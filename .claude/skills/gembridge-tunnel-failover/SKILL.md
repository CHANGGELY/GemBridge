---
name: gembridge-tunnel-failover
description: GemBridge 本地 MCP 网关（127.0.0.1:8787）对云端 AI 的公网出口排障与切换手册（macOS / Windows），含 Gemini Web 自定义连接器的新装/重装流程。当 Gemini/Claude 等云端客户端出现 CONNECTION_CLOSED / URL_UNREACHABLE、"GemBridge 没运行"、MCP 工具调用中途断流、连接器报 "We had trouble connecting to this server" 或 "Verify the URL and try again"、Funnel 保活守护报警，或需要把出口从 Tailscale Funnel 迁到 Cloudflare 命名隧道（及回滚）时使用。
---

# GemBridge 公网出口：排障、隧道切换与 Gemini 连接器接入

## 0. 先分清三层，别瞎修

```
云客户端  →  公网入口(Tailscale Funnel 或 Cloudflare)  →  本机 127.0.0.1:8787
   ①                          ②                                ③
```

- ③ 挂了：本地 `curl http://127.0.0.1:8787/` 无响应，或进程不在 → §3
- ② 挂了：本机访问公网 URL 正常，但**外部路径**不通（客户端报 CONNECTION_CLOSED）→ §4 / §5
- ① 挂了：客户端侧鉴权/会话问题，公网 URL 正常 → §6

**核心判据：本机 curl 通 ≠ 外部通。** 本机走就近入口，云端正从远端入口进来，是两条路。必须补一条“近似外部”的探针。

## 1. 30 秒诊断

把 `<PUBLIC_URL>` 换成你的公网入口（如 `https://<machine>.<tailnet>.ts.net` 或 `https://mcp.<your-domain>`）。

macOS / Linux：

```bash
curl -s -o /dev/null -w "local=%{http_code}\n" -m 5 http://127.0.0.1:8787/
curl -s -o /dev/null -w "public=%{http_code} t=%{time_total}s\n" -m 12 <PUBLIC_URL>/mcp
tailscale funnel status
tailscale status --json | python3 -c 'import sys,json;d=json.load(sys.stdin);print(d["Self"].get("Relay"), d["Self"].get("Online"))'
```

Windows（PowerShell 5.1 可用）：

```powershell
(Get-NetTCPConnection -LocalPort 8787 -State Listen -ErrorAction SilentlyContinue | Select-Object -First 1) -ne $null
try { $r=Invoke-WebRequest "<PUBLIC_URL>/mcp" -Method Head -TimeoutSec 12 -UseBasicParsing; $r.StatusCode }
catch { [int]$_.Exception.Response.StatusCode }          # 期望 401
& "C:\Program Files\Tailscale\tailscale.exe" funnel status
(& "C:\Program Files\Tailscale\tailscale.exe" status --json | ConvertFrom-Json).Self | Select-Object Relay,Online
```

结论映射：

- local 不通 → 重启网关（§2）。
- local 通、public 不是 2xx–4xx → Funnel 侧修复（§4），保活守护应已在 60 秒内处理。
- public 401 但外部很慢（>2s）→ 链路质量差，评估迁 Cloudflare（§5）。
- 客户端说“工具不存在 / 没挂 MCP” → **不是隧道问题**：Gemini 每轮都要显式 `@` 连接器（显示名以列表里的为准），接入步骤见 §6。

**探针健康口径**：`200 ≤ code < 500` 全算通（401/403 表示隧道通且在鉴权），只有 000/5xx 才算故障。把 401 误判成故障去“修”Funnel，会掐断正在跑的 MCP 连接。

## 2. 网关自身挂了

- 源码/venv 安装：`python gateway/task_gateway_ctl.py restart`（失败再 `start`）
- `uv tool` 安装：`gembridge restart`

会打断正在跑的 MCP 工具调用与 SSE 流，先确认没有长任务。

## 3. 排查“客户端没反应”先看网关访问日志

`gateway/task_gateway.py` 的 `uvicorn.run(...)` 设 `log_level="info"`、`access_log=True` 后，日志在 `<home_dir>/logs/task_gateway_stderr.log`（常见位置 `~/.local-agent-gateway/logs/`）。看到每次请求的来源 IP、方法、状态码、耗时，是区分“没发出去 / 发出去没回来 / 回来了客户端不用”的唯一硬证据：

- 日志里有 `POST /mcp` 且 200 → 请求到达且有响应，问题在客户端后续处理或该会话状态；
- 有请求但客户端提前断开（无响应行 / 499）→ 传输层被掐；
- **完全没有请求** → 客户端根本没发出，是云端客户端自身问题，与隧道无关。

不要因为“请求已取消”去动 Tailscale / Funnel。

## 4. Funnel 侧修复（默认方案）

```bash
tailscale funnel status                     # 应看到 / -> http://127.0.0.1:8787
tailscale funnel off && sleep 1 && tailscale funnel --bg 8787
tailscale funnel status
```

Windows 用 `& "C:\Program Files\Tailscale\tailscale.exe" funnel off` / `funnel --bg 8787`。

如果本机跑着保活守护（watchdog / launchd / 计划任务），它通常会自动做四件事：拉起 Tailscale、重挂 Funnel、重启网关、连续 3 次公网失败重建 Funnel。

**访问日志**：排查问题时把 `uvicorn.run(...)` 设为 `log_level="info"`、`access_log=True`；嫌吵改回 `access_log=False`。

## 5. 迁移到 Cloudflare 命名隧道

**触发条件（满足任一条才迁）**：72 小时内公网失败 ≥2 次；或 Funnel 再次导致云端任务中断且重启无法恢复；或用户明确要求。

**换的理由**：cloudflared 主动外连，NAT 不参与，断线秒级自愈，URL 固定。
**代价**：Cloudflare 边缘 **100 秒硬超时（524）**，长工具调用必须走 `job_submit` 异步；多一个常驻进程；到 CF 边缘质量不稳时可能要给它走代理。

完整步骤见 [`references/cloudflare-named-tunnel.md`](references/cloudflare-named-tunnel.md)。

## 6. Gemini Web 接入自定义连接器

适用：给某个 Google 账号新装 / 重装本机网关的 MCP 连接器。整条链路走同一个公网端点，不需要换隧道。

1. `https://gemini.google.com/customize/connectors` → **Create custom app**。
2. MCP Server URL 填公网端点（如 `<PUBLIC_URL>/mcp`），**Client ID / Client secret 全部留空** → Next。
   - 不要手填 client_id：手动模式会先对 `/mcp` 发 HEAD 探活，拿到 401 就判 “Verify the URL and try again”，此路不通。留空走动态注册反而能成。
3. 说明页勾选 “I understand …” → **Connect**。
4. 出现 Google 账号绑定页（标题 `Link your Google Account and [Custom] <host> account`）：**必须把内容滚到底**再点 **Agree and continue**。按钮被底部浮层压住时直接点会报 “interaction point is obscured”，不是按钮坏了。
5. 跳到本机授权页 → 填一次性配对码（`gembridge pair`，默认 120s 有效）+ Client Label（审计别名）→ **Approve Access**。
6. 回到 Gemini，等 **Save your custom app** 弹窗（App name 默认 `Gembridge`，列出动作数与 `Last synced`）→ **Connect**。
7. 列表最底部出现 **Custom apps / Gembridge** 即成功。注意它**不计入 Installed**（那一栏只数 Google 官方应用），别在 Installed 里找。

**验证真通（唯一硬口径）**：`@Gembridge 列出工作区根目录` → 网关审计日志出现 `POST /mcp tools/call` + 对应 `/v1/files/list 200`。不加 `@` 直接问“用 files_list 列目录”，模型会答“当前环境中没有这个工具”——这是没挂连接器，不是隧道故障。

**服务端正常长什么样**：`POST /oauth/register 201` → `GET /oauth/authorize 200` → `POST /oauth/authorize 302 approved` → `POST /oauth/token 200` → `initialize` → `notifications/initialized` → `tools/list 200` →（收尾再补一轮 `initialize`）→ `HEAD /mcp 401 (unauth_discovery)`。**HEAD 401 是正常探活，不是失败**。

**“We had trouble connecting to this server” 的归因**：出现在步骤 6 之前，说明没走到保存那一步（最常见是步骤 4 的账号绑定同意被跳过 / 取消），不是 OAuth 或隧道问题。重来一次、把第 4 步的 `Agree and continue` 点完即可。

**失败重试会留垃圾**：每次尝试都会生成一个 `lagk_cli_*` 客户端 + 一条同名 grant。多次失败后 `/ui` 里会出现多条同 alias 授权；保留最后成功那条，其余按 `client_id` 从 `oauth.db` 的 `oauth_tokens` / `oauth_grants` / `oauth_clients` 删掉。

## 7. 已知坑

1. **本机 curl 通不代表云端通**：本机可能 20ms 拿到 401，云端正从远端入口进来却连续 CONNECTION_CLOSED。别只在本机测。
2. **对称 NAT 打不了洞**：换目标就换外部端口，STUN 探到的端口对别人无效。只能靠固定端口映射或走中继。
3. **单边开洞不够**：只给本机做 UDP 映射，对端安全组不收入站 UDP 时仍走 DERP。
4. **`funnel --bg` 是持久的**：重启 tailscaled / 服务不丢配置，丢的是已建立连接。
5. **Gemini 的 MCP 挂载是按轮的**：每条消息都要 `@` 连接器名，否则模型说“工具不存在”，极易误判成隧道故障。
6. **会话上下文撑爆会被误认成网络问题**：老会话超限 + 悬空工具调用 → 换会话带交接单重开，别修网络。
7. **Windows 计划任务默认“仅用户登录时运行”**：重启后要登录才生效；改成 SYSTEM 会碰不到用户会话里的网关，不建议。
8. **`Register-ScheduledTask -RunLevel Highest` 非管理员会被拒**，且 try/catch 接不住（非终止错误）→ 用 `schtasks /Create ... /RL HIGHEST /F`。
9. **PowerShell 5.1 没有 `-SkipHttpErrorCheck`**：探测 401 要用 try/catch 读 `$_.Exception.Response.StatusCode`；不存在的 `ContentType` 带 charset 会被拒，SOAP 用 `text/xml`。
10. **保活守护的探针别把 401/403 当故障**：会造成“重建 Funnel → 掐断正常 MCP 连接”的假故障。健康判据用 `200 ≤ code < 500`，重建阈值别低于 3 次。
11. **`date +%M` 前导零会让 `$(( ))` 当八进制**：分钟 08/09/18/19/... 会报 `value too great for base`，心跳静默消失。写法用 `10#$(date +%M)`。
12. **Gemini 的 MCP 连接器是 Google 服务端发起，不是本机**：网关访问日志里会看到 Google IP 发来的 `DELETE /mcp 204`（会话清理）。判断“模型这轮到底有没有用工具”，只看有没有 `POST /mcp`，不要凭“它想了很久”猜。
13. **收尾阶段的 `HEAD /mcp 401` 是正常探活**，每次创建连接器都会出现一条甚至两条；别看它 401 就去改服务端、把 HEAD 放行成 200 或怀疑鉴权坏了。
14. **手动填 Client ID 是死路**：新 UI 的手动模式会先 HEAD 探活，401 直接判 “Verify the URL and try again”。Client ID / secret 留空、让 Gemini 走动态注册才能完成（细节见 §6）。
15. **连接器入口在 Custom apps，不在 Installed**：新建的自定义应用只出现在列表最底部，`Installed (N)` 只统计 Google 官方应用；找不到不等于没建成功，先翻到底部。
16. **“请求已取消”只能靠网关日志定性，禁止猜测归因**：权限卡一弹出用户就点了“始终允许”，点完整张卡变灰＝批准已提交（不是“死卡”）。**红线：任何情况下不得把故障归因于“用户没及时点允许”。**
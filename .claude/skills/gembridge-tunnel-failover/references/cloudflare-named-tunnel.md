# Cloudflare 命名隧道迁移手册（GemBridge，macOS / Windows）

## 目标

把云端 AI 访问本地 MCP 网关的入口，从 `https://<machine>.<tailnet>.ts.net/mcp`
迁到 `https://mcp.<你的域名>/mcp`。特点：**URL 永久固定**，本机主动外连，NAT/中继不再参与。
两端都适用：macOS 与 Windows。同一台机器只需要做一次。

## 前置条件

- 用户拥有域名，且该域名的 DNS 托管在 Cloudflare（NS 指向 Cloudflare）。
- 需要用户本人完成一次浏览器 OAuth 登录（`cloudflared tunnel login`），Agent 无法代替。
- `cloudflared` 已安装（见下）。

## 第 1 步：安装 cloudflared

优先试 Homebrew；若线路慢就直连下载：

```bash
brew install cloudflared || true

# 备选：直连下载（macOS arm64；其它平台换对应 release 文件）
cd /tmp
nohup curl -L --retry 8 --retry-delay 3 --max-time 2400 \
  -o /tmp/cf.tgz \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-darwin-arm64.tgz \
  >/tmp/cf_dl.log 2>&1 &
# 完成后校验（tar 里成员略小于可执行文件，解压出来才是可执行文件）
tar -tzf /tmp/cf.tgz && tar -xzf /tmp/cf.tgz cloudflared -C /tmp && /tmp/cloudflared --version
sudo install -m 755 /tmp/cloudflared /usr/local/bin/cloudflared
```

**不要**用断点续传拼前面的半截文件（会出现 `tar: Truncated input file`）。失败就 `rm` 重下。

Windows：

```powershell
winget install --id Cloudflare.cloudflared -e
# 或下载 cloudflared-windows-amd64.exe，改名 cloudflared.exe 放到 %USERPROFILE%\.local\bin\
& "$env:USERPROFILE\.local\bin\cloudflared.exe" --version
```

## 第 2 步：登录并建隧道

```bash
cloudflared tunnel login          # 打开浏览器，用户选域名并授权 → ~/.cloudflared/cert.pem
cloudflared tunnel create gembridge
# 输出 Tunnel ID，并生成 ~/.cloudflared/<TUNNEL_ID>.json
```

## 第 3 步：绑定固定域名

```bash
cloudflared tunnel route dns gembridge mcp.<你的域名>
# 等价于在 Cloudflare DNS 里加一条 CNAME: mcp → <TUNNEL_ID>.cfargotunnel.com（已代理）
```

## 第 4 步：写配置

`~/.cloudflared/config.yml`：

```yaml
tunnel: gembridge
credentials-file: <你的用户目录>/.cloudflared/<TUNNEL_ID>.json
ingress:
  - hostname: mcp.<你的域名>
    service: http://127.0.0.1:8787
  - service: http_status:404
```

`cloudflared` 的几条硬约束（写配置时容易踩）：

- 最长连接空闲 **100 秒**会被回收；MCP 长工具调用必须走 `job_submit` 异步，别开同步长等待。
- 源站响应超过 **100 秒**直接返回 524。
- 单连接并发、请求体大小有上限；大文件走网关自己的分片读取接口。

## 第 5 步：常驻（macOS launchd）

```bash
cloudflared service install        # 官方会写 LaunchAgent，但建议自己管，便于和网关统一日志
```

自管版本 `~/Library/LaunchAgents/com.gembridge-cloudflared.plist`：
`ProgramArguments = [/usr/local/bin/cloudflared, tunnel, --config, <你的用户目录>/.cloudflared/config.yml, run]`，
`KeepAlive = true`，`RunAtLoad = true`，日志写 `~/Library/Logs/gembridge-cloudflared.log`。

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.gembridge-cloudflared.plist
launchctl print gui/$(id -u)/com.gembridge-cloudflared | rg 'state|last exit'
```

Windows（计划任务，开机启动）：

```powershell
schtasks /Create /TN "GemBridgeCloudflared" /SC ONSTART /RU SYSTEM /RL HIGHEST /F `
  /TR "\"$env:USERPROFILE\.local\bin\cloudflared.exe\" tunnel --config \"$env:USERPROFILE\.cloudflared\config.yml\" run"
```

注意 `%USERPROFILE%` 在 SYSTEM 账户下不是你的用户目录，要么写绝对路径，要么改用 `/RU <你的用户名>` 让任务跑在用户会话里。

## 第 6 步：切网关的 PUBLIC_URL

macOS：

```bash
# 1) 改配置（保留原值备份）
cp ~/.local-agent-gateway/gateway.env ~/.local-agent-gateway/gateway.env.bak-$(date +%Y%m%d)
# 把 TASK_GATEWAY_PUBLIC_URL 改成 https://mcp.<你的域名>
# 2) 重启网关让 OAuth 回调地址生效
python gateway/task_gateway_ctl.py restart   # uv tool 安装则: gembridge restart
```

Windows：

```powershell
Copy-Item "$env:USERPROFILE\.local-agent-gateway\gateway.env" "$env:USERPROFILE\.local-agent-gateway\gateway.env.bak-$(Get-Date -Format yyyyMMdd)"
# 改 TASK_GATEWAY_PUBLIC_URL 后：
gembridge restart
```

## 第 7 步：验收

```bash
curl -s -o /dev/null -w "no-token=%{http_code}\n" -m 12 https://mcp.<你的域名>/mcp   # 期望 401
TOK=$(rg -o 'TASK_GATEWAY_TOKEN=(\S+)' -r '$1' ~/.local-agent-gateway/gateway.env)
curl -sS -m 20 -X POST https://mcp.<你的域名>/mcp \
  -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}' \
  -o /dev/null -w "init=%{http_code}\n"                                        # 期望 200
```

然后：

1. Gemini 连接器里把 `…ts.net/mcp` 改成 `https://mcp.<你的域名>/mcp`，重新 OAuth 授权一次。
2. 新开会话 `@GemBridge` 提一句“报一下 workspace_spec”，确认工具可用。
3. 保留 Tailscale Funnel 作为备用入口（两条同时存在不冲突，只是客户端只用一条）。

## 回滚（5 分钟）

```bash
# 1) gateway.env 的 PUBLIC_URL 改回 https://<machine>.<tailnet>.ts.net
python gateway/task_gateway_ctl.py restart
# 2) 卸掉 cloudflared 守护
launchctl bootout gui/$(id -u)/com.gembridge-cloudflared
# 3) 确认 Funnel 仍在
tailscale funnel status
```

Windows 回滚：`gateway.env` 改回 `https://<machine>.<tailnet>.ts.net` → `gembridge restart` → `schtasks /Delete /TN GemBridgeCloudflared /F`。

## 常见失败

| 现象 | 原因 | 处理 |
|---|---|---|
| `tunnel login` 打不开浏览器 | 默认浏览器被劫持/无 GUI | 手动复制终端里打印的 URL 到浏览器 |
| 域名 502/1033 | cloudflared 没连上或 tunnel id 不匹配 | `cloudflared tunnel info gembridge`，看 `launchctl print` 日志 |
| 调用 100 秒后 524 | 同步长工具调用 | 改用 `job_submit` + `job_status` 轮询 |
| SSE 空闲断流 | CF 边缘 100 秒空闲回收 | 网关侧加心跳，或客户端定期重连 |
| 连不上 CF 边缘 | 线路问题 | 让 cloudflared 走代理（`HTTPS_PROXY=http://127.0.0.1:<port>`），但会引入代理依赖 |
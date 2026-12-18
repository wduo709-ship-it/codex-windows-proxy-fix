# Codex Windows 代理重连修复指南

> 一句话结论：Windows 上使用系统代理时，Codex 若反复重连、要等很久才收到回复，多半是走了 `ReqwestDefault` 代理策略。在 `config.toml` 的 `[features]` 下开启 `respect_system_proxy = true`，重启后即可恢复。

本指南适用于使用系统代理的 Windows 电脑。典型症状是 Codex 发送消息后反复重连，等待较久才能收到回复。若 VPN 仅使用隧道模式，请先核实流量走向。

## 发给另一台电脑上 Agent 的指令

请按本指南检查系统代理、一次真实请求的日志和本机 Codex 版本。若符合本案例，先备份配置，再启用系统代理支持。保留其他设置，勿照搬案例中的端口和节点。重启后用已登录的请求验证，报告修改前后的重试次数、连接方式和回滚方法。无法验证时，请说明还缺哪一步。

## 本次修复经过

本机使用 Windows、Clash Verge 和 Codex CLI 0.178.0-alpha.5。系统代理指向 `127.0.0.1:7897`，Clash 选择了新加坡 SG02。端口和节点仅供对照。

| 检查项 | 修复前 | 重启后实测 |
| --- | --- | --- |
| 代理策略 | ReqwestDefault | RespectSystemProxy |
| WebSocket | 每次约 15 秒后超时 | 握手耗时 577 毫秒，状态码 101 |
| 已登录的请求 | 重试 5 次后回退到 HTTP | 重试 0 次，复用已建立的连接 |

**第一次尝试没有生效。** 在 `[model_providers.openai]` 下添加 `supports_websockets = false` 后，配置检查通过，但该版本的[内置 OpenAI 服务](https://github.com/openai/codex/blob/rust-v0.178.0-alpha.5/codex-rs/model-provider-info/src/lib.rs#L780-L801)忽略了它。撤销这次尝试并启用[系统代理策略](https://github.com/openai/codex/blob/rust-v0.178.0-alpha.5/codex-rs/http-client/README.md#outbound-proxy-policy)后，连接恢复正常。

## 先判断是否属于同一问题

**核对代理。** 打开 Windows 设置，在“网络和 Internet”中选择“代理”。核对实际代理地址或自动配置脚本。若代理未运行或端口与客户端不符，先解决这一项。不要把沙箱内的临时代理地址写入系统设置。

**对齐时间。** 发送“测试网络”，记录时间。查找 `retrying response stream` 和 `request_timeout` 等记录。若重试期间代理没有相应的 chatgpt.com 流量，直到出现 `falling back to HTTP` 才有流量，继续检查代理开关。

**定位日志。** 本例从用户配置目录的 `logs_2.sqlite` 以只读方式查询 `logs` 表，按时间和会话筛选 `feedback_log_body` 字段。版本不同可查应用诊断日志。只提取必要的时间、状态和次数，勿分享登录凭据、完整日志或代理订阅。

## 修改前先确认版本和开关

在 PowerShell 中运行以下只读命令。优先使用桌面应用自带的 CLI。若从 PATH 找到另一个版本，先核对正在运行的 codex.exe 路径。

```powershell
$cli = $env:CODEX_APP_RUNTIME_CLI_PATH
if (!$cli) { $cli = (Get-Command codex -ErrorAction Stop).Source }
& $cli --version
& $cli features list
```

在列表中查找实验开关 `respect_system_proxy` 并确认当前值。已开启时，先核实进程是否重新加载配置。开关缺失或已移除时，跳过写入，检查该版本的代理机制。

## 备份并只改一个开关

**备份。** 优先使用桌面应用实际采用的 `CODEX_HOME`，默认目录为 `%USERPROFILE%\.codex`。把其中的 `config.toml` 复制到同目录，文件名加上时间戳和 `.bak` 后缀。原文件不存在时，记录本次新建。

**修改。** 如果配置中已经存在 `[features]` 表，只更新或添加下方的键。内联表或点号键沿用原写法，避免重复定义。若无此表，在文件末尾添加以下两行。

```toml
[features]
respect_system_proxy = true
```

**复核。** 再次运行 `& $cli features list` 查看结果，确认开关已开启。若解析失败，立即回滚。不改全局代理、DNS、证书或防火墙。

## 重启后用真实请求验收

保持代理运行，保存工作后完全退出并重启 Codex。登录后发送“测试网络”，收到回复后再发一条短消息。仅检查重启后的日志。

| 观察结果 | 判断与处理 |
| --- | --- |
| 握手 101，消息正常返回 | 确认代理日志时间吻合，两条消息均无重试或回退。复用连接时可见 reused=true，无需每次重新握手。 |
| 未登录探测返回 401 | 仅说明接口可达。用已登录的请求复测。若仍报 401，检查登录状态。 |
| 仍超时或反复重连 | 核对实际配置路径、代理分流和节点对 WebSocket 的支持。若有证书错误，保留校验并排查信任链。 |

**回滚。** 如需撤销，只还原本次改动。确认无后续编辑时可用备份恢复，再重启复测。报告版本、备份位置、代理策略、握手状态、重试次数及未验证项。

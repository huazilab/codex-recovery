# Codex Recovery

An Agent Skill for diagnosing Codex failures and verifying the fix from the surface that failed. It covers model reconnects, failed tool startup, unresponsive chat queries, and Windows or Dot browser-control problems.

[简体中文](#简体中文) · [Skill instructions](skills/codex-recovery/SKILL.md) · [Model reconnect guide](skills/codex-recovery/references/model-reconnect.md) · [Windows and Dot guide](skills/codex-recovery/references/windows-and-remote.md)

## Try it

In Codex, run:

```text
$skill-installer install the skill at skills/codex-recovery from xiaofeilovecoding/codex-recovery
```

Then ask:

```text
$codex-recovery Codex signed in, but my first prompt shows Reconnecting... 2/5 before it gets a reply. Check the model transport and tell me whether HTTPS fallback occurred.
```

The skill separates sign-in failures from model reconnects and checks whether a WebSocket failure falls back to HTTPS. It also checks delivery before resending a message and uses separate probes for Windows commands, chat routing and Dot browser control. It requires no separate runtime or credentials.

Independent community project. [MIT License](LICENSE).

## 简体中文

Codex 排障 Skill，适用于命令启动失败、模型流断开、会话请求无响应，以及 Windows 和 Dot 的浏览器控制故障。先用最小探针定位，再到原故障环境验证。临时网络错误可以退避重试，权限拒绝、配置错误和发送结果未知各有处理办法。

在 Codex 中安装并调用：

```text
$skill-installer 从 xiaofeilovecoding/codex-recovery 安装 skills/codex-recovery
$codex-recovery Codex 登录后发首条消息，显示 Reconnecting... 2/5。请只读核对是否是 WebSocket 失败，以及是否回退到 HTTPS。
```

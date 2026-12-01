# Codex Recovery

An Agent Skill for diagnosing Codex failures and verifying the fix from the surface that failed. It covers model reconnects, failed tool startup, unresponsive chat queries, and Windows or Dot browser-control problems.

[简体中文](#简体中文) · [Skill instructions](skills/codex-recovery/SKILL.md) · [Windows and Dot guide](skills/codex-recovery/references/windows-and-remote.md)

## Try it

In Codex, run:

```text
$skill-installer install the skill at skills/codex-recovery from xiaofeilovecoding/codex-recovery
```

Then ask:

```text
$codex-recovery Dot can run PowerShell on my Windows PC, but its Edge inventory fails with native pipe error 2. Diagnose it without changing settings and tell me what's verified.
```

The skill helps you distinguish the Windows command runner, chat routing and browser control with separate probes. It sets a retry budget for transient failures, checks delivery before re-sending a message, and keeps a local success from becoming a false remote recovery claim. It requires no separate runtime or credentials.

Independent community project. [MIT License](LICENSE).

## 简体中文

Codex 排障 Skill，适用于命令启动失败、模型流断开、会话请求无响应，以及 Windows 和 Dot 的浏览器控制故障。先用最小探针定位，再到原故障环境验证。临时网络错误可以退避重试，权限拒绝、配置错误和发送结果未知各有处理办法。

在 Codex 中安装并调用：

```text
$skill-installer 从 xiaofeilovecoding/codex-recovery 安装 skills/codex-recovery
$codex-recovery Dot 能跑 PowerShell，但在枚举 Edge 前报 os error 2。请只读排查，并标出已验证和待验证的范围。
```

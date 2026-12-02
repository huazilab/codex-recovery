# Codex & Dot Recovery Skill

An Agent Skill for recovering Codex and ChatGPT Dot connections. Diagnose failed sign-in, `Reconnecting... 5/5` before the first reply, or a Dot browser-control call that fails even though local Codex works.

[简体中文](#简体中文) · [Skill instructions](skills/codex-dot-recovery-skill/SKILL.md) · [Sign-in and reconnect guide](skills/codex-dot-recovery-skill/references/model-reconnect.md) · [Windows and Dot guide](skills/codex-dot-recovery-skill/references/windows-and-remote.md)

## Try it

In Codex, run:

```text
$skill-installer install the skill at skills/codex-dot-recovery-skill from xiaofeilovecoding/codex-recovery
```

Then ask:

```text
$codex-dot-recovery-skill Codex signed in, but my first prompt reaches Reconnecting... 5/5. Check which transport and proxy settings the client used.
```

The skill separates sign-in failures from model reconnects and checks whether a WebSocket failure falls back to HTTPS. It also checks delivery before resending a message and uses separate probes for Windows commands, chat routing and Dot browser control. It requires no separate runtime or credentials.

Independent community project. [MIT License](LICENSE).

## 简体中文

Codex 和 ChatGPT Dot 排障 Skill。国内代理环境遇到登录报错、首条消息反复重连到 `5/5`，可以按指南分别检查登录流程、WebSocket 与 HTTPS 回退、客户端实际使用的代理。Dot 控制本机浏览器失败时，在出错的 Dot 会话单独验收。中文社区案例附在[重连指南](skills/codex-dot-recovery-skill/references/model-reconnect.md#community-cases-from-mainland-china)。

在 Codex 中安装并调用：

```text
$skill-installer 从 xiaofeilovecoding/codex-recovery 安装 skills/codex-dot-recovery-skill
$codex-dot-recovery-skill Dot 能跑本机 PowerShell，但枚举 Edge 报 os error 2。请只读排查，并区分本机对照和 Dot 端实测。
```

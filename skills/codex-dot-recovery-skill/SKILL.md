---
name: codex-dot-recovery-skill
description: Diagnose Codex and ChatGPT Dot failures, including sign-in or proxy errors, Reconnecting 5/5, unresponsive chats, Windows sandbox setup, and Dot browser control on a connected computer. Verify recovery from the affected client.
---

# Codex & Dot Recovery Skill

Identify the failing operation, caller, target host and exact surface before changing anything. Analyze each failure separately, even when several appeared together. For sign-in failures on a proxy network or the `Reconnecting... n/m` banner, read [Codex sign-in and model reconnects](references/model-reconnect.md). For Dot, Windows sandbox, chat routing or Computer Use, read [Windows and connected computers](references/windows-and-remote.md).

## Establish a baseline

1. Capture the exact command or tool, sanitized error, local timestamp with time zone, duration, versions, and request ID if available. Tell an explicit error, a bounded timeout, and an empty success apart.
2. Reproduce once with a minimal side-effect-free probe in the affected context. If useful, run the same probe on a known-good surface or chat. A local success narrows the fault and leaves remote recovery unverified.
3. Inspect narrowly scoped logs and effective settings from the failing runtime when available. Label stored configuration, process state and actual request behavior separately. Use `codex doctor --help` and, if supported, `codex doctor --summary`. Use the applicable in-product diagnostics on clients without the command. Check the [current incident status](https://status.openai.com/) when multiple independent surfaces fail. See [Codex diagnostic commands](https://learn.chatgpt.com/docs/developer-commands#codex-doctor).

## Decide whether to retry

| Evidence | Action |
| --- | --- |
| Temporary network failure, service startup, 502/503/504, retryable stream interruption or short-term throttling | Respect `Retry-After` if available. Otherwise use capped exponential backoff with jitter. Count caller and built-in retries together. |
| Repeatable missing endpoint or pipe, invalid config, explicit cancellation, authentication or permission failure, exhausted quota | Stop automatic retries. Verify the relevant dependency, configuration or entitlement. Try again only after evidence of a state change. |
| A send, mutation or other side-effecting request timed out or disconnected after submission | Check the destination or job status read-only before a resend. Replay only with supported idempotency or reliable evidence the operation did not land. Leave delivery unknown if it cannot be verified. |

For a safe transient probe, keep retries within the user's deadline or a small time budget proportional to the operation. Stop on success, cancellation or a permanent error. Account for automatic client retries before issuing another probe. See [OpenAI rate-limit guidance](https://help.openai.com/en/articles/5955604-troubleshooting-api-rate-limits-and-429-errors).

## Repair and verify

- Prefer the supported fix for the observed fault. Work within the user's authorized scope. If a change is justified, keep a rollback path, change one cause at a time and preserve ongoing work. Check for active tasks before restarting a component.
- Repeat the minimal probe on the original affected surface. Verify meaningful state at the destination for sends or mutations. Report the exact scope that passed and label untested scopes as pending. Roll back unsuccessful experimental changes when safe.
- If evidence stops at a boundary you cannot inspect, prepare a sanitized escalation. Include the failure time, tool and input, error, outcomes of the controls, minimal config summary, and changes already tried. Keep credentials, private paths, message contents and raw logs out of the public report. Use private support for requested diagnostic attachments.

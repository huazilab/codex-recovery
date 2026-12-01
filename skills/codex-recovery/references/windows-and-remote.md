# Windows and connected computers

Use this reference when local PowerShell startup, a connected computer's chat routing, or Windows Computer Use fails. Test one operation per surface with the same task and comparable permissions.

| Surface | Minimal probe | Evidence to capture |
| --- | --- | --- |
| PowerShell launch | `Write-Output 'POWERSHELL_OK'` | Whether the command actually started, marker, exit code, active sandbox, time and exact startup error. Compare the ordinary local and affected connected environments. |
| Chat list or read | Native history listing and one known chat's metadata; optionally a second known chat as control | Response and latency per call. File existence only proves local storage. Prefer a supported metadata read over resume or message send. |
| Windows Computer Use | Enumerate via the affected tool; open a new `about:blank` in the target browser, read it, close only that test page | Distinguish inventory, opening and reading. Verify the requested browser is on the intended computer. A successful PowerShell probe does not test browser control. |

## PowerShell and permissions

On Windows, Win32 error 1223 means cancellation. Check whether an administrator prompt was shown, approved, declined or left unanswered, and what setup logged before the error. This code alone does not establish which happened. If logs instead point to managed policy, a failed helper or filesystem access, investigate that specific mechanism. Permission errors inside the affected runtime can differ from the ordinary user's filesystem permissions. Confirm the active sandbox and approval mode before suggesting supported provisioning. Preserve UAC, filesystem ACLs and sandbox boundaries. [Microsoft system errors](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--1000-1299-) · [Windows sandbox setup](https://learn.chatgpt.com/docs/windows/windows-sandbox#troubleshooting-and-faq)

## Chat routing and unknown delivery

Verify the connected host and permissions for the actual client. Dot computer access and other Codex connectivity features have distinct contexts. Use native history or metadata tools first. If working directly with a supported app-server interface, `thread/list` and `thread/read` are read operations, and `thread/read` does not resume the chat. If a request was sent before the transport closed, inspect the receiving side before trying to send again. For a bounded history test ending without a reply, report a timeout and record the limit. [Dot computer connections](https://learn.chatgpt.com/docs/dots/computers-and-apps#connect-your-computers) · [Codex App Server](https://learn.chatgpt.com/docs/app-server)

## Computer Use pipe errors

A representative case had three independent facts: the remote PowerShell marker succeeded, the same browser probe passed in local Codex, and the connected Dot chat failed during inventory with Win32 `os error 2`. That combination narrows the fault to remote browser control. Check the actual failing chat, tool invocation and effective target. A saved plugin value or live host listener on its own does not identify which endpoint a remote request used. Compare the effective target with the active listener only through permitted diagnostics. Report unknown when the affected runtime does not expose it.

Prefer a supported refresh or repair backed by evidence. Treat internal cache remediation as case-specific and reversible, with explicit scope, a backup and a verified rollback. Preserve the working local path. After any host-side change, re-run the browser probe from the original affected chat. A fresh chat provides a diagnostic control and has its own result. A running executor or green local test leaves Dot verification pending.

An OpenAI contributor requested evidence from the exact chat that fails before clearing caches or reinstalling. Where available, collect a narrow effective configuration and per-chat overrides. Send sensitive logs only through an authorized private support path. [OpenAI Codex issue #59114](https://github.com/openai/codex/issues/59114) · [Codex feedback command](https://learn.chatgpt.com/docs/reference/slash-commands) · [OpenAI Support](https://help.openai.com/en/articles/6614161-how-can-i-contact-support)

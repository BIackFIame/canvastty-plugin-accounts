# Changelog

## 0.1.1

- Target CanvasTTY 2.0.0, declare the CanvasTTY platform and document installation and integration checks.

## Earlier development notes

### What you'll notice

- No more losing accounts when storage cannot be read at startup: the page and launches refuse with "try again" instead of showing an empty list that the next save would write over your accounts and key bindings.
- A failed save no longer leaves the page showing an account that is not saved, and a removal that did not save keeps the account's agent homes.
- `list_routes` and `pick_account` answer sooner with many accounts: they probe only the accounts a requested row needs, four at a time instead of one after another.
- A route says `ollama-old` or `no-effort` when the launch would fail for that reason, instead of `ready` or a silent default effort.
- The settings page looks up every account's saved key at once instead of one round trip per account, saves one change at a time, and keeps a pasted key in its field when storing it fails.
- Orchestrators can pass these launch options to `spawn_agent` again on the new core, which refuses undeclared ones.

### Accounts and storage

- A failed storage read at start is no longer taken as "nothing saved"; the service reads again on each request and refuses until it can, persisting nothing meanwhile.
- Save and key binding write first and change memory only once the host stored them, one at a time.
- The settings page removes an account before its key (a failed save keeps both).
- The account's Claude Code settings are kept: a broken file is set aside as `.claude.json.unreadable`, an unreadable one refuses the launch, the temporary file is unique, and the homes folder is checked and kept private.

### Routes and launches

- Routes and the launch preflight share one Ollama version rule.
- `list_routes` checks the effort like `pick_account`: an unknown effort is an error, an agent without the level gets `no-effort`.
- A check that finishes after its account was edited or removed does not publish its old result.
- An Ollama answer without Content-Length is cut off at 4 MiB while it is read, instead of being read whole and measured afterwards.
- Launch options declared `launch.delegable`. An orchestrator's choice changes only the model, its endpoint and the effort: folder trust is ignored for subagents, and the OpenCode, Kimi and Codex configurations carry no approval, permission or sandbox keys (tested against the core's pattern; an OpenCode model name that would be such a key is refused).

### Service transport

- Host calls fail after 30 s and past 64 in flight; all pending calls fail when the host closes the connection.
- Incoming frames are cut from raw bytes at the host's 1 MiB limit; an oversized frame is skipped to its newline. Requests beyond 64 running handlers are answered busy.
- A frame over 1 MiB is never written (an answer becomes an error, a host call fails, an event is dropped with a warning). While the host is not reading, frames wait for `drain` and waiting events and logs are capped at 8 MiB, oldest first; answers and host calls are never dropped.
- On shutdown or end of input the service takes no new work and lets running handlers answer during a short drain.

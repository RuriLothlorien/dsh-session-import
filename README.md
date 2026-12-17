# dsh-session-import

Import conversations from **Codex**, **Claude Code / Claude Desktop** and **WorkBuddy** into DeepSeek Harness as ordinary DSH sessions.

The bundle adds one entry to the sidebar. Its page lists every conversation it can find on this machine, and you choose how much of each one to bring across: a time window, projects, an optional message cap, and a four-level granularity.

[中文说明](README.zh.md)

## What it reads

| Client | Directory | Files |
| --- | --- | --- |
| Codex | `$CODEX_HOME` or `~/.codex` | `sessions/YYYY/MM/DD/rollout-*.jsonl`, `archived_sessions/`, titles from `session_index.jsonl` |
| Claude Code | `$CLAUDE_CONFIG_DIR` or `~/.claude` | `projects/<slug>/<session-id>.jsonl` |
| Claude Desktop | the same Claude directory | the desktop app drives the same engine, so its conversations are those transcripts whose `entrypoint` is `claude-desktop-3p`; the list labels them *Claude Desktop* |
| WorkBuddy | `$WORKBUDDY_HOME` or `~/.workbuddy` | `projects/<slug>/<session-id>.jsonl` |

Each directory is read only. Nothing is rewritten, moved, or deleted.

Files that cannot be parsed are counted and reported rather than treated as failures — that covers the encrypted rollouts a data-loss-prevention agent writes, in-flight files, and empty placeholders.

One conversation can own several files: Codex writes a continuation log on every resume carrying the same thread id. Those files are folded into one row and the row marks how many were folded (`×2`, `×3`).

Codex continuation logs are **slices, not copies**: each one starts where the previous one stopped, so the newest turns live in the newest file and no file holds the whole conversation. They are therefore stitched together in write order, with records de-duplicated by item id across slices and the per-slice preamble (`AGENTS.md`, `<environment_context>`, the skills list) kept from the first slice only. A WorkBuddy resend fork is a full replay instead, so there the largest file alone is the conversation.

## Granularity

Every level contains everything the level above it does.

| Level | Contains |
| --- | --- |
| L1 摘要 / summary | user and assistant prose |
| L2 对话 / talk | plus the developer and system notes the client injected once the conversation had started |
| L3 工具 / tools | plus tool calls and their outputs, truncated to `toolOutputLimit` |
| L4 完整 / full | plus reasoning, and tool outputs in full |

The message cap keeps the most recent *n* messages of a conversation and aligns the result to a user turn, so a trimmed import still opens on something the user said. It defaults to **All**: a long conversation cut to its last hundred messages looks exactly like a failed import, so the cap is opt-in rather than opt-out.

The opening instructions a client replays at the start of a transcript are scaffolding, not conversation: at L2 and above they are kept only after the first real user turn.

One model response becomes one step: its reasoning, prose and the tool calls it issued share a single assistant message, with the tool results right behind them instead of pooled at the end of the turn. Codex records carry no response id, so the plugin splits responses on a new reasoning or prose record following a tool output, and on a further tool call inside an assistant message already spoken; Claude Code and WorkBuddy name the response directly and keep their own boundaries.

## What an import produces

Each selected conversation becomes a real DSH session:

- it is stored in the normal session directory, so it survives a Host restart;
- it joins the Workspace that owns the conversation's original directory, and a Workspace is created when none matches (`createWorkspace`);
- it is resumed once after writing (`publishSessions`), which is what makes the sidebar row, its title, and further conversation available immediately instead of after a restart;
- one log line per event, in the format the read path validates, so a broken write is reported at import time rather than when you open the session.

A second import of the same conversation is skipped. Enable *write a copy* to import it again at a different granularity; the copy gets a numeric suffix. Re-importing without a copy still repairs grouping and publication, which is what the **修复分组 / Repair grouping** button does.

Conversation ids are namespaced per source (`session-claude-<id>`, `session-workbuddy-<id>`), except Codex, which keeps `session-<id>` so sessions written by earlier builds stay attached to their transcripts.

## Install

Point the profile at a release asset — the packed bundle, not a checkout:

```bash
dsh plugin install https://github.com/RuriLothlorien/dsh-session-import/releases/latest/download/dsh-session-import.tgz
```

Or install from a local copy of that same archive, which is what `INSTALL.md` covers for an offline hand-off.

The bundle needs a DSH that provides the plugin Web carrier, the session persistence service, and the workspace registry. Supported DSH versions are `0.2.2-rc.5` and every 0.3.0 release from `0.3.0-rc.1` on (`>=0.3.0-rc.1 <0.4.0-0`). DSH 0.2.2-rc.5 additionally needs its `connection` service for the browser-trust fence; DSH 0.3.0 enforces that on the WebServer itself, so `connection` is not injected.

## Configuration

Defaults ship in `cordis.patch.yml` and are declared in the bundle's `Config` schema, so the settings form shows them and a mistyped value fails the load instead of being ignored. Override any field in the profile's plugin row; a row that sets one field restates all of them, because a row's config replaces the bundle's rather than merging with it.

| Key | Default | Meaning |
| --- | --- | --- |
| `codexHome` | `''` | Codex directory; empty means `$CODEX_HOME`, then `~/.codex` |
| `claudeHome` | `''` | Claude directory; empty means `$CLAUDE_CONFIG_DIR`, then `~/.claude` |
| `workbuddyHome` | `''` | WorkBuddy directory; empty means `$WORKBUDDY_HOME`, then `~/.workbuddy` |
| `toolOutputLimit` | `4000` | characters kept per tool output at L3; `0` keeps everything |
| `createWorkspace` | `true` | create the Workspace an imported session belongs to |
| `publishSessions` | `true` | resume an imported session so it appears without a restart |

## Endpoints

The browser half talks to the Host half below `/session-import`. All three endpoints are `POST` and are reachable only over the loopback interface.

Every request passes the Host's own browser-trust fence first. On DSH 0.3.0-rc.1 and later the route is registered with `auth: 'required'`, so the WebServer runs the same `webserver/authorize` check that guards `/api` before this plugin's handler sees the request, and the handler admits only the local owner Peer; a request whose `Host` names any domain other than this listener is refused even when a matching `Origin` accompanies it. That closes DNS rebinding, which `Origin`-only comparison cannot; it also refuses a bare `Origin:` and a request carrying no DSH session. On DSH 0.2.2-rc.5 the handler asks `ctx.connection.requestRejection` directly, which applies the same rules, and refuses the request if that legacy service or method is absent.

- `/ping` — the directory each source resolves to.
- `/scan` — the conversations found, with the requested scope applied.
- `/import` — write the selected conversations. A conversation is identified by `{source, id}` and must be one the Host scanned itself, so no path ever crosses the wire.


## Layout

```
lib/index.js    Host entry: endpoints, workspace grouping, publication
lib/sources.js  one adapter per client: directory, scan, transcript → items
lib/build.js    items → DSH session events, per granularity
lib/client.js   sidebar icon and the import page
```

## License

MIT.

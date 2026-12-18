---
name: sop-runner-rig
description: "Run, resume and maintain stateful multi-step workflows with time-decaying routing trails, over the hooosberg/SOP.md contract. Use when asked to 'run the workflow', 'resume the run', 'check which targets are rate-limited or degraded', 'inspect an unfinished cross-session run', 'check trails.log', or 'save an operational lesson'. Also the RIG entry point for the SOP.md pack. Upstream ships one skill (sop-runner); this layer adds RIG gates and the estate routing."
---

# SOP.md (RIG layer over hooosberg/SOP.md)

SOP.md is an RFC 2119 plain-text workflow contract with time-decaying routing
(`trails.log`) and a 7-tool MCP server for AI agents. Its one skill, `sop-runner`,
executes and resumes stateful multi-step workflows, checks which targets are
hard-inhibited or cooling down, inspects unfinished cross-session runs, and saves
operational lessons into Field Notes.

Upstream's contract and MCP server are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/SOP.md` (fork of `hooosberg/SOP.md`, MIT)
- Upstream pinned: `81b76e9`
- Upstream skill: `skills/sop-runner/SKILL.md`
- Upstream ships a 7-tool MCP server; the skill declares compatibility with Claude Code,
  Codex, Gemini CLI, OpenCode, Antigravity, Cursor, Zed, Kilo Code, Qwen Code, Goose,
  CodeBuddy/WorkBuddy, Trae and Qoder.

## What it is for

Multi-step workflows that **span sessions** and need durable state: releases, audits,
reconciliation, syndication, migrations. The workflow's state lives in the filesystem
(`run.yaml`, `trails.log`), so an agent can resume where the last one stopped without
re-deriving anything from chat history.

The time-decaying routing is the distinctive part. `trails.log` records which target was
used and how recently; a trail that has not been touched decays out of the routing
preference. That prevents a one-off lucky path from becoming a permanent default.

## When to reach for it

- A workflow runs over multiple targets (endpoints, channels, repos) and needs to know
  which ones are **hard-inhibited**, **rate-limited**, **cooling down**, **degraded** or
  **healthy** before it picks one.
- A run was interrupted and the unfinished state must be inspected from `run.yaml`.
- An operational lesson needs to be saved to Field Notes so the next run starts smarter.

## When not to

- Single-step work. Use a saved skill.
- Work with no cross-session state. There is nothing for `trails.log` to decay.
- Work where the target choice is deterministic anyway (one target, no routing decision).

## RIG gates (binding)

- **Gate-D.** Any outward action — publishing, sending, deploying, a paid API call —
  stays `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false`. Running a workflow that
  only reads and writes local state is internal and needs no gate. Source:
  `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the repo or the state files.** Keychain names only; never print or
  store raw keys. `run.yaml` and `trails.log` are durable files and travel with the
  repo. Source: `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  state file, taken through a different path than the one that wrote it. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **`trails.log` decays.** A target you used yesterday may not be preferred today, and
  that is the design, not a bug. Do not "fix" the decay by pinning a target.
- **`run.yaml` is the resume point, not the chat history.** If a session ended
  mid-workflow, the state is in `run.yaml`. Reconstructing from conversation is the
  wrong path and will drift.
- **Hard-inhibited means do-not-touch, not try-later.** The distinction between a
  hard inhibit and a cooldown is the whole point of the check. Do not route around a
  hard inhibit.
- **The MCP server is 7 tools.** If a tool is missing from the runtime, the MCP server
  did not load. Check the server, do not reimplement the call by hand.
- **Field Notes are operational lessons, not a knowledge base.** They exist so the next
  run of the same workflow starts better.

## Files

| Path | What it is |
|------|------------|
| `skills/sop-runner/SKILL.md` | Upstream's skill. Read it first |
| `scripts/` | The SOP tooling |
| `rig/SKILL.md` | This layer |

## Terms

- **SOP** — the RFC 2119 workflow contract. The keywords MUST, SHOULD and MAY carry
  their RFC meaning.
- **Trail** — a routing record in `trails.log`. It decays with time.
- **Hard inhibit** — a target that must not be used at all, as opposed to one that is
  merely cooling down.
- **Cooldown** — a temporary rate limit on a target. It expires.
- **Run state** — `run.yaml`, the durable state of an in-flight or finished workflow.
- **Field Notes** — the store of operational lessons saved for future runs.

## Limits

- The MCP server must be registered and reachable for the skill's tool calls to work.
  Without it, the skill has nothing to call.
- Decay timing is a design choice upstream makes, not a tunable RIG exposes. Treat the
  decay curve as given.
- The skill knows about workflows that exist in the workspace. It does not invent
  workflows or targets that are not there.
- This layer documents and installs the skill. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `skills/sop-runner/SKILL.md` — the skill's own description: run or resume a recurring
  workflow, check target health, inspect `run.yaml`, check `trails.log`, save lessons
  into Field Notes; the frontmatter also carries the license (MIT) and the runtime
  compatibility list
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/SOP.md> at `81b76e9`; upstream
  <https://github.com/hooosberg/SOP.md> at `81b76e9`; both MIT

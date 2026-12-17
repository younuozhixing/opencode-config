---
name: company-tools
description: Use when building, packaging, shipping/deploying, managing Python envs, running diagnostics, or discovering and calling any company CLI tool (`unodeploy` plus the `uno*` toolbox) — drive them instead of ad-hoc build, ssh, curl, or tool hunting.
---

## One front door: `unodeploy` + the company toolbox

`unodeploy` (`~/unodeploy/bin/unodeploy`, installed on PATH as `unodeploy`) is the
ONE tool for discover → build → package → publish across every Unomove repo, and the
inventory that installs and lists every company CLI. Use it — never ad-hoc cargo /
make / rsync deploy steps.

Locate it first: `command -v unodeploy` (entry `~/.local/bin/unodeploy`); if it is not on
PATH, run `~/unodeploy/bin/unodeploy` directly. If a toolbox command is missing, install
or refresh it with `unodeploy tools install` (`tools scan` + `tools collect` regenerate
`~/unodeploy/tools/tools.json` and `tools/bin`) — never write a replacement.

### Build / ship / toolchain
- `unodeploy build <repo>` (or `--all -j 4`) — compile (cargo / cargo-zigbuild / `unouv` + uv build).
- `unodeploy ship <repo>` — build → package → upload, one command.
- `unodeploy cross build|ship <repo> --targets fleet|rig|server` — cross-build from one target matrix.
- `unodeploy validate` — static checks: native arch/format, wheels, bundle checksums.
- `unodeploy env <repo>` — pinned-Python venv through `unouv`.
- `unodeploy doctor` — tools / config / registry / toolchain health.
- `unodeploy cache` — bust web asset caches; `unodeploy logs -n 20` — event trail;
  `unodeploy progress` — live runs; `unodeploy run <cmd>` — any command with a progress bar.

Fleet deploy from this Mac is `deploy/ship.sh` (`--only <host>`, `--stage`); a node
whose rollout is its own script runs that script after the tool's build.

### Discover and manage the toolbox
- `unodeploy tools list` — every collected company CLI and where it is installed (`~/.local/bin`).
- `unodeploy tools scan|collect|install` — refresh the inventory (`~/unodeploy/tools/tools.json`,
  `tools/bin`) and install into a prefix.
- Every tool self-documents: `<tool> --help`. `bin/README.md` in unoai is the on-demand index.

### The coding toolbox (on `~/.local/bin`; `command -v <tool>`)
- `unoai-doctor` — read-only "is unoai healthy, where is my work?": services, worker, engines,
  every repo's worktrees and git hazards. `--json`, `--live`, `--fleet`, `--repos`.
- `unoai-agent-health` — what the agent is doing right now: sessions, stall, orphan sidecars,
  worker link. `--all`, `--json`.
- `unoai-worktrees list|ensure|land|reap` — isolate work in a worktree, then land it back.
- `unoai-jump` — reach a company machine (write-enabled; `--read-only` for diagnostics).
  NEVER raw `ssh`/`scp`/`rsync-over-ssh`.
- `unoaxel` — HTTP probe/download (`-O`, `-I`, `-s`, `-k`). NEVER `curl`/`wget`.
- `unoai-fleet status|pull` — fleet reachability/drift; VPS data → build-host backup (pull-only).
- `unoai-validate` — live validation of every engine/model.
- `unouv` — the company uv wrapper (pinned Python, GFW-safe mirrors); use it instead of bare
  `uv`/`pip`. `uno-activate` exports the unolib prefix env.
- `uno-repo status|collect` — repo roster upkeep + publish libs; `uno-link status|bump` —
  pin consumers to the latest published lib.
- `uno-tool list|get|put|bundle` — the company tools registry page from the terminal.
- `unoai-drain` — pull-only bug drain / autofix; `unoai-ship-when-online <target>` — land a
  missed deploy when a node's ssh returns.
- `unoai-image`, `unoai-img-edit|extract|fit`, `unoai-cjk-deck` — image / deck asset work.
- `unoai-keys`, `deploy/keys.sh` — engine key pool and secrets.

### Use them systematically
1. Before hand-rolling a command, check the toolbox: `unodeploy tools list`, then `<tool> --help`.
2. Prefer the tool's subcommand over re-implementing build/deploy/env/ssh/http logic.
3. Diagnose with the read-only probes (`unodeploy doctor`, `unoai-doctor`, `unoai-agent-health`)
   before editing.
4. The hard rules hold in every repo: `unoai-jump` not raw ssh, `unoaxel` not curl/wget,
   `unodeploy` not ad-hoc build/deploy.

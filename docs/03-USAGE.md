# 03 — Usage

## The two workflows

### Wazi Agent Task (the point of the template)

`workflow_dispatch` inputs:

| Input | Default | Meaning |
| --- | --- | --- |
| `task_file` | `tasks/example-task.md` | a file in the repo whose text becomes the task |
| `task` | *(empty)* | inline task text — overrides `task_file` |
| `turns` | `6` | sequential engine sessions |
| `model` | `opencode/deepseek-v4.1-flash-free#high` | free-tier engine model |
| `budget_minutes` | `25` | per-turn wall-clock budget |

Each turn is one attached engine session. The runner:
frames the turn (task + turn number + previous-turn tail), runs it, streams a
filtered tail to the console, and on a free-limit hit heals the app and
retries the same turn. Full JSONL, prompts, stderr, and `summary.txt` land in
the `wazi-agent-task-<run_id>` artifact.

### Wazi Quota Smoke (the diagnostic)

`calls` (default 25) one-shot attached calls, fresh session each; every
free-limit triggers heal+retry of the same call. PASS = all answered. Run it
once after adopting the template (and whenever upstream Wazi Code releases
change behavior).

## Task files: the only convention

Put any `.md` under `tasks/`; point the workflow at it. Its **entire text**
becomes the agent's task. That's the whole contract — no required schema.
Good tasks nonetheless state:

- **Objective** — what done means, in checkable terms.
- **Deliverables** — concrete files/tests to produce.
- **A filesystem convention** — where the agent keeps durable state across
  turns (`PROGRESS.md` is the shipped default in the run book).

Because each turn is a fresh engine session, **the filesystem is the only
memory**. A task that keeps state in chat (not on disk) will re-learn each
turn. The runner also carries the tail (`TASK_CONTEXT_TAIL_CHARS`, default
1500 chars) of the previous turn's answer into the next prompt — enough to
keep the thread, not enough to substitute for on-disk state.

The shipped `tasks/example-task.md` is deliberately neutral (a tiny CLI
tool + tests). Replace it with anything: convert a codebase, drain an issue
backlog, write a test suite, do a repo audit, draft migration docs — the
runner does not care about the content.

## Sizing a run

- `timeout-minutes ≥ turns × (budget + ~2 min heal slack)`.
- Defaults: 6 × (25 + 2) = 162 → 240 is safe. For longer autonomous shape:
  `10 turns × 15m` (choppier, more re-orientation) or `4 × 45m` (deeper
  chunks). Both fit 240. For more, raise `timeout-minutes` toward 360 and/or
  chain runs (below).
- The engine spawns many tool/sub-agent calls *within* each turn
  (`--auto`), so "10-20 subagents over 2-3 hours" is typically 3-6 turns of
  deep work, not 20 turns.

## Customization

- **Commit results** — the workflows run `contents: read`. To let a task
  push its work, bump the workflow `permissions` (`contents: write`) and
  configure a git identity before the run step:
  ```yaml
  - name: Configure git identity
    run: |
      git config user.name "agent-bot"
      git config user.email "agent-bot@users.noreply.github.com"
  ```
  Then your task file instructs the agent to commit when a turn's chunk is
  done. (Use `GITHUB_TOKEN` for pushes only within the same repo; the
  template never stores credentials.)
- **Scheduled runs** — add to the workflow's `on:`:
  ```yaml
  schedule:
    - cron: "21 */6 * * *"
  ```
  The concurrency group makes overlap safe (queued, not cancelled).
- **Chained runs** — for unbounded back-to-back work, have the job's final
  step dispatch itself (needs `actions: write` permission and an
  authenticated PAT in a secret if you keep the repo private; a
  self-dispatching pattern is sketched in docs/06).
- **Different app version** — override `WAZI_TARBALL_URL` +
  `WAZI_SHA256` envs on the install step and bump the cache key; keep in
  mind the patcher's target map is version-specific (docs/04).
- **Extra envs** — the runner reads many knobs (see README table); set them
  on the run step's `env:`.

## Where to look when a run is weird

1. The **run summary** (job log tail + `summary.txt` artifact): verdict,
   rotations `start -> end`, exit IPs seen, heal count.
2. The **turn artifacts**: `turn_N.prompt.md` (exactly what the agent got),
   `turn_N.events.jsonl` (full engine transcript), `turn_N.stderr`.
3. `bash .github/scripts/start_wazi_app.sh status` — app/service/egress
   state at the run's start and end (printed automatically).

If any of that names a symptom you recognize, docs/05 has the fix.

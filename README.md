# Wazi Code Actions Template

**Run the Wazi Code desktop app itself — its autonomous OpenCode engine and its self-healing egress — inside a GitHub Actions runner, as a reusable template for multi-hour, quota-proof AI agent workloads.**

This template contains **no project-specific prompts or tasks**. You bring the task (any prompt, any project — code conversion, repo archaeology, test generation, documentation drains, anything an agent can do in a workspace); the template provides the runtime that keeps the agent alive for hours on the anonymous **free tier** without rate-limit stalls.

---

## Why this exists

The Wazi Code desktop app (https://github.com/DiyonGamage/Wazi-Code) bundles the OpenCode engine CLI and an egress gateway. When the engine hits the anonymous free-tier wall, the app **does not give up**:

1. A 2-second watchdog scans the engine log for `Free usage limit reached`.
2. It rotates to a **fresh, probe-verified WARP exit** (bundled MASQUE/wireproxy transports).
3. The app restarts ("bounce") and the engine re-binds its connections through the new exit.
4. The free tier is limited **per IP, not per identity** — so a fresh exit restores the window and the workload continues.

That self-healing loop is a property of the *app*, not of any CLI wrapper. So instead of assembling DIY components around a detached CLI, this template runs **the whole app, headlessly (Xvfb), inside the runner** — exactly the setup that never hits rate limits on a desktop.

```
┌────────────────────────── GitHub runner (ubuntu-latest) ──────────────────────────┐
│                                                                                    │
│  Xvfb :99 ──► Wazi Code app (Electron, headless)                                   │
│                 │  stages patched opencode-cli, runs `serve --service`             │
│                 │  egress gateway on 127.0.0.1:13430  (routing + autoRotate)      │
│                 │  2s watchdog ──► rotate exit ──► bounce ──► re-bind             │
│                 ▼                                                                  │
│  `opencode run ...`  (attaches to the app's background service)                    │
│         ▲                                                                          │
│         └── run_agent_task.sh / wazi_quota_smoke.sh (this template)                 │
└────────────────────────────────────────────────────────────────────────────────────┘
```

**Field evidence from the repo this template was extracted from** (GitHub-hosted `ubuntu-latest` runners):

| Test | Result |
| --- | --- |
| 25-call attached smoke | PASS — 25/25 answered in 62s |
| **150-call continuous hammer** | **PASS — 150/150 answered, 0 failures**; the runner IP's window exhausted mid-run, the app rotated through **6 fresh WARP exits (5 distinct IPs)**, each heal ≈ 50s, 11 minutes of continuous unattended work |
| Real worker dispatches through the app | PASS — engine probe green, workers ran the full lane pipeline |

## What's in the box

```
.github/scripts/
  install_wazi_cli.sh    installs the FULL official app (3.0.0, SHA-pinned) + patches the CLI
  start_wazi_app.sh      lifecycle manager: start | bounce | heal | status
  wazi_patch_cli.py      byte-length-preserving patcher for the Linux CLI (see docs/04)
  test_wazi_patch_cli.py  patcher unit tests (no binary required)
  factory_common.sh      shared lib: one attached engine call, heal, rate-limit detect, model policy
  run_agent_task.sh      the generic multi-turn autonomous task runner
  wazi_quota_smoke.sh    the quota hammer diagnostic
.github/workflows/
  wazi-agent-task.yml    ⭐ the main workflow — run any task, N turns, self-healing
  wazi-quota-smoke.yml   diagnostic: prove quota self-heal before trusting real work
tasks/
  example-task.md        the task-file convention (a neutral example — replace it)
docs/
  01-ARCHITECTURE.md     how the app runs headless in CI, service discovery, egress
  02-QUOTA-MODEL.md      the per-IP free tier: experiments, evidence, the heal loop
  03-USAGE.md            inputs, task files, multi-hour patterns, customization
  04-PATCH-NOTES.md      why the CLI binary is patched, and how it stays safe
  05-TROUBLESHOOTING.md  symptom → cause → fix
  06-ADVANCED-FACTORY.md the multi-role "agent factory" pattern (orchestrator/worker/tester)
```

## Quickstart

1. **Use this template** (green *Use this template* button) or fork it. Public or private — both work; the app tarball and all egress components are fetched from public sources.
2. Open the **Actions** tab → **Wazi Agent Task** → **Run workflow**.
3. Fill in either `task_file` (a path in the repo, default `tasks/example-task.md`) or `task` (inline text), plus `turns` / `budget_minutes`. Run it.
4. Watch the live log: the app installs (~347 MB, cached across runs under key `wazi-app-3.0.0-v1`), starts headless, the engine probe goes green, and each turn's filtered output streams to the console. The run summary ends with `VERDICT: PASS — every turn answered; quota never stopped the workload.`

**First run: also execute `Wazi Quota Smoke`** (e.g. `calls: 25`). It is the end-to-end health check of the whole self-heal path — cheap (~2 min) and independent of any task.

### The 10-20-subagents / 2-3-hour shape

A "turn" is one attached engine session — but a single session already spawns many sub-agent tool calls (`--auto` mode: plan, read, edit, run, verify…). So the autonomous shape is layered:

- **Within a turn**: the engine freely spawns tool/sub-agent calls for that chunk of work.
- **Across turns**: `run_agent_task.sh` chains sessions on the FILESYSTEM (the prompt tells the agent where durable state lives), carrying the previous turn's answer tail into the next prompt.
- 6 turns × 25 min is the shipped default; raise both (e.g. 10 × 15 or 4 × 45) — just keep `turns × (budget + ~2 min heal slack)` under the job's `timeout-minutes` (240 by default, GitHub's public ceiling is 360).

## Configuration reference (all optional)

| Variable | Default | Meaning |
| --- | --- | --- |
| `TASK_PROMPT` / `TASK_PROMPT_FILE` | — | the task text (inline / repo path) |
| `TASK_TURNS` | `6` | sequential engine sessions |
| `TASK_MODEL` | `opencode/deepseek-v4.1-flash-free#high` | engine model (free tier) |
| `TASK_BUDGET_MINUTES` | `25` | per-turn wall-clock budget |
| `TASK_HEAL_RETRIES` | `3` | extra heal+retry attempts per turn |
| `TASK_CONTEXT_TAIL_CHARS` | `1500` | previous-turn context carried forward |
| `TASK_ARTIFACT_DIR` | `/tmp/wazi-task` | logs + summary location (uploaded as artifact) |
| `WAZI_HOME` | `~/wazi` | where the app is installed (cache this) |
| `WAZI_START_PASSES` | `3` | start-mode probe passes |
| `WAZI_ROTATION_WAIT_S` | `240` | max wait for a rotation to complete |
| `WAZI_TARBALL_URL` / `WAZI_SHA256` | pinned 3.0.0 | override to pin another release |
| `WAZI_SMOKE_CALLS` | `25` | hammer size for the smoke test |

The two workflows expose the most common ones as `workflow_dispatch` inputs — no editing required.

## How it works (short version; details in docs/)

1. **Install** — `install_wazi_cli.sh` downloads the SHA-pinned official 3.0.0 Linux tarball, lays out POSIX shims, runs `wazi_patch_cli.py` (the bundled CLI embeds Windows build paths that break it on Linux — replaced byte-for-byte, see docs/04), and exposes the patched binary as `~/.local/bin/opencode` with a hard version gate.
2. **Start** — `start_wazi_app.sh start` ensures Xvfb, launches the app detached (`setsid`), waits for the background service (`~/.local/state/opencode/service.json`) and egress routing, then proves the engine live with an `FC_OK` probe — handling a pre-exhausted IP by waiting for the app's own rotation + bounce.
3. **Work** — every `opencode run` **attaches** to the app's background service; the app's egress gateway carries engine traffic behind its verified WARP exit. `</dev/null` on stdin (the v3 CLI polls stdin when no TTY — an open pipe would hang) and file-based output capture are both load-bearing details (docs/01).
4. **Self-heal** — on any free-limit signal: `factory_wazi_app_heal` waits for a **new** rotation (reads the app's `egress.json` rotations counter), bounces the app, and re-probes; the same turn is retried. Model-variant fallback is the last resort, never fatal.

## Fair use & notes

- The free tier is generous but not infinite: this template exists to make *legitimate long-running workloads* resilient, exactly as the desktop app does for a human user. One runner, one app, one workload at a time (workflows are concurrency-grouped to prevent overlap).
- The runner workspace is ephemeral; anything durable must be committed or uploaded. The template's workflows run with `contents: read`; raise permissions only if your task needs to push commits (docs/03 shows the pattern).
- No credentials are stored or shipped anywhere in this repo — the engine uses the app's anonymous community identity.

## Credits

- [Wazi Code](https://github.com/DiyonGamage/Wazi-Code) by Diyon Gamage — the app whose runtime and self-healing egress this template hosts.
- [OpenCode](https://opencode.ai) — the engine CLI the app bundles.
- The scripts here were extracted, unchanged in their load-bearing parts, from a production "agent factory" repo that converted a React Native codebase to Kotlin/Compose for hours at a time on the free tier; its multi-role architecture is documented in docs/06.

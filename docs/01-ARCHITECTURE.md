# 01 — Architecture

How the Wazi Code desktop app becomes a CI-native autonomous agent runtime.

## The one-sentence design

**Do not reconstruct the desktop app's behavior with DIY components — run the app itself, headless, inside the runner, and let it own the engine and the egress.**

## Component map

```
GitHub-hosted runner (ubuntu-latest)
│
├── ~/.local/bin/opencode            patched engine binary (hard version gate v3.0.0)
├── ~/wazi/app/wazicode-linux-x64/   the complete official app (347 MB, SHA-pinned)
│     ├── ai.wazicode                 Electron entrypoint (launched on Xvfb :99)
│     └── resources/opencode-cli     the bundled engine, patched → shims
├── ~/wazi/shim/                     POSIX shims the patched binary resolves against
├── ~/.config/ai.wazicode.desktop/
│     ├── cli/3.0.0-x64/             staged CLI copy the app launches (`serve --service`)
│     └── egress/egress.json         egress gateway state: routing, autoRotate,
│                                    rotations[], history[] (exit IPs), active{}
├── ~/.local/state/opencode/service.json   background-service discovery
└── Xvfb :99                         virtual display for the headless Electron app
```

Everything under `~/wazi` and `~/.local/bin/opencode` is cached across runs
(`actions/cache` key `wazi-app-3.0.0-v1`), so after the first run the install
step is a marker check, not a 347 MB download.

## Lifecycle

```
install_wazi_cli.sh            start_wazi_app.sh                 run_agent_task.sh / wazi_quota_smoke.sh
─────────────────────          ─────────────────────────         ──────────────────────────────────────
download + SHA check  ──►       Xvfb up ──► app up (setsid) ──►   per call:
lay out shims                   stage patched CLI                 opencode run --auto --archived
patch CLI (10 byte edits)       service.json healthy?             --format json --model ...
install ~/.local/bin/opencode   egress routing enabled?            </dev/null, output → FILE
version gate v3.0.0             FC_OK live probe                  on free-limit → heal → retry
```

Three properties make this work on a headless runner; each is load-bearing
and was discovered the hard way:

### 1. Attached, not detached

`opencode run` (v3) **attaches to a background service** when one is
discoverable via `~/.local/state/opencode/service.json` — and the service
the desktop app runs *is* that service. Every `opencode run` from any
script therefore rides the app's engine session, and with it the app's
egress gateway. There is no per-call proxy wiring anywhere in the runner:
the app owns egress, period.

### 2. stdin must be closed

With no TTY, the v3 CLI polls stdin for piped input and blocks forever on an
open, never-EOF pipe. Every invocation in this template ends with
`</dev/null`. CI runners have no TTY by default, which is why this bit on
interactive machines first.

### 3. Output goes to files, not pipes

The background service is a grandchild process; after a budget-timeout kill
of `opencode run`, a piped capture can block on EOF indefinitely. Capturing
to a file (then appending to the run-level event log) keeps timeout
semantics exact: kill the call, keep the partial transcript, move on.

## The egress gateway

`~/.config/ai.wazicode.desktop/egress/egress.json` is the ground truth for
the app's egress state:

```json
{
  "routing": true,
  "autoRotate": true,
  "rotations": [ /* one entry per rotation event */ ],
  "history": [ /* exit IPs tried, in order */ ],
  "active": { "transport": "masque|wireproxy|psiphon|direct", "ip": "104.28.247.68" }
}
```

- Default policy: `routing:true` + `autoRotate:true` — the self-healing
  behavior is on out of the box.
- `start_wazi_app.sh` reads this file (never guesses): the rotations counter
  is how a heal *waits* for a rotation to complete; the exit IPs are how run
  summaries report evidence.
- A "bounce" = stop app + service, relaunch, wait healthy. The engine's
  long-lived connections re-bind through the *active* exit — this is why a
  rotation alone is not always enough and the heal sequence is
  rotate → bounce → probe.

## The heal path (who does what)

| Step | Actor | Mechanism |
| --- | --- | --- |
| 1. Detect limit | the **app** | 2s watchdog scans the engine log for `Free usage limit reached` |
| 2. Rotate | the **app** | probes bundled WARP transports, selects a working exit |
| 3. Re-bind | `start_wazi_app.sh heal` | waits for rotations-counter > baseline, bounces the app |
| 4. Verify | `start_wazi_app.sh heal` | live `FC_OK` probe through the new exit |
| 5. Continue | `run_agent_task.sh` | retries the SAME turn (model untouched) |

The runner never talks to the WARP transports directly; it only reads the
app's own state file and restarts the app. That boundary is what keeps this
template honest: all egress intelligence stays inside the app, so upstream
changes to the app's rotation logic flow through automatically.

## Why the whole app and not the CLI alone

| Approach | Result |
| --- | --- |
| Detached CLI only | works until the first free-limit; then hard-fails (no egress, no rotation) |
| CLI + DIY WARP rotation wrapper | egress works, but the rotation/verification/rebind logic is yours to maintain and drifts from the app |
| **The app itself (this template)** | the app's own watchdog, probe verification, and rebind do the healing; the runner only orchestrates lifecycle |

## Job-level shape

- `runs-on: ubuntu-latest` (public free tier; ~14 GB disk free of ~21 GB — the app + cache fit comfortably).
- One `concurrency` group per workflow (`cancel-in-progress: false`): one app, one workload at a time.
- `timeout-minutes: 240` on the task workflow — always keep `turns × (budget + ~2 min heal slack)` under it; GitHub's public ceiling is 360.
- Artifacts: per-turn prompts, event JSONL, stderr, and `summary.txt` are uploaded `if: always()`.

# 05 — Troubleshooting

First, always read the run summary (job log tail / `summary.txt` artifact):
verdict, `app_rotations_during_run`, `exit_ips_seen`, heal count. Then
match a symptom below.

| # | Symptom | Likely cause | Fix |
| --- | --- | --- | --- |
| A1 | `sha256sum -c` fails on install | tarball changed upstream, or truncated download | re-run (curl retries 3x); if persistent, the release was re-published — re-pin `WAZI_SHA256` |
| A2 | `opencode-cli serve` died at startup / `ERR_INVALID_ARG_VALUE` | unpatched (Windows-path) binary reached the app | the stage-copy ordering in `start_wazi_app.sh` handles this; if you changed it, revert — patched CLI must be staged *before* app launch (docs/04) |
| A3 | `active_transport=direct`, `exit_ip=-`, no rotations ever, heal timeouts | egress routing not enabled | `start_wazi_app.sh` reads `egress.json` defaults (`routing:true autoRotate:true`); if the config was modified, restore defaults and bounce: `bash .github/scripts/start_wazi_app.sh bounce` |
| A4 | `run` hangs forever at the first turn | stdin left open (no `</dev/null`) — the v3 CLI polls stdin when no TTY | keep the runner's invocation exactly as shipped; never pipe stdin to `opencode run` |
| A5 | Turn output empty / piped capture blocks after budget-kill | output captured to a pipe instead of a file | keep file-based capture (`run_opencode_live`); the service is a grandchild, pipes block on EOF |
| A6 | `engine probe failed (pass 3)` at start with clean egress | runner IP genuinely exhausted AND app couldn't rotate (rare) | re-dispatch the workflow — a fresh runner usually has a fresh IP; check quota-smoke for the baseline |
| A7 | `Xvfb is required ... could not be installed` | apt install failed (offline/transient) | re-run; `ubuntu-latest` ships apt and the script installs `xvfb` itself |
| A8 | Every heal says "no rotation observed within 240s" but `autoRotate:true` | the engine never actually hit the limit text (different upstream wording) or the app's watchdog changed upstream | bump `WAZI_ROTATION_WAIT_S`; check the engine stderr in artifacts for the actual limit wording; if wording changed, add it to the free-limit regexes in `run_agent_task.sh` / `wazi_quota_smoke.sh` |
| A9 | Turns all fail with rc≠0, no free-limit text, probe passes | engine/session state wedged (upstream regression) | bounce before retrying is already automatic; escalate via a fresh run; if persistent, pin/check a different app release |
| A10 | Cache restore of `~/wazi` "hits" but install re-patches | marker/layout check failed (e.g. `~/.local/bin/opencode` missing from cache scope) | harmless: patch is idempotent; ensure the cache `path:` list includes both `~/.local/bin/opencode` and `~/wazi` exactly as the workflows ship them |
| A11 | Second concurrent dispatch queued, first one blocked | concurrency groups (by design) | one app/one workload at a time — this is intentional |

## Diagnostic commands (run inside a job step)

```bash
bash .github/scripts/start_wazi_app.sh status     # app / Xvfb / service / egress state
cat ~/.config/ai.wazicode.desktop/egress/egress.json | python3 -m json.tool | head -40
opencode --version                                 # must print v3.0.0
opencode service status                            # background service URL + health
tail -50 /tmp/wazi-app.log                         # Electron app log
python3 .github/scripts/test_wazi_patch_cli.py     # patcher self-test (no binary needed)
```

## The one-run health check

When in doubt: **run `Wazi Quota Smoke` with `calls: 25`** — it exercises
install, start, attached calls, and the full heal path end-to-end with zero
task content. If smoke passes but a task run fails, the problem is the task
(prompt, budget, or filesystem convention), not the runtime.

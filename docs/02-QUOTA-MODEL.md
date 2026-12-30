# 02 — The quota model

Everything below was established experimentally while building the repo this
template was extracted from. It explains *why* the self-heal works and what
evidence exists that it does.

## The core fact: the free tier is per-IP, not per-identity

Three experiments pinned this down:

1. **Burned IP + fresh identity** — exhaust the window on an IP, then swap to
   a brand-new anonymous identity on the *same* IP → still rate-limited.
   Identity rotation alone does not reset the window.
2. **Same IP through a WARP exit** — the identical identity, same machine,
   routed through a WARP exit with a different egress IP → quota restored.
3. **Back on the burned IP** — engine returns to the exhausted IP → limited
   again.

Conclusion: **the window is keyed to the egress IP.** Rotating the exit IP
therefore resets it — no identity tricks, no account games. That is exactly
the lever the Wazi Code app pulls automatically.

## The self-heal loop, precisely

```
engine call ──► provider answers with "Free usage limit reached"
                    │
                    ▼
        app watchdog (scans engine log every 2s)
                    │
                    ▼
        rotate: probe bundled WARP transports ──► pick a verified exit
                    │
                    ▼
        (runner-side heal) wait rotations-counter to move
                    │
                    ▼
        (runner-side heal) bounce the app  ──► engine re-binds to new exit
                    │
                    ▼
        (runner-side heal) FC_OK live probe ──► retry the SAME turn
```

Two subtleties worth internalizing:

- **Rotation ≠ immediate relief.** The engine holds long-lived connections;
  after a rotation they must re-bind, which happens on an app bounce. The
  heal sequence is rotate → bounce → probe — all three, always.
- **The runner never invents its own healing.** If no rotation happens
  within `WAZI_ROTATION_WAIT_S`, the heal falls back to a bounce (which
  re-binds through whatever exit is active) and, failing that, the model
  chain. Failure is degraded, never fatal, and never fabricated success.

## Evidence (GitHub-hosted runners, real runs)

| Run | Workload | Outcome |
| --- | --- | --- |
| Smoke, 25 attached calls | 25 one-shot runs, fresh sessions | PASS — 25/25 answered in 62s; app running on display :99; patch 10/10 applied, 0 Windows paths left |
| **Hammer, 150 calls** | 150 one-shot attached runs | **PASS — 150/150, 0 failed (147 direct + 3 post-heal); the runner IP's window exhausted mid-run; 6 rotations through 5 distinct WARP exit IPs; each heal ≈ 50s; 11 minutes continuous** |
| Worker dispatch | full role pipeline through the app | PASS — engine probe green, pipeline executed end-to-end |

The 150-call run is the interesting one: the quota did trip — *several
times* — and it never mattered. That is the entire thesis of this template
in one sentence: **quota stops nobody; it only costs ~50s per rotation.**

## What a healthy run looks like in the logs

```
[wazi-app] engine probe passed (pass 1); routing=True autoRotate=True rotations=0 active_transport=direct exit_ip=-
[agent-task] turn 3/6 attempt 1/4 on opencode/deepseek-v4.1-flash-free#high...
[agent-task] turn 3/6: free-tier window hit — app self-heal engaged
[wazi-app] rotation completed (count 2 -> 3).
[wazi-app] bouncing the Wazi app (engine re-binds through the active exit)...
[wazi-app] heal verified; routing=True autoRotate=True rotations=3 active_transport=masque exit_ip=104.28.247.68
::notice::Wazi app healed: engine re-bound behind a fresh verified exit...
[agent-task] turn 3/6: ok (61s, attempt 2)
...
VERDICT: PASS — every turn answered; quota never stopped the workload.
```

If you see `active_transport=direct` and constant `exit_ip=-`, egress routing
is off (see docs/05, symptom A3).

## Budgeting rotations into your schedule

- Each heal costs ~50s (rotation wait + bounce + probe).
- A window seems to survive on the order of ~100 light one-shot calls per
  IP for the flash free model; heavier turns burn it faster.
- For a 6 × 25min task, budget for 2-4 heals, i.e. add ~10 min of slack to
  the job timeout. If heal storms exceed that, something else is wrong —
  see docs/05.

## Fair-use stance

The app ships this self-healing behavior for desktop users; this template
simply runs the app where CI work happens. Use it for legitimate long
workloads — one runner, one workload at a time (the workflows enforce it
via concurrency groups). Don't parallelize many runners to multiply free
capacity; that is abuse of the mechanism, not a use case.

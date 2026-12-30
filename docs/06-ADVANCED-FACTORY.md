# 06 — The advanced pattern: an "agent factory"

This template was extracted from a production repo where the runtime you
just read about drove a **multi-role agent factory** that converted a React
Native app to Kotlin/Compose — hours of autonomous work per run, on the free
tier, with quota self-healing (the 150-call hammer in docs/02 came from it).
That repo's prompts and project specifics are not part of the template; the
*architecture* is documented here because it is the natural next step once
single runs (docs/03) work for you.

## Roles

```
              ┌──────────────┐
     issues ─►│ orchestrator │ plans waves, assigns lanes, files follow-ups
              └──────┬───────┘
                     │ dispatches (workflow_dispatch)
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐ ┌─────────┐  ┌─────────┐    one per "lane" (isolated branch
   │ worker 1 │ │ worker 2│  │ worker N│    + allowed-path boundary + label)
   └────┬────┘ └────┬────┘  └────┬────┘
        │           │            │
        ▼           ▼            ▼        agent output is PR'd per lane,
   ┌────────────────────────────────┐    verified by the tester, merged by
   │ tester (verify + build + e2e)   │    the builder into an integration
   └───────────────┬────────────────┘    branch
                   ▼
   ┌──────────────────────────────────┐   builder = release rail: gradle
   │ builder (integrate + ship APK)   │   assemble + artifact + tag
   └──────────────────────────────────┘
```

- **Orchestrator** — reads the backlog (issues), plans a *wave*, dispatches
  per-lane workers with a bounded instruction.
- **Workers** — one autonomous `run_agent_task`-style run per lane; each
  works only within `allowed_paths` for that lane (enforced pre-commit), on
  its own `lane/<name>` branch, and must update a handoff file the tester
  reads.
- **Tester** — picks up the handoff, runs builds/tests/e2e, files
  severity-labeled issues (P0-blocker / P1-bug / P2-gap) on failure.
- **Builder** — integrates verified lanes into the integration branch and
  ships.

## The three load-bearing ideas worth stealing

### 1. Lanes: parallel isolation

`lanes.json` declares each lane's branch, allowed paths, labels, handoff
file. Two lanes never touch the same files, so workers run concurrently
without stepping on each other — the merge later is boring. A boundary check
in the worker refuses to commit paths outside the lane's allowlist.

### 2. Drain gates: a convergent stop condition

A factory like this can run forever, so "stop" must be *provable*: the
orchestrator/worker/tester share one stop rule — **all waves done AND the
open-issue count at the drain level (P0/P1/P2) is a verified zero**. Key
properties (each was a bug before it was a rule):

- One shared implementation for all three roles — they can never disagree
  about when to stop.
- **Fails open**: a failed gh query yields the sentinel `-1` ("unknown"),
  which is treated as "keep running" — a broken API may never masquerade as
  "complete".
- Deduplication by issue number — one issue with several labels must not
  be counted twice.

### 3. Chain dispatch with cooldown

Workers re-dispatch themselves while work remains (`workflow_dispatch` to
their own workflow with `chain_depth+1`, gated on `MAX_CHAIN` and a pause
variable), with a randomized cooldown trimmed to the remaining job window
so a long sleep can never be killed by the job timeout mid-chain — that
would lose the chain silently.

## The quota layer, unchanged

Every role's engine calls went through the exact scripts this template
ships — same `install_wazi_cli.sh`, same `start_wazi_app.sh`, same
attached-run semantics, same `factory_wazi_app_heal` on every free-limit
retry point. That is the point of the extraction: **the factory is the
scheduling/stop logic; the template is the runtime.** You can build any
shape of factory (or none) on top of this template without ever touching
the egress/heal machinery.

## What to add if you rebuild a factory on this template

1. `lanes.json` + a worker script that reads it (branch, allowlist, handoff)
2. A boundary check that refuses out-of-lane commits (git-path diff vs the
   allowlist)
3. Severity-labeled issues from the tester + a shared `count_open_drain_issues`
   / `factory_drain_decision` pair with the fail-open sentinel
4. Self-dispatch with `chain_depth`, `MAX_CHAIN`, a pause variable, and a
   window-aware cooldown
5. `permissions: actions: write` (same-repo dispatch uses `GITHUB_TOKEN`;
   cross-repo or private-repo chains need a PAT in a secret — never commit
   one)

The template's `factory_common.sh` keeps the generic halves of that library
(model policy, attached-run call, heal, rate-limit detection, artifact
helpers) so only the project-specific parts above are yours to write.

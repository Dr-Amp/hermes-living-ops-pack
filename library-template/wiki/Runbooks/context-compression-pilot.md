---
title: Context compression pilot
aliases:
  - Headroom-style context compression pilot
created: 2026-07-06
updated: 2026-07-06
type: runbook
status: active
area: operations
subarea: context-management
knowledge_layer: compiled-wiki
tags: [runbook, context, compression, evaluation, guardrails]
related:
  - "[[Runbooks/knowledge-lifecycle]]"
  - "[[Runbooks/route-card-before-side-effects]]"
confidence: medium
---
# Context compression pilot

## Purpose

Use context compression as a measured pilot, not a default replacement for full context. The goal is to reduce context cost or latency without silently losing evidence, constraints, or user preferences.

## Adoption gate

Before enabling compression broadly, run it on representative trajectories where full context already succeeds:

1. **Baseline task set**: choose real sessions/tasks with known good outcomes.
2. **Compressed replay**: run the same task with compression enabled.
3. **Diff the result**: compare decisions, cited evidence, safety boundaries and final artifacts.
4. **Failure taxonomy**: record whether failures came from missing constraints, stale state, wrong source priority, or tool-output truncation.
5. **Rollback**: keep a documented way to disable compression per profile, cron, or route.

## Acceptance criteria

- No loss of safety limits, user approvals, secrets policy or side-effect gates.
- No loss of source priority: live systems and canonical docs still beat summaries.
- Compression failures are observable with logs or counters.
- A failed compressed run falls back to full context or asks for evidence instead of guessing.
- Benchmarks include at least one long operational task, one code task, one knowledge-curation task and one user-preference-heavy task.

## What not to do

- Do not enable globally after a single health check.
- Do not treat “tool connected” as proof that compressed reasoning is correct.
- Do not compress away explicit human decisions, approval gates, credentials policy or current-state warnings.
- Do not use compression to justify larger noisy prompts; reduce and structure source material first.

## Output

Record results in an operation ledger with:

```yaml
baseline_task:
compressed_result:
full_context_result:
differences:
missing_evidence:
acceptance: pass | fail | needs_more_runs
rollback:
```

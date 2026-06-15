---
title: Route Card Before Side Effects
type: runbook
status: active
area: ops
subarea: side-effect-gates
tags: [runbook, safety, architect, scout, preflight]
confidence: high
related: ['[[Runbooks/serious-research-lane]]', '[[Runbooks/architect-proposal-gate]]', '[[Runbooks/librarian-curation-loop]]']
---
# Route Card Before Side Effects

## Purpose

Do not let a generic tool name, provider label, repository, model family, or community signal become an action. Before any operation that can spend money, mutate files, change services, alter configuration, post externally, or write active memory, create a small **route card** and verify the exact route.

This is a generic pattern for fast-moving tools and integrations. A Scout or radar may discover a promising signal; the Librarian may preserve the lesson; the Architect may propose a test. None of those steps proves the action is safe.

## Route-card checklist

```yaml
intent: what the operator wants
scope:
  target: exact repo/service/file/store/provider/tool
  environment: local|sandbox|production|external
  side_effects: none|file_write|service_change|money|external_post|active_memory|other
route:
  tool_or_provider: exact implementation, not just a marketing name
  endpoint_or_command: exact command/API/workflow if applicable
  required_fields: list explicit required inputs
preflight:
  dry_run_available: true|false|unknown
  exact_payload_or_diff_recorded: true|false
  cost_or_quota_checked: true|false|not_applicable
  rollback_or_backout: path or explanation
approval:
  required: true|false
  approved_by_operator: true|false
status: blocked|ready_for_sandbox|ready_for_apply
coverage_gaps:
  - docs_gap
  - pricing_gap
  - permission_gap
  - community_gap
  - rollback_gap
```

## Hard rule — fail closed

Block the action when:

- the route is only a broad label rather than an exact implementation;
- cost, quota, permissions, required fields, or disabled/private-preview state are unknown;
- the action would affect credentials, billing, production services, active memory, external publishing, or user data without explicit approval;
- the rollback path is not known;
- the signal came from a radar/community source and has not been verified against official docs or local state.

Allowed blocked outcomes:

1. keep it as evidence or a candidate;
2. create a read-only sandbox plan;
3. ask the operator for a scoped approval string;
4. choose a safer route with a completed preflight.

## Radar signals are not routes

External radars, repo watches, community skill indexes, Discord/forum leads, and search results are **sensors**. They can suggest candidates, but they do not install tools, patch configs, create crons, write memory, or alert the operator by themselves.

## Verification before reporting ready

- Cite evidence paths or official docs.
- State the exact route and side effects.
- Record dry-run/test output when available.
- State what was not executed because it required approval.
- Run the library lint if the route card is promoted to canon.

Related: [[Runbooks/serious-research-lane]], [[Runbooks/architect-proposal-gate]], [[Runbooks/librarian-curation-loop]]

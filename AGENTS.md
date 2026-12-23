# Agent instructions

This repository manages the shared infrastructure for the DigitalOcean lab. Use it to operate the existing platform, not to rebuild it. Before work that affects deployment or service ownership, read the directly applicable sections of [README.md](README.md), [docs/RUNBOOK.md](docs/RUNBOOK.md), and [docs/REPOSITORY-BOUNDARY.md](docs/REPOSITORY-BOUNDARY.md).

## Sources of truth

- Treat Git as the intended configuration and the live server as the source of current runtime facts. Compare them before diagnosing drift or proposing a change.
- Do not assume this repository contains every workload on the VM. Inspect the affected workloads and their direct dependencies, including stopped containers, volumes, and schedules where relevant. A platform-wide inventory belongs to explicitly scoped platform maintenance.
- Keep project-specific application code, workflows, datasets, and experiments in their own repositories. Keep `services/` empty or generic in the canonical repository.
- Keep secrets outside Git and out of reports. Never print complete environment values, private database records, tokens, or unfiltered sensitive logs.

## Work boundaries

- Keep components independently implementable and testable through explicit public contracts. Do not add formal layers or abstractions solely for modularity.
- Follow the [central methodology, §§2.3 and 4.3](https://github.com/AndreySamojlov/codex-project-methodology/blob/main/development-methodology.md): one Story executor, inline Tasks, no subagents from Story executors, and independent review at Story level. Preserve existing executors at the next safe transition.
- Read and change only the current ticket's owners and necessary contracts. Ask the parent for specific missing knowledge; the parent revises the scope or decomposition when it is insufficient. Apply the same boundary to review.
- Own the simplicity and quality of the change. Do not add unrelated fixes, refactoring, or a mandatory `project-health` pass. The parent scopes technical debt and systemic diagnosis separately.

## Operating modes

### Observe

Use read-only inspection by default. Check the current state before drawing conclusions. Separate verified facts, hypotheses, and unchecked areas in reports.

You may inspect container state and resource use, host capacity, service health, recent relevant log signals, monitoring targets, backup timestamps, schedules, exposed ports, and Git-to-deployment differences. Limit log output to the smallest useful scope and redact sensitive values.

### Plan

For each proposed change, state the evidence, expected impact, affected services, downtime and data-loss risks, validation steps, and rollback path. Prefer the smallest change that addresses the confirmed cause.

### Execute

Make infrastructure or repository changes only after the user explicitly approves the concrete change. Before changing the server, inspect dependencies and establish a recovery point appropriate to the risk. Prefer reviewed, Git-tracked configuration and update the owning operational documentation with the change.

## Protected operations

- Never delete Docker volumes, alter production database contents or schemas, perform broad upgrades, change firewall or SSH configuration, or restart the entire stack without explicit approval for that specific operation.
- Do not start a second PostgreSQL SSH tunnel on local port `15432`. Check the supervised `lab-do-db-tunnel` task and the listening port first; follow [docs/RUNBOOK.md](docs/RUNBOOK.md).
- Do not treat a successful backup command or a fresh dump as proof that recovery works. Do not start a restore without explicit approval and an isolated target.
- Do not introduce floating image tags or automatic image upgrades. Follow the per-service manual upgrade procedure in [README.md](README.md) and [docs/RUNBOOK.md](docs/RUNBOOK.md).
- Do not expose database ports publicly. Inspect published host ports and firewall rules when reviewing exposure.

## Verification and continuity

- Task verifies changed behavior, its safety, directly affected contracts, and local tests. For an approved operational change, select checks of the changed service and directly affected paths within that boundary.
- Story verifies its acceptance criteria and changed component interactions. General product regression is prohibited during Task and Story, including under Impact Testing, related-risk checks, or diagnostic broadening.
- Epic completion owns product integration and system checks, E2E regression, acceptance, and release. Preserve recovery checks, protected-operation approvals, and mandatory release gates; do not release unverified changes to production. A conflicting broad gate goes to the parent for a delivery-route decision, without running prohibited regression or bypassing the gate.
- Strengthen checks of changed behavior when degradation appears. Ask the parent to scope systemic diagnosis separately; degradation does not expand the current ticket.
- Report exactly what was checked and what remains unknown.
- Keep durable operational facts in the document that owns them. Extend the existing runbook instead of duplicating its procedures. Task records material local results; Story records material changes for the Epic; Epic updates affected FACT owners once before completion. A full documentation audit is not a Task or Story closure requirement. Record temporary incidents separately from stable project guidance.
- Do not claim that an assessment, backup, rollback, or recovery test succeeded unless its result was observed.

For work tracked in Ticket, follow the [profile ticket content and reading rules, §3](C:/Users/samoj/.codex/development-methodology.md#3-intent-и-fact). Prepare description and expected result at creation; keep one INTENT document per ticket and execution facts in comments. Use Q-02 compact for navigation and expanded to add only the selected ticket’s full Intent. Request comments, workflow, metrics and details explicitly when needed; use Q-03 for other documents and Q-07 for events. --context aliases canonical compact. Meaningful intent revisions remain allowed. Preserve historical Result/Plan records and file workflows outside Ticket.

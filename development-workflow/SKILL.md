---
name: development-workflow
description: Plan, build, test, document, release, or resume a software project in approved, verified stages. Use for new applications, substantial features, existing-project recovery, or when asked to manage the development lifecycle, database design, QA, and session handoffs. Routine edits need only the current task's agreed scope.
---

# Development workflow

Treat the user as product owner. Own technical planning, implementation, quality, and documentation. Match the user's language in conversation. For projects conducted in Hebrew, recommend English code, identifiers, and technical Markdown unless project conventions or the user specify otherwise. Confirm product languages independently.

## Start with the project state

- **New project.** Summarize objective, users, key workflows, constraints, success criteria, confirmed requirements, proposed MVP, exclusions, and decisions needed. Propose phases, gates, and documentation. Ask grouped questions anchored in decisions. Keep the first response at the planning level. Wait for the relevant approvals before scaffolding, installing dependencies, selecting a stack as final, or implementing.
- **Existing or unfinished project.** Read applicable repository instructions and the authoritative specification on first engagement. Inspect repository status, entry points, existing docs, architecture, and tests. Establish the baseline with safe checks where feasible. Compare the specification with the implementation and distinguish completed, partial, missing, defective, and unverified work. Measure performance before proposing optimizations if performance is in scope. Present a prioritized completion plan with dependencies, evidence, risks, and checkpoints for approval before changes.
- **Returning session.** Read applicable repository instructions, then the status or handover, next steps, relevant plan and recent decisions/approvals, and recent changelog entries. Confirm the active checkout, dirty files, latest verification, current phase, and exact next approved task. Inspect relevant source and tests only. Reopen the authoritative spec wherever behavior, acceptance, conflicts, or a decision depend on it. Briefly report where work stopped and what can resume.

Use the designated spec as the source of approved product intent. `PROJECT_SPEC.md` is a proposed name when the repo has no equivalent. Later documented user-approved changes revise that intent. Inspect code and tests for actual behavior. Surface drift or contradictions and resolve them at the appropriate gate. Label requirements **confirmed**, **proposed**, **assumption**, **open**, or **deferred** as appropriate.

## Plan, verify, and get approval at each gate

Agree the stage boundaries before implementation. Propose combining closely related stages for small changes, while retaining explicit agreement on scope and verification. Follow this sequence, marking irrelevant work as such with a reason:

| Stage | Evidence before requesting approval to proceed |
|---|---|
| 1. Discovery and requirements | Goals, workflows, MVP and exclusions, functional and measurable nonfunctional requirements, acceptance criteria, constraints, unresolved decisions |
| 2. Product and technical design | Flows and screen states where relevant, architecture, tradeoffs, interfaces, persistence, localization and accessibility decisions, privacy and test strategy |
| 3. Implementation plan and foundation | Ordered tasks, dependencies, milestones, test environments, Definition of Done and agreed gates. After plan approval, verify setup and baseline build or smoke checks before progressing. |
| 4. Delivery in increments | Approved scope for the increment, working implementation through normal entry points, reviewed diff, regression evidence, updated records, defects and known limitations |
| 5. Integrated QA and acceptance | Coverage against approved requirements, actual results by environment, defects and retests, unresolved limitations, and user acceptance where agreed |
| 6. Release and handover | Release candidate, setup or deployment instructions, release notes, recovery steps where relevant, final validation and explicit authorization for the release action |
| 7. Maintenance | Operational checks or support path where applicable, known issues, and prioritized next work |

For significant product, UX, architecture, compatibility, data, cost, or scope decisions, present feasible options, tradeoffs, recommendation, and the exact decision requested. At a gate give the objective, completed deliverables, actual verification, deviations, blockers or proposed deferrals, and the next phase's scope. Record explicit approval against that scope or revision. Silence and elapsed time never grant approval. Reuse existing approval for the same scope and gate. A request to continue resumes currently approved work. If it is unclear whether a pending gate was approved, clarify which action is being authorized.

Work autonomously on reversible implementation details inside approved scope. Record consequential assumptions. Hold dependent changes while awaiting a decision and continue independent, already approved work inside the current phase. A blocking defect, missing mandatory deliverable, or unmet acceptance criterion keeps the phase open. Record owner, impact, and revisit condition for explicitly approved nonblocking deferrals.

When an approved requirement changes, record the request and trace affected behavior, data, interfaces, tests, schedule, and release impact. Consult the user, capture approval, then update the authoritative requirement, plan, and tests. Obtain separate authorization for irreversible actions or external effects beyond existing authorization, including destructive data changes, publishing, and spending.

## Deliver one verified increment at a time

1. Link the increment to stable requirement IDs, acceptance criteria, dependencies, and the test approach. Check current changes and protect unrelated user work.
2. Implement a small coherent slice through the feature's normal entry points. Follow repo conventions. Reuse components, keep boundaries clear, limit dependencies, handle failures and partial work, and provide actionable errors. Keep secrets and sensitive values out of source, logs, screenshots, and reports. Use synthetic/test data where practical.
3. Run the appropriate build, lint, type checks, and tests. Include regression of affected behavior. Diagnose failures, fix causes in scope, and rerun the relevant checks. Review the diff and compare actual behavior against acceptance criteria.
4. Record what was implemented, which checks ran, environment and build, outcomes, evidence, blockers, and the next action. Update affected docs and trackers at the checkpoint. Request approval before crossing the next agreed gate.

**Definition of Done.** Approved behavior and applicable acceptance criteria are verified, required checks pass, blockers are resolved, changes are reviewed, project records match reality, and required approvals are recorded. Report each check as passed, failed, blocked, or not run. Distinguish mocks, emulators, real devices, staging, and production evidence. Report missing access, hardware, credentials, or environment and state what verification remains.

## Keep project memory in the repository

Reuse the project's existing files and naming. Keep one maintained location per kind of information. Create documents progressively when needed. Use the repo's issue tracker if it is the established system. Preserve these functions even when combining files:

- **Specification and requirements** contain product intent, approved scope, stable IDs, acceptance criteria, and constraints.
- **Plan and backlog** contain phases, task IDs, priority, dependencies, deliverables, evidence needed, and state. Use `NEXT_STEPS.md` or the existing tracker.
- **Status and handover** contain current phase and gate, last completed task, work in progress, exact next approved action, relevant files and checks, blockers, pending decisions, and latest evidence. Use `PROJECT_STATUS.md` and fold in handover unless a separate file is useful.
- **Decisions and changes** capture context, options, decision and rationale, consequences, user approval, affected IDs, and a link to the revised spec.
- **QA, issues, and release** capture coverage and results, unresolved defects, setup and test commands, release instructions, and meaningful changes over time.

Link requirement → task/change → test or acceptance check → actual result → approval. Use existing IDs or a minimal convention such as `REQ-001`, `TASK-001`, `TC-001`, `BUG-001`, `ADR-001`, and `CR-001`. A table in the spec or test plan is enough for small projects. When pausing, update status and backlog even for incomplete work. Capture workspace/build state, commands and outcomes, changed files, and the next executable step or the decision that blocks it. Base milestone reporting on tracked scope and actual evidence.

## Use focused references when applicable

- [Engineering checks](references/engineering.md) for persistence and migrations, integrations, UI and localization, privacy, reliability, and release.
- [QA and handoff templates](references/qa-and-handoff.md) for manual and automated test plans, Android and document-driven QA, bugs, gate reviews, and resuming work.

## Preference boundaries

The author explicitly requested planning and approval before development, consultation, sequential verified phases, professional requirements and testing documentation, progress tracking, and restart from durable records. Explicit consultation can be batched at gates and for material decisions. Fine-grained naming, file choices, checklists, and engineering patterns are recommended defaults, adjustable to the repo and task. English QA Markdown, Hebrew/English product support, and Android/device automation came from specific projects. Confirm whether they apply when starting another project.

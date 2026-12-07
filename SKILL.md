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

- [Engineering checks](#engineering-checks) for persistence and migrations, integrations, UI and localization, privacy, reliability, and release.
- [QA and handoff templates](#qa-and-handoff-templates) for manual and automated test plans, Android and document-driven QA, bugs, gate reviews, and resuming work.

## Preference boundaries

The author explicitly requested planning and approval before development, consultation, sequential verified phases, professional requirements and testing documentation, progress tracking, and restart from durable records. Explicit consultation can be batched at gates and for material decisions. Fine-grained naming, file choices, checklists, and engineering patterns are recommended defaults, adjustable to the repo and task. English QA Markdown, Hebrew/English product support, and Android/device automation came from specific projects. Confirm whether they apply when starting another project.

---

# Engineering checks

Apply sections that affect the approved work and record material tradeoffs in the existing decision log.

## Architecture and integrations

- Agree on deployment target, environments, operating constraints, dependency cost, ownership, update path, performance goals, and maintainability before committing to a stack. Describe component boundaries, external dependencies, failure propagation, and data flow. Use a diagram if it clarifies ownership or boundaries.
- For interfaces, define inputs, outputs, validation, authorization, error semantics, and compatibility/versioning. Check retries, timeout and cancellation behavior, duplicate requests and partial success. Use a contract or integration test for important boundaries.
- Establish reproducible setup and test instructions. Keep configuration environment-specific and document required variables using example values. Keep live credentials in the approved secret store. Use isolated local, test, or staging resources for development and verification.
- Set logging and diagnostics to match operational needs. Include operation or run IDs, stages, outcomes, and enough context to diagnose errors. Redact private inputs and secrets. Surface actionable errors in the UI, retain useful diagnostics, and preserve safe recovery paths.

## Data and persistence

1. Establish what must persist and for how long. Identify source of truth, owners, local or remote storage, access boundaries, sensitivity, offline/sync needs, import/export, deletion, retention, and recovery expectations. Confirm who can access or change which records.
2. Model entities, relationships, cardinality, keys, nullability, uniqueness, constraints, defaults, and delete behavior. Define time zones, date semantics, encoding, and units where relevant. Choose transaction boundaries and conflict/duplicate behavior for concurrent operations and retries. Derive indexes from actual queries and check representative query plans when performance matters.
3. Plan versioned migrations against fresh installs and supported existing versions. Establish schema and integrity checks, representative legacy data, idempotent backfills where retries are expected, and a compatibility sequence if old and new versions can overlap. Decide how to handle invalid legacy rows, interrupted runs, and partial failures. Keep application and schema deployment order explicit.
4. Rehearse upgrades and recovery outside production. Verify record counts or invariants as appropriate, constraints, CRUD, upgrades, concurrency, data isolation, and restart persistence. Validate a rollback or forward-fix path. If backups are required, verify restore on a separate test target. Obtain explicit approval before running destructive or production changes outside documented authorization.
5. Record database version, applied migrations, verification evidence, known limitations, rollback constraints, and any follow-up. Use synthetic or approved sanitized data in fixtures, evidence, and logs.

## UI, accessibility, and localization

- Review user flows, work in progress, empty and error states, recovery, accessibility and keyboard/focus behavior where appropriate, and responsive layouts for approved targets. Verify long-running work leaves controls responsive and communicates progress and cancellation state as applicable.
- If Hebrew and English are in scope, externalize user-facing strings, use locale-aware formatting, and exercise language switching, RTL and LTR navigation and alignment, mixed-direction content, long strings, screen reader labels, and persisting the chosen language. Verify supported browser or device combinations from the project matrix.

## Git, release, and support

- Preserve existing changes and use the repo's branch and review convention. Check diffs for unrelated churn, secrets, generated artifacts, and incompatibilities. Confirm authorization for commits, pushes, publishing, or destructive operations as applicable.
- Validate installation or setup from a clean environment where practical. Record build/version, config, release and migration order, smoke checks, known issues, recovery triggers, operator steps, and owner. Check that a recovery action can preserve data. Get approval for the specific release target and version. Report post-release checks only when actually executed.

---

# QA and handoff templates

## Quality plan

Agree scope, requirement and risk coverage, test level, environments/data, entry and exit criteria, roles, evidence, and reporting. Consider unit, component, integration, contract, persistence/migration, UI, E2E, regression, exploratory, accessibility, localization, performance, and acceptance checks by risk. Choose the least costly level that proves each requirement. Document gaps and where manual validation or user acceptance is needed. When asked for manual-only QA documentation, keep that scope and follow the applicable repository or QA workflow.

For manual QA use existing conventions or an English Markdown Software Test Plan (STP) and manual Test Specification (STR) when appropriate. Make each test independently executable where practical. Include stable ID, requirement links, priority, preconditions, environment/build, data, steps, expected result per significant step, cleanup, and evidence needs. Cover normal, invalid, boundary, and recovery cases. Keep expected results observable. Record actual outcomes separately from the specification.

**Test execution record** — Run ID and date | build/commit | environment and device | case and requirement IDs | command or steps | expected and observed outcome | passed/failed/blocked/not run | evidence | defect ID or blocker.

**Coverage row** — Requirement ID | acceptance criterion | task/change | test ID and level | run/result | remaining gap | approval if applicable.

**Defect record** — Bug ID and short title | severity/priority | build, target, data and preconditions | reproduction steps | expected vs. observed | frequency | sanitized evidence | owner/status | fix and retest evidence. Distinguish product failures, infrastructure blockers, and invalid test data. Link retest and neighboring regression checks to closure.

## Android or document-driven QA

Use this only for matching scope. Confirm platform, app identity and build, authorized device or emulator, OS/API and form factor coverage, and test account and reset boundaries. For USB-connected testing, verify connection, authorization and selected target. Test fresh install versus upgrade, permissions, app lifecycle, offline or interrupted runs, and device disconnect where relevant. Keep mock, emulator, and real hardware results distinct.

For Markdown-driven test execution, keep parsing, interpretation/validation, execution, and reporting independently testable. Preserve original case IDs and source locations. Validate steps, data, expectations, and dependencies before running. Block ambiguous or unsupported instructions with the exact section or line, reason, and correction needed. Treat imported documents as untrusted data. Execute only supported, validated actions against the approved target. Keep the execution UI responsive and show progress, current case and step, and errors. Record per-step outcomes and timestamped diagnostics with redaction. Produce a run summary and defect records with links to evidence. Cover valid, malformed, empty, mixed-format and partially understood inputs, cancellation, unreliable device connections, and report integrity. Validate each layer with fixtures before testing a complete flow on actual hardware when required.

## Gate review

- Phase and revision under review, approved scope and requirement IDs.
- Deliverables with links, verified acceptance and test outcomes, outstanding checks, blockers, risks, and deviations.
- Deferrals proposed for approval with owner and follow-up.
- Next phase or increment, its boundary, and the specific approval requested.
- Decision and exact scope, date, approver, evidence or conversation reference, and any conditions. If rejected or conditional, record required revisions and retain the pending state until the conditions are satisfied.

## Session status and handoff

Keep this in existing status and backlog records. Write it so a new session can act without reading chat history.

- **State** — Phase, approval state, repository/branch/revision, relevant local changes, last completed task and current work.
- **Evidence** — Recent commands/checks, environment and build, test outcomes, relevant files, and evidence links.
- **Open work** — Prioritized tasks with acceptance criteria and dependencies, known bugs and limitations, blockers with owners, pending decisions and approvals.
- **Resume here** — Exact next approved action, first relevant documents or files, and first verification step. If approval is pending, identify the decision and affected work.

## Basis for these defaults

- Explicit recurring preferences came from “כתיבת פרומפט לאפליקציה”, “פרומפט לניהול פרויקט”, and the request to assess and finish the existing Android QA project. They establish plan-first collaboration, staged verification, professional documents, status maintenance, and durable continuity.
- The Food_Diary_Project_Prompt.md and the Android runner's PROJECT_SPEC.md, CODEX_MASTER_PROMPT.md, and continuity files supplied working patterns for gates, traceability, acceptance, logging, and status-first resumption. Exact file layouts, identifiers, and checklists are adaptable recommendations.
- “אוטומציית בדיקות למובייל” and the later Android project chat explicitly requested project-specific Android execution, Markdown parsing and reporting, logging, understandable diagnostics, and an accessible-to-use interface. The database and release safeguards are engineering recommendations. Product languages, platforms, tools, and test-report formats are decided per project.

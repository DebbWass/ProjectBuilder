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

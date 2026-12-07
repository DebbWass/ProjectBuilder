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

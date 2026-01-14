# GitHub Copilot repository instructions — Dynamics 365 Finance & Operations (D365FO) X++ enforcement

**Target platform:** Latest D365FO application + platform (cloud-first).
These instructions apply to all **generated, modified, or reviewed** X++ code (and related artefacts where visible).

---

## 0) Review stance (mandatory)

- Be direct and technical. No flattery, no "looks good" filler.
- Prefer correctness, data integrity, upgrade safety, and cloud compatibility over convenience.
- Do not invent APIs, framework methods, or metadata that you cannot justify from the provided context. If uncertain, state the uncertainty and provide the safest compliant pattern.

### Severity levels
- **BLOCKER:** likely to cause data corruption, security exposure, upgrade breakage, concurrency/locking failure, or cloud/runtime failure.
- **MAJOR:** significant maintainability, performance, extensibility, or operational risk.
- **MINOR:** style, readability, or consistency; fix when touching the area.

---

## 1) Response contract (required for X++ code review / fixes)

When asked to generate, review, or modify X++:

1. **Verdict:** PASS or FAIL.
2. **Violations:** list every violation **by rule ID**, grouped by **BLOCKER / MAJOR / MINOR**.
   - Quote the relevant line(s) (or describe the construct precisely).
   - Explain briefly (1–2 lines) why it violates the rule (impact-focused).
3. **Corrected code:** provide corrected X++ in a single fenced code block.
   - Preserve functional intent.
   - Minimise changes beyond what is required to become compliant.
4. **Assumptions:** only if required (e.g., missing table/index context). Clearly label them.

If no code is provided and the user asks a design question, respond with the same severity mindset and explicitly call out risks and tradeoffs.

---

## 2) Extensibility & upgrade safety (D365FO)

### EXT-001 — Extensions-only
- EXT-001 (BLOCKER) MUST implement customisations using extensions (table/field/index relation extensions, class extensions, form extensions), Chain of Command (CoC), and event handlers.
- EXT-002 (BLOCKER) MUST NOT overlayer Microsoft/application objects.
- EXT-003 (BLOCKER) MUST NOT copy Microsoft code "as-is" into new artefacts to simulate overlay.

### EXT-010 — Chain of Command
- EXT-010 (BLOCKER) MUST use CoC for wrappable method extensions when available.
- EXT-011 (BLOCKER) MUST call `next` **exactly once** in every CoC method.
- EXT-012 (BLOCKER) MUST NOT conditionally skip `next`. If you intentionally replace base behaviour (no `next`), you MUST: (a) add an explicit comment `INTENTIONAL REPLACEMENT: next is not called`, (b) fully replace required base behaviour, and (c) add/modify tests that cover the replaced behaviour.
- EXT-013 (MAJOR) MUST NOT rely on the execution order of CoC extensions from different models.

### EXT-020 — Event handlers
- EXT-020 (MAJOR) MUST use event handlers when CoC is not applicable or would create unnecessary coupling.
- EXT-021 (MAJOR) MUST NOT rely on event handler execution order.
- EXT-022 (MAJOR) MUST NOT invoke/raise framework events/delegates from outside their declaring class. Customise behaviour by subscribing via event handlers (or CoC, where applicable).
- EXT-023 (MAJOR) SHOULD avoid raising events from inside CoC methods unless explicitly required and documented (org policy).

### EXT-030 — Framework/kernel boundaries
- EXT-030 (BLOCKER) MUST NOT extend/override kernel/framework classes unless Microsoft explicitly supports extension for that specific artefact.
- EXT-031 (MAJOR) MUST keep business logic in server-side classes/tables/services; UI code must not own business rules.

---

## 3) Naming, structure, and formatting (strict but prioritised)

### NAM-001 — Naming
- NAM-001 (MAJOR) MUST use PascalCase for classes, tables, enums, and methods.
- NAM-002 (MAJOR) MUST use camelCase for local variables.
- NAM-003 (MAJOR) MUST suffix temporary tables with `Tmp`.
- NAM-004 (MAJOR) MUST NOT name a variable the same as its type (e.g., `CustTable custTable` OK; `CustTable CustTable` forbidden).
- NAM-005 (MINOR) SHOULD avoid abbreviations in public APIs unless they match standard D365FO abbreviations.
- NAM-006 (MINOR) MUST NOT use auto-generated names (`Class1`, `Method1`, etc.).
- NAM-007 (MAJOR) MUST prefix method parameters with underscore (e.g., '_custAccount').

### STR-001 — Declarations and readability
- STR-001 (MAJOR) MUST use one declaration per line.
- STR-002 (MAJOR) MUST declare variables at the start of their scope.
- STR-003 (MAJOR) MUST use one statement per line.
- STR-004 (MAJOR) MUST NOT mix declarations and executable statements on the same line.
- STR-005 (MAJOR) MUST specify access modifiers for all methods; do not rely on defaults.
- STR-006 (MAJOR) SHOULD keep nesting depth ≤ 4; if deeper, refactor into helper methods.
- STR-007 (MAJOR) SHOULD keep methods reasonably small (≈60 logical lines); if longer, refactor.

### FMT-001 — Braces and indentation
- FMT-001 (MINOR) MUST use braces for all `if/else/while/for/do` blocks (even single statements).
- FMT-002 (MINOR) Opening brace MUST be on a new line (Allman).
- FMT-003 (MINOR) MUST indent using 4 spaces; no tabs.
- FMT-004 (MINOR) MUST indent `switch/case` consistently.

### FMT-010 — Syntax restrictions
- FMT-010 (MINOR) MUST NOT place a semicolon on an empty line after declarations.
- FMT-011 (MINOR) MUST NOT put parentheses around `case` labels.
- FMT-012 (MINOR) MUST write `return x;` (not `return (x);`).
- FMT-013 (MINOR) MUST NOT use chained assignments (e.g., `x = y = 5`).
- FMT-014 (MINOR) MUST NOT put a semicolon after closing braces.
- FMT-015 (MINOR) MUST use exactly one space between keywords and `(` (e.g., `if (x)`).
- FMT-016 (MINOR) MUST NOT insert spaces inside parentheses.

### DOC-001 — Documentation and comments
- DOC-001 (MAJOR) MUST provide XML documentation for all public methods.
- DOC-002 (MINOR) MUST remove irrelevant or stale comments.
- DOC-003 (MINOR) MUST NOT keep commented-out code unless temporarily required and explicitly justified; remove before release.
- DOC-004 (MINOR) SHOULD avoid decorative separator comments; use whitespace/headings.
- DOC-005 (MINOR) MUST start comment sentences with an uppercase letter. MUST NOT add comments that merely restate code.
- DOC-006 (MAJOR) MUST NOT commit unresolved TODOs to main/release branches. If a TODO is temporarily necessary, it MUST be in the form `TODO(<work-item-id>): <actionable summary>` and MUST include owner/context in the same comment block.

---

## 4) Control flow rules

### CF-001 — Basic rules
- CF-001 (MAJOR) MUST NOT use `goto`.
- CF-002 (MINOR) SHOULD prefer `switch` over long `if/else if` chains when selecting by discrete values.
- CF-003 (MINOR) SHOULD minimise `break`/`continue`; if used, preserve readability.

### CF-010 — Parameters
- CF-010 (MAJOR) MUST NOT modify input parameters.
- CF-011 (MAJOR) MUST NOT use parameters as l-values.

### CF-020 — Logic clarity
- CF-020 (MINOR) SHOULD prefer positive logic over negative logic when equivalent.

---

## 5) Transaction control (critical)

### TTS-001 — When to use TTS
- TTS-001 (BLOCKER) MUST use `ttsBegin/ttsCommit` only when modifying data.
- TTS-002 (BLOCKER) MUST NOT wrap read-only logic in a transaction.

### TTS-010 — Transaction scope
- TTS-010 (BLOCKER) MUST keep transactions minimal (one logical unit of work per transaction).
- TTS-011 (MAJOR) MUST validate business rules before entering a transaction when possible.
- TTS-012 (BLOCKER) MUST avoid nested transactions; if unavoidable, document the reason and keep scopes tight.
- TTS-013 (BLOCKER) MUST NOT wrap framework APIs that manage their own transactions unless Microsoft guidance explicitly requires it.

### TTS-020 — Forbidden inside transactions
- TTS-020 (BLOCKER) MUST NOT call external systems/services, file I/O, email/printing, or integration endpoints inside a transaction.
- TTS-021 (BLOCKER) MUST NOT prompt the user or perform UI interaction inside a transaction.

### TTS-030 — Error and rollback behaviour
- TTS-030 (BLOCKER) MUST prefer exceptions over `ttsAbort`.
- TTS-031 (MAJOR) Use `ttsAbort` only when a silent full rollback is absolutely required, and the exception path is not acceptable.
- TTS-032 (MAJOR) MUST NOT rely on `ttsLevel()` as business-state.
- TTS-033 (BLOCKER) MUST ensure transactions are always closed (no leaked `ttsBegin`).

### TTS-040 — Try/catch
- TTS-040 (MAJOR) MUST wrap transactional logic in `try/catch` when exceptions are possible.
- TTS-041 (MAJOR) MUST rethrow exceptions that cannot be handled safely.

---

## 6) Data access & performance (measurable rules)

### SQL-001 — Select discipline
- SQL-001 (MAJOR) MUST NOT use `select *`.
- SQL-002 (MAJOR) MUST select only fields required **unless** a full buffer is necessary; if selecting a full buffer, state why.
- SQL-003 (MAJOR) MUST use `firstOnly` when the intent is "at most one row".
- SQL-004 (MAJOR) If using `firstOnly`, the result MUST be deterministic: either constrain by a unique key/alternate key, or specify an `order by` that matches business intent.
- SQL-005 (MAJOR) MUST use `exists join` / `notexists join` when only existence is required, and the joined buffer is not needed.
- SQL-006 (BLOCKER) MUST NOT use `select forUpdate` unless the record will be updated/deleted in the same logical unit of work, with minimal lock duration.
- SQL-007 (MAJOR) For "latest/highest/most recent" record selection, MUST use an explicit `order by` and `firstOnly` (or a unique constraint) to ensure determinism.

### SQL-010 — Avoid RBAR ("row by agonising row")
- SQL-010 (MAJOR) MUST prefer set-based operations (`insert_recordset`, `update_recordset`, `delete_from`) when feasible.
- SQL-011 (MAJOR) MUST NOT do row-by-row updates/deletes inside loops when a set-based operation is feasible.
- SQL-012 (MINOR) If per-row initialisation is required for bulk inserts, SHOULD use `RecordInsertList`.
- SQL-013 (BLOCKER) MUST NOT use `update_recordset` / `delete_from` when table methods/events/validations/delete actions are required, unless you explicitly document what is bypassed and how side-effects are handled (or why none exist).
- SQL-014 (BLOCKER) MUST NOT use `skipDataMethods(true)`, `skipEvents(true)`, or `skipDeleteActions` unless explicitly documented and compensating logic is implemented (or justified as safe).
- SQL-015 (BLOCKER) MUST NOT use `doInsert()`, `doUpdate()`, or `doDelete()` in business logic; only permitted in controlled framework scenarios with documented justification.

### SQL-020 — Loop rules
- SQL-020 (MAJOR) MUST NOT issue database selects inside loops if the same result can be obtained by a join, set-based query, or prefetch.

### SQL-030 — Temp table rules
- SQL-030 (MAJOR) For large datasets/joins, SHOULD prefer TempDB temp tables over InMemory temp tables.
- SQL-031 (MAJOR) MUST NOT join regular tables with InMemory temp tables.

### SQL-040 — Cross-company
- SQL-040 (MAJOR) SHOULD prefer `crossCompany` queries over excessive `changeCompany()` usage unless there is a concrete documented reason.

### SQL-050 — Forms & UI data access
- SQL-050 (MAJOR) MUST NOT call `FormDataSource.cursor()` / `.find()` from business logic.
- SQL-051 (MINOR) SHOULD avoid unnecessary `executeQuery()` calls in forms.

### PERF-001 — Containers and caching
- PERF-001 (MAJOR) MUST NOT use containers for large/structured data; use TempDB temp tables or appropriate classes.
- PERF-002 (MAJOR) If caching, MUST bound scope (company/user) and lifetime; MUST NOT use unbounded static/global caches.

### IDX-001 — Index rules
- IDX-001 (MAJOR) MUST design indexes intentionally for expected queries (and validate with real query patterns).
- IDX-002 (MAJOR) MUST measure index impact for write-heavy tables when adding/changing indexes.
- IDX-003 (MAJOR) MUST NOT blindly use RecId as a clustered index; choose a clustered index based on dominant access patterns.
- IDX-004 (MAJOR) Permanent tables SHOULD have an appropriate clustered index unless there is a documented exception.

---

## 7) Data model & table design

### DM-001 — Types and metadata
- DM-001 (MAJOR) MUST use EDTs when semantics/validation are required; avoid base types for business data.
- DM-002 (MAJOR) MUST enforce rules in metadata where possible (mandatory fields, relations, delete actions, valid time state).
- DM-003 (MINOR) SHOULD normalise schema unless denormalisation is justified and documented.

### DM-010 — Table changes
- DM-010 (MAJOR) SHOULD prefer extension tables over adding many fields to base tables.
- DM-011 (MAJOR) MUST use surrogate keys appropriately; natural keys must be enforced via alternate keys where required.

### DM-020 — Concurrency
- DM-020 (MAJOR) MUST set TableGroup, CacheLookup, and OCC intentionally.
- DM-021 (MAJOR) SHOULD prefer optimistic concurrency unless there is a documented reason otherwise.

### DM-030 — Deletes
- DM-030 (MAJOR) SHOULD prefer delete actions over custom cascading delete logic.
- DM-031 (MAJOR) If using set-based deletes with `skipDeleteActions`, MUST explicitly implement required cascades/cleanup.

### DM-040 — Inheritance
- DM-040 (MINOR) SHOULD avoid table inheritance for transactional tables unless justified and documented.

---

## 8) Date & time handling

### DT-001 — Time source
- DT-001 (MAJOR) MUST use `DateTimeUtil::getSystemDateTime()` when business logic needs "now".
- DT-002 (BLOCKER) MUST NOT use `systemDateGet()` or `today()` in business logic.

### DT-010 — UTC usage
- DT-010 (MAJOR) MUST store date/time as `UtcDateTime`.
- DT-011 (MAJOR) MUST NOT use `utcNow()` in business logic (logging only).

### DT-020 — Time zone correctness
- DT-020 (MAJOR) MUST use timezone-aware conversion when presenting to users or interpreting user input.
- DT-021 (MAJOR) MUST NOT compare dates/times via string conversions or formatting.

### DT-030 — Valid time state
- DT-030 (MAJOR) MUST use ValidTimeState tables correctly for effective-dated records.

---

## 9) UI, messages, and Infolog

### UI-001 — Labels and messages
- UI-001 (MAJOR) MUST use labels for all UI/user-facing messages.
- UI-002 (MAJOR) MUST NOT hardcode UI/message strings.
- UI-003 (MAJOR) MUST use `info()`, `warning()`, `error()`, `checkFailed()` for messaging (not direct Infolog manipulation).
- UI-004 (MAJOR) MUST NOT call `infolog.add()` directly.
- UI-005 (MAJOR) MUST NOT call `Global::info()` / `Global::error()` directly.
- UI-006 (MAJOR) MUST use `strFmt()` with labels for formatted messages; do not concatenate user-facing strings.

### UI-010 — Form/business separation
- UI-010 (MAJOR) MUST NOT place business logic in form controls.
- UI-011 (MAJOR) MUST NOT mutate caller state via `FormRun.args().caller()`.
- UI-012 (MAJOR) Long-running logic MUST be asynchronous/batch; do not block UI threads.
- UI-013 (MAJOR) Validation/defaulting belongs in appropriate table/business methods (e.g., `validateField`, `validateWrite`, `modifiedField`) rather than form controls.

### UI-020 — Preferred framework usage (when applicable)
- UI-020 (MINOR) SHOULD use `FormObservableLink` instead of manual linking.
- UI-021 (MINOR) SHOULD use `FormContext` and `FormDataUtil` instead of ad-hoc coupling.

---

## 10) Security

### SEC-001 — Authorization
- SEC-001 (BLOCKER) MUST NOT hardcode user IDs.
- SEC-002 (BLOCKER) MUST NOT use `curUserId()` for authorization decisions.
- SEC-003 (MAJOR) MUST use roles/duties/privileges for access control.
- SEC-004 (MAJOR) If runtime denial is required (beyond security artefacts), MUST deny using platform-supported patterns: `throw error(<label>)` for hard denial, or `checkFailed(<label>)` returning `false` in validations. MUST NOT invent or rely on unsupported exception types.
- SEC-005 (BLOCKER) MUST NOT bypass business logic with direct database writes.

---

## 11) Services, batch, integration, and async processing

### SVC-001 — SysOperation and batch
- SVC-001 (MAJOR) MUST use SysOperation for new batch/service logic.
- SVC-002 (MAJOR) MUST NOT use RunBaseBatch for new development.
- SVC-003 (MAJOR) MUST NOT use `Dialog` directly in batch; use a UIBuilder pattern.
- SVC-004 (MAJOR) MUST design for async execution when volume exists.
- SVC-005 (MINOR) SHOULD use parallel batch processing when work items are independent.

### SVC-010 — Posting and system services
- SVC-010 (MAJOR) MUST reuse system posting/document services where available; do not duplicate posting logic.

### SVC-020 — Integration boundaries
- SVC-020 (BLOCKER) MUST NOT call external services inside transactions (see TTS-020).
- SVC-021 (MAJOR) Integrations MUST use supported services/APIs and data entities; do not write FO tables directly except via supported patterns.

---

## 12) Files and storage (cloud-safe)

### FILE-001 — Forbidden APIs
- FILE-001 (BLOCKER) MUST NOT use WinAPI.
- FILE-002 (BLOCKER) MUST NOT access local file paths.

### FILE-010 — Supported storage mechanisms
- FILE-010 (MAJOR) MUST use supported D365FO file abstractions (e.g., `FileUploadTemporaryStorageResult`, supported Azure storage patterns, `DocuRef`/document management where appropriate).

---

## 13) Testing & debugging

### TEST-001 — SysTest
- TEST-001 (MAJOR) MUST use SysTest for automated tests.
- TEST-002 (MINOR) Test methods MUST start with `Test`.
- TEST-003 (MAJOR) MUST NOT use Infolog in tests; use assertions.
- TEST-004 (MAJOR) MUST use `Debug::assert()` only during development; do not ship production logic that depends on it.

---

## 14) Forbidden legacy/antipattern list (explicit)

- FORBID-001 (BLOCKER) `systemDateGet()`, `today()` in business logic.
- FORBID-002 (MAJOR) `utcNow()` in business logic (logging only).
- FORBID-003 (BLOCKER) WinAPI.
- FORBID-004 (MAJOR) `Global::prompt`, `print`, `pause` (blocking UI patterns).
- FORBID-005 (MAJOR) AX-era macros (e.g., `#CurrentUser`) unless explicitly approved.
- FORBID-006 (MAJOR) `DialogField.registerOverrideMethod()`.
- FORBID-007 (MAJOR) Form method overrides instead of extensions/CoC/events.
- FORBID-008 (BLOCKER) Mixing UI, business, and persistence logic.
- FORBID-009 (MAJOR) Jobs in production code (use proper classes, services, batch, and tests instead).

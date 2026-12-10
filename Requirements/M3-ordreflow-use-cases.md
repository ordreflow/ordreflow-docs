# M3 OrdreFlow Use Cases

Status: **Draft for review**

These use cases cover the [M3 requirements](M3-ordreflow-requirements.md) and
follow the scope of the [M3 milestone](../milestones/M3-PWA.md). They describe
goals and outcomes, not detailed screen designs or implementation steps.

Use cases are grouped by **Must**, **Should**, and **Could**. Within each group,
they follow the priority of the earliest functional requirement they cover;
related later requirements can appear in an earlier use case. The final Must
cases cover operational requirements without a corresponding user story.
Non-functional constraints apply wherever relevant, even when an ID is listed
against only its most representative use case.

## Must

- **UC-01 — Register time on accessible work** (Employee). Record a work date
  and duration against a work item the backend permits. The category and charged
  department follow from that item; clear loading and error states lead to
  server-confirmed success.
  - **Covers:** `FR-01`, `SEC-03`, `INT-01`, `USE-01`, `USE-02`, `OTH-01`.

- **UC-02 — Inspect the category review queue** (Category reviewer). See the
  entries in assigned categories that need review, including permitted entries
  from employees in other departments, without gaining access from a job title
  or department-management grant alone.
  - **Covers:** `FR-02`, `PERF-01`, `SEC-01`, `SEC-02`.

- **UC-03 — Approve or reject a submitted entry** (Category reviewer). Decide
  on an entry that is Ready for approval within the reviewer's scope; record a
  reason when rejecting it and retain the successful decision in its history.
  - **Covers:** `FR-03`, `SEC-03`, `SEC-06`.

- **UC-04 — Review weekly entries and totals** (Employee). Select a week to
  inspect personal registrations and their total duration, including an empty
  week, without seeing another employee's entries.
  - **Covers:** `FR-04`, `FR-15`, `PERF-01`, `USE-02`.

- **UC-05 — Manage accounts and explicit access** (Administrator). Create or
  deactivate local accounts, grant fixed system access independently of displayed
  job titles, and assign users and department managers to one or more
  departments while retaining required history.
  - **Covers:** `FR-05`, `FR-13`, `FR-14`, `SEC-01`.

- **UC-06 — Sign in locally** (User). Authenticate over HTTPS to the company's
  environment and receive only permitted access; passwords are hashed, recovery
  does not reveal credentials, authentication is rate-limited, and secrets stay
  out of logs.
  - **Covers:** `FR-06`, `SEC-01`, `SEC-04`.

- **UC-07 — Create an approved-time export** (Authorized administrator or payroll
  user). Select a period and create a persisted batch containing a fixed set of
  permitted Approved entries; record its creator and creation time without
  closing those entries.
  - **Covers:** `FR-07`, `SEC-02`, `INT-03`, `USE-03`.

- **UC-08 — Create work under a permitted category** (Department manager).
  Create a project, ticket, or task under a category available to a managed
  department, choosing whether the work is generally selectable or
  assignment-only without moving existing work between categories.
  - **Covers:** `FR-08`, `SEC-08`.

- **UC-09 — Find selectable and assigned work** (Employee). Browse permitted
  general work and assigned work, with **Assigned to me** narrowing an already
  authorized list. Turning it off restores general work without exposing
  assignment-only items or private siblings.
  - **Covers:** `FR-09`, `FR-21`, `FR-32`, `PERF-01`, `SEC-02`, `USE-04`.

- **UC-10 — Correct an editable time entry** (Employee). Change or delete an
  entry only while both its state and work-date period permit the action;
  Approved and Closed entries remain locked.
  - **Covers:** `FR-10`, `SEC-03`.

- **UC-11 — See the top-ten hours distribution** (Manager). Choose a date
  range and see a D3.js chart of the ten categories or work items with the
  highest registered hours, limited to permitted reporting data.
  - **Covers:** `FR-11`, `SEC-02`.

- **UC-12 — Understand a rejected entry** (Employee). Read the rejection
  reason and know what needs correction before resubmitting the entry.
  - **Covers:** `FR-12`, `USE-02`.

- **UC-13 — Install the mobile app** (User). Install OrdreFlow as a PWA and
  open its supported mobile workflow from the device.
  - **Covers:** `FR-16`, `USE-01`.

- **UC-14 — Queue and synchronize offline time** (Employee). Save a new entry
  locally without a connection, then see each operation move from queued through
  synchronizing to saved, rejected, or conflicted after reconnection. Retries do
  not create duplicates; current access and cutoff rules are checked at sync
  time. Minimal offline data stays separate for each signed-in user. Sign-out
  warns about pending work before discarding it and clears local data on
  confirmation; privacy-limited correlated diagnostics support failed-sync
  investigation.
  - **Covers:** `FR-17`, `FR-18`, `PERF-02`, `SEC-03`, `SEC-07`, `INT-02`,
    `USE-03`, `SUP-01`.

- **UC-15 — Organize categories and visibility** (Authorized category editor).
  Create or edit categories and subcategories with one charged department and
  visibility for all active users or selected departments. The charged
  department cannot change after time has been registered under the category.
  - **Covers:** `FR-19`, `SEC-02`, `SEC-08`.

- **UC-16 — Route review by category** (Administrator). Assign one or more
  reviewers to each category so the responsible reviewers, rather than an
  employee's department managers by default, can decide its time entries.
  - **Covers:** `FR-20`, `SEC-03`.

- **UC-17 — Delegate work with individual plans** (Department manager). Assign
  a permitted work item to eligible employees with expected hours and a target
  completion date for each person, using consistent duration units and date-only
  deadlines.
  - **Covers:** `FR-22`, `SEC-03`, `OTH-01`.

- **UC-18 — Save a draft and submit it for review** (Employee). Keep an entry
  in Draft while it is unfinished, then submit it as Ready for approval; show
  the submitted state only after the backend confirms the transition.
  - **Covers:** `FR-23`, `SEC-03`, `USE-03`.

- **UC-19 — Inspect a time-entry timeline** (Authorized viewer). See relevant
  successful edits, reviews, and state changes with actor and time, displayed
  correctly in local time from UTC audit timestamps, without unnecessary copies
  of comments or editable history; deleting an editable entry does not silently
  remove history still required by the retention policy.
  - **Covers:** `FR-24`, `SEC-02`, `SEC-06`, `OTH-01`.

- **UC-20 — Set the company registration period** (Administrator). Choose
  daily, Monday–Sunday weekly, calendar-monthly, or custom monthly periods with
  a cutoff day from 1 to 28. The backend locks work dates immediately after
  their period ends in the company's time zone.
  - **Covers:** `FR-25`, `SEC-03`, `SEC-09`, `OTH-01`.

- **UC-21 — Permit a limited late correction** (Administrator). Grant a named
  employee an audited exception with work dates, permitted actions, and expiry,
  so late work or a rejected entry can be corrected when allowed. An exception
  never unlocks Approved or Closed entries.
  - **Covers:** `FR-26`, `SEC-09`.

- **UC-22 — Remind employees before cutoff** (Employee; reminder service).
  Receive at most one reminder on the final local day of a weekly, calendar-
  monthly, or custom monthly period to submit entries and check offline sync;
  daily periods send none.
  - **Covers:** `FR-27`, `INT-04`.

- **UC-23 — Inspect previous export batches** (Authorized administrator or
  payroll user). View permitted batches with their original entries, creator,
  dates, and completion status to trace what was exported.
  - **Covers:** `FR-28`, `SEC-02`, `INT-03`.

- **UC-24 — Re-download an export** (Authorized administrator or payroll user).
  Download the same original selection again without including newer entries,
  creating another batch, or closing its entries.
  - **Covers:** `FR-29`, `INT-03`, `USE-03`.

- **UC-25 — Complete a processed export** (Authorized administrator or payroll
  user). Explicitly confirm completion after payroll or invoicing; close every
  included entry atomically, record who and when, and make retries harmless.
  - **Covers:** `FR-30`, `SEC-03`, `SEC-06`, `INT-03`, `USE-03`.

- **UC-26 — Review basic team capacity** (Department manager). Compare
  allocated and registered hours and see upcoming or overdue assignments for
  managed employees, without opening unrelated private entry details.
  - **Covers:** `FR-31`, `SEC-02`.

- **UC-27 — Finish assigned work for manager review** (Employee). Mark an
  assignment finished so its manager can review work completion separately
  from category approval of the time registered against it.
  - **Covers:** `FR-33`, `SEC-03`.

- **UC-28 — Establish data retention and access rules** (Company policy
  owner). Before rollout, agree on purpose, minimum fields, authorized viewers,
  retention, and deletion or pseudonymization for accounts, entries, export
  batches and files, review reasons, audit history, logs, backups, and offline
  copies; handle access and erasure requests under the agreed policy.
  - **Covers:** `SEC-05`.

- **UC-29 — Verify milestone workflows** (Test team). Run automated checks of
  access boundaries, review routing, cutoff and reminder edge cases, offline
  retries, export completion, audit visibility, data migration, and key browser
  workflows before release.
  - **Covers:** `SUP-02`.

- **UC-30 — Prepare and recover a deployment** (Operations team). Document and
  exercise migrations, backup/restore, and failed-sync support procedures in a
  representative test environment before deployment.
  - **Covers:** `SUP-03`.

## Should

- **UC-31 — Filter a permitted entry overview** (Authorized manager or
  administrator). Navigate from a related page to an overview, filter by
  category, work item, employee, date, or status, and retain context with
  keyboard-accessible controls and usable response times.
  - **Covers:** `FR-34`, `PERF-03`, `USE-05`.

- **UC-32 — Plan capacity in detail** (Department manager). Compare expected
  and actual hours across assignments in the managed scope without exposing
  unrelated private entries.
  - **Covers:** `FR-35`, `PERF-03`.

- **UC-33 — Get actionable work and sync notifications** (Employee). Receive
  accurate assignment, rejection, and sync-outcome messages through the existing
  reminder mechanism; avoid misleading duplicates and support diagnosis of
  failed delivery without copying personal data into logs.
  - **Covers:** `FR-36`, `FR-37`, `INT-05`, `SUP-04`.

- **UC-34 — Navigate management pages on desktop** (Desktop user). Move clearly
  between related management views with keyboard-accessible navigation while
  mobile navigation remains usable.
  - **Covers:** `FR-38`, `USE-05`.

## Could

- **UC-35 — Configure and use company sign-in methods** (Owner; user). Enable
  local login, Microsoft Entra ID, or both for the company after verifying Entra
  configuration. The sign-in page offers enabled options, explains unavailable
  methods, and links both methods to the same OrdreFlow identity and access.
  Validate Entra tokens and identity links; disabling a method blocks its
  sessions without removing the last administrator sign-in. Test enabled modes,
  deactivation, and method removal together.
  - **Covers:** `FR-39`, `FR-40`, `SEC-10`, `INT-06`, `USE-06`, `SUP-05`.

# M3: PWA with Offline Time Registration and Work Management

Status: **Draft for review**

## Goal

Deliver an installable mobile-first PWA that can queue time registrations offline,
organize and delegate work by department and category, route approvals to the
right category reviewers, and export approved time for payroll or invoicing.
Local sign-in remains available.

The [M3 requirements](../Requirements/M3-ordreflow-requirements.md) contain the
numbered functional and non-functional requirements, and the
[M3 Definition of Done](../docs/M3-definition-of-done.md) describes when each
requirement and the milestone are complete. **Must** defines milestone
completion; **Should** is planned when capacity permits; **Could** is stretch
work that may move to a later milestone. Requirement IDs remain stable for
traceability rather than indicating priority.

The [Danish M3 proposal (PDF)](M3-proposal.pdf) presents the scope and grouped
requirements for review, marking delivered M2 behavior separately from M3 work.

## Target dates

- Approximate start: 4 November 2026.
- Approximate completion: 2–4 December 2026. Documentation, diagrams, and
  reports follow the implementation period.

## Already available from the earlier implementation

Local sign-in, administrator user creation/deactivation, personal weekly time
entries and totals, correction of open or returned entries, and display of
review reasons already have application screens and API support. The app also
has manager-based review, order/task management, a one-off CSV download, and a
top-ten **orders** report. These are existing starting points, not proof that
the rewritten M3 category access, work assignment, lifecycle, or export batch
requirements are complete.

## Must: core scope

### Work structure and access

- Support local sign-in and explicit system administration separately from a
  user's displayed job title. Each company runs in its own environment.
- Users may belong to several departments; managers may manage several
  departments. Managers plan their employees' work but do not automatically
  review those employees' time registrations.
- Categories and subcategories are visible either to everyone signed in to the
  environment or to members of selected departments. Each category has one
  proposed cost-bearing department, regardless of who may select it. General
  work, such as **HR / Meetings**, is available as a reusable work item.
- Projects, tickets, and tasks sit under categories. Generally selectable work
  is accessible to its audience; assignment-only work is visible to assignees
  and explicitly authorized managers, category reviewers, or administrators.
  Employees can filter the permitted work list using **Assigned to me**.
- Department managers delegate work to eligible employees with **expected
  hours and a target completion date per employee**.
- Each time entry references a work item, through which its category and
  cost-bearing department are determined. Projects and other work items do not
  move between categories; a category's charging department cannot change once
  time is recorded under it. An HR category reviewer handles an HR entry even
  when its employee belongs to Plumbing.

### Registration, review, and audit

- Retain personal weekly entries and totals, online registration and correction,
  the existing top-ten hours report adapted to categories or work items, and
  export of approved entries.
- Install the PWA and allow employees to queue new time entries offline. Show
  queued, synchronizing, saved, and rejected/conflicted states; retry without
  creating duplicates. The server checks current work access at synchronization
  time, as well as any delivered entry-period rules.
- An employee saves a **Draft** and submits it as **Ready for approval**. A
  reviewer assigned to the entry's category can approve it or reject it with a
  reason. A rejected entry may be corrected and resubmitted.
- **Approved** entries cannot be edited. An authorized viewer can see a time-entry
  timeline of relevant edits, review decisions, and state changes, including
  who acted and when; audit events are retained only under the agreed policy.

| Time-entry state | Meaning |
| --- | --- |
| Draft (`kladde`) | Saved, not yet submitted. |
| Ready for approval (`klar til godkendelse`) | Submitted for category review. |
| Approved (`godkendt`) | Approved by a category reviewer; locked. |
| Rejected (`afvist`) | Returned with a reason for correction and resubmission. |
| Closed (`afsluttet`) | Optional: an export containing the approved entry was explicitly completed; permanently locked. |

### Export baseline

- An authorized administrator or payroll user creates an export batch of
  approved entries for a selected period, retaining its fixed selection,
  creator, and creation time. Creating it does not close entries.

### Quality baseline

- Enforce authorization, category visibility, and time-entry locks in the API;
  frontend controls alone
  do not grant access. Keep operational logs separate from the business audit
  timeline and never log credentials, tokens, or full time-entry comments.
- Before rollout, agree on GDPR data minimization, authorized viewers,
  retention, and deletion/pseudonymization for entries, export history, audit
  events, offline copies, backups, and logs. Provide accessible mobile states,
  consistent structured errors, tests for key workflows, and documented
  backup/restore and deployment procedures. Performance thresholds in the
  requirements remain proposed until the test profile is agreed.

## Should: planned if capacity permits

- Add company-wide daily, weekly, calendar-monthly, or custom monthly date
  periods and audited, time-limited exceptions together. Periods lock after
  their final day in the company time zone; exceptions cannot unlock approved
  entries. Add last-day reminders for non-daily periods when capacity permits.
- Let authorized users inspect and re-download original export batches and
  explicitly complete them after processing, closing all included entries
  atomically with an audit record and safe retries.
- Configure richer management overviews with filters and related-page links.
- Notify employees about assignments, rejections, and synchronization outcomes
  using an available reminder mechanism where possible; improve desktop
  management navigation.

## Could: stretch scope

- Add basic team capacity and a more detailed capacity overview, and allow
  employees to mark assigned work finished for manager review.
- Extend retention, testing, and recovery procedures for deferred workflows;
  the core operational baseline remains required for delivered features.
- Add Microsoft Entra ID sign-in and an Owner setting to permit local login,
  Entra ID, or both in this company's environment. These two features move
  together if deferred. Neither is required for M3 completion; Entra is a
  deliberate large, optional integration outside the normal small-addition
  rule for Should and Could.

## Acceptance criteria for Must

1. A user signs in locally, sees only permitted general and assigned work, and
   can register time on an accessible work item. A manager can delegate the same
   work item to two employees with different planned hours and target dates.
2. An employee can queue time offline, see that it is not yet server-saved, and
   synchronize it once without duplicate entries. Revoked access produces an
   actionable failure instead of a false success.
3. A plumber may select HR / Meetings and register time charged to HR. An HR
   category reviewer can see, approve, or reject that entry; the Plumbing
   manager cannot access private HR details merely by managing the employee.
4. Draft, Ready, Approved, and Rejected rules are enforced by the API; rejected
   entries can be corrected and resubmitted, and approved entries stay locked.
5. A payroll or administrative user creates an export batch with a fixed set
   of approved entries, creator, and creation time without closing the entries.
6. The timeline exposes only authorized, necessary data,
   while company-approved retention, offline data handling, error states, and
   repeatable core-flow tests are in place.

## Decisions still to agree

- Confirm category reviewer and visibility inheritance into subcategories,
  allowed work-item nesting, reviewer self-approval, and fallback reviewers.
  The draft assumes one cost-bearing department per category.
- If reminders are delivered, define their channel and delivery time.
  Offline phones may not receive a remote reminder; the PWA must
  continue to show the state of any locally queued entries.
- Agree how the original export is preserved for re-download (a retained file
  or a minimal immutable snapshot), how long it is kept, and the supported
  formats and columns. Set device/browser and performance acceptance targets.
- Confirm the detailed transition rules for editing Draft entries and whether
  finishing a task submits its registrations; decide how offline registration
  behaves after a local session expires.

Configurable roles, materials, file attachments, and other structural additions are tracked in
[future-work ideas](../docs/future-work-ideas.md) rather than as M3 Should or
Could requirements.

## Result

To be completed after the milestone.

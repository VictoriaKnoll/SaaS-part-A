# FieldFlow Scheduling MVP — Implementation Plan

Status: Plan reviewed after codebase audit. The next build should prioritize reliable scheduling and daily field operations, then add the SaaS foundation required for production use. This revision is the implementation blueprint; no application code changes are included here.

## 1. Product goal

FieldFlow is a responsive scheduling and client-management MVP for contractors. The first release should let a contractor:

- sign up and create a business workspace;
- add, view, and update clients;
- schedule, edit, complete, or cancel jobs;
- review today’s work and the upcoming week;
- receive clear double-booking warnings;
- see basic business billing information;
- operate comfortably on a phone, tablet, or desktop.

## 2. Scope and non-goals

### In scope

- Contractor authentication and business onboarding
- One locked business workspace per contractor account
- Client profiles and job history
- Weekly calendar and list views
- Job creation and editing
- Job status: scheduled, completed, canceled
- Conflict detection and warnings
- Recently added clients
- Quick Add Job and Quick Add Client actions
- Business users and role-aware access
- Billing-information view
- Import/mapping of the “updated contractor dataset” from the referenced Google Sheet

### Defer from the MVP

- Online payments and invoicing
- Route optimization and maps
- Automated customer reminders
- Recurring jobs
- Two-way calendar synchronization
- Advanced reporting
- Full subscription-management flows beyond displaying billing status/details

## 3. Primary user journey

1. Contractor signs up with name, email, password, and business name.
2. Contractor confirms the business workspace and lands on the dashboard.
3. Contractor adds a client with name, phone/email, service address, and notes.
4. Contractor schedules a job for that client with date, start time, end time/duration, service type, and notes.
5. If the time overlaps another active job, FieldFlow shows a visible conflict warning before save and on the calendar.
6. Contractor edits the job from the job detail view or calendar.
7. Contractor marks the job completed or canceled; the status appears in the client’s history and upcoming-job views.

## 4. Information architecture

### Main navigation

- Dashboard
- Calendar
- Clients
- Jobs
- Business / Team
- Billing

### Dashboard

- Today’s jobs, ordered by start time
- Upcoming jobs, with the next several jobs visible immediately
- Simple weekly calendar preview
- Conflict warnings requiring attention
- Recently added clients
- Persistent Quick Add Job and Quick Add Client actions

### Client profile

Each client profile must include:

- Client name
- Contact details, including tap-to-call phone number and tap-to-email address where available
- Service address
- Notes
- Upcoming jobs
- Previous jobs
- Add Job action
- Edit Client action

### Job detail

Show the most scannable fields first:

- Status badge
- Client name
- Date and time
- Service address
- Service type/title
- Conflict warning, if any
- Notes
- Edit, Mark Completed, and Cancel actions

## 5. Core data model

Every record must carry a business/workspace identifier and be authorized against it server-side.

- Business: name, owner, contact details, timezone, billing customer/status
- User: business ID, name, email, role, active status
- Client: business ID, name, phone, email, address, notes, created/updated timestamps
- Job: business ID, client ID, assigned user, title/service type, date, start time, end time or duration, status, notes, created/updated timestamps
- Billing record: business ID, plan, status, renewal information, external billing reference

Recommended job-status rules:

- Scheduled → Completed or Canceled
- Scheduled → Scheduled when edited
- Completed and Canceled are terminal in the default UI; reopening requires an explicit edit action and confirmation if later needed

## 6. Business isolation and authorization

Treat each business as a locked room.

- Resolve the active business from the authenticated session, never from an editable client-side business ID.
- Enforce business ownership/membership on every read, create, update, and delete operation.
- Scope users, clients, jobs, and billing records by business ID in the data layer and API layer.
- Prevent IDOR-style access by checking both the record ID and the authenticated user’s business membership.
- Use role permissions: owner/admin for business and billing settings; staff for assigned or permitted jobs and clients.
- Never expose another business’s records through search, autocomplete, counts, exports, or error messages.
- Add audit events for sign-in, client changes, job changes, status changes, user changes, and billing changes.
- Test cross-business access explicitly with two test businesses and multiple users.

## 7. Scheduling and conflict behavior

- Store all job times with an explicit business timezone and normalize timestamps consistently.
- Detect overlaps for the same business and, if jobs are assigned, for the same contractor/user.
- Exclude canceled jobs from active double-booking warnings.
- Define boundary behavior: a job ending at 10:00 and another beginning at 10:00 do not conflict.
- Warn before saving, identify the conflicting job, and allow the contractor to return to editing or confirm the booking.
- Keep a persistent warning indicator on the dashboard, week view, and job detail until resolved or acknowledged.
- Highlight conflicting calendar blocks with accessible color plus an icon/text label; never rely on color alone.

## 8. Responsive UX requirements

- Design mobile-first with a single-column layout at phone widths and progressively denser calendar views on larger screens.
- Keep primary actions visible: Quick Add Job, Quick Add Client, Save, Complete, and Cancel.
- Use short forms with progressive disclosure for optional notes and advanced fields.
- Use readable body text, high contrast, clear labels, and generous touch targets.
- Make phone numbers direct tap targets and provide a visible copy option.
- Keep job cards scannable: time, client, status, address, and conflict state before secondary notes.
- Use sticky or bottom action areas on mobile for save/status actions, while avoiding keyboard obstruction.
- Provide loading, empty, error, and success states for every list and form.
- Support keyboard navigation, visible focus, semantic labels, and screen-reader status announcements.

## 9. Screen-by-screen plan

### Sign-up and onboarding

Fields: name, email, password, business name, timezone. Validate inline. On success, create the business and owner membership, then show the dashboard with a short “add your first client” prompt.

### Dashboard

Start with today’s jobs and the next upcoming jobs. Show conflicts above or adjacent to the relevant jobs. Include the weekly preview, recently added clients, and the two quick actions.

### Add/edit client

Required: client name and at least one contact method. Optional: second contact method, address details, notes. After save, show the client profile and offer Add Job.

### Add/edit job

Required: client, date, start time, and end time or duration. Optional: service type, assigned user, address override, notes. Show conflict checking during entry and again on save.

### Calendar

Provide week navigation, a clear “today” control, and a list fallback for narrow screens. Tapping a job opens its detail. Tapping an empty slot starts Add Job with date/time prefilled.

### Clients and jobs lists

Use search and simple filters. Keep results business-scoped. Show recent activity without exposing sensitive details in list previews.

### Business/team and billing

Show team members and roles, then billing plan/status and renewal details. Keep billing actions owner/admin-only.

## 10. Dataset import plan

Source sheet supplied by the user: [updated contractor dataset](https://docs.google.com/spreadsheets/d/1lGlrY1eQ7J6-B3h9oaDUhihJnL5Z5e6WJnuivHdpvMk/edit?usp=sharing).

Implementation source: `Copy of updated contractors dataset.xlsx` — 1 flat worksheet, 690 work orders, 20 columns. The data includes work order number, job date, status, priority, job type, scope of work, labor hours, estimated/actual cost, technician, client, phone, service address, business, trade, plan, invoice status, due/paid amounts, and customer rating.

The sheet could not be inspected from the available browser/data connectors in this workspace, so the exact tabs and columns remain unverified. Before implementation:

1. Confirm that the supplied sheet is shared with the implementation account or provide an approved export/access method.
2. Confirm the tab named “updated contractor dataset” or identify the exact tab name.
3. Inspect columns and map them to Business, User, Client, Job, and Billing fields.
4. Define required-field handling, duplicate detection, timezone/date parsing, and invalid-row reporting.
5. Import into a staging area first; validate row counts and sample records.
6. Approve the mapping and run the production import with an exportable error report.
7. Preserve the source row/reference for traceability and make the import idempotent.

Do not treat a shared sheet as the authorization source. Imported records must be assigned to a verified business ID and governed by the same locked-room rules.

## 11. Delivery phases

### Phase 0 — Discovery and data contract

Confirm the dataset link, roles, timezone assumptions, job-status rules, billing scope, and mobile breakpoints. Produce wireframes and the approved data mapping.

### Phase 1 — Foundation

Set up authentication, business/workspace creation, membership roles, database constraints, authorization middleware, audit events, and seed data for two businesses.

### Phase 2 — Client management

Build client list, add/edit form, profile, contact actions, notes, and upcoming/previous job sections.

### Phase 3 — Scheduling

Build job forms, job detail, dashboard job cards, week view, status transitions, edit flows, and conflict detection.

### Phase 4 — Business operations

Add recently added clients, team management, billing view, data import, empty/error states, and audit visibility needed for support.

### Phase 5 — Responsive/accessibility QA

Test phone, tablet, and desktop layouts; keyboard and screen-reader behavior; touch target size; long names/addresses; slow network; and error recovery.

## 12. Acceptance criteria

- A contractor can complete sign-up, add a client, schedule a job, edit it, complete it, and cancel it.
- Dashboard shows today’s jobs, upcoming jobs, weekly preview, recent clients, quick actions, and conflicts.
- Client profiles show all requested fields and job history.
- Overlapping active jobs produce a clear warning before save and remain visible in relevant views.
- Canceled jobs do not create active conflicts.
- Phone numbers are directly selectable/tappable on supported devices.
- All primary actions are usable without horizontal scrolling on a phone.
- Two businesses cannot read or mutate one another’s users, clients, jobs, or billing records.
- Staff cannot access owner/admin-only business or billing actions.
- Dataset import produces a validation summary, duplicate handling, and an error report.
- Automated authorization tests cover valid same-business access and invalid cross-business access.

## 13. Open decisions

- Google Sheets URL, access permissions, and exact worksheet/tab name
- Whether conflict detection is per assigned contractor, per business, or both
- Staff permission granularity for clients and jobs
- Whether address is always client-level or may be overridden per job
- Billing provider and whether billing is read-only in the MVP
- Default business hours, timezone behavior, and calendar week start day
- Whether completed/canceled jobs may be reopened

## 14. Current implementation audit

### What exists today

- A static single-page app served from `fieldflow-mvp/index.html`.
- Client-side data loaded from `data.js`, containing 690 imported work orders across 20 businesses.
- Dashboard, clients, client profile, jobs, calendar, and business views.
- Demo schedule backfill for Bright Spark Electric with jobs on August 24–30, 2026.
- Client-side add/edit client, add/edit job, status changes, calendar navigation, search, filtering, and basic overlap warnings.
- Responsive CSS with a mobile sidebar, stacked layouts, tap-to-call links, and mobile-friendly forms.

### Important limitations

- There is no sign-up, sign-in, session handling, password reset, or invitation flow.
- There is no backend, database, persistence, API validation, or multi-device synchronization. Changes disappear on refresh.
- Business switching is a demo selector, not authorization. A real user could not safely rely on it as a locked-room boundary.
- The dataset is a flat work-order export. Clients are derived by name, users are not modeled as memberships, and billing is only summarized.
- Job start times are synthesized when absent in the source data. Imported work orders do not have dependable schedule times until a schedule-time mapping is defined.
- The current add-job flow warns only after the job exists in the client-side state; it does not block or require confirmation before saving an overlap.
- Conflict detection is business-wide rather than clearly scoped to a technician/resource, and the current demo does not model technician availability, travel time, or business hours.
- The dashboard date is hardcoded to August 24, 2026 rather than derived from the business timezone and current date.
- The top notification control, account menu, team management, billing actions, and sign-up journey are visual placeholders.
- There is no import validator, duplicate-resolution UI, error report, audit log, or re-import strategy.
- Accessibility is started but incomplete: icon buttons need stronger accessible names/tooltips, focus trapping is missing for modals, and keyboard/calendar semantics need testing.

## 15. Revised product direction

FieldFlow should become a “today-first operations cockpit” for small contractors. The core promise is: open the app, immediately understand today, schedule the next visit in seconds, and know when a booking is unsafe.

The revised priority order is:

1. Make scheduling trustworthy: real date/time fields, technician-aware conflicts, explicit confirmation, timezone correctness, and reliable status transitions.
2. Make daily work fast: dashboard triage, one-tap contact/address actions, compact job detail, and mobile-first add/edit flows.
3. Make the client record useful: current details, upcoming work, history, notes, and a clear “what happens next” action.
4. Add the SaaS foundation: authentication, persistent storage, locked-room authorization, team roles, and auditability.
5. Add operational leverage: reminders, recurring work, estimates/invoicing, payments, reporting, and integrations after the core loop is stable.

## 16. Improved user flow

### First-run contractor setup

1. Sign up with email/password or an approved identity provider.
2. Create the business with name, trade, timezone, business hours, and default job duration.
3. Land on an empty-state dashboard with one clear next step: “Add your first client.”
4. After saving a client, offer “Schedule a job” with the client and service address prefilled.
5. After saving a job, return to the client profile and show the new upcoming visit.

### Daily workflow

1. Open Dashboard on “Today” by default.
2. Scan urgent warnings first, then the day’s timeline sorted by start time.
3. Tap a job to call the client, open the address, view notes, edit, or mark completed.
4. Use Quick Add Job from any view; keep the client, date, time, duration, assigned technician, and service type visible.
5. If the booking overlaps, show the conflicting job inline with three choices: change time, view conflict, or confirm anyway with an explicit reason.
6. Complete the job with an optional completion note, actual duration, outcome, and follow-up date.
7. Close the day with a “completed / canceled / needs follow-up” summary.

### Client workflow

1. Search by name, phone, address, or work order.
2. Open a profile that starts with contact and service location, then upcoming jobs, then history.
3. Show a next-best action: schedule, call, text/email, add note, or follow up.
4. Preserve client notes separately from job scope so an old work order cannot overwrite durable client context.

## 17. Visual hierarchy improvements

- Make Dashboard the strongest landing surface: Today’s date, active conflicts, next job, and quick actions above the fold.
- Replace the four equal stat cards with a primary today summary plus smaller supporting metrics; contractors need action priority more than dashboard decoration.
- Use a consistent job card anatomy: time, status, client, service/address, assigned technician, conflict state, then secondary finance/detail data.
- Add a visible “Now / Next / Later” grouping on mobile and a time-column schedule on desktop.
- Make warnings actionable and specific: “2:00 PM overlaps with Maria Brooks” with a direct View conflict action.
- Keep primary actions sticky on mobile, but avoid competing primary buttons in the same visual area.
- Use status text and icons in addition to color, and reserve amber/red for attention states.
- Add clear loading, save-success, failed-save, no-results, no-jobs, and first-run empty states.
- Add consistent page titles, result counts, filters, and a visible current business context without making the workspace switcher feel like an authorization control.

## 18. Functional improvements

### Scheduling

- Store `start_at`, `end_at`, `timezone`, and `assigned_user_id` as first-class fields.
- Default to the business timezone; display the timezone when users or clients are in different zones.
- Validate end time after start time and enforce a configurable minimum duration.
- Detect same-technician overlaps, business-wide capacity conflicts, outside-hours bookings, and optionally travel-time collisions.
- Block accidental conflicts by default, with an owner/admin override that requires a reason and creates an audit event.
- Add a “Today” control, day/week toggle, technician filter, status filter, and list fallback.
- Support rescheduling from the job detail and, later, drag/drop only if it remains reliable on touch devices.

### Jobs

- Give each job a stable ID independent of work-order number.
- Separate service address from client address with an explicit override option.
- Add assigned technician, job type, duration, priority, notes, completion note, cancellation reason, and follow-up date.
- Add confirmation for cancellation and a recoverable status-history view.
- Keep financial fields secondary in the day-to-day job view; surface them in billing/invoice context.

### Clients

- Store normalized clients once, with stable IDs and deduplication based on business plus normalized contact/address.
- Add email, preferred contact method, tags, access instructions, and client-level notes.
- Show upcoming vs previous jobs with clear empty states and a “last contact”/“next action” field.
- Add safe copy actions for phone/address and tap-to-call/tap-to-email links.

### Business/team/billing

- Replace the demo business selector with an authenticated business context.
- Add team invitations, role changes, deactivation, and an access overview.
- Show billing plan/status in a read-only MVP view; route payment changes to the chosen provider later.
- Add audit history for access, client, job, status, and billing events.

## 19. Data and backend implementation plan

### Canonical schema

Create normalized tables/entities for `businesses`, `users`, `memberships`, `clients`, `jobs`, `job_status_events`, `business_settings`, `billing_accounts`, and `import_runs`. Put `business_id` on every tenant-owned record and add database-level constraints/indexes around it.

### Import pipeline

1. Keep the original workbook as a versioned source snapshot.
2. Load rows into a staging table with source row number, import run ID, and validation status.
3. Map `business_name`, `client_name`, phone, address, technician, work order number, job date, status, priority, job type, scope, labor hours, and financial fields.
4. Normalize names, phones, addresses, dates, statuses, and trades without discarding original values.
5. Deduplicate businesses and clients within each business; never merge records across businesses solely on name.
6. Treat missing schedule times as unscheduled/history records, not synthesized calendar appointments, except for explicitly labeled demo seed data.
7. Produce counts for imported, updated, skipped, duplicate, invalid, and unresolved rows.
8. Make re-import idempotent using source file hash plus source work-order/business keys.

### Authorization

- Derive business context from the authenticated membership.
- Enforce tenant filters in repository/query functions and API handlers.
- Test same-business read/write, cross-business read/write denial, removed-member denial, and owner/admin-only billing/team actions.
- Avoid returning whether an inaccessible record exists.

## 20. Delivery plan after Phase A and Phase B

Phase A and Phase B are defined in detail in Section 23. The remaining delivery phases are:

### Phase C — Add persistence and tenant security

- Add authentication, sessions, password recovery, business creation, invitations, memberships, and roles.
- Move clients/jobs/business settings to the database and API.
- Enforce business isolation server-side and add cross-tenant authorization tests.

### Phase D — Make the client record operational

- Normalize client entities and add deduplication.
- Add client notes, contact history, follow-up dates, copy actions, and next-best actions.
- Add import staging, validation, preview, and repeatable import runs.

### Phase E — Expand only after core usage is reliable

- Add reminders and communication templates.
- Add recurring jobs and estimates/invoices.
- Add payment integration, route/travel assistance, reporting, and external calendar sync.

## 21. Quality gates for the next build

- A new contractor can sign up, create a business, add a client, schedule a job, see it today/in the week view, edit it, complete it, and cancel another job without losing data on refresh.
- Creating a conflicting job either blocks save or requires explicit override and reason; false warnings from completed/canceled jobs are impossible.
- Imported historical rows do not appear as fabricated scheduled appointments.
- Two businesses can be tested side-by-side with guaranteed cross-tenant denial.
- Mobile users can complete the daily workflow with one hand and without horizontal scrolling.
- All important actions work by keyboard; modals trap focus, close with Escape, and return focus to the triggering control.
- Add/edit/status flows have automated tests plus representative desktop and mobile visual checks.
- Import runs are repeatable, auditable, and produce a human-readable validation report.

## 22. Plan review decision

The plan is internally consistent after revision. The critical change is sequencing: scheduling reliability and daily usability come before advanced billing, integrations, and growth features. The next implementation should build against the revised Phase A and Phase B work, while treating the current static app as a prototype shell rather than a security boundary or data system.

## 23. Phase A and Phase B build brief

This section makes the immediate build scope explicit.

### Phase A — Stabilize the prototype

Purpose: make the current demo dependable and useful for a contractor testing the product on a phone or laptop.

Deliverables:

- Replace the hardcoded “August 24, 2026” dashboard assumption with a single demo clock/configuration and a clear Today action.
- Treat the current demo appointments as explicit schedule records with date, start time, end time/duration, status, and demo-source labels.
- Split job views into Today, Upcoming, Completed/History, and Canceled, with counts and empty states.
- Add a Today button to the calendar and preserve the selected week when moving between Dashboard, Calendar, and Jobs.
- Keep Add Client and Add Job short, validate names, phone numbers, addresses, date/time, duration, and required client selection before saving.
- Add a pre-save conflict check. Show the conflicting client, time, and technician/resource; require an explicit “Schedule anyway” confirmation to override.
- Add cancellation confirmation with a required cancellation reason.
- Add completion confirmation with optional completion notes, actual duration, and follow-up date.
- Keep client notes separate from job scope/notes; ensure adding a client never creates a job.
- Make Edit Client and Edit Job preserve the selected record, update every dependent view, and show save errors without losing entered form data.
- Add modal focus trap, Escape-to-close, focus return to the triggering button, clear labels, and inline validation messages.
- Add touch-friendly action placement and a visible mobile bottom action area where needed.

Phase A acceptance test:

1. Open the app and confirm Today shows real demo appointments.
2. Move to another week, return to Today, and confirm the calendar returns to the demo current week.
3. Add a client and verify the client count changes but job count does not.
4. Schedule a job for today during an existing appointment and verify the pre-save warning appears.
5. Cancel a job and verify a reason is required and the job leaves active conflict counts.
6. Complete a job and verify completion notes/status appear in the job and client history.
7. Edit a client/job, refresh the view, and verify all in-session views reflect the change.
8. Use keyboard-only modal navigation and Escape-to-close; use the same flows at phone width.

### Phase B — Build the scheduling core

Purpose: replace demo-only scheduling behavior with a trustworthy operational scheduling model.

Deliverables:

- Introduce a canonical job model with stable job ID, business ID, client ID, assigned technician/user ID, service type, location, start/end timestamps, timezone, status, priority, notes, and audit fields.
- Parse and preserve real schedule times from the imported source when available. Keep historical rows without times out of the calendar instead of inventing appointments.
- Add business hours, technician availability, time-off blocks, travel buffer, and a configurable default duration.
- Define overlap rules: same technician conflicts by default; business capacity conflicts when configured; canceled jobs excluded; end-at-start boundary allowed.
- Add day and week views, technician filter, status filter, priority filter, list fallback, and a clear current-time/today indicator.
- Add conflict detail with View conflicting job, Change time, and Override with reason actions.
- Add reliable rescheduling from job detail and calendar selection; ensure the same rules run on create and edit.
- Add status history for scheduled, completed, and canceled transitions, including actor, timestamp, reason, and notes.
- Add completion/follow-up workflow so a contractor can turn a completed visit into a next action.
- Add persistence through an API and database so changes survive refresh and can be used on multiple devices.
- Add automated scheduling tests for overlap, timezone, date boundaries, canceled/completed behavior, technician assignment, and edit/reschedule behavior.

Phase B acceptance test:

1. Create two jobs for the same technician with overlapping times and confirm the booking is blocked or explicitly overridden.
2. Create jobs that touch at the boundary and confirm they are not falsely flagged.
3. Cancel one of two overlapping jobs and confirm the active conflict clears.
4. Move a job to another technician and confirm the conflict result changes accordingly.
5. Refresh or reopen the app and confirm jobs, notes, status history, and schedule changes persist.
6. Verify all dates display correctly in the business timezone and historical unscheduled rows do not appear as fake appointments.

## 24. Recommended function backlog after Phase B

Prioritize these in order once the scheduling core is stable:

- Client communication timeline with call, text/email, and note events
- Automated appointment reminders and arrival-window messages
- Recurring maintenance jobs
- Estimates, invoices, payment status, and payment links
- Technician mobile mode with offline-friendly job details and completion capture
- Route/travel-time awareness
- Calendar sync and import/export
- Business performance reporting: booked hours, completion rate, cancellations, outstanding balance, and repeat-client rate
- Role-based team management, invitations, audit log, and billing administration

Do not add these before Phase A and Phase B pass their acceptance tests; they would increase surface area while the core schedule remains demo-only.

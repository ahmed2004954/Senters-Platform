# 🎯 User Stories — Entity: Student_Lead

> **Language**: English
> **Arabic Version**: [`@docs/ar/student-lead.md`](../ar/student-lead.md)
> **Last Updated**: 2026-04-28
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Student_Lead** entity = a visitor expressing interest in a center/teacher/group before becoming a registered student. This is the **funnel** from the Marketplace to actual Enrollment.

Each Lead:
- Belongs to **one center** (`center_id`) — but the visitor doesn't necessarily have an account.
- Carries: `Lead_ID, center_id, name, phone, subject_of_interest, source, source_id, status, notes, ip_address, created_at, contacted_at, converted_at, converted_user_id`.
- No `user_id` when the visitor is anonymous — only linked to a user post-conversion.

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Who can submit a Lead** | Public Visitor (no signup required) |
| **Form Fields** | Minimal: Name + Phone + Subject |
| **Sources** | Center Page + Group Page + Teacher Page + Manual entry |
| **Workflow** | New → Contacted → Converted/Lost (3 statuses) |
| **Managers** | Center Owner + Admin only |
| **Conversion** | Manual (admin clicks Convert) |
| **Anti-Spam** | Rate Limit by IP (max 5/hour) |
| **Notification** | Daily Digest Email to Owner/Admin |
| **Retention** | 6 months for unconverted (Converted persists forever) |

---

## 🗂️ Stories Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | SL-01 | Student_Lead Schema (Data Model) | 🔴 MVP |
| 2 | SL-02 | Lead Form Component (reusable) | 🔴 MVP |
| 3 | SL-03 | Visitor submits Lead from Center Page | 🔴 MVP |
| 4 | SL-04 | Visitor submits Lead from Group Page | 🔴 MVP |
| 5 | SL-05 | Visitor submits Lead from Teacher Page | 🔴 MVP |
| 6 | SL-06 | Owner/Admin adds Lead manually | 🔴 MVP |
| 7 | SL-07 | Rate Limit by IP | 🔴 MVP |
| 8 | SL-08 | Owner/Admin views Leads list | 🔴 MVP |
| 9 | SL-09 | Filters & Search | 🔴 MVP |
| 10 | SL-10 | Lead Detail Page | 🔴 MVP |
| 11 | SL-11 | Change Status (New → Contacted → Lost) | 🔴 MVP |
| 12 | SL-12 | Add Notes to a Lead | 🔴 MVP |
| 13 | SL-13 | Convert Lead to Student (Manual) | 🔴 MVP |
| 14 | SL-14 | Conversion to existing user | 🔴 MVP |
| 15 | SL-15 | Daily Digest Email to Owner/Admin | 🔴 MVP |
| 16 | SL-16 | Duplicate Lead Detection | 🔴 MVP |
| 17 | SL-17 | Multi-Center Lead | 🔴 MVP |
| 18 | SL-18 | Cross-Tenant isolation | 🔴 MVP |
| 19 | SL-19 | Visitor abandons form mid-way | 🔴 MVP |
| 20 | SL-20 | Retention job (6 months cleanup) | 🔴 MVP |

---

# 🅰️ Setup & Schema

## SL-01 — Student_Lead Schema (Data Model) 🔴

**As a** Backend Developer
**I want** a unified leads schema
**So that** every source uses it consistently.

### Acceptance Criteria

- **AC-1** — Table `student_leads`:
  ```
  - id (UUID, PK)
  - center_id (FK → centers.id, indexed) — the center the lead is for
  - name (varchar 100, required)
  - phone (varchar 20, required, indexed)
  - subject_of_interest (varchar 200, required) — text or reference to a subject
  - source: enum('center_page', 'group_page', 'teacher_page', 'manual_entry')
  - source_id (UUID, nullable) — group_id or teacher_id depending on source
  - status: enum('new', 'contacted', 'converted', 'lost') (default 'new', indexed)
  - notes (jsonb, default []) — array of {note: text, by_user_id, created_at}
  - ip_address (inet, nullable) — for public submissions
  - user_agent (varchar 500, nullable)
  - referrer (varchar 500, nullable)
  - converted_user_id (FK → users.id, nullable) — set when status=converted
  - converted_at (timestamp, nullable)
  - contacted_at (timestamp, nullable) — first time status became 'contacted'
  - created_at (timestamp, indexed)
  - updated_at (timestamp)
  ```
- **AC-2** — Indexes:
  - `(center_id, status, created_at DESC)` — for Owner queries
  - `(phone, center_id)` — for Duplicate Detection
  - `(created_at)` — for retention job
- **AC-3** — Constraints:
  - `phone` validation: Egyptian mobile (010, 011, 012, 015) + 11 digits.
  - `status` transitions: no `converted` → `lost` (one-way).

### Permissions

- 🤖 System (Schema)

### Notes

- No `email` field in MVP (Minimal form).
- `notes` is jsonb so we can append multiple notes without a JOIN.

---

## SL-02 — Lead Form Component (reusable) 🔴

**As a** Frontend Developer
**I want** a unified Lead form component
**So that** I use it on every page.

### Acceptance Criteria

- **AC-1** — Component `<LeadForm />` accepts props:
  - `center_id` (required)
  - `source` (enum: 'center_page' | 'group_page' | 'teacher_page')
  - `source_id` (optional — for group/teacher page)
  - `default_subject` (optional — pre-fill)
- **AC-2** — Form fields:
  - **Name** (required — 2-100 chars)
  - **Phone** (required — Egyptian mobile validation)
  - **Subject** (required — dropdown of center's subjects, or text if "Other")
- **AC-3** — Submit button: "Send Request" — disabled until the form is valid.
- **AC-4** — Success state:
  - Form disappears.
  - Message: "✓ Your request has been received. The center will contact you soon".
  - No redirect (visitor stays on the same page).
- **AC-5** — Error states:
  - Inline validation messages below each field.
  - General error toast if submit fails.

### Validation Rules

| Field | Rule |
|---|---|
| `name` | 2-100 chars, Arabic + English allowed |
| `phone` | Egyptian mobile: ^01[0125][0-9]{8}$ |
| `subject_of_interest` | 2-200 chars |

### Error Messages

| Reason | Message |
|---|---|
| Short name | "Name must be at least 2 characters" |
| Wrong phone | "Phone must be a valid Egyptian mobile (e.g., 01012345678)" |
| Empty subject | "Choose a subject" |
| Rate limit hit | "Many requests received from your network. Try again in an hour" |

### Permissions

- ✅ Public (no signup) — see SL-07 for rate limiting

### UI Hints

- Simple form: 3 large fields + a clear submit button.
- Phone field with Egypt flag prefix.
- Subject dropdown with "Other → text input" if the center doesn't teach the subject.

---

# 🅱️ Lead Submission

## SL-03 — Visitor submits Lead from Center Page 🔴

**As a** Public Visitor
**I want** to submit an enrollment request to a center I saw in the Marketplace
**So that** the center contacts me.

### Acceptance Criteria

- **AC-1** — `Given` I'm on a center page (`/c/{center-slug}`), `Then` a "Request Info" button appears prominently in the hero section.
- **AC-2** — `When` I click the button, `Then` a Modal opens with `<LeadForm source="center_page" />`.
- **AC-3** — `Given` I filled the form and clicked Submit, `Then`:
  - Backend performs Duplicate check (see SL-16).
  - If not Duplicate, insert into `student_leads` with:
    - `center_id`
    - `source = 'center_page'`
    - `source_id = null`
    - `status = 'new'`
    - `ip_address` + `user_agent` + `referrer`
- **AC-4** — Backend sends notification (see SL-15).
- **AC-5** — Front-end shows the success message.

### Validation Rules

- Same as SL-02.
- Cross-tenant isolation: lead links to the correct center based on the URL.

### Permissions

- ✅ Public Visitor

### UI Hints

- "Request Info" button with primary color + hover effect.
- Animated modal open/close.

---

## SL-04 — Visitor submits Lead from Group Page 🔴

**As a** Public Visitor
**I want** to submit a request for a specific group
**So that** the center knows I'm interested in this group.

### Acceptance Criteria

- **AC-1** — `Given` I'm on a group page (`/c/{center}/g/{group-slug}`), `Then` a "Join Group" button appears.
- **AC-2** — `When` I click, `Then` a Modal with `<LeadForm source="group_page" source_id="{group_id}" default_subject="{group.subject_name}" />`.
- **AC-3** — `Given` Submit, `Then` lead is recorded with:
  - `source = 'group_page'`
  - `source_id = group_id`
  - `subject_of_interest = group.subject_name` (pre-filled, editable).
- **AC-4** — On the Lead detail page for the Owner, a link to the related group is shown.

### Permissions

- ✅ Public Visitor

### Notes

- If the group has `enrollment_open = false` (closed), the button is disabled with: "This group isn't accepting enrollments right now".

---

## SL-05 — Visitor submits Lead from Teacher Page 🔴

**As a** Public Visitor
**I want** to submit a request for a specific teacher
**So that** the center routes the lead to that teacher.

### Acceptance Criteria

- **AC-1** — `Given` I'm on a teacher page (`/c/{center}/t/{teacher-slug}`), `Then` a "Request Lesson" button appears.
- **AC-2** — `When` I click, `Then` a Modal with `<LeadForm source="teacher_page" source_id="{teacher_id}" />`.
- **AC-3** — `Given` Submit, `Then`:
  - `source = 'teacher_page'`
  - `source_id = teacher_id`
- **AC-4** — On the Lead detail, link to the teacher profile.

### Permissions

- ✅ Public Visitor

### Notes

- The teacher does not see leads in MVP (Owner/Admin only — see SL-08).

---

## SL-06 — Owner/Admin adds Lead manually 🔴

**As a** Center Owner / Admin
**I want** to add a lead manually (call, walk-in)
**So that** all leads are in one place.

### Acceptance Criteria

- **AC-1** — `Given` I'm on the Leads page, `When` I click "Add Lead Manually", `Then` a form opens with the same public fields + extras:
  - **Name** (required)
  - **Phone** (required)
  - **Subject** (required)
  - **Source**: "Phone Call" / "Walk-in" / "WhatsApp" / "Other"
  - **Initial Note** (optional — saved as the first note)
- **AC-2** — `Given` Submit, `Then`:
  - Lead is recorded with `source = 'manual_entry'`
  - `source_id = null`
  - The first note has `by_user_id = current_admin.id` + the text.
- **AC-3** — Center Admin/Owner can then update the status normally.

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ Teacher / Assistant / Student / Parent

### UI Hints

- Simple form in a side drawer.
- Pre-fill the source dropdown with "Phone Call" by default.

### Notes

- Logged in `Activity_Log` (action: `lead.created_manual`).

---

## SL-07 — Rate Limit by IP 🔴

**As a** Platform
**I want** to prevent lead spam
**So that** centers aren't overwhelmed.

### Acceptance Criteria

- **AC-1** — Rate limits:
  - **Per IP**: max 5 leads / 1 hour.
  - **Per IP**: max 20 leads / 24 hours.
- **AC-2** — `Given` IP hit the limit, `Then`:
  - Backend response: 429 Too Many Requests.
  - Frontend: "Many requests received from your network. Try again in an hour".
- **AC-3** — Counter resets after the period (sliding window).
- **AC-4** — Manual entries (SL-06) are **not affected** by the rate limit (Owner/Admin authenticated).

### Permissions

- 🤖 System

### Notes

- Use Redis for counters.
- Logged in Activity_Log (action: `lead.rate_limited`) with IP.

---

# 🅲 Lead Management

## SL-08 — Owner/Admin views Leads list 🔴

**As a** Center Owner / Admin
**I want** to see all my leads
**So that** I can follow up.

### Acceptance Criteria

- **AC-1** — `Given` I'm in `Center Management → Leads`, `Then` a table with:
  - **Date**: when the lead arrived
  - **Name**: visitor name
  - **Phone**: clickable to open call or WhatsApp
  - **Subject**: subject
  - **Source**: colored badge (Center / Group / Teacher / Manual)
  - **Status**: colored badge (New=blue / Contacted=yellow / Converted=green / Lost=gray)
  - **Actions**: Edit / Convert / Mark Lost buttons
- **AC-2** — Default sort: Newest first.
- **AC-3** — Default filter: New + Contacted (active leads). Converted/Lost in a separate tab.
- **AC-4** — Pagination: 20 per page.
- **AC-5** — Counters in the header:
  - "New: X | Contacted: Y | Converted (this month): Z | Lost: W"

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ Others

### UI Hints

- Phone column: click → opens `tel:` link (mobile) or copies to clipboard (desktop).
- Status badges with icons.

---

## SL-09 — Filters & Search 🔴

**As a** Owner / Admin
**I want** to filter leads
**So that** I can find what I need.

### Acceptance Criteria

- **AC-1** — Filter chips:
  - **Status**: All / New / Contacted / Converted / Lost
  - **Source**: All / Center / Group / Teacher / Manual
  - **Date Range**: Today / Last 7 / Last 30 / Custom
  - **Source Detail**: if I picked "Group" → dropdown of my groups
- **AC-2** — Search bar: free-text in `name`, `phone`, `subject_of_interest`, `notes`.
- **AC-3** — URL params: filters persist in URL (deep linkable).
- **AC-4** — Live counter: "{N} matching".

### Permissions

- ✅ Owner / Admin

### UI Hints

- Reset filters button.
- Highlight matches in search results.

---

## SL-10 — Lead Detail Page 🔴

**As a** Owner / Admin
**I want** to see the details of a specific lead
**So that** I can take action.

### Acceptance Criteria

- **AC-1** — `Given` I clicked a row in the list, `Then` a detail page (or large drawer) opens:
  - **Header**: Name + Status badge + Phone (callable)
  - **Info**: Subject + Source (clickable for group/teacher) + Created date
  - **Quick Actions**: Mark Contacted / Convert / Mark Lost / Delete
  - **Notes Timeline**: list of notes with by_user + timestamp + text
  - **Add Note**: textarea + "Add Note" button
  - **Visitor Metadata**: IP + Referrer + User-Agent (collapsible — for debug)
- **AC-2** — If status = `converted`:
  - Extra section: "Converted to Student: [link to user]"
  - Conversion date + by_admin.
- **AC-3** — If status = `lost`:
  - Reason for Lost (if available).

### Permissions

- ✅ Owner / Admin

### UI Hints

- Phone with click-to-call icon + WhatsApp shortcut.
- Notes timeline like Linear/Jira.

---

## SL-11 — Change Status (New → Contacted → Lost) 🔴

**As a** Owner / Admin
**I want** to update the lead's status
**So that** I can track the funnel.

### Acceptance Criteria

- **AC-1** — `Given` lead status = `new`, `When` I click "Mark as Contacted", `Then`:
  - `status = 'contacted'`
  - `contacted_at = now()`
  - Auto note added: "Logged contact by {Admin}".
- **AC-2** — `Given` status = `contacted` or `new`, `When` "Mark as Lost", `Then` Modal asks for reason:
  - "Reason (optional): [text]"
  - "Cancel" / "Confirm Lost" buttons.
  - `status = 'lost'`, Note updated with reason.
- **AC-3** — `Given` `status = 'converted'`, `Then` cannot revert to `lost` or `new` (one-way from converted).
- **AC-4** — `Given` `status = 'lost'`, Owner can revert it to `new` if mistaken (within 7 days).

### Validation Rules

- Forbidden transitions: `converted → *` (no rollback).
- Allowed transitions:
  - `new → contacted`
  - `new → lost`
  - `contacted → converted` (see SL-13)
  - `contacted → lost`
  - `lost → new` (within 7 days only)

### Permissions

- ✅ Owner / Admin

### Notes

- Logged in Activity_Log (action: `lead.status_changed`) with before/after.

---

## SL-12 — Add Notes to a Lead 🔴

**As a** Owner / Admin
**I want** to write notes on the lead
**So that** the team knows what happened.

### Acceptance Criteria

- **AC-1** — On the Lead Detail page, textarea + "Add Note" button.
- **AC-2** — `Given` I typed text and clicked Add, `Then`:
  - Note appended to the `notes` jsonb array:
    - `{ note: text, by_user_id, by_user_name, created_at }`
  - Timeline refreshes immediately.
- **AC-3** — Validation:
  - Note 1-1000 chars.
- **AC-4** — Notes are immutable after they're added.
- **AC-5** — Auto notes (from status changes or conversion) are tagged "🤖 System".

### Validation Rules

| Field | Rule |
|---|---|
| `note` | 1-1000 chars |

### Error Messages

| Reason | Message |
|---|---|
| Empty note | "Write a note" |
| Long note | "Maximum 1000 characters" |

### Permissions

- ✅ Owner / Admin (can add)
- ❌ No one can edit or delete

---

# 🅳 Conversion

## SL-13 — Convert Lead to Student (Manual) 🔴

**As a** Owner / Admin
**I want** to convert a lead to an actual student
**So that** they're enrolled in a group.

### Acceptance Criteria

- **AC-1** — `Given` lead status = `new` or `contacted`, `When` I click "Convert to Student", `Then` a form opens:
  - Lead data pre-filled:
    - Name, Phone, Subject of Interest
  - Extra fields:
    - **Group** (required — dropdown of subject groups)
    - **Parent Phone** (optional — if the visitor is the student)
    - **Initial Fee** (optional — for any deposit)
- **AC-2** — Backend logic:
  - Check if a user with the same phone exists (see SL-14).
  - If not, create a new user (role=student) with the phone from the lead.
  - Send Phone OTP to the user to activate the account.
  - Create an Enrollment record for the Group.
  - Update lead:
    - `status = 'converted'`
    - `converted_at = now()`
    - `converted_user_id = new_user.id`
- **AC-3** — Auto note: "✅ Converted to student in group {Group} by {Admin}".
- **AC-4** — Toast: "Conversion successful ✓ OTP sent to the student".

### Validation Rules

| Field | Rule |
|---|---|
| `group` | Must be a center group with subject = lead.subject or same category |
| `phone` | Egyptian mobile |

### Error Messages

| Reason | Message |
|---|---|
| Phone exists for another user | "This phone is already registered — use 'Link Existing User' instead" |
| Group full | "This group is full. Pick another" |

### Permissions

- ✅ Owner / Admin

### UI Hints

- Form is a 2-step wizard: (1) confirm lead data → (2) pick group.
- Preview before submit.

### Notes

- Logged in Activity_Log (action: `lead.converted`).

---

## SL-14 — Conversion to existing user 🔴

**As a** Owner / Admin
**I want** to convert a lead to an existing user (same phone)
**So that** we don't create duplicate accounts.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "Convert" and a user with the same phone exists, `Then`:
  - System detects and shows a warning: "A user with this phone already exists: {existing user info}".
  - "Link to existing user" button + "Cancel" button.
- **AC-2** — `Given` I clicked "Link to existing user", `Then`:
  - Instead of creating a new user, link the lead to the existing user.
  - Add an enrollment for the user in the group.
  - `lead.converted_user_id = existing_user.id`
  - The user gets a notification: "You've been enrolled in group {Group} at center {Center}".
- **AC-3** — If the user belongs to another center, the enrollment is added but the user remains a single cross-center user.

### Permissions

- ✅ Owner / Admin

### Notes

- This supports a user with multiple enrollments across multiple centers.

---

# 🅴 Notifications

## SL-15 — Daily Digest Email to Owner/Admin 🔴

**As a** Owner / Admin
**I want** to know about new leads
**So that** I can follow up in reasonable time.

### Acceptance Criteria

- **AC-1** — Daily background job (8pm Egypt time):
  - Aggregates all leads with `status = 'new'` from the last 24 hours per center.
  - Sends a digest email to Owner + Admin.
- **AC-2** — Email content:
  - Subject: "📊 Today's summary: {N} new requests for {Center Name}"
  - Body: list of leads with Name + Phone + Subject + Source + a "View in Dashboard" link.
  - If > 20 leads, show top 10 + a "View All" link.
- **AC-3** — `Given` no new leads, the email **isn't sent** (avoid noise).
- **AC-4** — Owner can toggle off the digest from Settings (Phase 2).
- **AC-5** — In-App notification (NT-04): appears on the bell with count = N (`category: critical`).

### Permissions

- 🤖 System (background job)

### Notes

- Cron schedule: `0 20 * * *` (8pm daily).
- Phase 2: Configurable digest time per center.

---

# 🅵 Edge Cases

## SL-16 — Duplicate Lead Detection 🔴

**As a** Platform
**I want** to avoid creating a duplicate lead for the same phone in the same center
**So that** the Owner isn't confused.

### Acceptance Criteria

- **AC-1** — `Given` Visitor submitted a lead with phone X for center Y, `When` the same phone submits another lead for the same center within 30 days, `Then`:
  - **No new lead is created**.
  - The original lead `updated_at = now()`.
  - An auto-note is added to the original: "🔁 Repeat contact attempt on {date} (Source: {new_source})".
  - The visitor sees the same regular success message (doesn't know it's a duplicate).
- **AC-2** — `Given` after 30 days, a new lead with the same phone, `Then` a new lead is created (treated as fresh).
- **AC-3** — Manual entry (SL-06): Admin sees a warning if the phone exists in a recent lead, but they can proceed if they want.

### Permissions

- 🤖 System

### Notes

- Duplicate window: 30 days from `created_at` of the original lead.

---

## SL-17 — Multi-Center Lead 🔴

**As a** Platform
**I want** the visitor to be able to send leads to different centers without issues
**So that** centers don't get confused.

### Acceptance Criteria

- **AC-1** — `Given` Visitor with the same phone submitted leads to center A and center B, `Then`:
  - 2 independent leads in `student_leads` (one per center).
  - Each center sees only their lead.
- **AC-2** — No "global view" by phone (privacy).
- **AC-3** — Cross-tenant isolation: Center A doesn't see Center B's lead (see SL-18).

### Permissions

- 🤖 System

---

## SL-18 — Cross-Tenant isolation 🔴

**As a** Platform
**I want** to ensure a center's lead doesn't leak to another center
**So that** privacy is preserved.

### Acceptance Criteria

- **AC-1** — Every Owner/Admin query is filtered by:
  - `WHERE center_id = current_user.center_id`
- **AC-2** — If an Admin tries opening a URL for a lead in another center → 404 (not 403).
- **AC-3** — API endpoint rejects cross-tenant access.
- **AC-4** — Auto-tests for cross-tenant isolation in QA.

### Permissions

- ✅ Owner / Admin (their center)
- ✅ Super Admin (cross-tenant — rare)

### Error Messages

| Reason | Message |
|---|---|
| Cross-tenant access | "Not found" (404) |

---

## SL-19 — Visitor abandons form mid-way 🔴

**As a** Platform
**I want** to not save half-completed leads
**So that** the data stays clean.

### Acceptance Criteria

- **AC-1** — `Given` Visitor opened the form, filled some fields but didn't click submit, `Then`:
  - **No data is saved in `student_leads`**.
  - Form state is lost if the tab closes.
- **AC-2** — No "save draft" feature (Minimal MVP).
- **AC-3** — If the visitor reopens the form during the same session, the form starts empty (we don't persist in localStorage).

### Permissions

- 🤖 System (defensive design)

### Notes

- Phase 2: we may add "Save my progress" if the form gets longer.

---

# 🅖 Lifecycle

## SL-20 — Retention job (6 months cleanup) 🔴

**As a** Platform
**I want** to delete old unconverted leads
**So that** the DB doesn't bloat.

### Acceptance Criteria

- **AC-1** — Daily background job (3am Egypt):
  ```sql
  DELETE FROM student_leads
  WHERE status IN ('new', 'lost')
    AND created_at < NOW() - INTERVAL '180 days';
  ```
- **AC-2** — `Converted` leads **are never deleted** (part of the student record).
- **AC-3** — Notes tied to deleted leads are deleted cascade.
- **AC-4** — Activity_Log records: `action: 'lead.auto_purged', payload: { count: N }`.
- **AC-5** — If a conversion journey existed (lead → user) but the lead itself is `lost`, the converted_user_id stays in the `users` table, but the lead record is deleted.

### Permissions

- 🤖 System

### Notes

- Cron schedule: `0 3 * * *`.
- Lifetime: `created_at + 180 days`.
- Phase 2: Owner can archive before deletion if they want to re-engage later.

---

## 🔗 Dependencies & References

- `@docs/PRD-EN.md` — Phase 11 (Marketplace Discovery)
- `@docs/DATA-MODEL.md` — Domain 10 — `StudentLead`
- `@docs/PERMISSIONS-MATRIX.md` — Section 🎯 Leads (to be added)
- `@docs/en/notification.md` — Daily Digest (NT-15)
- `@docs/en/activity-log.md` — Lead actions logged

---

## 📌 MVP Scope Summary

| Category | Stories | Priority |
|---|:-:|---|
| Setup & Schema | 2 | 🔴 |
| Lead Submission | 5 | 🔴 |
| Lead Management | 5 | 🔴 |
| Conversion | 2 | 🔴 |
| Notifications | 1 | 🔴 |
| Edge Cases | 4 | 🔴 |
| Lifecycle | 1 | 🔴 |
| **Total** | **20** | **All MVP** |

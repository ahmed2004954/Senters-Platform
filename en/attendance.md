# 📅 User Stories — Entity: Attendance

> **Language**: English
> **Arabic version**: [`@docs/ar/attendance.md`](../ar/attendance.md)
> **Last updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Attendance** entity tracks student attendance for sessions. Each attendance record:

- Belongs to **exactly one Student** and **exactly one Session**.
- Carries a **Status** (`Present` or `Absent`).
- Carries an **Attendance_Mode** (`QR_Scan` or `Manual`).
- Carries a **Recorded_By** (User_ID of who recorded it, or System for auto-marked absences).

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Status** | `Present` / `Absent` only (no `Late`) |
| **Attendance_Mode** | `Manual` / `QR_Scan` only (no `Online`) |
| **Grace Period** | `absence_grace_minutes` in `CenterPolicy` (default 15 minutes) |
| **Absence Alert Threshold** | `absence_alert_threshold` in `CenterPolicy` (default 3 absences) |
| **Editing after session ends** | Teacher cannot — Center Admin/Owner only (with Audit Log) |
| **Geofencing** | None (dynamic QR is sufficient) |
| **Bulk Operations** | None (per-student recording only) |
| **Cancelled Session + Scan** | Scan is rejected with "Session cancelled" message |
| **Records of left students** | Retained for 6 months, then auto-purged |
| **Substitute Teacher** | Cannot record attendance — Center Admin only |
| **Accumulation alert** | Notification only (no auto-suspension) |
| **Assistant permission** | ON by default |

---

## 🗂️ Story Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | AT-01 | Configure Center Grace Period | 🔴 MVP |
| 2 | AT-02 | Configure Absence Alert Threshold | 🔴 MVP |
| 3 | AT-03 | Customize Assistant Attendance Permission | 🔴 MVP |
| 4 | AT-04 | Teacher starts session and displays dynamic QR | 🔴 MVP |
| 5 | AT-05 | Student records attendance via QR scan | 🔴 MVP |
| 6 | AT-06 | Manual attendance recording | 🔴 MVP |
| 7 | AT-07 | Real-time attendance view during session | 🔴 MVP |
| 8 | AT-08 | Auto-mark Absent after grace period | 🔴 MVP |
| 9 | AT-09 | Student views own attendance history | 🔴 MVP |
| 10 | AT-10 | Parent views child's attendance | 🔴 MVP |
| 11 | AT-11 | Teacher views students' attendance | 🔴 MVP |
| 12 | AT-12 | Attendance reports for Center Admin/Owner | 🔴 MVP |
| 13 | AT-13 | Instant absence notification to parent | 🔴 MVP |
| 14 | AT-14 | Absence accumulation alert | 🔴 MVP |
| 15 | AT-15 | Edit attendance after session ends | 🔴 MVP |
| 16 | AT-16 | Block teacher edits after session ends | 🔴 MVP |
| 17 | AT-17 | Reject QR scan for cancelled session | 🔴 MVP |
| 18 | AT-18 | Reject QR scan for non-enrolled session | 🔴 MVP |
| 19 | AT-19 | Reject QR scan for unpaid student | 🔴 MVP |
| 20 | AT-20 | Block substitute teacher from recording | 🔴 MVP |
| 21 | AT-21 | Purge left-student records after 6 months | 🔴 MVP |
| 22 | AT-22 | Reject expired QR token | 🔴 MVP |
| 23 | AT-23 | Export attendance report (PDF/Excel) | 🟡 Phase 2 |

---

# 🅰️ Setup & Configuration

## AT-01 — Configure Center Grace Period 🔴

**As a** Center Owner
**I want** to configure the grace period before students are auto-marked Absent
**So that** I can control tardiness flexibility per my center's nature.

### Acceptance Criteria

- **AC-1** — `Given` I'm a Center Owner on `Center Settings → Attendance Policies`, `When` I edit `absence_grace_minutes`, `Then` the value is persisted in `CenterPolicy.absence_grace_minutes`.
- **AC-2** — `Given` no value was configured, `Then` the system uses the default = **15 minutes**.
- **AC-3** — `Given` the Center Owner changes the value, `When` saved, `Then` the change applies to **future sessions only** (not in-progress or completed ones).

### Validation Rules

| Field | Rule |
|---|---|
| `absence_grace_minutes` | Integer between 0 and 60 |

### Error Messages

| Cause | Message |
|---|---|
| Value < 0 or > 60 | "Grace period must be between 0 and 60 minutes" |
| Empty value | "Grace period is required" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (if granted "Manage Policies")
- ❌ Everyone else

### UI Hints

- Screen: `Center Settings → Attendance`.
- Numeric input + helper text: "Minutes from session start before unmarked students are auto-marked Absent."
- Save button + toast confirmation.

### Notes

- Each change must be logged in `Activity_Log` (action: `policy.attendance_grace.updated`).
- A value of 0 means absences are recorded immediately at session start (allowed but discouraged).

---

## AT-02 — Configure Absence Alert Threshold 🔴

**As a** Center Owner
**I want** to define the number of absences that trigger an accumulation alert
**So that** parents and teachers can intervene early.

### Acceptance Criteria

- **AC-1** — `Given` I'm a Center Owner, `When` I edit `absence_alert_threshold`, `Then` the value is saved to `CenterPolicy`.
- **AC-2** — `Given` no value is set, `Then` default = **3 absences** (consecutive or not) within the same group over 30 days.
- **AC-3** — `Given` a student reaches the threshold, `When` a new absence is recorded that meets/exceeds the threshold, `Then` an alert is sent (see AT-14).

### Validation Rules

| Field | Rule |
|---|---|
| `absence_alert_threshold` | Integer >= 1 (max 30) |

### Error Messages

| Cause | Message |
|---|---|
| Value < 1 | "Threshold must be at least 1" |
| Value > 30 | "Threshold must be 30 or less" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (with policy permission)

### UI Hints

- Same screen as AT-01.
- Helper text: "Number of absences after which an alert is sent to parent and teacher."

---

## AT-03 — Customize Assistant Attendance Permission 🔴

**As a** Teacher
**I want** to control whether my assistant can record attendance
**So that** I can delegate appropriately.

### Acceptance Criteria

- **AC-1** — `Given` I assign a new assistant, `Then` the `attendance.record` permission is **ON by default**.
- **AC-2** — `Given` I'm on `My Assistants → [Name]`, `When` I uncheck "Record Attendance", `Then` the assistant cannot access attendance screens for future sessions.
- **AC-3** — `Given` I changed the permission, `Then` it takes effect immediately on in-progress and future sessions.

### Permissions

- ✅ Teacher (for own assistants only)
- ❌ Everyone else

### UI Hints

- Screen: `My Assistants`.
- Checkbox "Record student attendance" under Permissions section.
- If OFF and assistant tries to access, toast: "You don't have permission to record attendance for this group".

### Notes

- Assistant default permissions per Phase 13: attendance + content upload + grade entry.
- Logged in `Activity_Log` (action: `assistant.permission.changed`).

---

# 🅱️ Live Attendance Recording

## AT-04 — Teacher starts session and displays dynamic QR 🔴

**As a** Teacher
**I want** to start the session and display a rotating QR code for students to scan
**So that** I can record attendance quickly and securely.

### Acceptance Criteria

- **AC-1** — `Given` I'm the teacher, `When` time is within session range (`start_time - 5min` to `end_time`), `Then` a "Start Session" button appears.
- **AC-2** — `Given` I press "Start Session", `Then` the system:
  - Changes session status from `scheduled` to `in_progress`.
  - Generates a `SessionQRToken` valid for 30 seconds.
  - Displays the QR full-screen + countdown "Expires in Xs".
- **AC-3** — `Given` token is about to expire, `When` <= 5s remaining, `Then` a new token is auto-generated and the QR refreshes without manual reload.
- **AC-4** — `Given` session is `in_progress`, `Then` the teacher can press "End Attendance" anytime to close recording before grace period ends.
- **AC-5** — `Given` session is completed or cancelled, `Then` "Start Session" button is hidden.

### Validation Rules

| Field | Rule |
|---|---|
| Session status | Must be `scheduled` |
| Time | Must be within `start_time - 5min` to `end_time` |
| Teacher identity | Must equal `Session.teacher_id` (no substitutes) |

### Error Messages

| Cause | Message |
|---|---|
| Session hasn't started yet | "Session not started yet — wait until {start_time}" |
| Session ended | "Session has ended, you can't start it" |
| Cancelled | "This session is cancelled — no attendance recording" |
| Substitute attempt | "Substitute teachers cannot record attendance — contact center admin" |

### Permissions

- ✅ Teacher (original only)
- ✅ Teacher Assistant (if permission ON)
- ❌ Substitute Teacher
- ❌ Student / Parent / Visitor

### UI Hints

- Screen: `My Sessions → [Session] → Attendance`.
- QR full-screen on click, return to normal on Esc.
- Below QR: countdown + live attendees list.

### Notes

- QR Token = encrypted random string containing `session_id`, `nonce`, `expires_at`. Avoid plain JWT to prevent reverse engineering.
- If teacher closes the page, QR generation stops but pre-generated tokens remain valid for their 30s window.

---

## AT-05 — Student records attendance via QR scan 🔴

**As a** Student
**I want** to scan the session QR from my phone to register my attendance
**So that** I'm not delayed in queue and don't depend on the teacher writing my name manually.

### Acceptance Criteria

- **AC-1** — `Given` I'm on the platform on my phone, `When` I press "Mark Attendance", `Then` an in-app camera scanner opens (PWA).
- **AC-2** — `Given` I scan a valid QR, `Then` the system checks in order:
  1. QR token exists and not expired.
  2. Student is enrolled in the session's group (`Enrollment.status='active'`).
  3. Session is `in_progress`.
  4. Student has a paid invoice for the active period (not `overdue` past `grace_period`).
  5. No prior `Attendance` record exists for this student in this session.
- **AC-3** — `Given` all checks pass, `Then` an `Attendance` record is created:
  - `status = 'present'`
  - `attendance_mode = 'qr_scan'`
  - `recorded_by = student_user_id`
  - `marked_at = now()`
- **AC-4** — `Given` recording succeeds, `Then` show "Attendance recorded ✓" + the student appears in the teacher's live list.

### Validation Rules

| Condition | Behavior |
|---|---|
| QR token expired | Reject + message (see AT-22) |
| Not enrolled | Reject (see AT-18) |
| Session cancelled | Reject (see AT-17) |
| Unpaid student | Reject (see AT-19) |
| Already recorded | Reject with "You're already marked present" |

### Error Messages

| Cause | Message |
|---|---|
| Camera unavailable | "Cannot access camera. Ask the teacher to record manually" |
| Token expired | "QR expired — ask teacher to refresh" |
| Wrong session QR | "This QR is for a different group — make sure it's your session" |
| Already marked | "You're already marked present for this session ✓" |

### Permissions

- ✅ Student (for self only)
- ❌ Everyone else

### UI Hints

- "Mark Attendance" button at top of student dashboard.
- Full-screen camera with QR target frame.
- Haptic feedback on successful scan.
- Optional sound feedback.

### Notes

- If offline, scan fails with clear message "No internet — request manual recording".
- Scan must originate from **student's own device** (implicit via session JWT).

---

## AT-06 — Manual Attendance Recording 🔴

**As a** Teacher / Teacher Assistant
**I want** to manually record a student's attendance
**So that** students without phones or with camera issues can still attend.

### Acceptance Criteria

- **AC-1** — `Given` I'm on the attendance screen, `Then` I see a list of all enrolled students with statuses: `present` / `absent` / `not_marked`.
- **AC-2** — `When` I tap a `not_marked` student, `Then` they're set to `present` with:
  - `attendance_mode = 'manual'`
  - `recorded_by = teacher/assistant_user_id`
- **AC-3** — `Given` a student is `present` (via QR or manual), `When` I tap them again, `Then` a confirm dialog "Cancel student attendance?" appears. If confirmed → revert to `not_marked`.
- **AC-4** — `Given` Session is `completed`, `Then` I cannot edit (see AT-16).

### Validation Rules

- Session status = `in_progress` (not `completed` or `cancelled`).
- User must have `attendance.record` permission for this session/group.

### Error Messages

| Cause | Message |
|---|---|
| Session ended | "Session ended — can't edit attendance now. Contact center admin" |
| Assistant lacks permission | "You don't have permission to record attendance for this group" |

### Permissions

- ✅ Teacher (own groups)
- ✅ Teacher Assistant (if permission ON)
- ❌ Substitute Teacher
- ❌ Student / Parent

### UI Hints

- Student list with names + small avatars + status icons (✓ green, ✗ red, gray for not_marked).
- Tap → quick toast "Recorded ✓".
- "End Attendance" button at top (see AT-08).

---

## AT-07 — Real-time attendance view during session 🔴

**As a** Teacher / Teacher Assistant
**I want** to see the attendees list update live as I show the QR
**So that** I know how many are tardy and can intervene.

### Acceptance Criteria

- **AC-1** — `Given` session is `in_progress`, `Then` the screen displays:
  - Counter `present / total` (e.g., 12/20).
  - Attendee list ordered by check-in time (newest first).
  - Unmarked list below.
- **AC-2** — `Given` a new student scans or is recorded manually, `Then` the list updates within 1 second (WebSocket / SSE).
- **AC-3** — `Given` the teacher sorts/filters (e.g., "absences only"), `Then` real-time updates respect the filter.

### Permissions

- ✅ Teacher / Assistant (for their session)
- ✅ Center Owner / Admin (any session in center)

### UI Hints

- "Live" badge to confirm connection.
- Subtle slide-in animation for new entries.

### Notes

- If WebSocket disconnects, fall back to polling every 5s.

---

## AT-08 — Auto-Mark Absent after Grace Period 🔴

**As a** System
**I want** to auto-mark students who didn't check in as Absent after the grace period
**So that** absence records are complete without manual teacher effort.

### Acceptance Criteria

- **AC-1** — `Given` Session is `in_progress`, `When` `start_time + absence_grace_minutes` passes, `Then` a background job scans all enrolled students (`Enrollment.status='active'`).
- **AC-2** — `Given` a student has no `Attendance` record for the session, `Then` auto-create:
  - `status = 'absent'`
  - `attendance_mode = 'manual'` (no auto mode value)
  - `recorded_by = NULL` or special `system_user_id`
- **AC-3** — `Given` student is auto-marked Absent, `Then` an absence notification is sent to parent (see AT-13).
- **AC-4** — `Given` Teacher pressed "End Attendance" before grace period, `Then` the same logic runs immediately.
- **AC-5** — `Given` session has ended (past `end_time`), `Then` Session.status changes to `completed`, no further auto edits.

### Validation Rules

- Background job runs every minute.
- Skip students with `Enrollment.status != 'active'`.

### Permissions

- 🤖 System only

### Notes

- Runs even if teacher closed the page.
- Idempotency keys prevent duplicate marking.

---

# 🅲 Viewing & History

## AT-09 — Student views own attendance history 🔴

**As a** Student
**I want** to see my full attendance history over time
**So that** I track my consistency and see attendance % per group.

### Acceptance Criteria

- **AC-1** — `Given` I'm on `My Attendance`, `Then` I see all sessions I'm enrolled in, sorted newest first.
- **AC-2** — Each row contains:
  - Session date + day of week
  - Group name + teacher
  - Status badge (Present ✓ / Absent ✗)
  - Mode (QR / Manual) — secondary info
- **AC-3** — `Given` I filter by single group, `Then` I see:
  - Attendance % (e.g., 87%).
  - Counts (e.g., 13/15).
- **AC-4** — `Given` I filter "Absences only", `Then` only absent records show.

### Permissions

- ✅ Student (own records only)

### UI Hints

- Tabs: "All Groups" / "Per Group".
- Calendar view (Phase 2).

### Notes

- Records older than 6 months after leaving a group are purged (see AT-21).

---

## AT-10 — Parent views child's attendance 🔴

**As a** Parent
**I want** to view my child's attendance history
**So that** I can monitor and intervene if needed.

### Acceptance Criteria

- **AC-1** — `Given` I'm a parent linked to a student, `Then` I see the same UI as AT-09 but for the linked child.
- **AC-2** — `Given` I have multiple children linked, `Then` a dropdown lets me pick which child.

### Permissions

- ✅ Parent (for linked children)

### UI Hints

- Same layout as AT-09 + indicator "Viewing {Child Name}'s record".

---

## AT-11 — Teacher views students' attendance 🔴

**As a** Teacher
**I want** to see attendance records for all my students
**So that** I can flag chronic absentees.

### Acceptance Criteria

- **AC-1** — `Given` I'm a teacher, `When` I open `My Students → [Name]`, `Then` an "Attendance" sub-tab appears.
- **AC-2** — Sub-tab shows:
  - Overall attendance % (across all my groups containing them).
  - Per-group breakdown if relevant.
  - Full list (same format as AT-09).
- **AC-3** — `Given` I sort by lowest attendance first, `Then` weak attendees appear on top.

### Permissions

- ✅ Teacher (only students in their groups)

### UI Hints

- Heatmap calendar (Phase 2).

---

## AT-12 — Attendance reports for Center Admin/Owner 🔴

**As a** Center Owner / Admin
**I want** center-wide attendance reports
**So that** I can monitor operational performance.

### Acceptance Criteria

- **AC-1** — `Given` I'm Center Owner/Admin, `When` I open `Reports → Attendance`, `Then` I see:
  - Center-wide attendance rate (this week / month / custom range).
  - Top/bottom groups by attendance rate.
  - Top/bottom teachers by attendance rate.
  - Top 10 most-absent students.
- **AC-2** — `Given` I click a group, `Then` group details open (deeper version of AT-11).

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (if permission granted)

### UI Hints

- Charts: bar + line.
- Export → PDF/Excel button (Phase 2 — see AT-23).

---

# 🅳 Notifications

## AT-13 — Instant absence notification to parent 🔴

**As a** Parent
**I want** to receive an instant notification when my child is marked absent
**So that** I can act quickly if there's an issue.

### Acceptance Criteria

- **AC-1** — `Given` `Attendance.status='absent'` is created (auto or manual), `Then` a notification is sent within 60 seconds.
- **AC-2** — Channels:
  - **In-App Notification** (always)
  - **Email** (if parent enabled email)
- **AC-3** — Body: "Your child {student name} was marked absent for {group name} session on {date} at {time}."
- **AC-4** — Includes CTA "Call Teacher" → opens dialer (mobile) or shows teacher's phone.
- **AC-5** — `Given` parent has `notifications.mode='critical_only'`, `Then` absence notification is treated as critical and delivered.

### Permissions

- ✅ Parent (for their child)
- ✅ Student (for self — duplicate)

### Notes

- Teacher does **not** receive an alert per absence (to reduce noise) — only accumulation alerts (see AT-14).
- Stored in `Notification` table (see Notification entity).

---

## AT-14 — Absence accumulation alert 🔴

**As a** Parent / Teacher / Center Admin
**I want** to be alerted when a student exceeds the absence threshold
**So that** we can intervene before situation worsens.

### Acceptance Criteria

- **AC-1** — `Given` a new absence is recorded, `When` the student's absences in this group within last 30 days >= `absence_alert_threshold`, `Then` an accumulation alert is sent.
- **AC-2** — Recipients:
  - Parent
  - Teacher of the group
  - Center Admin / Owner
- **AC-3** — Body: "⚠️ {Student name} has reached {N} absences in group {group name} over the last 30 days."
- **AC-4** — Alert is sent **once** when threshold is crossed — not for every absence after that. If student returns to normal range, then crosses again → new alert.
- **AC-5** — Alert does NOT auto-suspend the student (decision: notification only).

### Permissions

- 🤖 System

### Notes

- Logic: count `Attendance.status='absent'` over last 30 days per `(student, group)` pair.
- Notification category = `attendance_alert`.

---

# 🅴 Editing & Correction

## AT-15 — Edit attendance after session ends 🔴

**As a** Center Owner / Admin
**I want** to edit attendance records after sessions end if errors occurred
**So that** records remain accurate.

### Acceptance Criteria

- **AC-1** — `Given` I'm Center Owner/Admin (with permission), `When` I open `Session → Attendance Log`, `Then` each student row has an "Edit" button.
- **AC-2** — `Given` I click Edit, `Then` a dialog opens with:
  - Current status
  - New status (`Present` / `Absent`)
  - Reason field (required — e.g., "Student arrived 5min late and was with teacher")
- **AC-3** — `Given` I save, `Then`:
  - `Attendance` record is updated.
  - An entry is created in `Activity_Log` (action: `attendance.modified`):
    - `old_data` = pre-edit Attendance
    - `new_data` = post-edit Attendance
    - `reason` = entered text
    - `user_id` = editor
- **AC-4** — `Given` edit changed Absent → Present, `Then` a correction notification is sent to parent: "Your child's absence in session {name} was corrected to Present based on {reason}."

### Validation Rules

| Field | Rule |
|---|---|
| Reason | Non-empty, length >= 10 chars |
| New status | Must differ from old status |

### Error Messages

| Cause | Message |
|---|---|
| Reason too short/empty | "Reason must be at least 10 characters to document the change" |
| Status unchanged | "Choose a status different from the current one" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (with permission)
- ❌ Teacher / Assistant / Everyone else

### UI Hints

- Dialog with warning icon: "Edits are tracked in Activity Log".
- Log appears under the record: "Last edited: {user} on {date} — Reason: {...}".

### Notes

- No timeout — Center Admin can edit any historical record.
- Audit Log retention per Activity_Log entity policy.

---

## AT-16 — Block teacher edits after session ends 🔴

**As a** Platform
**I want** to prevent teachers from editing attendance after a session ends
**So that** undocumented changes/tampering are prevented.

### Acceptance Criteria

- **AC-1** — `Given` Session.status = `completed`, `When` the teacher opens the attendance screen, `Then` all edit controls are disabled.
- **AC-2** — `Given` teacher attempts via API, `Then` Backend rejects with 403.
- **AC-3** — `Given` teacher needs to edit, `Then` a CTA appears: "Contact center admin to fix the record".

### Error Messages

| Cause | Message |
|---|---|
| Teacher edit attempt post-session | "Session ended — edits are handled by center admin only" |

### Permissions

- ❌ Teacher (after `session.completed`)
- ❌ Teacher Assistant
- ✅ Center Owner / Admin

### Notes

- Same rule applies to substitute teachers without exception.

---

# 🅵 Edge Cases

## AT-17 — Reject QR scan for cancelled session 🔴

**As a** Platform
**I want** to reject any scan attempt for a cancelled session with a clear message
**So that** students understand the situation immediately.

### Acceptance Criteria

- **AC-1** — `Given` `Session.status = 'cancelled'`, `When` teacher opens session page, `Then` "Start Session" button is hidden (see AT-04).
- **AC-2** — If a stale valid QR token still exists, `When` student attempts scan, `Then` Backend rejects with "This session is cancelled".
- **AC-3** — Cancellation notification (Phase 6) explicitly states: "Don't come to the center."

### Permissions

- 🤖 System

---

## AT-18 — Reject QR scan for non-enrolled session 🔴

**As a** Platform
**I want** to ensure students only scan QRs for groups they're in
**So that** we prevent fraud.

### Acceptance Criteria

- **AC-1** — `Given` student scans QR for a session whose group they are **not enrolled in**, `When` request hits Backend, `Then` reject with "This QR isn't for your group".
- **AC-2** — `Given` student is enrolled but `Enrollment.status != 'active'` (left or removed), `Then` same rejection.

### Error Messages

| Cause | Message |
|---|---|
| Not enrolled | "This QR is not for any of your groups" |
| Inactive enrollment | "Your enrollment in this group is paused — contact center admin" |

---

## AT-19 — Reject QR scan for unpaid student 🔴

**As a** Platform
**I want** to reject scans from students whose payment is overdue past grace period
**So that** payment is incentivized and fairness is preserved.

### Acceptance Criteria

- **AC-1** — `Given` student has an active invoice, `When` they scan, `Then` system checks invoice status:
  - `paid` → allow
  - `pending` and `due_date` not reached → allow
  - `overdue` and within `late_payment_grace_days` → allow + UI warning "Your invoice is overdue, pay before {date}"
  - `overdue` past grace → reject
- **AC-2** — If rejection is for payment, message must be clear and friendly.

### Error Messages

| Cause | Message |
|---|---|
| Overdue + grace expired | "Your subscription is paused due to late payment. Contact center admin to resolve" |

### Notes

- `late_payment_grace_days` from `CenterPolicy`.
- Same rule applies to content access — see Workflow 7.

---

## AT-20 — Block substitute teacher from recording 🔴

**As a** Platform
**I want** to prevent substitute teachers from recording attendance
**So that** records are made by accountable parties only.

### Acceptance Criteria

- **AC-1** — `Given` Session.actual_teacher_id != Session.original_teacher_id (substitute present), `When` substitute opens attendance, `Then` screen shows "You're not authorized to record attendance for this session. Contact center admin".
- **AC-2** — `Given` substitute attempts via API, `Then` rejected with 403.
- **AC-3** — In this case, `Center Admin` is the only one who can record (manually, since no QR is shown).
- **AC-4** — If no Center Admin is around, the center uses an in-center tablet/desktop login.

### Permissions

- ❌ Substitute Teacher
- ✅ Center Owner / Admin

### Error Messages

| Cause | Message |
|---|---|
| Substitute attempts | "You're a substitute teacher — attendance for this session is recorded by center admin only" |

### Notes

- Without a Center Admin, the center loses auto-QR for that session — intentional trade-off to prevent fraud.

---

## AT-21 — Purge left-student records after 6 months 🔴

**As a** Platform
**I want** to delete attendance records 6 months after a student leaves a group
**So that** we balance retention with data minimization.

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.status = 'left'` or `'removed'`, `When` 180 days pass after `Enrollment.left_at`, `Then` a background job purges all `Attendance` records for that student in that group.
- **AC-2** — `Given` records were purged, `Then` `Activity_Log` entry created (action: `attendance.purged`):
  - `entity_type = 'enrollment'`
  - `entity_id = enrollment_id`
  - `metadata = { records_count, student_id, group_id }`
  - **No** actual data preserved.
- **AC-3** — `Given` student's records purged, `Then` "My Attendance" page for that group shows empty with note: "Records older than 6 months have been archived".
- **AC-4** — Aggregate reports (e.g., historical center-wide attendance) are affected — purged records are not counted.

### Permissions

- 🤖 System

### Notes

- Purges happen in nightly batches.
- If student rejoins the group within 180 days, purge is cancelled and records are retained.

---

## AT-22 — Reject expired QR token 🔴

**As a** Platform
**I want** to reject old QR tokens to prevent screenshot sharing
**So that** scans only happen inside the center.

### Acceptance Criteria

- **AC-1** — Each `SessionQRToken` has `expires_at = generated_at + 30s`.
- **AC-2** — `Given` student scans an expired token, `Then` Backend rejects with "QR expired".
- **AC-3** — Frontend prompts re-scan from camera.
- **AC-4** — Old tokens cannot be used even if session is still `in_progress`.

### Error Messages

| Cause | Message |
|---|---|
| Token expired | "QR expired — scan the new code" |
| Token invalid (not in DB) | "Invalid QR" |

### Notes

- Tokens generated in Backend with cryptographic randomness (avoid UUID v4).

---

# 🅖 Phase 2

## AT-23 — Export attendance report (PDF/Excel) 🟡 Phase 2

**As a** Center Admin
**I want** to export attendance reports as PDF/Excel
**So that** I can share with parents or archive.

### Acceptance Criteria

- **AC-1** — "Export" button on attendance reports page.
- **AC-2** — Format options: PDF / Excel / CSV.
- **AC-3** — Scope options: single group / all groups / per teacher / per grade.
- **AC-4** — Period: this week / this month / custom range.

### Permissions

- ✅ Center Owner / Admin
- ✅ Teacher (own groups only)

### Notes

- Background job + email user when ready.

---

## 🔗 Dependencies & References

- `@docs/PERMISSIONS-MATRIX.md` — Section 📅 Sessions & Attendance
- `@docs/WORKFLOWS.md` — Workflow 4 (QR Attendance)
- `@docs/DATA-MODEL.md` — Domain 4 (Sessions & Attendance)
- `@docs/USER-STORIES.md` — Epic 5 (overview)
- Notification entity (see `@docs/en/notification.md` later)
- Activity_Log entity (see `@docs/en/activity-log.md` later)

---

## 📌 MVP Scope Summary

| Category | # Stories | Priority |
|---|:-:|---|
| Setup & Configuration | 3 | 🔴 |
| Recording (Live) | 5 | 🔴 |
| Viewing | 4 | 🔴 |
| Notifications | 2 | 🔴 |
| Editing | 2 | 🔴 |
| Edge Cases | 6 | 🔴 |
| Phase 2 | 1 | 🟡 |
| **Total** | **23** | — |

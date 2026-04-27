# 📚 User Stories — Entity: Assignment

> **Language**: English
> **Arabic version**: [`@docs/ar/assignment.md`](../ar/assignment.md)
> **Last updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Assignment** entity is a task/homework issued by a teacher to a specific group. The student uploads their solution (image/PDF) on the platform before the due_date, and the teacher reviews and assigns a grade.

Each Assignment:
- Belongs to **exactly one Group** and **one Teacher**.
- Carries: `Assignment_ID`, `name`, `start_date`, `due_date`, `description`, `total_grade`, `attachments`.

Each Submission:
- Belongs to **one Student** and **one Assignment**.
- Carries: student files + teacher grade + status.

---

## ⚠️ Modification to Phase 9

Original Phase 9 decision: "Quiz + Exam only, no separate Homework". The new decision **extends Phase 9** by adding **Assignment** as a third type (a digital-submission task).

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Type** | On-platform submission (image/PDF) |
| **File types** | JPG / PNG / PDF only |
| **Max submission** | 5 files × 5MB = 25MB |
| **Late Submission** | Hard Cutoff (grade = 0 if missed) |
| **Resubmission** | Allowed before teacher grades |
| **Grading** | Simple grade (X/Y) |
| **Feedback** | Grade only (no text feedback) |
| **Who can create** | Teacher + Assistant (Custom permission) |
| **Submission visibility** | Private (Student + Teacher only). Parent sees grade only |
| **Teacher attachments** | Description + up to 3 attachments |
| **Publish notification** | Student only |
| **Reminder** | 24h before due_date (for non-submitters) |
| **Missed alert** | To parent |
| **Grade notification** | Student + Parent |
| **Edit/Delete after publish** | Allowed with rules |
| **Retention** | 6 months after student leaves group |

---

## 🗂️ Story Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | AS-01 | Customize Assignment-create permission for Assistant | 🔴 MVP |
| 2 | AS-02 | Teacher creates new Assignment | 🔴 MVP |
| 3 | AS-03 | Teacher adds Description + Attachments | 🔴 MVP |
| 4 | AS-04 | Notify students on Assignment publish | 🔴 MVP |
| 5 | AS-05 | Student views new Assignment | 🔴 MVP |
| 6 | AS-06 | Student uploads Submission | 🔴 MVP |
| 7 | AS-07 | Validate uploaded files | 🔴 MVP |
| 8 | AS-08 | Resubmission before grading | 🔴 MVP |
| 9 | AS-09 | Hard Cutoff at due_date | 🔴 MVP |
| 10 | AS-10 | Reminder 24h before due_date | 🔴 MVP |
| 11 | AS-11 | Missed alert to parent | 🔴 MVP |
| 12 | AS-12 | Teacher views submissions list | 🔴 MVP |
| 13 | AS-13 | Teacher opens & previews student submission | 🔴 MVP |
| 14 | AS-14 | Teacher enters grade and publishes | 🔴 MVP |
| 15 | AS-15 | Notify on grade publish | 🔴 MVP |
| 16 | AS-16 | Student views own assignments | 🔴 MVP |
| 17 | AS-17 | Parent views child's grades | 🔴 MVP |
| 18 | AS-18 | Teacher edits Assignment before any submission | 🔴 MVP |
| 19 | AS-19 | Teacher extends due_date after first submission | 🔴 MVP |
| 20 | AS-20 | Teacher deletes Assignment (with confirmation) | 🔴 MVP |
| 21 | AS-21 | Block overdue student from submitting | 🔴 MVP |
| 22 | AS-22 | Block student edits after grading | 🔴 MVP |
| 23 | AS-23 | Block visitors / non-enrolled from viewing | 🔴 MVP |
| 24 | AS-24 | Purge left-student data after 6 months | 🔴 MVP |
| 25 | AS-25 | Center Assignment reports | 🟡 Phase 2 |

---

# 🅰️ Setup & Permissions

## AS-01 — Customize Assignment-create permission for Assistant 🔴

**As a** Teacher
**I want** to control whether my assistant can create and grade Assignments
**So that** I delegate based on trust.

### Acceptance Criteria

- **AC-1** — `Given` I'm a teacher who assigned a new assistant, `Then` `assignment.create` permission is **OFF by default** (unlike `attendance.record` which is ON).
- **AC-2** — `When` I enable "Create & Grade Assignments", `Then` the assistant can create assignments + open grading screen + enter grades.
- **AC-3** — If checkbox OFF and assistant tries, toast: "You don't have permission to create Assignments for this group".

### Permissions

- ✅ Teacher (own assistants only)

### Notes

- Logged in `Activity_Log` (action: `assistant.permission.changed`).
- Separate permissions: `assignment.create` and `assignment.grade` may be split (Phase 2).

---

# 🅱️ Creating & Publishing

## AS-02 — Teacher creates new Assignment 🔴

**As a** Teacher / Teacher Assistant (with permission)
**I want** to create a new Assignment for my group
**So that** I task students with on-platform submission work.

### Acceptance Criteria

- **AC-1** — `Given` I'm a teacher on `My Groups → [Group] → Assignments`, `When` I click "New Assignment", `Then` a dialog/screen appears with fields:
  - `name` (required)
  - `description` (optional)
  - `start_date` + `start_time` (required — when it becomes visible)
  - `due_date` + `due_time` (required)
  - `total_grade` (required — integer)
  - `attachments` (optional — up to 3 files)
- **AC-2** — `Given` all fields filled and I press "Publish", `Then`:
  - An `Assignment` record is created.
  - Status = `published` if `now() >= start_date`, else `scheduled`.
  - Publish notification is sent to all students in the group (see AS-04).
- **AC-3** — `Given` I press "Save Draft" instead, `Then` status = `draft` and no notification.
- **AC-4** — `Given` Assignment in `draft` or `scheduled`, `Then` teacher can freely edit any field.
- **AC-5** — `Given` `start_date` arrives, `When` background job runs, `Then` `Assignment.status` transitions from `scheduled` to `published` and notification is sent.

### Validation Rules

| Field | Rule |
|---|---|
| `name` | 3-100 chars, non-empty |
| `description` | Optional, 0-2000 chars |
| `start_date` | Must be >= now() (not in the past) |
| `due_date` | Must be > `start_date` by at least 30 minutes |
| `total_grade` | Integer between 1 and 1000 |
| `attachments` | Up to 3 files (PDF/JPG/PNG), 5MB each |

### Error Messages

| Cause | Message |
|---|---|
| Empty/short name | "Assignment name must be 3-100 characters" |
| start_date in past | "Start date must be in the future" |
| due_date <= start_date | "Due date must be after start date" |
| due_date < start_date + 30min | "Due date too close — leave students enough time" |
| total_grade out of range | "Total grade must be 1-1000" |
| Attachment > 5MB | "Each file must be ≤ 5MB. File '{name}' is {X}MB" |
| > 3 attachments | "Maximum 3 attachments allowed" |
| Unsupported file type | "Supported types: PDF / JPG / PNG only" |

### Permissions

- ✅ Teacher (own groups)
- ✅ Teacher Assistant (if `assignment.create` ON)
- ❌ Everyone else

### UI Hints

- "New Assignment" button at top of `Assignments` page.
- Attachment preview before upload (image thumbnails, PDF icon).
- Two buttons: "Publish" (primary) and "Save Draft" (secondary).

### Notes

- Logged in `Activity_Log` (action: `assignment.created`).

---

## AS-03 — Teacher adds Description + Attachments 🔴

**As a** Teacher
**I want** to add a description and attachments (template, questions, instructions) to the Assignment
**So that** students understand the task precisely.

### Acceptance Criteria

- **AC-1** — `Given` I'm in the Assignment dialog, `Then` a Description Editor (basic Rich Text: bold + bullet + link) appears.
- **AC-2** — `Given` I press "Add Attachment", `Then` a file picker restricted to PDF/JPG/PNG opens.
- **AC-3** — Each attachment shows:
  - Thumbnail / icon
  - File name
  - Size
  - Remove button (X)
- **AC-4** — Attempt to upload a 4th attachment is rejected with appropriate message.

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Description editor placeholder: "Write instructions for students here…".
- Drag & drop area + "Choose file" button.

---

## AS-04 — Notify students on Assignment publish 🔴

**As a** System
**I want** to notify all enrolled students when an Assignment is published
**So that** they're aware immediately.

### Acceptance Criteria

- **AC-1** — `Given` `Assignment.status` becomes `published` (immediately or via scheduled job), `Then` send notification to every student in the group with `Enrollment.status='active'`.
- **AC-2** — Body: "📚 New Assignment in {group}: {name}. Due {due_date} at {due_time}."
- **AC-3** — Channels: In-App + Email (per student's `notifications.mode`).
- **AC-4** — **No notification to parent** at publish time (parent only gets the grade — see AS-15).
- **AC-5** — CTA "Open Assignment" links directly to the assignment page.

### Permissions

- 🤖 System

### Notes

- Logged in `Notification` table (category: `assignment_published`).

---

## AS-05 — Student views new Assignment 🔴

**As a** Student
**I want** to see new Assignments in my dashboard
**So that** I don't forget or miss them.

### Acceptance Criteria

- **AC-1** — `Given` I'm a student on `Dashboard`, `Then` an "Active Assignments" card appears with:
  - Assignments where `status = 'published'` and not yet submitted.
  - Sorted by closest due_date first.
  - Each card shows: name + group + due_date + countdown ("3 days left").
- **AC-2** — `Given` I tap an Assignment, `Then` a details page opens with:
  - Description
  - Attachments (download/view)
  - Total grade
  - Button "Submit" or "Edit Submission" (if uploaded but not graded yet)
- **AC-3** — Filters: All / Active / Submitted / Graded / Missed.

### Permissions

- ✅ Student (only enrolled groups)

### UI Hints

- Color coding: green for 3+ days away, orange for ≤24h, red for ≤6h.
- Calendar view (Phase 2).

---

# 🅲 Submission

## AS-06 — Student uploads Submission 🔴

**As a** Student
**I want** to upload my solution (image/PDF) for the Assignment on the platform
**So that** the teacher can grade it.

### Acceptance Criteria

- **AC-1** — `Given` I'm on the Assignment page, `When` I press "Submit", `Then` a file picker opens.
- **AC-2** — `Given` I select files and confirm upload, `Then`:
  - Files upload to storage.
  - A `Submission` record is created:
    - `student_id` = me
    - `assignment_id` = the Assignment
    - `files` = uploaded files
    - `status` = `submitted`
    - `submitted_at` = `now()`
  - Toast: "Submission uploaded ✓".
- **AC-3** — `Given` I submitted before, `When` I submit again, `Then` the submission is updated (see AS-08).
- **AC-4** — Progress bar shows upload percentage per file.

### Validation Rules

| Field | Rule |
|---|---|
| File type | PDF / JPG / PNG only |
| File size | <= 5MB per file |
| Files count | 1-5 files |
| due_date | `now() <= due_date` (see AS-09) |
| Subscription | Student must be paid (see AS-21) |

### Error Messages

| Cause | Message |
|---|---|
| Unsupported type | "Unsupported file type. Upload PDF, JPG, or PNG" |
| File > 5MB | "File '{name}' is {X}MB. Max 5MB" |
| > 5 files | "Maximum 5 files allowed" |
| due_date passed | "Submission deadline has passed — no further submissions" |
| Overdue invoice | "Your subscription is paused for late payment. Pay to submit assignments" |

### Permissions

- ✅ Student (for their enrolled groups)

### UI Hints

- Large drag & drop area + "Choose files" button.
- Image previews before submission.
- "Confirm Upload" (primary) + "Cancel".

### Notes

- Files stored at: `assignments/{assignment_id}/submissions/{submission_id}/{filename}`.
- If upload fails midway, submission is not persisted (atomic).

---

## AS-07 — Validate uploaded files 🔴

**As a** Platform
**I want** to reject files violating constraints
**So that** we prevent abuse and conserve storage.

### Acceptance Criteria

- **AC-1** — Client-side validation before upload (file size + type) — fast feedback.
- **AC-2** — Server-side validation on upload (real mime-type check, not just extension) — security.
- **AC-3** — `Given` a file contains malware (if scanner enabled), `Then` upload is rejected.
- **AC-4** — `Given` center storage exceeded its quota, `Then` upload rejected with "Center cannot host new files. Contact center admin".

### Permissions

- 🤖 System

### Notes

- File scanning may be Phase 2 (not MVP).
- Mime-type check is mandatory in MVP for basic security.

---

## AS-08 — Resubmission before grading 🔴

**As a** Student
**I want** to edit/replace my submission before the teacher grades it
**So that** I can improve my solution if I find a mistake.

### Acceptance Criteria

- **AC-1** — `Given` `Submission.status = 'submitted'` and `graded_at IS NULL`, `Then` the student can:
  - Add new files (as long as total <= 5).
  - Delete old files.
  - Replace a file with another.
- **AC-2** — `Given` teacher graded (`graded_at IS NOT NULL`), `Then` submission is locked:
  - Student cannot edit.
  - "Edit Submission" button hidden.
  - UI shows "Your submission has been graded" + the grade.
- **AC-3** — `Given` student edited, `Then` `last_modified_at` is updated; no second submission record.

### Permissions

- ✅ Student (for own submission, before grading)

### Error Messages

| Cause | Message |
|---|---|
| Edit attempt after grading | "Your submission has already been graded. Cannot edit" |

---

## AS-09 — Hard Cutoff at due_date 🔴

**As a** Platform
**I want** to permanently close submission at due_date
**So that** fairness is preserved between students.

### Acceptance Criteria

- **AC-1** — `Given` `now() >= Assignment.due_date`, `Then` all upload/edit attempts are rejected.
- **AC-2** — `Given` student submitted before due_date, `Then` submission stays valid for grading.
- **AC-3** — `Given` student didn't submit before due_date, `Then` a `Submission` record is created with:
  - `status = 'missed'`
  - `student_grade = 0`
  - `files = []`
- **AC-4** — Background job runs every minute to close expired assignments.
- **AC-5** — Missed alert sent to parent (see AS-11).

### Permissions

- 🤖 System

### Notes

- If student opens the Assignment after due_date, they see "Submission deadline passed" + grade 0.

---

## AS-10 — Reminder 24h before due_date 🔴

**As a** System
**I want** to remind non-submitters 24h before due_date
**So that** we reduce missed submissions.

### Acceptance Criteria

- **AC-1** — `Given` `Assignment.due_date - now() = 24h` (±10min margin), `Then` send a notification to each student in the group who:
  - Has `Submission.status != 'submitted'` (didn't submit)
  - Or no submission record at all
- **AC-2** — Body: "⏰ Reminder: Assignment {name} in {group} is not yet submitted. Due {due_date} ({remaining}h left)."
- **AC-3** — Reminder is sent **once only** per student (no duplicates).

### Permissions

- 🤖 System

---

## AS-11 — Missed alert to parent 🔴

**As a** Parent
**I want** to know if my child missed an Assignment
**So that** I can intervene.

### Acceptance Criteria

- **AC-1** — `Given` Assignment closed (due_date passed) and student has `Submission.status = 'missed'`, `Then` notify parent within 60 seconds.
- **AC-2** — Body: "⚠️ Your child {name} missed Assignment {assignment_name} in {group}. Recorded grade: 0/{total_grade}".
- **AC-3** — Channels: In-App + Email.
- **AC-4** — Treated as critical (delivered even if parent prefers `critical_only`).

### Permissions

- 🤖 System (Recipient: Parent)

### Notes

- Student does NOT receive a "missed" notification (no value after deadline passed).

---

# 🅳 Grading

## AS-12 — Teacher views submissions list 🔴

**As a** Teacher / Assistant (with permission)
**I want** to see the list of submissions per Assignment
**So that** I can grade quickly and track non-submitters.

### Acceptance Criteria

- **AC-1** — `Given` I'm on the Assignment page, `Then` a "Submissions" tab shows:
  - General counter: `{X} submitted / {Y} in group`.
  - List of all students with status:
    - `submitted` (not yet graded)
    - `graded` (with grade)
    - `missed` (didn't submit by due_date)
    - `not_yet` (still time)
- **AC-2** — Filters: All / Pending / Graded / Missed.
- **AC-3** — Sort by: submission time / name / grade.

### Permissions

- ✅ Teacher (own groups)
- ✅ Assistant (if `assignment.grade` ON)

### UI Hints

- "Grade Next" button to quickly navigate between submissions.

---

## AS-13 — Teacher opens & previews student submission 🔴

**As a** Teacher
**I want** to open a student's submission and preview the files
**So that** I can grade.

### Acceptance Criteria

- **AC-1** — `Given` I tap a `submitted` student, `Then` a page opens with:
  - Student details
  - Uploaded files (image preview / PDF viewer)
  - Submission timestamp
  - Grade input field (numeric)
  - "Publish Grade" button
- **AC-2** — `Given` submission is `graded`, `Then` grade is shown read-only (no edit in MVP).
- **AC-3** — Image viewer with zoom + rotate.
- **AC-4** — PDF viewer inline.

### Permissions

- ✅ Teacher / Assistant (with grading permission)

### UI Hints

- Large image viewer + side thumbnails for files.

---

## AS-14 — Teacher enters grade and publishes 🔴

**As a** Teacher
**I want** to enter the grade and publish it
**So that** student and parent are informed.

### Acceptance Criteria

- **AC-1** — `Given` I entered `student_grade` (between 0 and total_grade) and pressed "Publish Grade", `Then`:
  - `Submission.student_grade = number`
  - `Submission.graded_at = now()`
  - `Submission.graded_by = teacher/assistant_user_id`
  - `Submission.status = 'graded'`
- **AC-2** — Notification sent to student + parent (see AS-15).
- **AC-3** — Submission locked against student edits.

### Validation Rules

| Field | Rule |
|---|---|
| `student_grade` | Number >= 0 and <= total_grade |

### Error Messages

| Cause | Message |
|---|---|
| Negative grade | "Grade must be at least 0" |
| Grade > total_grade | "Grade must be at most {total_grade}" |
| Empty field | "Enter a grade before publishing" |

### Permissions

- ✅ Teacher (own groups)
- ✅ Assistant (if `assignment.grade` ON)

### UI Hints

- Confirmation dialog before publishing: "You're about to publish grade {X}/{Y} for {student}. Confirm?"

### Notes

- Logged in `Activity_Log` (action: `assignment.graded`).

---

## AS-15 — Notify on grade publish 🔴

**As a** Student / Parent
**I want** to receive notification when the grade is published
**So that** I know my performance quickly.

### Acceptance Criteria

- **AC-1** — `Given` grade published, `Then` notify within 60 seconds:
  - Student
  - Parent (if linked)
- **AC-2** — Student body: "✅ Assignment {name} graded. Your grade: {X}/{Y}".
- **AC-3** — Parent body: "📊 Assignment grade for your child {name}: {X}/{Y} in {group}".
- **AC-4** — Channels: In-App + Email.

### Permissions

- 🤖 System

### Notes

- Parent receives the **grade only** (not the uploaded files — see Visibility).

---

# 🅴 Viewing

## AS-16 — Student views own assignments 🔴

**As a** Student
**I want** to see all my assignments with status and grade
**So that** I track my progress.

### Acceptance Criteria

- **AC-1** — Assignments page with 4 tabs:
  - **Active** (`published` not yet submitted / `submitted`)
  - **Graded**
  - **Missed**
  - **All**
- **AC-2** — Each assignment displays:
  - Name + group
  - due_date / submitted_at / graded_at
  - Grade (if graded)
  - Status badge
- **AC-3** — `Given` I tap a graded assignment, `Then` show grade + my uploaded files (no text feedback since none exists).

### Permissions

- ✅ Student

---

## AS-17 — Parent views child's grades 🔴

**As a** Parent
**I want** to see my child's Assignment grades
**So that** I can monitor performance.

### Acceptance Criteria

- **AC-1** — Page: Parent → "Child Reports → Assignments".
- **AC-2** — Each assignment shows:
  - Name + group
  - due_date
  - Status (submitted / graded / missed)
  - Grade if graded
- **AC-3** — **Parent CANNOT open the child's uploaded files** (privacy decision).
- **AC-4** — Charts: child's average per group (Phase 2).

### Permissions

- ✅ Parent (linked children)

### Error Messages

| Cause | Message |
|---|---|
| Attempt to open file | "Assignment submissions are private to student and teacher only" |

---

# 🅵 Editing & Deletion

## AS-18 — Teacher edits Assignment before any submission 🔴

**As a** Teacher
**I want** to edit the Assignment before anyone submitted
**So that** I can fix any task errors.

### Acceptance Criteria

- **AC-1** — `Given` Assignment has zero submissions, `Then` teacher can edit any field (name/description/start/due/total_grade/attachments).
- **AC-2** — Edit happens in-place (not a new assignment).
- **AC-3** — If start_date changes, previously-sent notifications aren't unsent (teacher can manually post an announcement).

### Permissions

- ✅ Teacher / Assistant (with permission)

### UI Hints

- "Edit" button at top of Assignment page.

---

## AS-19 — Teacher extends due_date after first submission 🔴

**As a** Teacher
**I want** to extend due_date after first submission if circumstances arise
**So that** I provide flexibility.

### Acceptance Criteria

- **AC-1** — `Given` >= 1 submission exists, `Then` teacher **can ONLY** edit:
  - `due_date` (extend — not shorten)
- **AC-2** — All other fields (name/description/total_grade/attachments) are read-only.
- **AC-3** — `Given` teacher extended, `Then`:
  - Assignments with status `missed` and `submission_at = NULL` revert to `published`.
  - Notification sent: "Assignment {name} deadline extended. New due: {due_date}".

### Validation Rules

| Field | Rule |
|---|---|
| New due_date | Must be > current due_date |

### Error Messages

| Cause | Message |
|---|---|
| due_date earlier than current | "Cannot shorten the deadline after students started submitting" |
| Attempt to edit other field | "After first submission, you can only extend the deadline. Contact center admin for bigger changes" |

### Permissions

- ✅ Teacher / Assistant

---

## AS-20 — Teacher deletes Assignment (with confirmation) 🔴

**As a** Teacher
**I want** to delete an Assignment if I created it by mistake
**So that** students don't get confused.

### Acceptance Criteria

- **AC-1** — `Given` Assignment in `draft` or `scheduled`, `Then` deletion happens immediately.
- **AC-2** — `Given` Assignment is `published` with no submissions, `Then`:
  - Confirm prompt: "Delete Assignment {name}? Students who saw it will find it removed. Confirm?"
  - Notification to students: "Assignment {name} has been cancelled".
- **AC-3** — `Given` submissions exist (1+):
  - Strong confirm: "{N} submissions exist. Deleting will permanently erase data including submissions. Confirm by typing 'delete'."
  - Notification to submitters: "Assignment {name} cancelled. Your submission won't be counted".
- **AC-4** — Deletion is soft (not hard) in MVP — data remains in DB with `deleted_at` for 30 days for recovery.

### Permissions

- ✅ Teacher (own groups)
- ❌ Assistant (no delete permission)
- ✅ Center Owner / Admin (exceptional)

### Error Messages

| Cause | Message |
|---|---|
| Confirmation typo | "Type 'delete' exactly to confirm" |

### Notes

- Logged in `Activity_Log` (action: `assignment.deleted`).

---

# 🅖 Edge Cases

## AS-21 — Block overdue student from submitting 🔴

**As a** Platform
**I want** to reject submissions from students past payment grace period
**So that** payment is incentivized.

### Acceptance Criteria

- **AC-1** — Same logic as AT-19 (but for Assignment submission instead of QR scan).
- **AC-2** — If student is overdue + grace expired, the Assignment page shows the message + "Pay Now" button instead of "Submit".

### Error Messages

| Cause | Message |
|---|---|
| Overdue + grace expired | "Subscription paused for late payment. Pay to submit Assignments" |

### Notes

- If student pays after due_date, Assignment status remains `missed` (no change).

---

## AS-22 — Block student edits after grading 🔴

(Repeat from AS-08 — listed for completeness)

**As a** Platform
**I want** to prevent students from editing after grading
**So that** grading records remain trustworthy.

### Acceptance Criteria

- **AC-1** — `Given` `Submission.graded_at IS NOT NULL`, `Then` submission is locked from any student edits.
- **AC-2** — UI hides button, Backend rejects API call.

### Permissions

- ❌ Student (after grading)
- ✅ Center Owner / Admin (exceptional, with Audit Log)

---

## AS-23 — Block visitors / non-enrolled from viewing 🔴

**As a** Platform
**I want** to prevent non-enrolled users from viewing Assignments
**So that** content stays private to the group.

### Acceptance Criteria

- **AC-1** — `Given` Visitor (no account), `When` they hit Assignment URL, `Then` redirect to login.
- **AC-2** — `Given` Student not enrolled in the group, `Then` 404 (not 403 — don't reveal Assignment exists).
- **AC-3** — Public marketing assignments are NOT in MVP — all assignments are private to the group.

### Permissions

- ❌ Visitor / non-enrolled

---

## AS-24 — Purge left-student data after 6 months 🔴

**As a** Platform
**I want** to delete submission data 6 months after a student leaves a group
**So that** retention vs. data minimization is balanced (same logic as AT-21).

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.left_at` is 180+ days ago, `Then` background job purges:
  - All `Submission` records for the student in the group.
  - All uploaded files from storage.
- **AC-2** — `Activity_Log` entry without actual data.
- **AC-3** — If student rejoins within 180 days, purge cancelled.

### Permissions

- 🤖 System

---

# 🅷 Phase 2

## AS-25 — Center Assignment reports 🟡 Phase 2

**As a** Center Owner / Admin
**I want** to see reports on student performance in Assignments
**So that** I can monitor teachers and grades.

### Acceptance Criteria

- **AC-1** — Dashboard shows:
  - Active / completed Assignments per group.
  - Average grades per teacher / group / grade level.
  - Submission rate (% who submitted).
  - Top/bottom performing Assignments.

### Permissions

- ✅ Center Owner / Admin

---

## 🔗 Dependencies & References

- `@docs/PRD-EN.md` — Phase 9 (original)
- `@docs/DATA-MODEL.md` — Domain 6 (Assessments) — needs adding `Assignment` and `Submission` entities
- `@docs/PERMISSIONS-MATRIX.md` — Section 📝 Assessments (needs update for Assignment)
- Notification entity — details later
- Activity_Log entity — details later

---

## 📌 MVP Scope Summary

| Category | # Stories | Priority |
|---|:-:|---|
| Setup | 1 | 🔴 |
| Creating | 4 | 🔴 |
| Submission | 6 | 🔴 |
| Grading | 4 | 🔴 |
| Viewing | 2 | 🔴 |
| Editing/Delete | 3 | 🔴 |
| Edge Cases | 4 | 🔴 |
| Phase 2 | 1 | 🟡 |
| **Total** | **25** | — |

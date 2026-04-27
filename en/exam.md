# 📝 User Stories — Entity: Exam

> **Language**: English
> **Arabic Version**: [`@docs/ar/exam.md`](../ar/exam.md)
> **Last Updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Exam** entity = an auto-graded online exam generated from a question bank. Model used:

- **Exam (Template)**: Created once by the teacher; contains exam settings + bank filters.
- **ExamAttempt (Per Student)**: Each student's individual attempt; contains the questions assigned to them + their answers + their score.

Each Exam:

- Belongs to **one Group**, **one Teacher**, and **one Center**.
- Uses **one Question Bank** from the same Center.
- Carries: `Exam_ID, name, total_grade, opens_at, closes_at, duration_minutes, num_questions, bank_filters, feedback_timing, feedback_mode, shuffle_questions, shuffle_choices`.

Each ExamAttempt:

- Belongs to **one Student** + **one Exam**.
- Carries: `Attempt_ID, student_id, exam_id, questions_snapshot, answers, score, started_at, submitted_at, status`.

---

## 📋 Governing Decisions (Reference)

| Item                          | Decision                                              |
| ----------------------------- | ----------------------------------------------------- |
| **Model**                     | Template + Attempt                                    |
| **Question generation**       | Lazy — when the student clicks "Start"                |
| **Delivery Mode**             | Online only (no Paper)                                |
| **Question types**            | MCQ + True/False only                                 |
| **Grading**                   | 100% Automatic                                        |
| **Number of attempts**        | Single attempt only                                   |
| **Anti-Cheating**             | Timer + Random shuffle (no Lockdown Mode)             |
| **When student sees answers** | Teacher chooses (`feedback_timing` + `feedback_mode`) |
| **Auto-Save**                 | Every answer + server-side timer                      |
| **Hard Cutoff**               | Auto-submit + unanswered questions = wrong            |
| **Who creates**               | Teacher + Assistant (Custom permission)               |
| **Missed (didn't enter)**     | Score = 0 + parent notification                       |
| **Reminders**                 | One notification when the exam opens                  |
| **Retention**                 | 6 months after the student leaves the group           |

---

## 🗂️ Stories Index

| #   | ID    | Title                                                  | Priority   |
| --- | ----- | ------------------------------------------------------ | ---------- |
| 1   | EX-01 | Granting Exam-creation permission to the Assistant     | 🔴 MVP     |
| 2   | EX-02 | Teacher creates a new Exam (template)                  | 🔴 MVP     |
| 3   | EX-03 | Teacher links Exam to a question bank + filters        | 🔴 MVP     |
| 4   | EX-04 | Save Exam as draft                                     | 🔴 MVP     |
| 5   | EX-05 | Publish Exam                                           | 🔴 MVP     |
| 6   | EX-06 | Notify students when the exam opens                    | 🔴 MVP     |
| 7   | EX-07 | Student sees available Exam and starts it              | 🔴 MVP     |
| 8   | EX-08 | Lazy generation of questions                           | 🔴 MVP     |
| 9   | EX-09 | Random shuffle of questions and choices                | 🔴 MVP     |
| 10  | EX-10 | Timer during the exam                                  | 🔴 MVP     |
| 11  | EX-11 | Auto-Save for every answer                             | 🔴 MVP     |
| 12  | EX-12 | Student clicks Submit                                  | 🔴 MVP     |
| 13  | EX-13 | Hard Cutoff + Auto-Submit                              | 🔴 MVP     |
| 14  | EX-14 | Automatic Auto-Grading                                 | 🔴 MVP     |
| 15  | EX-15 | Feedback Timing (when results appear)                  | 🔴 MVP     |
| 16  | EX-16 | Feedback Mode (level of result detail)                 | 🔴 MVP     |
| 17  | EX-17 | Record Missed for those who didn't enter               | 🔴 MVP     |
| 18  | EX-18 | Student sees their result                              | 🔴 MVP     |
| 19  | EX-19 | Parent sees their child's score                        | 🔴 MVP     |
| 20  | EX-20 | Teacher sees results of all students                   | 🔴 MVP     |
| 21  | EX-21 | Exam analytics for the teacher                         | 🟡 Phase 2 |
| 22  | EX-22 | Teacher edits Exam before first attempt                | 🔴 MVP     |
| 23  | EX-23 | Teacher extends `closes_at` after first student starts | 🔴 MVP     |
| 24  | EX-24 | Teacher deletes Exam (with confirmation)               | 🔴 MVP     |
| 25  | EX-25 | Resume after internet disconnection                    | 🔴 MVP     |
| 26  | EX-26 | Block overdue student from entering                    | 🔴 MVP     |
| 27  | EX-27 | Block Visitor / non-enrolled                           | 🔴 MVP     |
| 28  | EX-28 | Delete withdrawn student data after 6 months           | 🔴 MVP     |

---

# 🅰️ Setup & Permissions

## EX-01 — Granting Exam-creation permission to the Assistant 🔴

**As a** Teacher
**I want** to control whether my Assistant can create Exams
**So that** I define how much I trust them.

### Acceptance Criteria

- **AC-1** — `Given` I am a teacher who appointed a new assistant, `Then` the `exam.create` permission is **OFF by default**.
- **AC-2** — `When` I toggle the "Create Exams" checkbox, `Then` the assistant can create Exams for my groups.
- **AC-3** — Grading is automatic, so there is no separate grading permission.

### Permissions

- ✅ Teacher (for their own assistants)

### Notes

- The change is logged in `Activity_Log`.

---

# 🅱️ Creating Exam

## EX-02 — Teacher creates a new Exam (template) 🔴

**As a** Teacher / Assistant (with permission)
**I want** to create a new Exam for my group
**So that** I can assess students' understanding.

### Acceptance Criteria

- **AC-1** — `Given` I'm in `My Groups → [Group] → Exams`, `When` I click "New Exam", `Then` a dialog opens with the fields:
  - `name` (required)
  - `description` (optional)
  - `opens_at` + `closes_at` (required)
  - `duration_minutes` (required — exam duration per student)
  - `total_grade` (required)
  - `num_questions` (required — number of questions to generate per student)
  - Question Bank reference (see EX-03)
  - `shuffle_questions` (boolean — default true)
  - `shuffle_choices` (boolean — default true)
  - `feedback_timing`: `immediate` / `after_close` (default `after_close`)
  - `feedback_mode`: `full` / `score_only` / `wrong_only` (default `score_only`)
- **AC-2** — `Given` I filled all the data, `Then` I can:
  - "Save as draft" → status = `draft`.
  - "Publish" → status = `scheduled` if `now() < opens_at`, or `active` if `now() >= opens_at`.

### Validation Rules

| Field              | Rule                                                                       |
| ------------------ | -------------------------------------------------------------------------- |
| `name`             | 3–100 chars                                                                |
| `opens_at`         | >= now()                                                                   |
| `closes_at`        | > opens_at + duration_minutes (i.e., enough time for at least one student) |
| `duration_minutes` | 5–180 minutes                                                              |
| `total_grade`      | 1–1000                                                                     |
| `num_questions`    | 1–100                                                                      |
| Question Bank size | Number of questions in the bank (after filters) >= num_questions           |

### Error Messages

| Reason                              | Message                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------ |
| Short name                          | "Exam name must be 3–100 characters"                                                       |
| `opens_at` in the past              | "Open time must be in the future"                                                          |
| `closes_at` too close to `opens_at` | "Close time must be after open by at least the exam duration ({duration_minutes} minutes)" |
| Duration too long                   | "Exam duration must be 5–180 minutes"                                                      |
| Bank has fewer questions            | "Selected bank has {X} questions (after filters). At least {num_questions} required"       |

### Permissions

- ✅ Teacher / Assistant (with permission)

### UI Hints

- Stepper UI: (1) Basic settings → (2) Bank linking + filters → (3) Review → (4) Publish.
- Preview: "The Exam will generate {num_questions} random questions per student from {bank_size} available questions after filters".

### Notes

- Logged in `Activity_Log` (action: `exam.created`).

---

## EX-03 — Teacher links Exam to a question bank + filters 🔴

**As a** Teacher
**I want** to choose a question bank and apply filters (difficulty/tags)
**So that** the exam is generated from specific questions.

### Acceptance Criteria

- **AC-1** — `Given` I'm in the "Bank linking" step, `Then` a list of my private banks appears (current teacher's banks only — see `@docs/en/question-bank.md`)
- **AC-2** — `Given` I selected a bank, `Then` filters appear:
  - Difficulty (Easy / Medium / Hard — multi-select)
  - Tags (multi-select)

> **Note**: No `Lesson/Chapter` filter — questions in Question_Bank don't carry that field — see `@docs/en/question-bank.md`.

- **AC-3** — `Given` I applied filters, `Then` a counter "Available: {X} questions" displays in real time.
- **AC-4** — `Given` `X < num_questions`, `Then` warning: "Bank after filters is insufficient. Loosen filters or reduce question count".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Filter chips that are easy to remove.
- Live counter for available questions.

---

## EX-04 — Save Exam as draft 🔴

**As a** Teacher
**I want** to save an Exam as draft before publishing it
**So that** I can come back and finish it later.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "Save as draft", `Then`:
  - `Exam.status = 'draft'`
  - No notification is sent.
  - Students don't see the Exam.
- **AC-2** — Drafts are fully editable.
- **AC-3** — `Given` the draft has been around for a long time (30+ days), `Then` show notice: "Old draft. Use it or delete it".

### Permissions

- ✅ Teacher / Assistant

---

## EX-05 — Publish Exam 🔴

**As a** Teacher
**I want** to publish a ready Exam
**So that** students can take it on time.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "Publish", `Then`:
  - `Exam.status = 'scheduled'` if `now() < opens_at`
  - `Exam.status = 'active'` if `now() >= opens_at`
  - No notification is sent to students until `opens_at` (see EX-06).
- **AC-2** — `Given` status is `scheduled`, `When` `opens_at` is reached, `Then` background job flips status to `active` and dispatches notification.

### Permissions

- ✅ Teacher / Assistant

---

# 🅲 Notifications & Student Access

## EX-06 — Notify students when the exam opens 🔴

**As a** System
**I want** to notify students when the exam opens
**So that** they enter immediately.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.opens_at` is reached, `Then` a notification is sent to every student in the group with `Enrollment.status='active'`:
  - Body: "📝 Exam {Exam name} just opened in group {Group name}. Timer is {duration} minutes. Closes {closes_at}".
- **AC-2** — Channels: In-App + Email.
- **AC-3** — CTA: "Start Exam" opens the exam page directly.
- **AC-4** — No notification sent to parent (notification is for the student only).

### Permissions

- 🤖 System

---

## EX-07 — Student sees available Exam and starts it 🔴

**As a** Student
**I want** to see available Exams and start one
**So that** I can take it before it closes.

### Acceptance Criteria

- **AC-1** — `Given` I am a student on the `Exams` page, `Then` 4 tabs appear:
  - **Available now** (Exam.status = `active` and not started yet)
  - **Upcoming** (Exam.status = `scheduled`)
  - **Ended** (closes_at has passed or already submitted)
  - **Results**
- **AC-2** — `Given` I clicked an available Exam, `Then` an info page opens with:
  - Name + Group + Teacher
  - Question count + Total grade + Duration
  - Countdown ("Available until {closes_at}")
  - **"Start Exam"** button
  - Warning: "No going back — once you start, the timer begins and the attempt is single-shot".
- **AC-3** — `Given` I clicked "Start", `Then` Confirmation dialog: "Are you sure you're ready? The timer will start now". On "Confirm" → goes to the Exam.

### Permissions

- ✅ Student (for groups they're enrolled in)

### UI Hints

- Pulsing "Start" button so it's noticeable.
- Clean, focused info page.

---

# 🅳 Taking Exam

## EX-08 — Lazy generation of questions 🔴

**As a** System
**I want** to generate random questions for the student the moment they click "Start"
**So that** each student gets a different set without storage overhead.

### Acceptance Criteria

- **AC-1** — `Given` the student clicked "Start", `Then`:
  - The system creates a new `ExamAttempt` record with:
    - `student_id`, `exam_id`
    - `started_at = now()`
    - `status = 'in_progress'`
  - It picks `num_questions` random questions from the bank after filters.
  - It snapshots the questions (question text + choices + correct answer) into `ExamAttempt.questions_snapshot`.
- **AC-2** — `Given` shuffle is enabled (the global Exam shuffle flags), `Then`:
  - Questions are ordered randomly
  - Choices in each MCQ are ordered randomly
- **AC-3** — `Given` the student already has an `ExamAttempt` (status='in_progress'), `When` they click "Start" again, `Then` no new attempt is created — they continue the old one.
- **AC-4** — If lazy generation fails (e.g., bank shrunk), Toast: "Issue occurred, contact your teacher" + no attempt is created.

### Permissions

- 🤖 System (triggered by Student)

### Notes

- The snapshot is essential in case the bank changes later (e.g., teacher deleted a question) — the student can finish their attempt without issues.

---

## EX-09 — Random shuffle of questions and choices 🔴

**As a** Platform
**I want** to randomize questions and choices for each student
**So that** we prevent cheating between students.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.shuffle_questions = true`, `Then` the order of `questions_snapshot` is randomized.
- **AC-2** — `Given` `Exam.shuffle_choices = true`, `Then` for each MCQ, the choices order is randomized.
- **AC-3** — `Given` the teacher disabled shuffle, `Then` the bank's original order is preserved (rare).
- **AC-4** — Shuffle is deterministic per attempt (i.e., if the student returns, they see the same order).

### Permissions

- 🤖 System

---

## EX-10 — Timer during the exam 🔴

**As a** Student
**I want** to see the timer clearly and know how much time remains
**So that** I can pace myself.

### Acceptance Criteria

- **AC-1** — `Given` I started the exam, `Then` a Timer appears at the top of the screen:
  - Format `mm:ss` if < 1 hour, or `hh:mm:ss` if >= 1 hour
  - Color coding: green, yellow in last 5 minutes, red in last minute
- **AC-2** — Timer is computed from server time (not client) — to prevent tampering.
- **AC-3** — Front-end updates display every second, but the source of truth is the server.
- **AC-4** — `Given` `now() - started_at >= duration_minutes`, `Then` Auto-submit (see EX-13).

### Permissions

- ✅ Student

### UI Hints

- Sticky header (timer always visible).
- Sound notification in the last minute.

---

## EX-11 — Auto-Save for every answer 🔴

**As a** Student
**I want** my answers to save automatically when I select them
**So that** I don't lose anything if internet drops.

### Acceptance Criteria

- **AC-1** — `Given` the student selected an answer, `Then` within 1 second the answer is sent to the Backend and persisted in `ExamAttempt.answers`.
- **AC-2** — `Given` internet dropped, `Then` Front-end retries automatically 3 times.
- **AC-3** — `Given` all retries failed, `Then` warning Banner: "Internet issue, your answers may not be saved".
- **AC-4** — `Given` internet is back, `Then` Front-end sends the queued answers + hides the Banner.

### Validation Rules

- Every answer must reference a question that exists in the snapshot.
- The answer must be one of the available choices.

### Permissions

- ✅ Student

### Notes

- Auto-Save uses 300ms debounce so the Backend isn't flooded.

---

## EX-12 — Student clicks Submit 🔴

**As a** Student
**I want** to click Submit when I'm done
**So that** I officially end the exam.

### Acceptance Criteria

- **AC-1** — `Given` the student clicked "Submit", `Then` Confirmation dialog: "Sure? No going back after submit".
- **AC-2** — `Given` "Confirm", `Then`:
  - `ExamAttempt.status = 'submitted'`
  - `ExamAttempt.submitted_at = now()`
  - Auto-grading runs immediately (see EX-14)
  - The student sees: instant result or "Result will appear after the exam closes" depending on `feedback_timing`.
- **AC-3** — `Given` the student still has unanswered questions, `Then` Confirmation: "{X} unanswered question(s) will be marked wrong. Are you sure?"

### Permissions

- ✅ Student

### UI Hints

- Submit button is red/strong so it's clear.
- Pre-submit summary: "{X} answered / {Y} total".

---

## EX-13 — Hard Cutoff + Auto-Submit 🔴

**As a** Platform
**I want** to auto-submit when the timer ends or `closes_at` passes
**So that** we ensure fairness.

### Acceptance Criteria

- **AC-1** — `Given` the student is still `in_progress`, `When` `now() - started_at >= duration_minutes` OR `now() >= closes_at`, `Then`:
  - Backend auto-submits the attempt.
  - Saved answers (if any) count.
  - Unanswered questions = wrong (0).
  - `status = 'submitted'`, `submitted_at = now()`.
- **AC-2** — `Given` the Front-end saw the timer end, `Then` it shows overlay "Time's up — submitting..." + auto-clicks submit.
- **AC-3** — Background job runs every minute to check attempts that have exceeded their time but are still `in_progress` and auto-submits them (in case the student closed the tab).

### Permissions

- 🤖 System

---

# 🅴 Grading & Results

## EX-14 — Automatic Auto-Grading 🔴

**As a** System
**I want** to compute the student's score immediately after submit
**So that** the result is ready without human intervention.

### Acceptance Criteria

- **AC-1** — `Given` `ExamAttempt.status = 'submitted'`, `Then` the system computes:
  - For each question: `correct = (student_answer == correct_answer)`
  - Score = `(correct_count / total_questions) × total_grade`
  - Rounded to 2 decimal places.
- **AC-2** — `ExamAttempt.score = computed score`.
- **AC-3** — `ExamAttempt.graded_at = now()`.
- **AC-4** — On rare computation errors, Activity_Log records, and the teacher can edit manually.

### Permissions

- 🤖 System

---

## EX-15 — Feedback Timing 🔴

**As a** Teacher
**I want** to control when the student sees correct answers
**So that** I prevent leaks between students.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.feedback_timing = 'immediate'`:
  - After submit, the student sees the score + feedback (per `feedback_mode`) immediately.
- **AC-2** — `Given` `Exam.feedback_timing = 'after_close'`:
  - After submit, the student sees "Submitted. Result will appear after {closes_at}".
  - After `closes_at`, they can open and see the score + feedback.

### Permissions

- 🤖 System (driven by teacher's setting)

---

## EX-16 — Feedback Mode 🔴

**As a** Teacher
**I want** to control the level of detail the student sees in their result
**So that** I balance learning with leak prevention.

### Acceptance Criteria

- **AC-1** — `feedback_mode = 'full'`:
  - Sees: score + every question + their answer + correct answer + correct/wrong flag.
- **AC-2** — `feedback_mode = 'wrong_only'`:
  - Sees: score + only the questions they got wrong + the correct answers for those.
- **AC-3** — `feedback_mode = 'score_only'`:
  - Sees: only the score (X/Y) without question details.

### Permissions

- 🤖 System

### UI Hints

- Result page: rendering changes based on the mode.

---

## EX-17 — Record Missed for those who didn't enter 🔴

**As a** System
**I want** to create a default ExamAttempt with score=0 for students who didn't enter
**So that** reports are accurate.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.closes_at` has passed, `When` background job runs, `Then` for every active student in the group without an `ExamAttempt`:
  - Create an attempt with:
    - `status = 'missed'`
    - `score = 0`
    - `questions_snapshot = []`
    - `answers = {}`
- **AC-2** — Notification to parent:
  - "⚠️ Your child {student name} did not enter exam {Exam name} in {Group name}. Recorded score 0/{total_grade}".
- **AC-3** — Channels: In-App + Email (treated as critical).

### Permissions

- 🤖 System

---

# 🅵 Viewing Results

## EX-18 — Student sees their result 🔴

**As a** Student
**I want** to see my result and review it
**So that** I learn from my mistakes.

### Acceptance Criteria

- **AC-1** — `Given` feedback is available per timing, `Then` the student opens the result page showing:
  - Score (X/Y) + percentage
  - Feedback per mode (see EX-16)
  - Start time + submit time + duration consumed
- **AC-2** — `Given` feedback isn't available yet, `Then` message: "Result will appear after {closes_at}".
- **AC-3** — Result page is print-friendly.

### Permissions

- ✅ Student (own attempt only)

---

## EX-19 — Parent sees their child's score 🔴

**As a** Parent
**I want** to see my child's scores in Exams
**So that** I follow their progress.

### Acceptance Criteria

- **AC-1** — `Given` I am a linked parent, `Then` "Child Reports → Exams" page shows:
  - All Exams across all their groups
  - Per Exam: Name + Group + Date + Score (X/Y) + Percentage
  - Score average (Phase 2)
- **AC-2** — Parent **cannot open answer details** (Privacy + leak prevention while feedback is `after_close`).

### Permissions

- ✅ Parent (for linked children)

### Error Messages

| Reason                         | Message                                          |
| ------------------------------ | ------------------------------------------------ |
| Attempt to open answer details | "Exam details are available to the student only" |

---

## EX-20 — Teacher sees results of all students 🔴

**As a** Teacher
**I want** to see the results of all students
**So that** I review performance.

### Acceptance Criteria

- **AC-1** — `Given` I'm on Exam page → "Results" tab, `Then` a table of all students appears:
  - Name + Score + Percentage + Submit time + Status (submitted / missed / in_progress / auto_submitted)
- **AC-2** — Filters: All / Graded / Missed / In Progress.
- **AC-3** — Sort by: Name / Score / Submit time.
- **AC-4** — Click a student → full attempt details (questions + their answers + correct/wrong).

### Permissions

- ✅ Teacher (for their groups)
- ✅ Assistant (if permission is ON)

---

## EX-21 — Exam analytics for the teacher 🟡 Phase 2

**As a** Teacher
**I want** to see analytics for the Exam (average, hardest question, score distribution)
**So that** I improve my teaching.

### Acceptance Criteria

- **AC-1** — Dashboard with:
  - Average score
  - Median score
  - Highest / Lowest
  - Distribution histogram
  - Hardest question (lowest correct-answer rate)
  - Easiest question (highest)
  - Time analytics (average submission time)

### Permissions

- ✅ Teacher

---

# 🅖 Editing & Deleting

## EX-22 — Teacher edits Exam before first attempt 🔴

**As a** Teacher
**I want** to edit the Exam before anyone starts it
**So that** I can fix mistakes.

### Acceptance Criteria

- **AC-1** — `Given` no `ExamAttempt` exists for the Exam, `Then` the teacher can edit any field freely.
- **AC-2** — `Given` status is `scheduled`, `Then` editing updates the background job responsible for notifications.

### Permissions

- ✅ Teacher / Assistant (with permission)

---

## EX-23 — Teacher extends `closes_at` after first student starts 🔴

**As a** Teacher
**I want** to extend the close time if circumstances arise
**So that** I provide flexibility.

### Acceptance Criteria

- **AC-1** — `Given` there's >= 1 ExamAttempt, `Then` the teacher **can only** edit:
  - `closes_at` (extend — not shorten)
- **AC-2** — All other fields are read-only.
- **AC-3** — If `closes_at` is extended, `missed` attempts are reverted if the student didn't already have an attempt during the new window.
- **AC-4** — Notification: "Exam {Exam name} close time extended to {new time}".

### Validation Rules

| Field           | Rule                          |
| --------------- | ----------------------------- |
| New `closes_at` | Must be > current `closes_at` |

### Error Messages

| Reason              | Message                                                        |
| ------------------- | -------------------------------------------------------------- |
| Earlier `closes_at` | "You can't shorten the close time after students have started" |

### Permissions

- ✅ Teacher / Assistant

---

## EX-24 — Teacher deletes Exam 🔴

**As a** Teacher
**I want** to delete an Exam if I created it by mistake
**So that** students aren't confused.

### Acceptance Criteria

- **AC-1** — `Given` Exam is in `draft`, `Then` deletion happens directly.
- **AC-2** — `Given` `scheduled` and no attempts:
  - Confirm: "You'll delete Exam {name}. Confirm?"
  - Notification "Exam {name} has been canceled".
- **AC-3** — `Given` attempts exist (1+):
  - Strong confirm: "{N} students started. Deletion will cancel their scores. Type 'delete'".
  - Notification: "Exam {name} has been canceled. Your score won't count".
- **AC-4** — Soft delete (30-day recovery).

### Permissions

- ✅ Teacher (for their groups)
- ❌ Assistant
- ✅ Center Owner / Admin (exceptional)

---

# 🅷 Edge Cases

## EX-25 — Resume after internet disconnection 🔴

**As a** Student
**I want** to continue the exam if the internet drops and returns
**So that** I don't lose my time.

### Acceptance Criteria

- **AC-1** — `Given` the student returned after internet drop, `When` they reopen the exam, `Then`:
  - The system finds `ExamAttempt.status = 'in_progress'`.
  - It shows the same questions (from the snapshot).
  - It loads the answers saved before the drop.
  - The Timer continues from the remaining time **per server time** (not client) — meaning lost time during disconnection is not refunded.
- **AC-2** — Toast: "Exam resumed. {X} minutes lost during disconnection".

### Permissions

- ✅ Student

### Notes

- This is the decision: timer ticks server-side — students don't gain from disconnection.

---

## EX-26 — Block overdue student from entering 🔴

**As a** Platform
**I want** to reject access for students whose subscription is overdue
**So that** we incentivize payment.

### Acceptance Criteria

- **AC-1** — Same logic as AT-19 (but for Exam).
- **AC-2** — If the student is overdue + grace ended, the Exam page shows "Subscription suspended" + "Pay Now" button instead of "Start".

### Error Messages

| Reason  | Message                                                                     |
| ------- | --------------------------------------------------------------------------- |
| Overdue | "Your subscription is suspended due to late payment. Pay to enter the exam" |

---

## EX-27 — Block Visitor / non-enrolled 🔴

**As a** Platform
**I want** to prevent non-registered users from viewing Exams
**So that** exams remain private.

### Acceptance Criteria

- **AC-1** — Visitor → redirect to login.
- **AC-2** — Student not enrolled → 404 (not 403).

### Permissions

- ❌ Visitor / non-enrolled

---

## EX-28 — Delete withdrawn student data after 6 months 🔴

**As a** Platform
**I want** to delete ExamAttempts for withdrawn students after 6 months
**So that** we balance retention with data minimization.

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.left_at` is older than 180 days, `Then` a background job deletes every `ExamAttempt` record for the student in the Group.
- **AC-2** — `Activity_Log` retains the action without the actual data.
- **AC-3** — If the student returns, deletion is canceled.

### Permissions

- 🤖 System

---

## 🔗 Dependencies & References

- `@docs/PRD-EN.md` — Phase 9 (original + amendment)
- `@docs/DATA-MODEL.md` — Domain 6 — `Assessment` and `AssessmentInstance` are `Exam` and `ExamAttempt`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📝 Assessments
- `@docs/en/question-bank.md` — Later (Entity 4)
- Notification entity — Later
- Activity_Log entity — Later

---

## 📌 MVP Scope Summary

| Category               |    Stories    | Priority |
| ---------------------- | :-----------: | -------- |
| Setup & Permissions    |       1       | 🔴       |
| Creating               |       4       | 🔴       |
| Notifications & Access |       2       | 🔴       |
| Taking Exam            |       6       | 🔴       |
| Grading & Results      |       4       | 🔴       |
| Viewing                | 4 (1 Phase 2) | 🔴/🟡    |
| Editing & Deleting     |       3       | 🔴       |
| Edge Cases             |       4       | 🔴       |
| **Total**              |    **28**     | —        |

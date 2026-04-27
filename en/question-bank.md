# 📚 User Stories — Entity: Question_Bank

> **Language**: English
> **Arabic Version**: [`@docs/ar/question-bank.md`](../ar/question-bank.md)
> **Last Updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Question_Bank** entity = a **private** repository of questions owned by a single teacher, used to feed Exams with random questions filtered by tags and difficulty.

Each Bank:
- Belongs to **one Teacher** and **one Center**.
- No sharing between teachers (Private).
- Contains an **unlimited** number of questions.
- Carries: `Bank_ID, teacher_id, center_id, name, description, created_at, deleted_at (soft)`.

Each Question:
- Belongs to **one Bank**.
- Type: **MCQ** or **True/False** only.
- Carries: `Question_ID, bank_id, question_type, question_text, image_url, difficulty, tags, choices, correct_answer, explanation`.

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Ownership** | Teacher-Owned only (Private) |
| **Banks per teacher** | Multiple (unlimited) — teacher decides |
| **Question types** | MCQ + True/False only |
| **Question fields** | text + choices + correct_answer + type + difficulty + tags + image + explanation |
| **MCQ choices** | Variable 2–6 |
| **Add methods** | Manual one-by-one only (no Bulk Import / Duplicate / AI) |
| **Edit/Delete** | Snapshot Protection + Block if used in active/scheduled Exam |
| **Question limit** | No limit |
| **Assistant permission** | `question_bank.manage` (OFF by default) |
| **Bank deletion** | Block + Soft Delete (30-day recovery) |
| **Preview** | Per single question only |
| **Re-grading** | Phase 2 |

---

## 🗂️ Stories Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | QB-01 | Granting bank-management permission to the Assistant | 🔴 MVP |
| 2 | QB-02 | Teacher creates a new bank | 🔴 MVP |
| 3 | QB-03 | Teacher views their list of banks | 🔴 MVP |
| 4 | QB-04 | Teacher edits bank name/description | 🔴 MVP |
| 5 | QB-05 | Teacher deletes a bank | 🔴 MVP |
| 6 | QB-06 | Teacher adds an MCQ question | 🔴 MVP |
| 7 | QB-07 | Teacher adds a True/False question | 🔴 MVP |
| 8 | QB-08 | Upload image for a question | 🔴 MVP |
| 9 | QB-09 | Teacher edits a question | 🔴 MVP |
| 10 | QB-10 | Teacher deletes a question | 🔴 MVP |
| 11 | QB-11 | Preview a question (student view) | 🔴 MVP |
| 12 | QB-12 | Filter & Search inside the bank | 🔴 MVP |
| 13 | QB-13 | Stats counter for available questions | 🔴 MVP |
| 14 | QB-14 | Sort & Pagination | 🔴 MVP |
| 15 | QB-15 | Tag management for a question | 🔴 MVP |
| 16 | QB-16 | Bulk edit tags | 🔴 MVP |
| 17 | QB-17 | Bulk delete questions | 🔴 MVP |
| 18 | QB-18 | Wrong question correction + Re-grade | 🟡 Phase 2 |
| 19 | QB-19 | Teacher account deletion → fate of banks | 🔴 MVP |
| 20 | QB-20 | Empty bank linked to Exam | 🔴 MVP |
| 21 | QB-21 | Recovery from Soft Delete | 🔴 MVP |
| 22 | QB-22 | Block non-owner access | 🔴 MVP |

---

# 🅰️ Setup & Permissions

## QB-01 — Granting bank-management permission to the Assistant 🔴

**As a** Teacher
**I want** to control whether my Assistant can manage question banks
**So that** I define how much I trust them.

### Acceptance Criteria

- **AC-1** — `Given` I am a teacher who appointed a new assistant, `Then` `question_bank.manage` permission is **OFF by default**.
- **AC-2** — `When` I toggle "Manage Question Banks" on, `Then` the assistant can:
  - Create new banks (under the teacher's name).
  - Add/edit/delete questions in banks.
  - Delete banks (with Block guard if Exam is active).
- **AC-3** — `Given` permission is OFF, `Then` the assistant doesn't even see the "Question Banks" tab.
- **AC-4** — Change is logged in `Activity_Log` (action: `permission.changed`).

### Permissions

- ✅ Teacher (for their assistants)
- ❌ Assistant cannot change their own permissions

### Notes

- If the assistant creates a bank, `teacher_id` remains the teacher (not the assistant) — the assistant is just an "agent".
- If the assistant is terminated, banks remain owned by the teacher.

---

# 🅱️ Bank CRUD

## QB-02 — Teacher creates a new bank 🔴

**As a** Teacher / Assistant (with permission)
**I want** to create a new question bank
**So that** I can organize my questions by topic/level.

### Acceptance Criteria

- **AC-1** — `Given` I am on the `Question Banks` page, `When` I click "New Bank", `Then` a dialog opens with fields:
  - `name` (required — 3-100 chars)
  - `description` (optional — max 500 chars)
- **AC-2** — `Given` data is valid, `Then` Bank record is created:
  - `teacher_id` = current user's teacher_id
  - `center_id` = current center
  - `created_at = now()`
  - `deleted_at = null`
- **AC-3** — `Given` creation succeeded, `Then` redirect to the bank page (empty, "0 questions" counter).

### Validation Rules

| Field | Rule |
|---|---|
| `name` | 3-100 chars, unique per teacher (not global) |
| `description` | optional, max 500 chars |

### Error Messages

| Reason | Message |
|---|---|
| Short name | "Bank name must be 3 to 100 characters" |
| Duplicate name | "You already have a bank with this name. Choose another" |
| Long description | "Description must be less than 500 characters" |

### Permissions

- ✅ Teacher
- ✅ Assistant (if `question_bank.manage` is ON)
- ❌ Student / Parent / Visitor

### UI Hints

- Simple modal dialog: 2 fields only + "Create" button.
- Success toast: "Bank created ✓".

### Notes

- Logged in `Activity_Log` (action: `bank.created`).

---

## QB-03 — Teacher views their list of banks 🔴

**As a** Teacher
**I want** to see all my banks in a list
**So that** I can navigate between them quickly.

### Acceptance Criteria

- **AC-1** — `Given` I am on the `Question Banks` page, `Then` cards/rows appear for each bank:
  - `name` (clickable → opens the bank)
  - `description` (truncated)
  - Total question count
  - Difficulty distribution: "Easy: X | Medium: Y | Hard: Z"
  - Number of Exams linked to the bank
  - Last modified date
  - 3-dots menu: Edit / Delete
- **AC-2** — `Given` no banks exist, `Then` Empty state: "You have no banks. Start by creating a new bank".
- **AC-3** — Search bar at top: searches by name.
- **AC-4** — Sort: by name (A-Z), by created_at (newest first), by question count.

### Permissions

- ✅ Teacher (sees only their banks)
- ✅ Assistant (sees teacher's banks if permission is ON)
- ❌ Other teachers / Center Admin / Owner cannot see another teacher's banks (Privacy)

### UI Hints

- Responsive card layout (Grid on desktop, list on mobile).
- If a bank has > 100 questions, show "🔥 Popular" badge.

---

## QB-04 — Teacher edits bank name/description 🔴

**As a** Teacher
**I want** to edit the name or description of a bank
**So that** I can update its information.

### Acceptance Criteria

- **AC-1** — `Given` I am on one of my banks, `When` I click "Edit", `Then` a dialog opens with the same form as Create, pre-filled.
- **AC-2** — `Given` I changed name/description and saved, `Then`:
  - `Bank.name` and `Bank.description` are updated
  - `Bank.updated_at = now()`
  - Questions inside are unaffected
- **AC-3** — Edit doesn't affect historical Exams (snapshots remain intact).

### Validation Rules

- Same rules as QB-02.

### Permissions

- ✅ Teacher (for their banks)
- ✅ Assistant (if permission is ON)

### Notes

- Logged in `Activity_Log` (action: `bank.updated`).

---

## QB-05 — Teacher deletes a bank 🔴

**As a** Teacher
**I want** to delete a bank I no longer need
**So that** the UI stays clean.

### Acceptance Criteria

- **AC-1** — `Given` I am on a bank, `When` I click "Delete", `Then` the system checks:
  - **Is there an active or scheduled Exam linked to the bank?**
- **AC-2** — `Given` yes, an Exam is running, `Then` Block:
  - Message: "Cannot delete. There are {N} running exams on this bank ({list of exam names}). Cancel/end the exams first".
  - "Cancel" button only.
- **AC-3** — `Given` no running Exam (but possibly old completed Exams), `Then` Confirmation dialog:
  - "Delete bank {name} and all its questions ({N} questions)? Historical Exams won't be affected (snapshots are preserved). Confirm?"
  - "Cancel" + "Confirm Delete" buttons.
- **AC-4** — `Given` "Confirm", `Then`:
  - `Bank.deleted_at = now()` (soft delete)
  - All Questions inside `deleted_at = now()` too (cascade soft delete)
  - Bank disappears from lists
  - Recoverable for 30 days (see QB-21)
- **AC-5** — After 30 days, a background job performs **Hard Delete** of bank and questions.

### Error Messages

| Reason | Message |
|---|---|
| Active Exam linked | "Cannot delete. There are {N} running exams on this bank" |
| User not owner | "This bank isn't yours" |

### Permissions

- ✅ Teacher (for their banks)
- ✅ Assistant (if permission is ON)
- ✅ Center Owner (exceptional, logged in Activity_Log)

### UI Hints

- "Delete" button in red.
- Confirmation dialog displays a list of active exams if any.

### Notes

- Logged in `Activity_Log` (action: `bank.deleted`).
- Hard delete runs exactly 30 days later.

---

# 🅲 Question Management

## QB-06 — Teacher adds an MCQ question 🔴

**As a** Teacher
**I want** to add a multiple-choice question to the bank
**So that** Exams can use it.

### Acceptance Criteria

- **AC-1** — `Given` I am inside a bank, `When` I click "New Question" → "MCQ", `Then` a form opens with fields:
  - `question_text` (required — Rich Text — 5-2000 chars)
  - `image_url` (optional — see QB-08)
  - `difficulty` (required — Easy / Medium / Hard — default Medium)
  - `tags` (optional — multi-input — max 10 tags)
  - `choices` (required — 2-6 choices, each 1-300 chars)
  - `correct_answer` (required — radio button next to each choice)
  - `explanation` (optional — max 500 chars)
- **AC-2** — `Given` I clicked "Add Choice", `Then` a new input is added (up to 6 max).
- **AC-3** — `Given` I clicked "Remove Choice", `Then` the choice is removed (with warning if it's the `correct_answer`).
- **AC-4** — `Given` data is valid, `When` I click "Save", `Then`:
  - Question record is created
  - Bank counter updates ("Y → Y+1 questions")
  - Form resets and stays open (for fast next entry)
  - Toast: "Question added ✓"

### Validation Rules

| Field | Rule |
|---|---|
| `question_text` | 5-2000 chars |
| `choices` | array length: 2-6 |
| each choice | 1-300 chars |
| `correct_answer` | must be a valid index in choices |
| `tags` | array, max 10 elements, each 1-30 chars |
| `explanation` | max 500 chars |

### Error Messages

| Reason | Message |
|---|---|
| Short text | "Question text must be at least 5 characters" |
| Long text | "Question text must be less than 2000 characters" |
| Few choices | "At least 2 choices required" |
| Too many choices | "Maximum is 6 choices" |
| No correct answer | "Select the correct answer" |
| Empty choice | "Each choice must have text" |
| Long choice | "Each choice must be less than 300 characters" |
| Too many tags | "Maximum 10 tags" |

### Permissions

- ✅ Teacher
- ✅ Assistant (if permission is ON)

### UI Hints

- Form layout: Question text (large textarea) → Image upload → Difficulty (radio chips) → Tags (chip input) → Choices (dynamic list with radio for correct) → Explanation.
- "Add Choice" button.
- Submit options: "Save" / "Save & Add Another".

### Notes

- Logged in `Activity_Log` (action: `question.created`).

---

## QB-07 — Teacher adds a True/False question 🔴

**As a** Teacher
**I want** to add a true/false question
**So that** I can vary question types.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "New Question" → "True/False", `Then` a simpler form opens:
  - `question_text` (required — 5-2000 chars)
  - `image_url` (optional)
  - `difficulty` (required)
  - `tags` (optional)
  - `correct_answer` (required — radio: "True" / "False")
  - `explanation` (optional)
- **AC-2** — No `choices` (system stores them internally as ["True", "False"]).
- **AC-3** — Save behavior matches QB-06.

### Validation Rules

- Same as QB-06 except `choices`.

### Permissions

- ✅ Teacher / Assistant

---

## QB-08 — Upload image for a question 🔴

**As a** Teacher
**I want** to attach an image to a question
**So that** I can show diagrams/equations.

### Acceptance Criteria

- **AC-1** — `Given` I am in a question form, `When` I click "Add Image", `Then` File picker opens.
- **AC-2** — Image validation:
  - Type: JPG, PNG, WebP only
  - Size: max 2MB
  - Dimensions: max 2000x2000 px
- **AC-3** — `Given` image accepted, `Then`:
  - Uploaded to Cloudflare R2 at: `centers/{center_id}/banks/{bank_id}/questions/{question_id}/{filename}`
  - `Question.image_url` = signed URL of the object
  - Preview appears in the form
- **AC-4** — "Remove image" button removes it before save.
- **AC-5** — If question is saved with an image, it appears in the student preview above the question text.

### Validation Rules

| Field | Rule |
|---|---|
| File type | JPG / PNG / WebP |
| File size | <= 2MB |
| Dimensions | <= 2000x2000 px |

### Error Messages

| Reason | Message |
|---|---|
| Unsupported type | "Image must be JPG, PNG, or WebP" |
| Size too large | "Image is larger than 2MB. Compress and try again" |
| Dimensions too large | "Image is too large (max 2000x2000)" |

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Drag & Drop area.
- Compression hint: "Ideal size: < 500KB".

### Notes

- If the question is deleted, the image is deleted from R2 (background job).
- Images are auto-watermarked with `center_id` (consistent with the rest of the platform).

---

## QB-09 — Teacher edits a question 🔴

**As a** Teacher
**I want** to edit an existing question
**So that** I can fix mistakes.

### Acceptance Criteria

- **AC-1** — `Given` I am on a question in the bank, `When` I click "Edit", `Then` a form opens with the same data.
- **AC-2** — `Given` I changed any field and saved, `Then`:
  - `Question.updated_at = now()`
  - **Snapshot Protection**: ExamAttempts before the edit retain their old snapshot.
  - Scheduled Exams (no attempts yet) use the new version.
  - Active Exams with running attempts: students who started before the edit continue with the old version.
- **AC-3** — If the question is in an **active Exam with attempts > 0**, show a warning before saving:
  - "⚠️ This question is in a running exam ({Exam name}). The edit won't affect {N} students who started, but will affect new ones. Confirm?"
- **AC-4** — If the user changed `correct_answer`, an additional warning:
  - "⚠️ Changing the correct answer! This may distort reports. Continue?"

### Validation Rules

- Same as QB-06/QB-07.

### Permissions

- ✅ Teacher / Assistant

### Notes

- Logged in `Activity_Log` (action: `question.updated`) with `before` and `after` snapshots.

---

## QB-10 — Teacher deletes a question 🔴

**As a** Teacher
**I want** to delete a wrong question
**So that** it's not used in new exams.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "Delete" on a question, `Then` the system checks: is the question linked to an **active or scheduled** Exam?
  - "Linked" = Exam's `bank_id` = current bank + filters match the question.
- **AC-2** — `Given` yes, Exam is active, `Then` Block:
  - "Cannot delete. This question may be used in a running exam ({Exam name}). End the exam first".
- **AC-3** — `Given` no active Exam:
  - Confirmation: "Delete the question permanently? Historical attempts are protected by snapshots".
  - `Question.deleted_at = now()` (soft delete).
  - After 90 days, Hard delete (background job).
- **AC-4** — Bank counter updates.

### Error Messages

| Reason | Message |
|---|---|
| Active Exam linked | "Cannot delete. The question is in a running exam" |

### Permissions

- ✅ Teacher / Assistant

### Notes

- Soft delete period: 90 days (longer than the bank itself, to allow more flexibility).
- Logged in `Activity_Log` (action: `question.deleted`).

---

## QB-11 — Preview a question (student view) 🔴

**As a** Teacher
**I want** to see the question as the student would see it
**So that** I can verify the wording.

### Acceptance Criteria

- **AC-1** — `Given` I am on a question, `When` I click "Preview", `Then` a modal opens showing:
  - Question rendered as it would appear to the student (text + image if any)
  - Choices (for MCQ) or "True/False" (for T/F)
  - **No highlight on the correct answer** in Preview
- **AC-2** — "Show Answer" button → reveals the correct answer + explanation.
- **AC-3** — Preview doesn't affect any state or create records.

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Large modal (mimics exam screen).
- Toggle: "Preview Mode (Student)" / "Edit Mode".

---

# 🅳 Browsing & Filtering

## QB-12 — Filter & Search inside the bank 🔴

**As a** Teacher
**I want** to search for a question by text or tags
**So that** I can find it quickly.

### Acceptance Criteria

- **AC-1** — `Given` I am on the bank page, `Then` a Search bar at top + Filter chips:
  - Difficulty (Easy / Medium / Hard — multi-select)
  - Type (MCQ / True_False — multi-select)
  - Tags (multi-select from existing tags in the bank)
- **AC-2** — Search: matches `question_text` (case-insensitive, Arabic + English).
- **AC-3** — Filters apply with AND logic (all filters together).
- **AC-4** — Counter updates live: "{N} matching questions".
- **AC-5** — Empty state: "No matching questions. Loosen filters".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Filter chips removable easily (X icon).
- Reset all button.
- Highlight matches in search results.

---

## QB-13 — Stats counter for available questions 🔴

**As a** Teacher
**I want** to see my bank's stats
**So that** I know if I need to add more.

### Acceptance Criteria

- **AC-1** — `Given` I am on the bank page, `Then` a **Stats panel** appears at top:
  - **Total**: X questions
  - **Difficulty**: Easy: A | Medium: B | Hard: C
  - **Type**: MCQ: D | True/False: E
  - **Top 5 Tags**: list (with counts)
- **AC-2** — Stats are real-time (update on add/delete).

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Colored pills/badges (Easy=green, Medium=yellow, Hard=red).

---

## QB-14 — Sort & Pagination 🔴

**As a** Teacher
**I want** to sort questions and navigate them
**So that** I can manage a large bank.

### Acceptance Criteria

- **AC-1** — Sort options: Newest first (default) / Oldest first / Difficulty / Last modified.
- **AC-2** — Pagination: 20 questions per page.
- **AC-3** — Page navigation: << < 1 2 3 ... > >>.
- **AC-4** — Quick jump: "Go to page #" input.

### Permissions

- ✅ Teacher / Assistant

---

# 🅴 Tags Management

## QB-15 — Tag management for a question 🔴

**As a** Teacher
**I want** to add/remove tags for a question
**So that** I can organize my questions.

### Acceptance Criteria

- **AC-1** — In the question form, free Tag input + autocomplete from existing tags in the bank.
- **AC-2** — Validation: max 10 tags, each 1-30 chars.
- **AC-3** — Tags are case-insensitive in matching ("Algebra" = "algebra").

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Chip input with X to remove.
- Suggestions dropdown.

---

## QB-16 — Bulk edit tags 🔴

**As a** Teacher
**I want** to add/remove tags for multiple questions at once
**So that** I save time.

### Acceptance Criteria

- **AC-1** — `Given` I am on the bank page, `When` I select several questions (checkboxes), `Then` an Action bar appears:
  - "Add tag" / "Remove tag"
- **AC-2** — `When` I click "Add tag", `Then` a modal opens:
  - Input for the new tag name
  - "Apply to {N} questions" button
- **AC-3** — `When` "Apply", `Then` all selected questions' `tags` are updated (tag is added to the array, no duplicates).
- **AC-4** — Toast: "Updated {N} questions ✓".

### Permissions

- ✅ Teacher / Assistant

### Notes

- Logged in `Activity_Log` (action: `bulk_question.tags_updated`) with list of IDs.

---

# 🅵 Bulk Operations

## QB-17 — Bulk delete questions 🔴

**As a** Teacher
**I want** to delete multiple questions at once
**So that** I save time.

### Acceptance Criteria

- **AC-1** — `Given` I selected several questions + clicked "Delete", `Then` the system checks each: is it linked to an active Exam?
- **AC-2** — `Given` some are protected, `Then` Confirmation:
  - "{X} questions will be deleted. {Y} are protected and won't be deleted (in active exams). Confirm?"
- **AC-3** — `Given` "Confirm", `Then`:
  - Deletable questions get `deleted_at = now()`.
  - Protected ones are skipped, Toast: "Deleted {X}. {Y} skipped".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Confirmation dialog displays list of protected questions (if any).

### Notes

- Logged in `Activity_Log` (action: `bulk_question.deleted`).

---

# 🅖 Wrong Question Recovery

## QB-18 — Wrong question correction + Re-grade 🟡 Phase 2

**As a** Teacher
**I want** to fix a wrong question after the Exam ended + auto re-grade
**So that** students don't lose points due to my mistake.

### Acceptance Criteria

- **AC-1** — `Given` Exam is completed + I discovered `correct_answer` for a question is wrong, `When` I edit the question + tick "Re-grade past Exams", `Then`:
  - The system fetches all ExamAttempts where the question exists in their snapshot (old version).
  - Re-grades: if the student picked the answer that "is now correct" → they earn the point.
  - Score updates.
- **AC-2** — Strong Confirmation:
  - "⚠️ This will change scores for {N} students across {M} exams. Notifications will go out. Confirm?"
  - The teacher types "re-grade" to confirm.
- **AC-3** — Notifications to affected students:
  - "📊 A question in exam {Exam name} was corrected. Your new score is {new score} (was {old score})".
- **AC-4** — Notification to parent too (since it's in their reports).
- **AC-5** — Logged in `Activity_Log` with full details (audit trail).

### Permissions

- ✅ Teacher (for their banks and Exams)

### UI Hints

- Strong warning dialog (before Apply).
- Impact preview: "Will affect {N} students: {list of names + impact}".

### Notes

- This feature is complex, so deferred to Phase 2.
- In Phase 1, the teacher can edit the question (in QB-09), but Re-grade does not auto-run.

---

# 🅷 Edge Cases

## QB-19 — Teacher account deletion → fate of banks 🔴

**As a** Platform
**I want** to handle banks if the teacher leaves/is removed
**So that** data isn't lost incorrectly.

### Acceptance Criteria

- **AC-1** — `Given` the teacher decides to leave the center (`Teacher.left_at = now()`), `Then` Background job:
  - Teacher's banks **are transferred to Center Owner ownership** (automatic).
  - `Bank.teacher_id = null`, `Bank.center_owner_id = center_owner_id`.
  - The Center Owner can view, use, or delete them.
- **AC-2** — Email to Center Owner:
  - "Teacher {Teacher Name} left the center. {N} question banks transferred to your management".
- **AC-3** — `Given` the teacher soft-deleted their account (account.deleted), `Then` their banks are also transferred to Center Owner (not deleted).
- **AC-4** — `Given` the Center Owner decides to delete a departed teacher's bank, `Then` same logic as QB-05 (Block + Soft Delete).
- **AC-5** — Snapshots in historical Exams remain intact (independent of the bank).

### Permissions

- 🤖 System
- ✅ Center Owner (after transfer)

### Notes

- Logged in `Activity_Log` (action: `bank.ownership_transferred`).

---

## QB-20 — Empty bank linked to Exam 🔴

**As a** Platform
**I want** to prevent teacher from linking an empty bank to an Exam
**So that** Lazy generation doesn't error.

### Acceptance Criteria

- **AC-1** — `Given` the teacher is in the "Link bank" step of Exam creation, `When` they pick a bank with `0` questions, `Then` Block:
  - "This bank is empty. You can't use it".
- **AC-2** — `Given` bank has questions but `0` after filters, `Then` Warning per EX-03:
  - "Bank after filters is insufficient".

### Permissions

- ✅ Teacher / Assistant (Exam creation context)

---

## QB-21 — Recovery from Soft Delete 🔴

**As a** Teacher
**I want** to restore a bank I deleted by mistake (within 30 days)
**So that** I don't lose work.

### Acceptance Criteria

- **AC-1** — `Given` I am in "Archive / Deleted" page (bank settings), `Then` banks with `deleted_at` within the last 30 days appear.
- **AC-2** — Each bank: name + deletion date + counter "Will be permanently deleted in {X} days".
- **AC-3** — "Restore" button → `Bank.deleted_at = null` + all questions inside as well.
- **AC-4** — Toast: "Bank restored ✓".
- **AC-5** — After 30 days: Hard delete (Background job).

### Permissions

- ✅ Teacher (for their banks)
- ✅ Assistant (if permission is ON)

### UI Hints

- Dedicated "Archive" tab or menu item.

---

## QB-22 — Block non-owner access 🔴

**As a** Platform
**I want** to prevent anyone other than the bank's owning teacher from viewing it
**So that** privacy is preserved.

### Acceptance Criteria

- **AC-1** — Another teacher (in the same center) tries to open a bank URL → 404 (not 403).
- **AC-2** — Center Admin/Owner tries to open a bank → 404 (except in QB-19 case).
- **AC-3** — Student/Parent doesn't see a banks entry at all (route hidden).
- **AC-4** — Visitor → redirect to login.
- **AC-5** — API endpoint rejects any request not from the owner, assistant, or system.

### Error Messages

| Reason | Message |
|---|---|
| Cross-tenant access | "Not found" (404) |

### Permissions

- ✅ Owner Teacher + Assistant (with permission)
- ❌ Anyone else

### Notes

- Logged in `Activity_Log` (action: `bank.unauthorized_access`) on any access attempt.

---

## 🔗 Dependencies & References

- `@docs/en/exam.md` — All Exam stories depend on Question_Bank
- `@docs/PRD-EN.md` — Phase 9 (original + amendment)
- `@docs/DATA-MODEL.md` — Domain 6 — `QuestionBank` and `Question`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📚 Question Banks (to be added)
- Notification entity — Later (for Re-grading notifications)
- Activity_Log entity — Later

---

## 🔄 Required updates to Exam Stories

Based on the "no Lesson/Chapter" decision:

| Story | Update |
|---|---|
| `EX-02` | Remove the "lesson" filter line from Question Bank size |
| `EX-03` | Remove "Lesson / Chapter (multi-select)" from filters in AC-2 |

---

## 📌 MVP Scope Summary

| Category | Stories | Priority |
|---|:-:|---|
| Setup & Permissions | 1 | 🔴 |
| Bank CRUD | 4 | 🔴 |
| Question Management | 6 | 🔴 |
| Browsing & Filtering | 3 | 🔴 |
| Tags Management | 2 | 🔴 |
| Bulk Operations | 1 | 🔴 |
| Wrong Question Recovery | 1 | 🟡 Phase 2 |
| Edge Cases | 4 | 🔴 |
| **Total** | **22** | **(21 MVP + 1 Phase 2)** |

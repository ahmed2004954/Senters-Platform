# User Stories — منصة سناتر

> **Phase 15** — تفاصيل الـ User Stories منظمة في 18 Epic.  
> Format: `As a [role], I want [action], so that [benefit].`  
> Each story has Acceptance Criteria + Priority (P0=must, P1=should, P2=nice-to-have).

---

## فهرس الـ Epics

1. [Epic 1 — Authentication & Onboarding](#epic-1)
2. [Epic 2 — Center Setup](#epic-2)
3. [Epic 3 — Subjects, Groups & Enrollment](#epic-3)
4. [Epic 4 — Schedule & Sessions](#epic-4)
5. [Epic 5 — Attendance](#epic-5)
6. [Epic 6 — Payments & Invoicing](#epic-6)
7. [Epic 7 — Educational Content](#epic-7)
8. [Epic 8 — Question Bank](#epic-8)
9. [Epic 9 — Quizzes & Exams](#epic-9)
10. [Epic 10 — Grades & Performance](#epic-10)
11. [Epic 11 — Notifications](#epic-11)
12. [Epic 12 — Announcements](#epic-12)
13. [Epic 13 — Marketplace Discovery](#epic-13)
14. [Epic 14 — Reviews & Ratings](#epic-14)
15. [Epic 15 — Reporting & Analytics](#epic-15)
16. [Epic 16 — SaaS & Subscriptions](#epic-16)
17. [Epic 17 — Permissions & Audit](#epic-17)
18. [Epic 18 — Disputes & Edge Cases](#epic-18)

---

<a id="epic-1"></a>

## Epic 1 — Authentication & Onboarding

### US-1.1 — Student self sign-up (P0)
**As a** Public Visitor, **I want** to create a student account from the marketplace, **so that** I can request to join a center.
- AC1: Required: 4-part name, mobile, parent mobiles, school, governorate, gender, grade, email, password, photo.
- AC2: Phone OTP verifies the mobile before creating the account.
- AC3: Mobile and email must be unique platform-wide.
- AC4: After signup, status = "Active" but not yet enrolled in any center.

### US-1.2 — Center Owner sign-up (P0)
**As a** Center Owner, **I want** to register my center, **so that** I can start using the platform.
- AC1: Owner enters personal data + center name + license number + uploads ID + license image.
- AC2: Account is created in "Pending Verification" status.
- AC3: Super Admin reviews and approves manually.
- AC4: Once approved, the owner can log in and start setup.

### US-1.3 — Phone OTP login (P0)
**As any user**, **I want** to log in using my mobile and an OTP, **so that** I don't need to remember a password.
- AC1: System sends a 6-digit OTP via SMS.
- AC2: OTP is valid for 5 minutes.
- AC3: Maximum 3 wrong attempts before locking for 15 minutes.

### US-1.4 — Email + password login (P0)
**As a** Center Owner / Super Admin, **I want** to log in via email + password, **so that** I have a stable login channel.
- AC1: Password rules: minimum 8 chars, mixed case, digit.
- AC2: 2FA mandatory for Super Admin.

### US-1.5 — Password reset (P0)
**As any user**, **I want** to reset my password, **so that** I can regain access if I forget it.
- AC1: Reset link sent via email with 1-hour expiry.
- AC2: Mobile-only users use phone OTP for reset.

### US-1.6 — Center invites a teacher (P0)
**As a** Center Admin, **I want** to invite a teacher via SMS, **so that** they can join the center.
- AC1: System sends an SMS containing a unique invitation link.
- AC2: If the teacher has an existing account, they accept inside the platform.
- AC3: If new, they sign up via the link.

### US-1.7 — Teacher accepts a center invitation (P0)
**As a** Teacher, **I want** to accept or reject join requests from centers, **so that** I keep control of who I work with.
- AC1: Notification on the dashboard shows pending invitations.
- AC2: Buttons: Accept / Reject / Reject + Block.

### US-1.8 — Parent links to a child account (P0)
**As a** Parent, **I want** to link my account to my children's accounts, **so that** I can monitor their progress.
- AC1: Parent enters the child's mobile number.
- AC2: System sends a confirmation OTP to the child's number.
- AC3: Child confirms → link is created.
- AC4: A parent can be linked to multiple children.

### US-1.9 — Profile edit (P1)
**As any user**, **I want** to edit my profile, **so that** my data stays current.
- AC1: Editable: name, photo, address, school, secondary email.
- AC2: Mobile cannot be changed without OTP verification.

### US-1.10 — Account deletion (P1)
**As any user**, **I want** to delete my account, **so that** my data is removed.
- AC1: Confirmation step + 14-day grace period.
- AC2: After grace period, data is anonymized (Right to be Forgotten).

---

<a id="epic-2"></a>

## Epic 2 — Center Setup

### US-2.1 — Set up the main branch (P0)
**As a** Center Owner, **I want** to set up my main branch, **so that** I can start scheduling groups.
- AC1: Enter name, full address, governorate, region, GPS, contact info.
- AC2: System auto-marks it as the main branch.

### US-2.2 — Add additional branches (P1)
**As a** Center Owner on Pro+, **I want** to add more branches, **so that** I can manage all my locations.
- AC1: Pro plan = up to 3 branches; Enterprise = unlimited.
- AC2: Each branch has its own rooms.

### US-2.3 — Manage rooms inside a branch (P0)
**As a** Center Admin, **I want** to add rooms with capacity, **so that** I can use them in scheduling.
- AC1: Room name + max seats.
- AC2: Used in conflict checks during scheduling.

### US-2.4 — Configure cancellation policies (P0)
**As a** Center Owner, **I want** to choose the cancellation policy, **so that** it suits my center's culture.
- AC1: Minimum cancellation notice (1 / 6 / 12 / 24 hours).
- AC2: Cancellation effect: Wallet credit / Mandatory make-up / No effect.

### US-2.5 — Configure payment policies (P0)
**As a** Center Owner, **I want** to set the late payment grace period, **so that** late payers are managed clearly.
- AC1: Grace period in days (default: 7).
- AC2: Effect after the grace: lock content + lock QR.

### US-2.6 — Connect a payment gateway (P0)
**As a** Center Owner, **I want** to connect my payment account, **so that** I receive online payments directly.
- AC1: Supported: Paymob, Fawry, Instapay.
- AC2: Onboarding wizard guides linking the account.
- AC3: Test mode lets the owner verify the integration before going live.

### US-2.7 — Brand customization (P1)
**As a** Center Owner on Basic+, **I want** to upload a logo and choose colors, **so that** my subdomain matches my brand.
- AC1: Upload logo (PNG/SVG, max 1 MB).
- AC2: Pick primary and secondary colors.
- AC3: Live preview before publishing.

### US-2.8 — Center subdomain (P0)
**As a** Center Owner, **I want** my own subdomain, **so that** my students access a branded URL.
- AC1: Subdomain is unique and reserved at owner sign-up.
- AC2: Format: `{slug}.senters.com`.

---

<a id="epic-3"></a>

## Epic 3 — Subjects, Groups & Enrollment

### US-3.1 — Add a subject (P0)
**As a** Center Admin, **I want** to add subjects, **so that** I can create groups under them.
- AC1: Name, description, grade, language.
- AC2: Auto-tagged in the backend (e.g., `math_grade_12`).

### US-3.2 — Create a group (P0)
**As a** Teacher / Center Admin, **I want** to create a new group, **so that** students can enroll.
- AC1: Required: subject, teacher, grade, schedule, capacity, room, pricing model.
- AC2: System runs a conflict check before saving.

### US-3.3 — Set group pricing (P0)
**As a** Teacher / Center Admin, **I want** to choose the pricing model, **so that** it matches the offering.
- AC1: Per Session / Per Month / Per Term.
- AC2: System lets the center optionally show or hide the price publicly.

### US-3.4 — Group visibility (P1)
**As a** Teacher, **I want** to choose Public / Private, **so that** I control whether the group appears in the marketplace.
- AC1: Public → visible in marketplace.
- AC2: Private → only via direct invite.

### US-3.5 — Browse groups by subject (P0)
**As a** Student, **I want** to browse groups by subject first, **so that** I find the right teacher for that subject.
- AC1: Subject → list of teachers → list of groups.

### US-3.6 — Request to join a group (P0)
**As a** Student, **I want** to request to join a group, **so that** I can attend the sessions.
- AC1: Subscription must be active.
- AC2: Capacity must allow it.
- AC3: Status = "Pending Approval".

### US-3.7 — Approve a join request (P0)
**As a** Teacher / Assistant, **I want** to approve / reject requests, **so that** I control my group's roster.
- AC1: Auto-rejection when capacity is full.
- AC2: Approval triggers a student notification.

### US-3.8 — Move a student between groups (P1)
**As a** Center Admin, **I want** to move a student to another group, **so that** I handle schedule changes.
- AC1: Conflict check on the new group.
- AC2: Old grades / attendance remain associated with the old group.

### US-3.9 — Pause a group (P1)
**As a** Teacher, **I want** to pause my group temporarily, **so that** I can handle exceptional circumstances.
- AC1: Status changes to "Paused".
- AC2: Students notified.
- AC3: Sessions in the paused period don't count financially.

### US-3.10 — Close a group (P1)
**As a** Teacher / Center Admin, **I want** to close a group permanently, **so that** the term cleanly ends.
- AC1: Confirmation + cancellation reason.
- AC2: Students get credit for the remaining period.

---

<a id="epic-4"></a>

## Epic 4 — Schedule & Sessions

### US-4.1 — Generate the weekly schedule automatically (P0)
**As a** Teacher, **I want** the system to generate the weekly schedule from the group definition, **so that** I don't enter sessions one by one.
- AC1: From group's start to end, system creates a session per slot in the weekly plan.
- AC2: Each session has unique `session_id`, room, time.

### US-4.2 — Cancel a session (P0)
**As a** Teacher / Center Admin, **I want** to cancel a session, **so that** I can handle emergencies.
- AC1: Mandatory cancellation reason.
- AC2: Auto-notifications to students + parents.
- AC3: Cancellation must respect the configured min-notice.

### US-4.3 — Reschedule a session (P0)
**As a** Teacher / Center Admin, **I want** to move a session to another time, **so that** students don't miss it.
- AC1: New slot must be within one week.
- AC2: Conflict check (teacher + room).
- AC3: Warning notification to students.

### US-4.4 — Substitute teacher (P1)
**As a** Center Admin, **I want** to assign a substitute teacher, **so that** the session continues.
- AC1: Substitute is picked from the center's teacher list.
- AC2: Substitute name appears clearly to students.

### US-4.5 — Center-wide cancellation (P1)
**As a** Center Owner, **I want** to cancel an entire day, **so that** I handle holidays.
- AC1: Cancels all sessions of the chosen day at once.
- AC2: Bulk notification.

### US-4.6 — Merge two groups in one session (P2)
**As a** Teacher, **I want** to merge two groups, **so that** I save time when the same content is delivered.
- AC1: Both groups share one room.
- AC2: Attendance is logged independently per group.

### US-4.7 — Reschedule reminder (P1)
**As a** Student, **I want** a reminder 24h before the new time, **so that** I don't miss a rescheduled session.
- AC1: System auto-sends 24h prior.

### US-4.8 — Pre-session reminder (P1)
**As a** Student, **I want** a reminder one hour before each session, **so that** I attend on time.
- AC1: Default: 1 hour before. Configurable per user.

---

<a id="epic-5"></a>

## Epic 5 — Attendance

### US-5.1 — Generate dynamic QR for a session (P0)
**As a** Teacher, **I want** to generate a QR code for the session, **so that** students scan in.
- AC1: QR rotates a token every 30 seconds.
- AC2: QR is valid only during the session window.

### US-5.2 — Scan QR for attendance (P0)
**As a** Student, **I want** to scan a QR to mark my attendance, **so that** I don't queue up.
- AC1: Multi-layer check: token valid, group enrollment, active subscription, valid time.
- AC2: Confirmation message on scan success.

### US-5.3 — Manual attendance (P0)
**As a** Teacher / Assistant, **I want** to mark attendance manually, **so that** I have a fallback for tech issues.
- AC1: Pick the student → mark Present / Absent.
- AC2: Logged in audit trail.

### US-5.4 — Absence notification to parent (P0)
**As a** Parent, **I want** an immediate notification when my child is absent, **so that** I know early.
- AC1: 15 minutes after the session start without a scan = absence.
- AC2: Notification: In-App + Email.

### US-5.5 — Attendance report per student (P1)
**As a** Parent / Student, **I want** to see the attendance log, **so that** I track the record.
- AC1: List of all sessions: Present / Absent / Excused.
- AC2: Attendance percentage.

### US-5.6 — Cumulative absence alert (P1)
**As a** Teacher, **I want** an alert after 5 absences for a student, **so that** I take action.
- AC1: Alert to teacher + parent.
- AC2: Threshold configurable per center.

### US-5.7 — Block QR for unpaid students (P0)
**As a** System, **I want** to block QR scans for unpaid students, **so that** the payment policy is enforced.
- AC1: Subscription check on every scan.
- AC2: Clear error message: "Subscription required before attending."

---

<a id="epic-6"></a>

## Epic 6 — Payments & Invoicing

### US-6.1 — Generate an automatic invoice (P0)
**As a** System, **I want** to generate an invoice on subscription start, **so that** the student knows what's due.
- AC1: Invoice contains: amount, due date, group, period.
- AC2: Reminder notification to student + parent.

### US-6.2 — Online payment (P0)
**As a** Student, **I want** to pay online, **so that** I don't carry cash.
- AC1: Redirect to gateway (Paymob/Fawry/Instapay).
- AC2: Payment confirmation in real time.
- AC3: Auto-receipt issued.

### US-6.3 — Cash payment recording (P0)
**As a** Center Admin, **I want** to record a cash payment, **so that** the system accounts for it.
- AC1: Pick the student → input amount → record.
- AC2: PDF receipt printed.

### US-6.4 — Apply a discount (P1)
**As a** Center Admin, **I want** to apply a discount to an invoice, **so that** I follow my pricing policies.
- AC1: Discount types: siblings, coupon, multi-subject, manual.
- AC2: Discount logged with the user who issued it.

### US-6.5 — Coupon code (P1)
**As a** Student, **I want** to enter a coupon code, **so that** I get a discount.
- AC1: System validates and applies it before payment.

### US-6.6 — Late payment reminder (P0)
**As a** System, **I want** to send reminders before and after the due date, **so that** payments are collected.
- AC1: Reminder 3 days before.
- AC2: Reminder on the due date.
- AC3: Reminder daily during the grace period.

### US-6.7 — Late payment lockout (P0)
**As a** System, **I want** to lock content + QR after the grace period, **so that** I enforce the policy.
- AC1: Content access blocked.
- AC2: Attendance scan blocked.
- AC3: Auto-unlock once paid.

### US-6.8 — Payment history (P1)
**As a** Parent / Student, **I want** to view the payment history, **so that** I track everything.
- AC1: Each entry: date, amount, method, downloadable receipt.

### US-6.9 — Issue a refund (P1)
**As a** Center Admin, **I want** to issue a manual refund, **so that** I can fix mistakes or honor agreements.
- AC1: Mandatory reason.
- AC2: Logged in the audit trail.
- AC3: Notification to the student.

---

<a id="epic-7"></a>

## Epic 7 — Educational Content

### US-7.1 — Upload a session video (P0)
**As a** Teacher, **I want** to upload the session recording, **so that** students can revise.
- AC1: Supported formats: MP4, MOV.
- AC2: Max 2 GB per file (subject to plan).
- AC3: Auto background processing for watermarking.

### US-7.2 — Upload a PDF file (P0)
**As a** Teacher, **I want** to upload PDFs / handouts, **so that** students download them.
- AC1: Max 50 MB per file.
- AC2: Watermark with the student's name on download (Phase 2).

### US-7.3 — Choose content scope (P0)
**As a** Teacher, **I want** to set who sees this content, **so that** I control distribution.
- AC1: Single group / Multiple groups / Public Marketing.
- AC2: Choice can be edited later.

### US-7.4 — Browse content session by session (P0)
**As a** Student, **I want** to view content per session, **so that** I see everything in context.
- AC1: Each session page contains: video + handouts + assignments + images.

### US-7.5 — Mark content as watched (P1)
**As a** Student, **I want** to mark a video as watched, **so that** I track my progress.
- AC1: Marker per video / per file.
- AC2: Teacher sees the watch rate.

### US-7.6 — Watch a video with a watermark (P0)
**As a** System, **I want** to display a dynamic watermark, **so that** content is protected.
- AC1: Watermark = student name + ID.
- AC2: Random position, moves periodically.
- AC3: Cannot be removed by inspect element.

### US-7.7 — Block content download (P0)
**As a** System, **I want** to block direct download of videos, **so that** content isn't leaked.
- AC1: No "save video" right-click option.
- AC2: Stream from the platform only.

### US-7.8 — External link to a video (P1)
**As a** Teacher, **I want** to link to an external video (YouTube/Drive), **so that** I save storage.
- AC1: System embeds the external player.
- AC2: No watermark applied (clear notice to the teacher).

### US-7.9 — Audit trail of uploads (P1)
**As a** Center Owner, **I want** to view content's audit trail, **so that** I track who uploaded what.
- AC1: Each upload logs: user, time, file type, target group.

---

<a id="epic-8"></a>

## Epic 8 — Question Bank

### US-8.1 — Add a question to the bank (P0)
**As a** Teacher, **I want** to add a question with an answer, **so that** I can use it in quizzes.
- AC1: Required: text, type, choices, correct answer, subject, lesson, difficulty, points.

### US-8.2 — Edit a question (P0)
**As a** Teacher, **I want** to edit a question, **so that** I correct mistakes.
- AC1: Editing doesn't affect previous quiz attempts (snapshots stored).

### US-8.3 — Delete a question (P1)
**As a** Teacher, **I want** to delete a question, **so that** I clean my bank.
- AC1: Soft delete (still kept for old attempts).

### US-8.4 — Bulk import questions (P2)
**As a** Teacher, **I want** to import questions from CSV / Excel, **so that** I save time.
- AC1: Validation template before import.
- AC2: Error report if any rows are invalid.

### US-8.5 — Browse the question bank (P0)
**As a** Teacher, **I want** to filter the bank, **so that** I find a specific question.
- AC1: Filters: subject, lesson, difficulty, tags.

### US-8.6 — Question reuse statistics (P1)
**As a** Teacher, **I want** to see how often each question was used, **so that** I monitor variety.
- AC1: Counter per question.
- AC2: Average score on the question.

---

<a id="epic-9"></a>

## Epic 9 — Quizzes & Exams

### US-9.1 — Create a Quiz (P0)
**As a** Teacher, **I want** to create a Quiz with random questions, **so that** I save time.
- AC1: Pick: number of questions, lessons, difficulty, time, deadline.
- AC2: System generates a unique set per student.

### US-9.2 — Configure a Quiz (P0)
**As a** Teacher, **I want** to set the Quiz options, **so that** they match my needs.
- AC1: Random ordering Yes/No.
- AC2: Lockdown mode Yes/No.
- AC3: Late submission policy.
- AC4: Feedback type (Full / Partial / Score-only).
- AC5: Grade release time.

### US-9.3 — Take an online Quiz (P0)
**As a** Student, **I want** to take a Quiz online, **so that** I solve questions instantly.
- AC1: Mandatory countdown timer.
- AC2: Auto-save on every change.
- AC3: Auto-submit when time is up.

### US-9.4 — Resume a Quiz after a disconnect (P0)
**As a** Student, **I want** to resume a Quiz if my internet drops, **so that** I don't lose progress.
- AC1: Previous answers are preserved.
- AC2: Timer continues from where it stopped.

### US-9.5 — Submit a Quiz (P0)
**As a** Student, **I want** to submit a Quiz, **so that** I get my grade.
- AC1: Confirmation before submission.
- AC2: After submission, no edits.

### US-9.6 — Auto-grade MCQ / TF (P0)
**As a** System, **I want** to auto-grade MCQ / TF, **so that** I save the teacher's time.
- AC1: Calculation done within seconds.
- AC2: Result available based on the chosen release timing.

### US-9.7 — Paper exam + grade upload (P0)
**As a** Teacher, **I want** to manually enter grades for paper exams, **so that** I keep an electronic record.
- AC1: List of students → input grade per student.
- AC2: Bulk paste from Excel.

### US-9.8 — Paper exam + photo upload (P1)
**As a** Student, **I want** to upload a photo of my paper, **so that** I get a digital grade.
- AC1: Upload before the deadline.
- AC2: Teacher sees the image and grades manually.

### US-9.9 — Lockdown mode (P1)
**As a** Teacher, **I want** to enable lockdown mode, **so that** anti-cheating is enforced.
- AC1: Browser enters full-screen.
- AC2: Tab switching is logged as a warning.
- AC3: Attempt is suspended after N warnings.

### US-9.10 — Reopen an attempt (P1)
**As a** Teacher, **I want** to reopen a missed Quiz, **so that** the student gets another chance.
- AC1: Reason mandatory.
- AC2: New deadline.

---

<a id="epic-10"></a>

## Epic 10 — Grades & Performance

### US-10.1 — Student grade book (P0)
**As a** Student, **I want** to view my grade book, **so that** I track my performance.
- AC1: All Quiz / Exam grades.
- AC2: Trend chart per subject.

### US-10.2 — Class performance for the teacher (P0)
**As a** Teacher, **I want** to see the class average, **so that** I judge difficulty.
- AC1: Average + standard deviation.
- AC2: Hardest and easiest questions.

### US-10.3 — Detailed Quiz analysis (P1)
**As a** Teacher, **I want** to see a full Quiz analysis, **so that** I improve next time.
- AC1: Score histogram.
- AC2: Per-question pass rate.

### US-10.4 — Alert on a declining student (P1)
**As a** Teacher / Parent, **I want** an alert when a student declines, **so that** intervention is timely.
- AC1: Trigger: 3 consecutive Quizzes below 50%.

### US-10.5 — Export grades (P2)
**As a** Teacher / Center Admin, **I want** to export grades, **so that** I keep an offline record.
- AC1: Excel / PDF.

---

<a id="epic-11"></a>

## Epic 11 — Notifications

### US-11.1 — Receive in-app notifications (P0)
**As any user**, **I want** to receive in-app notifications, **so that** I'm aware of changes.
- AC1: Notification icon shows unread count.
- AC2: Sortable: New / Read.

### US-11.2 — Email notifications (P0)
**As any user**, **I want** to receive email notifications, **so that** I see them outside the platform.
- AC1: Verified email address.
- AC2: Unsubscribe link in each email.

### US-11.3 — Notification preferences (P1)
**As any user**, **I want** to choose my notification level, **so that** I'm not overwhelmed.
- AC1: All / Critical Only.
- AC2: Saved per user.

### US-11.4 — System notifications (P0)
**As a** System, **I want** to fire notifications for events, **so that** users stay informed.
- AC1: Trigger events: enrollment, payment, attendance, schedule, grade.

---

<a id="epic-12"></a>

## Epic 12 — Announcements

### US-12.1 — Send an announcement to a single group (P0)
**As a** Teacher, **I want** to send an announcement to a group, **so that** I share news.
- AC1: Title + body + optional attachment.
- AC2: Notification to all group members.

### US-12.2 — Send to all my groups (P0)
**As a** Teacher, **I want** to send to all my groups, **so that** I share central news.
- AC1: One click to send to multiple groups.

### US-12.3 — Center-wide announcement (P0)
**As a** Center Admin, **I want** to send a center-wide announcement, **so that** I reach everyone.
- AC1: Optional grade-level filter.

### US-12.4 — Targeted by grade (P1)
**As a** Center Admin, **I want** to target a specific grade, **so that** I send relevant info only.
- AC1: Filter by grade or section.

### US-12.5 — Announcements log (P1)
**As any user**, **I want** to view announcement history, **so that** I revisit past announcements.
- AC1: Sorted by date.
- AC2: Filter by sender.

---

<a id="epic-13"></a>

## Epic 13 — Marketplace Discovery

### US-13.1 — Browse the marketplace (P0)
**As a** Public Visitor, **I want** to browse the marketplace, **so that** I learn what's available.
- AC1: No login required.
- AC2: Centers / teachers / groups visible.

### US-13.2 — Search by keyword (P0)
**As a** Visitor, **I want** to search by keyword, **so that** I find relevant results.
- AC1: Search across center / teacher / subject.
- AC2: Auto-suggest.

### US-13.3 — Geographic filter (P0)
**As a** Visitor, **I want** to filter by location, **so that** I see nearby centers.
- AC1: By governorate / region / district.
- AC2: With GPS access, by radius.

### US-13.4 — Subject + grade filter (P0)
**As a** Visitor, **I want** to filter by subject + grade, **so that** I find exactly the right groups.

### US-13.5 — Price filter (P1)
**As a** Visitor, **I want** to filter by price range, **so that** I match my budget.

### US-13.6 — Rating filter (P1)
**As a** Visitor, **I want** to filter by rating, **so that** I see top-rated centers.

### US-13.7 — Free Slots filter (P1)
**As a** Visitor, **I want** to see only groups with free slots, **so that** I don't waste time.
- AC1: Capacity check live.

### US-13.8 — Center page (P0)
**As a** Visitor, **I want** to view the center's full page, **so that** I evaluate it.
- AC1: Description + branches + teachers + groups + reviews.

### US-13.9 — Teacher page (P0)
**As a** Visitor, **I want** to view the teacher's profile, **so that** I learn about them.
- AC1: Description + subjects + groups + reviews.

### US-13.10 — Featured centers (P1)
**As a** Pro/Enterprise center, **I want** to show on the home page, **so that** I get more visibility.
- AC1: Featured rotation in the home banner.

---

<a id="epic-14"></a>

## Epic 14 — Reviews & Ratings

### US-14.1 — Write a review (P0)
**As a** Verified Student (4+ sessions), **I want** to review the center / teacher, **so that** I help others.
- AC1: Multi-dimensional rating (5 axes).
- AC2: Optional comment.

### US-14.2 — Display reviews on a page (P0)
**As a** Visitor, **I want** to read reviews, **so that** I make a decision.
- AC1: Sorted by recency.
- AC2: Distribution chart.

### US-14.3 — Moderate low reviews (P0)
**As a** Super Admin, **I want** to review reviews under 3 stars, **so that** I block abuse.
- AC1: Approve / Reject / Edit.
- AC2: Reason mandatory if rejecting.

### US-14.4 — Public reply by the center (P1)
**As a** Center Owner, **I want** to publicly reply to a review, **so that** I respond.
- AC1: One reply per review.
- AC2: Edits logged.

### US-14.5 — Report an inappropriate review (P1)
**As a** User, **I want** to report a review, **so that** Super Admin reviews it.
- AC1: Reason mandatory.
- AC2: Auto-submitted to admin.

---

<a id="epic-15"></a>

## Epic 15 — Reporting & Analytics

### US-15.1 — Center financial dashboard (P0)
**As a** Center Owner, **I want** a financial dashboard, **so that** I track income.
- AC1: Revenue by month/week.
- AC2: Outstanding invoices.
- AC3: Per-teacher revenue.

### US-15.2 — Student dashboard (P0)
**As a** Center Admin, **I want** a student dashboard, **so that** I track engagement.
- AC1: Total students.
- AC2: Distribution by grade / teacher / group.
- AC3: New vs. churned.

### US-15.3 — Performance dashboard (P0)
**As a** Center Owner, **I want** a performance dashboard, **so that** I gauge quality.
- AC1: Capacity utilization.
- AC2: Attendance rate.
- AC3: Grades per teacher.

### US-15.4 — Teacher daily dashboard (P0)
**As a** Teacher, **I want** a daily dashboard, **so that** I plan my day.
- AC1: Today's sessions.
- AC2: New Quizzes.
- AC3: Pending student requests.

### US-15.5 — Detailed Quiz analytics (P1)
**As a** Teacher, **I want** Quiz analytics, **so that** I improve.
- AC1: Average + std dev + per-question stats.

### US-15.6 — Parent dashboard (P0)
**As a** Parent, **I want** to track my children, **so that** I follow up.
- AC1: Next session.
- AC2: Latest grades.
- AC3: Pending invoices.

### US-15.7 — Super Admin SaaS metrics (P0)
**As a** Super Admin, **I want** SaaS metrics, **so that** I monitor the business.
- AC1: Total revenue + active centers + churn + funnel.

---

<a id="epic-16"></a>

## Epic 16 — SaaS & Subscriptions

### US-16.1 — Pick a plan (P0)
**As a** Center Owner, **I want** to pick a plan, **so that** I activate the features I need.
- AC1: Plans: Free / Basic / Pro / Enterprise.
- AC2: Upgrade / downgrade anytime.

### US-16.2 — Pay a SaaS subscription (P0)
**As a** Center Owner, **I want** to pay the SaaS subscription online, **so that** the service stays active.
- AC1: Monthly / yearly billing (yearly discounted).
- AC2: Subscription auto-renews unless cancelled.

### US-16.3 — Cancel a subscription (P1)
**As a** Center Owner, **I want** to cancel my subscription, **so that** I'm not auto-renewed.
- AC1: Service continues until the end of the paid period.

### US-16.4 — Plan limits enforcement (P0)
**As a** System, **I want** to enforce plan limits, **so that** users don't exceed them.
- AC1: Block exceeding student count, storage, branch count.
- AC2: Clear message recommending an upgrade.

### US-16.5 — Subscription invoices (P1)
**As a** Center Owner, **I want** SaaS invoices, **so that** I keep them for accounting.
- AC1: Each invoice downloadable as PDF.

---

<a id="epic-17"></a>

## Epic 17 — Permissions & Audit

### US-17.1 — Set Center Admin permissions (P0)
**As a** Center Owner, **I want** to set permissions per admin, **so that** I delegate appropriately.
- AC1: Permissions matrix view.
- AC2: Each permission as a checkbox.

### US-17.2 — Set Assistant permissions (P0)
**As a** Teacher, **I want** to set permissions for each assistant, **so that** I control their reach.
- AC1: Default: attendance + content upload + manual grade entry.

### US-17.3 — Audit log (P0)
**As a** Center Owner, **I want** to see the audit log, **so that** I track sensitive actions.
- AC1: Records: user, action, entity, time, IP, before/after.
- AC2: Search and filter.

### US-17.4 — Enforce permissions in the UI (P0)
**As a** System, **I want** to hide unauthorized features, **so that** access is controlled.
- AC1: Hide buttons + restrict APIs.
- AC2: Permission check in the backend, not just the UI.

---

<a id="epic-18"></a>

## Epic 18 — Disputes & Edge Cases

### US-18.1 — Open a refund dispute (P0)
**As a** Student / Parent, **I want** to open a refund dispute, **so that** Super Admin investigates.
- AC1: Form: amount + reason + evidence (photos / receipts).
- AC2: Routed to Super Admin Dashboard.

### US-18.2 — Open a service-quality dispute (P1)
**As a** Student / Parent, **I want** to file a complaint about service, **so that** the issue is addressed.
- AC1: Reason + evidence.
- AC2: Status tracking.

### US-18.3 — Report misconduct (P0)
**As any user**, **I want** to report misconduct, **so that** the platform takes action.
- AC1: Anonymous option.
- AC2: Strict confidentiality.

### US-18.4 — Manage disputes (P0)
**As a** Super Admin, **I want** to review disputes, **so that** I resolve them.
- AC1: Dashboard listing all disputes.
- AC2: Status: New / In Review / Resolved / Rejected.

### US-18.5 — Center closure (P0)
**As a** Center Owner, **I want** to close my center, **so that** operations end cleanly.
- AC1: Mandatory refund for the unconsumed period.
- AC2: Notification to all students and parents.

### US-18.6 — Auto-downgrade to Free Tier (P0)
**As a** System, **I want** to auto-downgrade to Free Tier when a subscription expires, **so that** the center keeps operating with limits.
- AC1: Notification to the owner.
- AC2: Disable features above Free Tier.

### US-18.7 — Anonymize a deleted account (P0)
**As a** System, **I want** to anonymize PII on account deletion, **so that** privacy laws are respected.
- AC1: Replace name / email / mobile with "Deleted User".
- AC2: Keep records for the center's statistics.

### US-18.8 — Anti-fraud: phone uniqueness (P0)
**As a** System, **I want** to enforce phone uniqueness, **so that** I prevent multi-accounting.
- AC1: Reject duplicate registration.
- AC2: Clear message.

---

**End of file — USER-STORIES.md**

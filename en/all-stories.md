# 📚 All User Stories — Simplified (7 Entities)

> **Language**: English | **Arabic**: [`@docs/ar/all-stories.md`](../ar/all-stories.md)
> **Last Updated**: 2026-04-28 | **Total**: 161 stories

> **Note**: This is a consolidated simplified file. For full details (Validation Rules, Error Messages, UI Hints, complete Edge Cases) see the dedicated entity file.

---

## 🗂️ Entities Index

| # | Entity | Count | Full File |
|:-:|---|:-:|---|
| 1 | Attendance | 23 | [`attendance.md`](attendance.md) |
| 2 | Assignment | 25 | [`assignment.md`](assignment.md) |
| 3 | Exam | 28 | [`exam.md`](exam.md) |
| 4 | Question_Bank | 22 | [`question-bank.md`](question-bank.md) |
| 5 | Notification | 22 | [`notification.md`](notification.md) |
| 6 | Activity_Log | 21 | [`activity-log.md`](activity-log.md) |
| 7 | Student_Lead | 20 | [`student-lead.md`](student-lead.md) |

**Priority**: 🔴 MVP | 🟡 Phase 2

---

# 1️⃣ Attendance (23)

**Decisions**: Status (present/absent only) | Mode (Onsite QR + Manual) | Configurable Grace Period | No edits after session | No Geofencing.

| ID | Title | Story (As/I want/So that) | Permissions | Pri |
|---|---|---|---|:-:|
| AT-01 | Assistant attendance permission | Teacher controls if assistant can record attendance — ON by default + Toggle | Teacher | 🔴 |
| AT-02 | Grace Period | Owner sets grace minutes in center settings (default 10, range 0-30) | Owner | 🔴 |
| AT-03 | Dynamic QR | Teacher generates a fresh QR per session — valid for session + grace + refresh button | Teacher / Assistant | 🔴 |
| AT-04 | Student scans QR | Student scans QR from app/web — valid token + enrolled = present automatically | Student | 🔴 |
| AT-05 | Manual recording | Teacher records attendance manually for students without phones — Roster table + Toggle | Teacher / Assistant | 🔴 |
| AT-06 | Lock record after session | After session_end + grace, records become read-only — no edits from teacher | 🤖 System | 🔴 |
| AT-07 | Center Admin edits (exceptional) | Edit a wrong record with mandatory Reason + logged in Activity_Log | Center Admin / Owner | 🔴 |
| AT-08 | Block QR for cancelled session | If Session.status=cancelled, scan fails + Toast | 🤖 System | 🔴 |
| AT-09 | Substitute Teacher | Center Admin appoints substitute, uses same QR/Manual flow | Center Admin | 🔴 |
| AT-10 | Student views their record | "My Attendance": table with Group/Date/Status + total stats (X/Y, Z%) | Student | 🔴 |
| AT-11 | Parent views child's attendance | Same as AT-10 but for linked children | Parent | 🔴 |
| AT-12 | Absence notification to parent | Sent after record locks (In-App + Email) — Body: "Your child missed group X session" | 🤖 System | 🔴 |
| AT-13 | Consecutive absence alert | After 3 consecutive absences, critical notification to parent | 🤖 System | 🔴 |
| AT-14 | Cancelled session notification | To students and parents immediately (In-App + Email) | 🤖 System | 🔴 |
| AT-15 | Teacher views attendance rates | Table: Student/Attended/Total/% — sort by % | Teacher | 🔴 |
| AT-16 | Owner attendance report | Dashboard with averages, trends, low attenders + filters | Owner | 🔴 |
| AT-17 | CSV Export | Teacher downloads group attendance CSV by date range | Teacher / Owner | 🔴 |
| AT-18 | Block non-authenticated | Routes protected + cross-tenant isolation (student of A can't see B's records) | ❌ Visitor | 🔴 |
| AT-19 | Block overdue student | If Subscription.status=suspended, QR scan fails + "Subscription suspended" message | 🤖 System | 🔴 |
| AT-20 | Delete withdrawn student data after 6 months | Background job after Enrollment.left_at + 180 days | 🤖 System | 🔴 |
| AT-21 | Offline sync | Local cache (IndexedDB) + sync when internet returns + "Pending" indicator | Teacher / Assistant | 🔴 |
| AT-22 | Notify teacher if forgot to open session | After 10 mins from session_start without opening, notification | 🤖 System | 🔴 |
| AT-23 | Bulk import | ❌ Rejected per original decision (no Bulk operations) | — | ❌ |

---

# 2️⃣ Assignment (25)

**Decisions**: Type (platform submission - image/PDF) | Files (5 × 5MB) | Late (Hard Cutoff) | Resubmission (allowed before grading) | Grading (X/Y, no text feedback).

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| AS-01 | Assistant create permission | OFF by default | Teacher | 🔴 |
| AS-02 | Teacher creates Assignment | Form: title + description + deadline + total_grade + attachments(max 3) — draft/publish | Teacher / Assistant | 🔴 |
| AS-03 | Description + attachments | description (rich, max 2000) + 3 files max (PDF/Image/Video link) | Teacher / Assistant | 🔴 |
| AS-04 | Save as draft | status=draft, hidden from students, freely editable | Teacher / Assistant | 🔴 |
| AS-05 | Publish | status=published + notification to students | Teacher / Assistant | 🔴 |
| AS-06 | Student views Assignments | Tabs: Pending/Submitted/Graded/Missed + counter | Student | 🔴 |
| AS-07 | Student opens assignment | Details + countdown + attachments + Submit button | Student | 🔴 |
| AS-08 | Upload image/PDF | max 5 files × 5MB, JPG/PNG/PDF, progress indicator | Student | 🔴 |
| AS-09 | Resubmission before grading | If graded_at=null, replace allowed | Student | 🔴 |
| AS-10 | Hard Cutoff | If now() > deadline, API rejects | 🤖 System | 🔴 |
| AS-11 | Missed registration | Background job after deadline sets score=0 | 🤖 System | 🔴 |
| AS-12 | Teacher views submissions | Table: Student/Submitted At/Files/Status + filters | Teacher | 🔴 |
| AS-13 | Notification on publish | "📚 New Assignment: {Title}" (In-App + Email) | 🤖 System | 🔴 |
| AS-14 | 24h reminder before deadline | Sent only to students who haven't submitted | 🤖 System | 🔴 |
| AS-15 | Teacher grades | Modal: files preview + score input (0-total_grade) | Teacher / Assistant | 🔴 |
| AS-16 | Grade notification to parent | "📊 Your child's score in {Title}: X/Y" after grading | 🤖 System | 🔴 |
| AS-17 | Missed notification to parent | Critical after deadline + 1 hour | 🤖 System | 🔴 |
| AS-18 | Student views their result | Score (X/Y) + percentage + timestamps | Student | 🔴 |
| AS-19 | Parent views grades | List of all assignments — can't open submission details | Parent | 🔴 |
| AS-20 | Edit before first submission | If 0 submissions, free edit; otherwise only deadline (extend) | Teacher / Assistant | 🔴 |
| AS-21 | Teacher deletes Assignment | Soft delete 30 days + strong confirm if submissions exist + notification to students | Teacher | 🔴 |
| AS-22 | Block overdue from submitting | Same logic as AT-19 | 🤖 System | 🔴 |
| AS-23 | Block Visitor / non-enrolled | Visitor → login, Student not enrolled → 404 | ❌ Visitor | 🔴 |
| AS-24 | Resume upload | Resumable chunked upload + auto retry | Student | 🔴 |
| AS-25 | Delete withdrawn data after 6 months | Deletes files from R2 + records | 🤖 System | 🔴 |

---

# 3️⃣ Exam (28)

**Decisions**: Template + Attempt | Lazy generation | Online only | MCQ + True/False | Single attempt | Timer + Random shuffle | Hard Cutoff + Auto-Submit | Auto-Save + server-side timer | Configurable feedback.

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| EX-01 | Assistant create permission | OFF by default | Teacher | 🔴 |
| EX-02 | Teacher creates Exam | Form: name + opens/closes + duration + total_grade + num_questions + bank ref + shuffle + feedback | Teacher / Assistant | 🔴 |
| EX-03 | Link Exam to bank + filters | Filters: Difficulty + Tags only (no Lesson/Chapter) + live counter | Teacher / Assistant | 🔴 |
| EX-04 | Save Exam as draft | status=draft | Teacher / Assistant | 🔴 |
| EX-05 | Publish Exam | scheduled or active per opens_at | Teacher / Assistant | 🔴 |
| EX-06 | Notification on exam open | To all group students (In-App + Email) | 🤖 System | 🔴 |
| EX-07 | Student views and starts Exam | 4 tabs (Available/Upcoming/Ended/Results) + confirmation before start | Student | 🔴 |
| EX-08 | Lazy Generation | When student clicks "Start" — creates ExamAttempt + question snapshot | 🤖 System | 🔴 |
| EX-09 | Random Shuffle | shuffle_questions + shuffle_choices flags, deterministic per attempt | 🤖 System | 🔴 |
| EX-10 | Timer | Sticky header + server-side time + color coding (green/yellow/red) | Student | 🔴 |
| EX-11 | Auto-Save | Save on change with debounce 300ms + retry 3x on disconnect | Student | 🔴 |
| EX-12 | Submit | Confirmation dialog + summary + auto-grading immediately | Student | 🔴 |
| EX-13 | Hard Cutoff + Auto-Submit | Backend job every minute + unanswered = wrong | 🤖 System | 🔴 |
| EX-14 | Auto-Grading | score = (correct/total) × total_grade — 2 decimals | 🤖 System | 🔴 |
| EX-15 | Feedback Timing | immediate / after_close (teacher chooses) | 🤖 System | 🔴 |
| EX-16 | Feedback Mode | full / wrong_only / score_only | 🤖 System | 🔴 |
| EX-17 | Missed registration | Background job after closes_at — score=0 + critical notification to parent | 🤖 System | 🔴 |
| EX-18 | Student views their result | Score + percentage + feedback per mode + Print-friendly | Student | 🔴 |
| EX-19 | Parent views child's score | List with scores — can't open answer details | Parent | 🔴 |
| EX-20 | Teacher views all results | Table with filters/sort + click opens attempt details | Teacher / Assistant | 🔴 |
| EX-21 | Exam analytics | Average, hardest question, score distribution | Teacher | 🟡 |
| EX-22 | Edit before first attempt | If attempts=0, free edit | Teacher / Assistant | 🔴 |
| EX-23 | Extend closes_at | Can extend only (not shorten) + notification to students | Teacher / Assistant | 🔴 |
| EX-24 | Delete Exam | Strong confirm if attempts exist + soft delete 30 days | Teacher / Owner | 🔴 |
| EX-25 | Resume after disconnect | Same snapshot + saved answers + timer continues from server time (lost time not refunded) | Student | 🔴 |
| EX-26 | Block overdue | Same logic as AT-19 | 🤖 System | 🔴 |
| EX-27 | Block Visitor / non-enrolled | Visitor → login, Student not enrolled → 404 | ❌ Visitor | 🔴 |
| EX-28 | Delete withdrawn ExamAttempts after 6 months | Background job | 🤖 System | 🔴 |

---

# 4️⃣ Question_Bank (22)

**Decisions**: Teacher-Owned only (Private) | Multiple banks per teacher (unlimited) | MCQ + True/False only | MCQ choices (2-6) | Question fields: text + choices + difficulty + tags + image + explanation (no Lesson/Chapter) | Manual only (no Bulk Import) | Re-grading Phase 2.

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| QB-01 | Assistant manage permission | `question_bank.manage` OFF by default | Teacher | 🔴 |
| QB-02 | Create bank | Form: name (3-100) + description (optional) | Teacher / Assistant | 🔴 |
| QB-03 | List of banks | Cards: name + description + question count + difficulty distribution | Teacher / Assistant | 🔴 |
| QB-04 | Edit name/description | Same form as create | Teacher / Assistant | 🔴 |
| QB-05 | Delete bank | Block if Exam active + soft delete 30 days | Teacher / Owner | 🔴 |
| QB-06 | Add MCQ question | text + choices(2-6) + correct + difficulty + tags + image + explanation | Teacher / Assistant | 🔴 |
| QB-07 | Add True/False question | choices = ["True","False"] internally | Teacher / Assistant | 🔴 |
| QB-08 | Upload question image | JPG/PNG/WebP, max 2MB, max 2000x2000px on Cloudflare R2 | Teacher / Assistant | 🔴 |
| QB-09 | Edit question | Snapshot Protection + Warning if question is in active Exam | Teacher / Assistant | 🔴 |
| QB-10 | Delete question | Block if Exam active + soft delete 90 days | Teacher / Assistant | 🔴 |
| QB-11 | Preview question | Modal with student-style rendering + "Show Answer" toggle | Teacher / Assistant | 🔴 |
| QB-12 | Filter & Search | Filters: Difficulty + Type + Tags + free-text search | Teacher / Assistant | 🔴 |
| QB-13 | Stats panel | Total + difficulty distribution + type breakdown + top 5 tags | Teacher / Assistant | 🔴 |
| QB-14 | Sort & Pagination | 20 per page + sort options | Teacher / Assistant | 🔴 |
| QB-15 | Tag management | Free input + autocomplete, max 10 tags × 30 char | Teacher / Assistant | 🔴 |
| QB-16 | Bulk edit tags | Multi-select + add/remove tag dialog | Teacher / Assistant | 🔴 |
| QB-17 | Bulk delete | Confirmation with protected count | Teacher / Assistant | 🔴 |
| QB-18 | Wrong question + Re-grade | Re-grade attempts + notify affected students | Teacher | 🟡 |
| QB-19 | Teacher account deletion | Banks transfer to Center Owner ownership automatically | 🤖 System / Owner | 🔴 |
| QB-20 | Empty bank linked to Exam | Block + warning | 🤖 System | 🔴 |
| QB-21 | Recovery from Soft Delete | "Archive" tab + restore button (30 days) | Teacher / Assistant | 🔴 |
| QB-22 | Block non-owner access | Cross-tenant: 404. Student/Parent: route hidden | ❌ Non-owner | 🔴 |

---

# 5️⃣ Notification (22)

**Decisions**: Channels (In-App + Email only) | Real-Time (Polling 30s) | Categories (critical/normal/marketing) | No User Preferences (except Marketing Unsubscribe) | Storage 30 days | Email Center Branded + Bilingual | Broadcasts (Owner/Admin → entire center, Teacher → their groups) | No Rate Limits, no Quiet Hours.

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| NT-01 | Schema | Table notifications: recipient, center, category, source, title_ar/en, body_ar/en, action_url, payload, is_read, email_status | 🤖 System | 🔴 |
| NT-02 | Polling unread count | GET /api/notifications/unread-count every 30s + stops when tab closes | Authenticated | 🔴 |
| NT-03 | Email Template | Center Branded (logo+name) + Bilingual + "Powered by Senters" footer + responsive | 🤖 System | 🔴 |
| NT-04 | Notifications page | Newest-first list + filter chips + pagination 20 + empty state | Authenticated | 🔴 |
| NT-05 | Bell icon + badge | Top Nav from any page + count + dropdown of last 5 + "View All" | Authenticated | 🔴 |
| NT-06 | Filter by category | All / Critical / Normal / Marketing / Unread | Authenticated | 🔴 |
| NT-07 | Mark all as read | UPDATE all unread + counter back to 0 + confirmation if > 10 | Authenticated | 🔴 |
| NT-08 | Auto-mark on click | PATCH /read + redirect to action_url | Authenticated | 🔴 |
| NT-09 | Triggers from Attendance | absent / threshold / cancelled session (see AT-12,13,14) | 🤖 System | 🔴 |
| NT-10 | Triggers from Assignment | published / reminder 24h / graded / missed | 🤖 System | 🔴 |
| NT-11 | Triggers from Exam | opened / missed / cancelled / extended | 🤖 System | 🔴 |
| NT-12 | Triggers from Payment | invoice created / due / overdue / confirmed / suspended | 🤖 System | 🔴 |
| NT-13 | Triggers from System events | new device login / password changed / account suspended | 🤖 System | 🔴 |
| NT-14 | Owner/Admin Broadcast to entire center | Form: title/body bilingual + category (Critical/Normal) + target audience + send_email | Owner / Admin | 🔴 |
| NT-15 | Teacher Broadcast to their groups | Same form but target = my groups + category=normal only | Teacher / Assistant | 🔴 |
| NT-16 | Recipient receives broadcast | In-App always + Email if send_email=true + 📢 icon | Recipients | 🔴 |
| NT-17 | Email Provider | SendGrid/SES/Resend (TBD) + BullMQ queue + retries (1m/5m/30m) + webhooks | 🤖 System | 🔴 |
| NT-18 | Marketing Unsubscribe | Footer link → JWT-token page → marketing_emails_enabled=false (Critical/Normal unaffected) | Recipient | 🔴 |
| NT-19 | Email Bounce handling | bounce_count >= 3 → email_invalid=true + In-App warning + stops delivery | 🤖 System | 🔴 |
| NT-20 | Account Deleted/Suspended | Pause all notifications + history persists (for recovery) | 🤖 System | 🔴 |
| NT-21 | Cross-Tenant Security | Every query filters by recipient + center_id IN linked_centers | 🤖 System | 🔴 |
| NT-22 | Auto-delete after 30 days | Daily background job 3am — DELETE WHERE created_at < NOW() - 30 days | 🤖 System | 🔴 |

---

# 6️⃣ Activity_Log (21)

**Decisions**: Critical Actions only | Viewers (Super Admin + Owner) | Retention 1 year | Strict Append-Only (DB-level) | Fields: Basic + Before/After + Reason | UI: Table + Filters + Drill-down | Export CSV (max 30d/50K) | Sync write | PII Hashing (SHA-256) | Edge Cases: System + Impersonation + Failed.

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| AL-01 | Schema | Table activity_logs: actor + impersonator + center + action + target + before/after + reason + ip + user_agent + status | 🤖 System | 🔴 |
| AL-02 | Sync Write helper | ActivityLog.write(tx, options) — hashes PII + injects ip/UA + insert | 🤖 System | 🔴 |
| AL-03 | Append-Only DB constraints | DB role: INSERT+SELECT only + triggers reject UPDATE/DELETE from app | 🤖 System | 🔴 |
| AL-04 | Authentication actions | login_success/failed, logout, password_changed, password_reset, email/phone_changed | 🤖 System | 🔴 |
| AL-05 | Permission changes | granted/revoked, role.assigned/removed, assistant.appointed/terminated — reason required for sensitive | 🤖 System | 🔴 |
| AL-06 | Entity CRUD | attendance/assignment/exam/bank/group/subject CRUD — reason required for delete | 🤖 System | 🔴 |
| AL-07 | Payment actions | invoice/payment/payout/subscription — always sync — reason required for refund/dispute | 🤖 System | 🔴 |
| AL-08 | System auto-actions | exam.auto_submitted, assignment.auto_missed, subscription.auto_suspended... — actor=null | 🤖 System | 🔴 |
| AL-09 | Super Admin cross-tenant view | Table: Date/Center/Actor/Action/Target/IP/Status | Super Admin | 🔴 |
| AL-10 | Owner views their center log | Same table without Center column, filter by current_owner.center_id | Owner | 🔴 |
| AL-11 | Filters & Search | Date range, actor, action type, target, status + free-text + URL params | Owner / Super Admin | 🔴 |
| AL-12 | Drill-down details modal | Actor + Target + Changes (diff) + Reason + Failure reason + Impersonator | Owner / Super Admin | 🔴 |
| AL-13 | CSV Export | from_date/to_date + filters → R2 signed URL + email if > 30s — max 30d / 50K | Owner / Super Admin | 🔴 |
| AL-14 | Rate limiting Export | 5/day Owner, 20/day Super Admin | 🤖 System | 🔴 |
| AL-15 | PII Hashing | SHA-256 + per-field salt for password/email/phone/national_id/payment_card... | 🤖 System | 🔴 |
| AL-16 | Cross-Tenant isolation | Every query filters by center_id + 403 if not center owner | Owner / Super Admin | 🔴 |
| AL-17 | Append-Only enforcement | ORM model readonly + DB triggers + retention job writes purge record | 🤖 System | 🔴 |
| AL-18 | System Actions (no actor) | actor_user_id=null + payload: source/job_name + "Show System" filter | 🤖 System | 🔴 |
| AL-19 | Impersonation tracking | Schema ready (impersonator_user_id) — Feature Phase 2 | Super Admin | 🔴/🟡 |
| AL-20 | Failed Actions | login_failed, permission.denied, cross_tenant.access_denied, rate_limit.exceeded | 🤖 System | 🔴 |
| AL-21 | Retention job (1 year) | Daily 3am — DELETE > 365 days + writes purge record | 🤖 System | 🔴 |

---

# 7️⃣ Student_Lead (20)

**Decisions**: Public Visitor (no signup) | Minimal Form (Name + Phone + Subject) | Sources (Center/Group/Teacher Pages + Manual) | Workflow (New → Contacted → Converted/Lost) | Managers (Owner + Admin only) | Manual Conversion | Anti-Spam (IP Rate Limit) | Daily Digest Email | Retention 6 months for unconverted.

| ID | Title | Story | Permissions | Pri |
|---|---|---|---|:-:|
| SL-01 | Schema | Table student_leads: center + name + phone + subject + source + source_id + status + notes(jsonb) + ip + converted_user_id | 🤖 System | 🔴 |
| SL-02 | Lead Form Component | Reusable: name (2-100) + phone (Egyptian mobile) + subject + success message | Public | 🔴 |
| SL-03 | Lead from Center Page | "Request Info" button + form modal + insert + notification | Public Visitor | 🔴 |
| SL-04 | Lead from Group Page | "Join Group" — source=group_page + source_id=group + default_subject | Public Visitor | 🔴 |
| SL-05 | Lead from Teacher Page | "Request Lesson" — source=teacher_page + source_id=teacher | Public Visitor | 🔴 |
| SL-06 | Owner/Admin manual entry | Drawer form + source dropdown (Phone/Walk-in/WhatsApp) + initial note | Owner / Admin | 🔴 |
| SL-07 | Rate Limit by IP | 5/hour + 20/24h per IP — Manual entries unaffected | 🤖 System | 🔴 |
| SL-08 | Leads list | Table: Date/Name/Phone/Subject/Source/Status/Actions + counters in header | Owner / Admin | 🔴 |
| SL-09 | Filters & Search | Status + Source + Date range + Source detail + free-text search + URL params | Owner / Admin | 🔴 |
| SL-10 | Lead Detail Page | Header + info + quick actions + notes timeline + add note + visitor metadata | Owner / Admin | 🔴 |
| SL-11 | Change Status | new ↔ contacted ↔ lost (one-way from converted) + lost → new within 7d | Owner / Admin | 🔴 |
| SL-12 | Add Notes | textarea + add — immutable after addition + auto-notes for status changes | Owner / Admin | 🔴 |
| SL-13 | Convert to Student | Form: pre-filled lead + group + parent phone + initial fee → create user + OTP + enrollment | Owner / Admin | 🔴 |
| SL-14 | Conversion to existing user | If phone exists, link to existing user (instead of create) + add enrollment | Owner / Admin | 🔴 |
| SL-15 | Daily Digest Email | Cron 8pm — aggregate new leads per center + email + In-App notification | 🤖 System | 🔴 |
| SL-16 | Duplicate Detection | Same phone within 30 days for same center → merge to original + auto-note | 🤖 System | 🔴 |
| SL-17 | Multi-Center Lead | Same phone for different centers → 2 independent leads, each center sees its own | 🤖 System | 🔴 |
| SL-18 | Cross-Tenant isolation | Query filters by center_id + 404 for cross-tenant access | Owner / Admin | 🔴 |
| SL-19 | Visitor abandons form | No data saved + no save draft + form starts empty on reload | 🤖 System | 🔴 |
| SL-20 | Retention job (6 months) | Daily 3am — DELETE WHERE status IN (new, lost) AND created_at < NOW() - 180d. Converted retained forever | 🤖 System | 🔴 |

---

## 📌 Total Summary

| Entity | MVP | Phase 2 | Total |
|---|:-:|:-:|:-:|
| Attendance | 23 | 0 | 23 |
| Assignment | 25 | 0 | 25 |
| Exam | 27 | 1 | 28 |
| Question_Bank | 21 | 1 | 22 |
| Notification | 22 | 0 | 22 |
| Activity_Log | 20 | 1* | 21 |
| Student_Lead | 20 | 0 | 20 |
| **Total** | **158** | **3** | **161** |

\* AL-19 schema MVP, feature Phase 2.

---

## 🔗 References

- **Full PRD**: `@docs/PRD-EN.md`
- **Data Model**: `@docs/DATA-MODEL.md`
- **Permissions Matrix**: `@docs/PERMISSIONS-MATRIX.md`
- **Workflows**: `@docs/WORKFLOWS.md`
- **Edge Cases**: `@docs/EDGE-CASES.md`
- **Roadmap**: `@docs/ROADMAP.md`

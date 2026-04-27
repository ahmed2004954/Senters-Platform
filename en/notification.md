# 🔔 User Stories — Entity: Notification

> **Language**: English
> **Arabic Version**: [`@docs/ar/notification.md`](../ar/notification.md)
> **Last Updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Notification** entity = a cross-cutting notification system serving every entity (Attendance, Assignment, Exam, Payment, Content, etc.). It manages:
1. **Storage** of notifications in DB.
2. **Delivery** through channels (In-App + Email).
3. **Read State** (read/unread).
4. **Bilingual Templates** (Ar + En).
5. **Broadcasts** (manual announcements by Owner/Admin/Teacher).
6. **Auto Cleanup** after 30 days.

Each Notification:
- Belongs to **one user** (recipient_user_id) and **one center** (center_id).
- Carries: `Notification_ID, recipient_user_id, center_id, category, title_ar, title_en, body_ar, body_en, action_url, payload (JSON), is_read, created_at, read_at, sent_via_email, email_status`.

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Channels (MVP)** | In-App + Email only |
| **Real-Time mechanism** | Polling (every 30 seconds) |
| **Categories** | 3 categories: `critical` / `normal` / `marketing` |
| **User Preferences** | None (Marketing-only Unsubscribe) |
| **Storage Period** | 30 days |
| **Read/Unread** | Yes + Mark all + Auto on click |
| **Email Template** | Center Branded + "Powered by Senters" |
| **Language** | Bilingual (Ar + En in same message) |
| **Broadcasts** | Owner/Admin → entire center, Teacher → their groups |
| **Rate Limits** | None |
| **Quiet Hours** | None |

---

## 🗂️ Stories Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | NT-01 | Notification Schema (Data Model) | 🔴 MVP |
| 2 | NT-02 | Polling mechanism for unread count | 🔴 MVP |
| 3 | NT-03 | Email Template (Center Branded + Bilingual) | 🔴 MVP |
| 4 | NT-04 | User views Notifications page | 🔴 MVP |
| 5 | NT-05 | Bell icon + Unread badge | 🔴 MVP |
| 6 | NT-06 | Filter by category | 🔴 MVP |
| 7 | NT-07 | Mark all as read | 🔴 MVP |
| 8 | NT-08 | Auto-mark-as-read on click | 🔴 MVP |
| 9 | NT-09 | Triggers from Attendance entity | 🔴 MVP |
| 10 | NT-10 | Triggers from Assignment entity | 🔴 MVP |
| 11 | NT-11 | Triggers from Exam entity | 🔴 MVP |
| 12 | NT-12 | Triggers from Payment entity | 🔴 MVP |
| 13 | NT-13 | Triggers from System events | 🔴 MVP |
| 14 | NT-14 | Owner/Admin sends broadcast to entire center | 🔴 MVP |
| 15 | NT-15 | Teacher sends broadcast to their groups | 🔴 MVP |
| 16 | NT-16 | Recipient receives broadcast | 🔴 MVP |
| 17 | NT-17 | Email Provider integration | 🔴 MVP |
| 18 | NT-18 | Unsubscribe link in Marketing emails | 🔴 MVP |
| 19 | NT-19 | Email Bounce handling | 🔴 MVP |
| 20 | NT-20 | Account Deleted/Suspended → stop notifications | 🔴 MVP |
| 21 | NT-21 | Cross-Tenant Security | 🔴 MVP |
| 22 | NT-22 | Auto-delete notifications after 30 days | 🔴 MVP |

---

# 🅰️ Setup & Infrastructure

## NT-01 — Notification Schema (Data Model) 🔴

**As a** Backend Developer
**I want** a unified notification schema
**So that** every entity uses it consistently.

### Acceptance Criteria

- **AC-1** — Table `notifications`:
  ```
  - id (UUID, PK)
  - recipient_user_id (FK → users.id, indexed)
  - center_id (FK → centers.id, indexed)
  - category: enum('critical', 'normal', 'marketing')
  - source_type: enum('attendance', 'assignment', 'exam', 'payment', 'system', 'broadcast')
  - source_id (UUID, nullable) — reference to the original entity
  - title_ar (varchar 200)
  - title_en (varchar 200)
  - body_ar (text)
  - body_en (text)
  - action_url (varchar 500, nullable) — deep link when user clicks
  - payload (jsonb) — extra data (e.g., exam_id, student_id)
  - is_read (boolean, default false, indexed)
  - read_at (timestamp, nullable)
  - sent_via_email (boolean, default false)
  - email_status: enum('pending', 'sent', 'delivered', 'bounced', 'failed') (nullable)
  - email_message_id (varchar, nullable) — from provider
  - created_at (timestamp, indexed)
  ```
- **AC-2** — Indexes:
  - `(recipient_user_id, is_read, created_at DESC)` — for unread query
  - `(center_id, created_at DESC)` — for broadcast queries
  - `(created_at)` — for cleanup job
- **AC-3** — `sent_via_email` is `true` only for `critical` and `marketing` categories. `normal` is In-App only.

### Permissions

- 🤖 System (Schema)

### Notes

- The `payload` JSON stores notification context (e.g., `{"exam_id": "...", "score": 85}`).
- The `action_url` directs the user to the related page on click.

---

## NT-02 — Polling mechanism for unread count 🔴

**As a** Frontend
**I want** to know the user's unread notification count
**So that** I can display a bell badge.

### Acceptance Criteria

- **AC-1** — `Given` user is logged-in, `Then` Front-end polls every 30 seconds:
  - `GET /api/notifications/unread-count`
  - Response: `{"count": 5}`
- **AC-2** — `Given` user is on Notifications page, `Then` Front-end performs full fetch instead of count:
  - `GET /api/notifications?page=1&limit=20`
  - Response: paginated list.
- **AC-3** — Polling stops when the user closes the tab (Page Visibility API).
- **AC-4** — Polling resumes when the user returns to the tab.

### Validation Rules

- Endpoint is protected (must be authenticated).
- Cross-tenant isolation: user only sees their own notifications (where `recipient_user_id = current_user.id`).

### Permissions

- ✅ All authenticated users

### UI Hints

- Polling interval fixed at 30s. Tunable later if performance is poor.

### Notes

- Phase 2: may switch to WebSocket / SSE.
- Backend response is lightweight (count only) — won't impact performance.

---

## NT-03 — Email Template (Center Branded + Bilingual) 🔴

**As a** Platform
**I want** a unified email template
**So that** every center sends professional emails.

### Acceptance Criteria

- **AC-1** — Email template HTML contains:
  - **Header**: Center logo + Center name (from `Center.name`).
  - **Body**: Title + Body (Ar on top + En below, separated by a divider).
  - **Action Button**: if there's an `action_url`, a large CTA button.
  - **Footer**:
    - "Powered by Senters" + small logo.
    - Email date.
    - If category = `marketing`: "Unsubscribe" button.
- **AC-2** — Template is responsive (works on mobile + desktop email clients).
- **AC-3** — All static text in the template itself (not in body) is bilingual. Footer:
  - "هذا الإيميل تم إرساله من {Center Name} عبر منصة Senters"
  - "This email was sent by {Center Name} via Senters Platform"
- **AC-4** — Email subject = title_ar + " | " + title_en (truncated).

### Validation Rules

- Logo size: max 200x80px (required in Center settings).
- Center name: 1-100 chars.

### Permissions

- 🤖 System

### UI Hints

- Use MJML or React Email for the template.
- Test on Gmail / Outlook / Yahoo / Apple Mail.

### Notes

- Phase 2: center can customize colors/font in template.

---

# 🅱️ User Notifications Page

## NT-04 — User views Notifications page 🔴

**As a** User (any role)
**I want** to see all my notifications in an organized page
**So that** I can track what matters.

### Acceptance Criteria

- **AC-1** — `Given` I clicked the bell icon or visited `/notifications`, `Then` a page appears with:
  - Header: "الإشعارات | Notifications" + "Mark all as read" button
  - Filter chips: All / Critical / Normal / Marketing / Unread (see NT-06)
  - Notification list sorted Newest first
- **AC-2** — Each notification card has:
  - Icon by source (Attendance: 📅 / Exam: 📝 / Payment: 💰 / Broadcast: 📢)
  - Title (Ar + En on two lines or via tab)
  - Body (truncated, expandable)
  - Time ("منذ ساعتين" / "2 hours ago")
  - Indicator (blue dot) if unread.
  - Action button if there's an `action_url`.
- **AC-3** — Pagination: 20 per page.
- **AC-4** — Empty state: "مفيش إشعارات | No notifications".

### Permissions

- ✅ All authenticated users (own notifications only)

### UI Hints

- Newest at top.
- Unread cards with light background (highlight).
- Clean spacing.

---

## NT-05 — Bell icon + Unread badge 🔴

**As a** User
**I want** to see the new notifications count from any page
**So that** I don't miss anything.

### Acceptance Criteria

- **AC-1** — Bell icon visible in Top Nav from any authenticated page.
- **AC-2** — `Given` `unread_count > 0`, `Then` red badge with count above the bell.
  - If > 99: shows "99+".
- **AC-3** — `Given` I clicked the bell, `Then`:
  - A small dropdown shows the latest 5 unread (Quick Preview).
  - "View All" button → `/notifications`.

### Permissions

- ✅ All authenticated users

### UI Hints

- Pulse animation if new unread (last minute).
- Sound notification (optional) — kept OFF by default.

---

## NT-06 — Filter by category 🔴

**As a** User
**I want** to filter my notifications
**So that** I can find what I need.

### Acceptance Criteria

- **AC-1** — Filter chips above the list:
  - "الكل | All"
  - "الحرجة | Critical"
  - "العادية | Normal"
  - "تسويقية | Marketing"
  - "غير مقروءة | Unread"
- **AC-2** — `Given` I clicked a chip, `Then` Front-end requests:
  - `GET /api/notifications?filter={category}&page=1`
- **AC-3** — Active chip stays highlighted.
- **AC-4** — Counter next to each chip (for unread).

### Permissions

- ✅ All users

---

## NT-07 — Mark all as read 🔴

**As a** User
**I want** to mark all my notifications as read in one click
**So that** I clear the badge.

### Acceptance Criteria

- **AC-1** — `Given` I clicked "Mark all as read", `Then`:
  - Quick confirmation: "Mark {N} notifications as read?" (only if > 10)
  - If ≤ 10: executes immediately without confirmation.
- **AC-2** — Backend:
  - `UPDATE notifications SET is_read = true, read_at = NOW() WHERE recipient_user_id = ? AND is_read = false`
  - Returns: `{"updated_count": N}`
- **AC-3** — Front-end:
  - Refresh the list.
  - Badge counter reverts to 0.
  - Toast: "تم ✓ | Done ✓"

### Permissions

- ✅ All users (their own notifications)

---

## NT-08 — Auto-mark-as-read on click 🔴

**As a** User
**I want** notifications to auto-mark as read when I click them
**So that** I don't need to mark them manually.

### Acceptance Criteria

- **AC-1** — `Given` I clicked a notification card (or its action_url), `Then`:
  - Frontend: `PATCH /api/notifications/{id}/read`
  - `is_read = true`, `read_at = NOW()`
  - Indicator (blue dot) disappears.
- **AC-2** — If `action_url` exists, redirect to URL after marking.
- **AC-3** — If notification was already read, click does no request (no-op).

### Permissions

- ✅ All users

---

# 🅲 Automatic System Notifications

## NT-09 — Triggers from Attendance entity 🔴

**As a** System
**I want** to send automatic notifications for Attendance events
**So that** students and parents stay informed.

### Acceptance Criteria

- **AC-1** — Triggers from Attendance:
  - **Student Absent** → Parent (category: `critical`)
    - Title: "غياب ابنك | Your child was absent"
    - Body: "Your child {Name} did not attend group {Group} on {Date}"
  - **Absence Threshold** (3 consecutive absences) → Parent (`critical`)
    - "تنبيه: ابنك غاب 3 حصص متتالية | Alert: 3 consecutive absences"
  - **Cancelled Session** → Students + Parents (`critical`)
    - "Group {Group} session on {Date} has been cancelled"
- **AC-2** — Each trigger creates a new record in `notifications` and enqueues an Email job.

### Permissions

- 🤖 System

### Notes

- Details in `@docs/en/attendance.md` (AT-12, AT-13, AT-14).

---

## NT-10 — Triggers from Assignment entity 🔴

**As a** System
**I want** to send notifications for Assignment events
**So that** students and parents stay informed.

### Acceptance Criteria

- **AC-1** — Triggers from Assignment:
  - **Assignment Published** → Student (`normal`)
    - "📚 New Assignment: {Title}"
  - **Reminder 24h before deadline** → Student (`normal`) — only if not yet submitted
    - "⏰ {Title} deadline in 24 hours"
  - **Assignment Graded** → Parent (`normal`)
    - "📊 Your child's score in {Title}: {X/Y}"
  - **Assignment Missed** → Parent (`critical`)
    - "⚠️ Your child did not submit {Title}. Score is 0"
- **AC-2** — Details: see `@docs/en/assignment.md`.

### Permissions

- 🤖 System

---

## NT-11 — Triggers from Exam entity 🔴

**As a** System
**I want** to send notifications for Exam events
**So that** students and parents stay informed.

### Acceptance Criteria

- **AC-1** — Triggers from Exam:
  - **Exam Opened** → Student (`critical`)
    - "📝 Exam {Title} is open. Timer is {duration} minutes"
  - **Exam Missed** → Parent (`critical`)
    - "⚠️ Your child did not enter exam {Title}. Score is 0"
  - **Exam Cancelled** → Student + Parent (`critical`)
    - "Exam {Title} has been cancelled"
  - **Exam Extended (closes_at)** → Student (`normal`)
    - "Exam {Title} extended to {new closes_at}"
- **AC-2** — Details: see `@docs/en/exam.md`.

### Permissions

- 🤖 System

---

## NT-12 — Triggers from Payment entity 🔴

**As a** System
**I want** to send notifications for Payment events
**So that** invoices and subscriptions are tracked.

### Acceptance Criteria

- **AC-1** — Triggers from Payment:
  - **Invoice Created** → Parent (`normal`)
    - "💰 New invoice for {Group}: {amount}"
  - **Payment Due (3 days before)** → Parent (`critical`)
    - "⏰ {Group} invoice due in 3 days"
  - **Payment Overdue** → Parent + Student (`critical`)
    - "❗ {Group} invoice is overdue. Subscription will suspend in {grace} days"
  - **Payment Confirmed** → Parent (`normal`)
    - "✅ Payment of {amount} received"
  - **Subscription Suspended** → Parent + Student (`critical`)
    - "Your subscription in {Group} is suspended. Pay to continue"
- **AC-2** — Details: see `@docs/PRD-EN.md` Phase 6/7.

### Permissions

- 🤖 System

---

## NT-13 — Triggers from System events 🔴

**As a** System
**I want** to send notifications for security and account events
**So that** the user stays informed.

### Acceptance Criteria

- **AC-1** — Triggers:
  - **Login from new device** → User (`critical`)
    - "🔒 New login from {Device} in {Location}. If this isn't you, reset your password"
  - **Password Changed** → User (`critical`)
    - "✅ Password has been changed"
  - **Account Suspended** → User (`critical`)
    - "Your account is suspended. Contact the center"
  - **Profile Updated** → User (`normal`)
    - "Your account details have been updated"
- **AC-2** — System events do not depend on center_id (cross-system).

### Permissions

- 🤖 System

---

# 🅳 Broadcasts

## NT-14 — Owner/Admin sends broadcast to entire center 🔴

**As a** Center Owner / Admin
**I want** to send an announcement to all users in my center
**So that** I share a general message.

### Acceptance Criteria

- **AC-1** — `Given` I am in `Center Management → Announcements`, `When` I click "New Announcement", `Then` a form opens:
  - `title_ar` (required — 5-200 chars)
  - `title_en` (required — 5-200 chars)
  - `body_ar` (required — 10-2000 chars)
  - `body_en` (required — 10-2000 chars)
  - `category` (radio: Critical / Normal — no Marketing from admin)
  - `target_audience` (radio: All Users / Parents Only / Students Only / Teachers Only)
  - `send_email` (checkbox — default ON if Critical, OFF if Normal)
- **AC-2** — `Given` I clicked "Send", `Then`:
  - Confirmation: "Send to {N} users. Confirm?"
- **AC-3** — `Given` "Confirm", `Then`:
  - Backend job fetches matching users.
  - Inserts into `notifications` for each user.
  - If `send_email = true`, enqueues email jobs.
  - Toast: "Sent to {N} users ✓"
- **AC-4** — Logged in `Activity_Log` (action: `broadcast.sent`).

### Validation Rules

| Field | Rule |
|---|---|
| `title_ar`, `title_en` | 5-200 chars |
| `body_ar`, `body_en` | 10-2000 chars |
| `target_audience` | enum value |

### Error Messages

| Reason | Message |
|---|---|
| Short title | "Title must be at least 5 chars" |
| Empty body | "Announcement body must be at least 10 chars" |

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ Teacher (uses NT-15)
- ❌ Assistant / Student / Parent

### UI Hints

- Preview before send (shows the announcement as the recipient sees it).
- Counter "Reaches {N} users" updates live based on target_audience.

### Notes

- No Schedule in MVP (announcement goes out immediately).
- Phase 2: Schedule + Edit/Delete sent broadcasts.

---

## NT-15 — Teacher sends broadcast to their groups 🔴

**As a** Teacher
**I want** to send an announcement to my groups' students
**So that** I share a message.

### Acceptance Criteria

- **AC-1** — `Given` I am in the `My Groups` page, `When` I click "Group Announcement", `Then` same form as NT-14 except:
  - `target_audience` = list of my groups (multi-select)
  - target matches students in selected groups
  - No "All Users" — Teacher is restricted to their groups.
- **AC-2** — `category` can only be `normal` (no Critical — Critical is for admin).
- **AC-3** — Email optional (checkbox OFF by default).
- **AC-4** — Logged in `Activity_Log`.

### Permissions

- ✅ Teacher (for their groups)
- ✅ Assistant (if permission is ON — see AT-01 / EX-01 / QB-01)
- ❌ Others

### UI Hints

- Group selector multi-select.
- Counter "Reaches {N} students".

---

## NT-16 — Recipient receives broadcast 🔴

**As a** Recipient (Student/Parent/Teacher)
**I want** to receive announcements
**So that** I stay updated on the center.

### Acceptance Criteria

- **AC-1** — `Given` Owner/Admin/Teacher sent a broadcast, `Then` every recipient receives:
  - In-App (always)
  - Email (if `send_email = true`)
- **AC-2** — Notification on the Notifications page:
  - Icon: 📢 (broadcast)
  - Source: "Announcement from {sender_role}: {sender_name}"
- **AC-3** — Action URL = full announcement page (if long).

### Permissions

- ✅ Recipients (per target_audience)

---

# 🅴 Email Delivery

## NT-17 — Email Provider integration 🔴

**As a** Backend
**I want** to use a reliable email provider
**So that** emails arrive without spam.

### Acceptance Criteria

- **AC-1** — Backend uses an email provider (SendGrid / AWS SES / Resend — TBD).
- **AC-2** — Email job queue (BullMQ on Redis):
  - Queue: `email-notifications`
  - Worker: reads job, renders template, sends via provider.
- **AC-3** — Retry policy:
  - 3 retries with exponential backoff (1m, 5m, 30m).
  - After 3 failures, job moves to DLQ + `Notification.email_status = 'failed'`.
- **AC-4** — Webhook from provider:
  - `delivered` → `email_status = 'delivered'`
  - `bounced` → `email_status = 'bounced'` + trigger NT-19
  - `spam_complaint` → `email_status = 'failed'` + log
- **AC-5** — Email rate (for safety):
  - Provider quota: 1000 emails/hour in MVP (scales with growth).

### Permissions

- 🤖 System

### Notes

- Email provider TBD: candidates SendGrid / AWS SES / Resend / Postmark.
- Domain verification + SPF + DKIM + DMARC for the center (custom domain) — Phase 2.
- In MVP: all emails from `noreply@senters.app` with "via Senters" branding.

---

## NT-18 — Unsubscribe link in Marketing emails 🔴

**As a** Recipient
**I want** to unsubscribe from marketing emails
**So that** I don't get spam.

### Acceptance Criteria

- **AC-1** — `Given` email category = `marketing`, `Then` Footer contains "Unsubscribe | إلغاء الاشتراك" button.
- **AC-2** — `Given` Recipient clicked Unsubscribe, `Then`:
  - Browser opens `https://senters.app/unsubscribe?token={JWT}`
  - Page confirms: "تم إلغاء اشتراكك في الإيميلات التسويقية ✓"
  - `User.marketing_emails_enabled = false`
- **AC-3** — `Given` `marketing_emails_enabled = false`, `Then` no marketing emails get sent to the user from any other center either.
- **AC-4** — User can re-enable from Settings.
- **AC-5** — Critical/Normal emails are unaffected (compliance: transactional, not marketing).

### Permissions

- ✅ Recipient (themselves)

### Error Messages

| Reason | Message |
|---|---|
| Token expired | "Link expired. Go to Settings → Notifications" |
| Invalid token | "Invalid link" |

### Notes

- Legal requirements: GDPR + CAN-SPAM Act.
- Logged in `Activity_Log` (action: `marketing_unsubscribed`).

---

# 🅵 Edge Cases

## NT-19 — Email Bounce handling 🔴

**As a** Platform
**I want** to handle emails that failed to deliver
**So that** we alert the user.

### Acceptance Criteria

- **AC-1** — `Given` Provider sent webhook `bounced` for an email, `Then`:
  - `Notification.email_status = 'bounced'`
  - `User.email_bounce_count += 1`
- **AC-2** — `Given` `email_bounce_count >= 3`, `Then`:
  - `User.email_invalid = true`
  - User receives In-App notification (`critical`):
    - "📧 Your email ({email}) is not receiving messages. Update it in Settings"
  - Backend stops email delivery for this user (only In-App remains).
- **AC-3** — `Given` user updated their email, `Then`:
  - `email_bounce_count = 0`
  - `email_invalid = false`
  - Email delivery resumes.

### Permissions

- 🤖 System

### Notes

- Logged in `Activity_Log` (action: `email.bounced` + `email.invalid_marked`).

---

## NT-20 — Account Deleted/Suspended → stop notifications 🔴

**As a** Platform
**I want** to stop notifications for inactive accounts
**So that** we don't send spam.

### Acceptance Criteria

- **AC-1** — `Given` `User.status = 'deleted'` (soft delete), `Then`:
  - Queued notifications for the user are cancelled.
  - No new emails sent.
  - User's Notifications history persists (for recovery if they return).
- **AC-2** — `Given` `User.status = 'suspended'`, `Then`:
  - Only suspension-related notifications are sent.
  - Marketing/Normal are paused.
- **AC-3** — `Given` user returns (`status = 'active'`), `Then` notifications resume.
- **AC-4** — `Given` `User.status = 'hard_deleted'` (after 90 days), `Then`:
  - All notifications for the user are deleted from DB.

### Permissions

- 🤖 System

---

## NT-21 — Cross-Tenant Security 🔴

**As a** Platform
**I want** to ensure notifications don't leak between centers
**So that** privacy is preserved.

### Acceptance Criteria

- **AC-1** — Every notification must carry a `center_id`.
- **AC-2** — API endpoint:
  - `GET /api/notifications` filters by `recipient_user_id = current_user.id` AND `center_id IN (current_user.linked_centers)`.
  - A user in 3 centers sees notifications from all 3.
- **AC-3** — If a user is removed from a center (left), they don't see that center's notifications (filter by active centers).
- **AC-4** — Admin in Center A cannot view or send notifications to Center B.

### Permissions

- 🤖 System

### Error Messages

| Reason | Message |
|---|---|
| Cross-tenant access | "Not found" (404) |

---

## NT-22 — Auto-delete notifications after 30 days 🔴

**As a** Platform
**I want** to delete old notifications
**So that** the DB doesn't slow down.

### Acceptance Criteria

- **AC-1** — Background job (daily):
  - `DELETE FROM notifications WHERE created_at < NOW() - INTERVAL '30 days'`
- **AC-2** — Job logs: "Deleted {N} notifications older than 30 days".
- **AC-3** — Hard delete (no soft).
- **AC-4** — If notifications relate to Critical events that need longer retention (e.g., legal documentation), they migrate to an archive table before deletion (Phase 2).

### Permissions

- 🤖 System

### Notes

- Cron schedule: daily 3am (off-peak).

---

## 🔗 Dependencies & References

- `@docs/en/attendance.md` — Triggers from Attendance (NT-09)
- `@docs/en/assignment.md` — Triggers from Assignment (NT-10)
- `@docs/en/exam.md` — Triggers from Exam (NT-11)
- `@docs/PRD-EN.md` — Phase 10 (Communications & Notifications)
- `@docs/DATA-MODEL.md` — Domain 7 — `Notification`
- `@docs/PERMISSIONS-MATRIX.md` — Section 🔔 Notifications (to be added)

---

## 📌 MVP Scope Summary

| Category | Stories | Priority |
|---|:-:|---|
| Setup & Infrastructure | 3 | 🔴 |
| User Page | 5 | 🔴 |
| Auto System Triggers | 5 | 🔴 |
| Broadcasts | 3 | 🔴 |
| Email Delivery | 2 | 🔴 |
| Edge Cases | 4 | 🔴 |
| **Total** | **22** | **All MVP** |

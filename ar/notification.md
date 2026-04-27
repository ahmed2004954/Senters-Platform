# 🔔 User Stories — Entity: Notification (الإشعارات)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/notification.md`](../en/notification.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Notification** entity = نظام إشعارات cross-cutting بيخدم كل الـ entities (Attendance, Assignment, Exam, Payment, Content, إلخ). بيدير:
1. **Storage** للإشعارات في DB.
2. **Delivery** عبر قنوات (In-App + Email).
3. **Read State** (read/unread).
4. **Templates** ثنائية اللغة (Ar + En).
5. **Broadcasts** (إعلانات يدوية من Owner/Admin/Teacher).
6. **Auto Cleanup** بعد 30 يوم.

كل Notification:
- بينتمي لـ **مستخدم واحد** (recipient_user_id) و **سنتر واحد** (center_id).
- بيحمل: `Notification_ID, recipient_user_id, center_id, category, title_ar, title_en, body_ar, body_en, action_url, payload (JSON), is_read, created_at, read_at, sent_via_email, email_status`.

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **Channels (MVP)** | In-App + Email بس |
| **Real-Time Mechanism** | Polling (كل 30 ثانية) |
| **Categories** | 3 فئات: `critical` / `normal` / `marketing` |
| **User Preferences** | مفيش (Marketing فقط لها Unsubscribe) |
| **Storage Period** | 30 يوم |
| **Read/Unread** | Yes + Mark all + Auto on click |
| **Email Template** | Center Branded + "Powered by Senters" |
| **Language** | Bilingual (Ar + En في نفس الرسالة) |
| **Broadcasts** | Owner/Admin → كل السنتر، Teacher → مجموعاته |
| **Rate Limits** | مفيش |
| **Quiet Hours** | مفيش |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | NT-01 | Notification Schema (Data Model) | 🔴 MVP |
| 2 | NT-02 | Polling mechanism لـ unread count | 🔴 MVP |
| 3 | NT-03 | Email Template (Center Branded + Bilingual) | 🔴 MVP |
| 4 | NT-04 | المستخدم يشوف Notifications page | 🔴 MVP |
| 5 | NT-05 | Bell icon + Unread badge | 🔴 MVP |
| 6 | NT-06 | Filter بـ category | 🔴 MVP |
| 7 | NT-07 | Mark all as read | 🔴 MVP |
| 8 | NT-08 | Auto-mark-as-read on click | 🔴 MVP |
| 9 | NT-09 | Triggers من Attendance entity | 🔴 MVP |
| 10 | NT-10 | Triggers من Assignment entity | 🔴 MVP |
| 11 | NT-11 | Triggers من Exam entity | 🔴 MVP |
| 12 | NT-12 | Triggers من Payment entity | 🔴 MVP |
| 13 | NT-13 | Triggers من System events | 🔴 MVP |
| 14 | NT-14 | Owner/Admin يبعت broadcast لكل السنتر | 🔴 MVP |
| 15 | NT-15 | Teacher يبعت broadcast لمجموعاته | 🔴 MVP |
| 16 | NT-16 | Recipient يستقبل broadcast | 🔴 MVP |
| 17 | NT-17 | Email Provider integration | 🔴 MVP |
| 18 | NT-18 | Unsubscribe link في Marketing emails | 🔴 MVP |
| 19 | NT-19 | Email Bounce handling | 🔴 MVP |
| 20 | NT-20 | Account Deleted/Suspended → stop notifications | 🔴 MVP |
| 21 | NT-21 | Cross-Tenant Security | 🔴 MVP |
| 22 | NT-22 | حذف notifications بعد 30 يوم | 🔴 MVP |

---

# 🅰️ Setup & Infrastructure

## NT-01 — Notification Schema (Data Model) 🔴

**As a** Backend Developer
**I want** schema موحّد للإشعارات
**So that** كل الـ entities تستخدمه بنفس الطريقة.

### Acceptance Criteria

- **AC-1** — Table `notifications`:
  ```
  - id (UUID, PK)
  - recipient_user_id (FK → users.id, indexed)
  - center_id (FK → centers.id, indexed)
  - category: enum('critical', 'normal', 'marketing')
  - source_type: enum('attendance', 'assignment', 'exam', 'payment', 'system', 'broadcast')
  - source_id (UUID, nullable) — reference for the original entity
  - title_ar (varchar 200)
  - title_en (varchar 200)
  - body_ar (text)
  - body_en (text)
  - action_url (varchar 500, nullable) — deep link لما المستخدم يضغط
  - payload (jsonb) — extra data (مثل exam_id, student_id)
  - is_read (boolean, default false, indexed)
  - read_at (timestamp, nullable)
  - sent_via_email (boolean, default false)
  - email_status: enum('pending', 'sent', 'delivered', 'bounced', 'failed') (nullable)
  - email_message_id (varchar, nullable) — من الـ provider
  - created_at (timestamp, indexed)
  ```
- **AC-2** — Indexes:
  - `(recipient_user_id, is_read, created_at DESC)` — لـ unread query
  - `(center_id, created_at DESC)` — لـ broadcast queries
  - `(created_at)` — للـ cleanup job
- **AC-3** — `sent_via_email` يكون `true` للـ category `critical` و الـ Marketing بس. الـ `normal` يكون In-App بس.

### Permissions

- 🤖 System (Schema)

### Notes

- الـ `payload` JSON بيحفظ context للإشعار (مثلاً: `{"exam_id": "...", "score": 85}`).
- الـ `action_url` بيوجّه المستخدم للصفحة المعنية لما يضغط.

---

## NT-02 — Polling mechanism لـ unread count 🔴

**As a** Frontend
**I want** أعرف عدد الـ unread notifications للمستخدم
**So that** أعرض bell badge.

### Acceptance Criteria

- **AC-1** — `Given` المستخدم logged-in، `Then` Front-end يعمل request كل 30 ثانية:
  - `GET /api/notifications/unread-count`
  - Response: `{"count": 5}`
- **AC-2** — `Given` المستخدم في صفحة Notifications، `Then` Front-end يعمل full fetch بدل count:
  - `GET /api/notifications?page=1&limit=20`
  - Response: list مع pagination.
- **AC-3** — Polling يتوقف لما المستخدم يقفل التاب (Page Visibility API).
- **AC-4** — Polling يستأنف لما المستخدم يرجع للتاب.

### Validation Rules

- Endpoint محمي (لازم authenticated).
- Cross-tenant isolation: المستخدم يشوف notifications بتاعته بس (where `recipient_user_id = current_user.id`).

### Permissions

- ✅ كل المستخدمين Authenticated

### UI Hints

- Polling interval ثابت 30s. ممكن يتعدّل لاحقاً لو الأداء بطيء.

### Notes

- Phase 2: ممكن نحوّل لـ WebSocket / SSE.
- Backend response خفيف (count بس) — مش هيأثر على الأداء.

---

## NT-03 — Email Template (Center Branded + Bilingual) 🔴

**As a** Platform
**I want** template موحّد للإيميلات
**So that** كل السنترات تبعت إيميلات احترافية.

### Acceptance Criteria

- **AC-1** — Email template HTML بيحتوي على:
  - **Header**: Logo السنتر + اسم السنتر (من `Center.name`).
  - **Body**: Title + Body (Ar فوق + En تحت، مفصولين بخط).
  - **Action Button**: لو في `action_url`، زرار CTA كبير.
  - **Footer**:
    - "Powered by Senters" + لوغو صغير.
    - تاريخ الإيميل.
    - لو category = `marketing`: زرار "Unsubscribe".
- **AC-2** — Template responsive (يشتغل على mobile + desktop email clients).
- **AC-3** — كل النصوص في الـ template نفسه (مش في الـ body) bilingual. Footer:
  - "هذا الإيميل تم إرساله من {Center Name} عبر منصة Senters"
  - "This email was sent by {Center Name} via Senters Platform"
- **AC-4** — Email subject = title_ar + " | " + title_en (truncated).

### Validation Rules

- Logo size: max 200x80px (إجباري في الـ Center settings).
- Center name: 1-100 char.

### Permissions

- 🤖 System

### UI Hints

- استخدم MJML أو React Email للـ template.
- Test على Gmail / Outlook / Yahoo / Apple Mail.

### Notes

- Phase 2: السنتر يقدر يعدّل colors/font في template.

---

# 🅱️ User Notifications Page

## NT-04 — المستخدم يشوف Notifications page 🔴

**As a** User (any role)
**I want** أشوف كل إشعاراتي في صفحة منظمة
**So that** أتابع المهم.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت على bell icon أو دخلت `/notifications`، `Then` تظهر صفحة فيها:
  - Header: "الإشعارات | Notifications" + زرار "Mark all as read"
  - Filter chips: All / Critical / Normal / Marketing / Unread (راجع NT-06)
  - List of notifications مرتبة Newest first
- **AC-2** — كل notification card فيها:
  - Icon حسب الـ source (Attendance: 📅 / Exam: 📝 / Payment: 💰 / Broadcast: 📢)
  - Title (Ar + En على سطرين أو tab)
  - Body (truncated، expandable)
  - Time ("منذ ساعتين" / "2 hours ago")
  - Indicator (نقطة زرقا) لو unread.
  - Action button لو في `action_url`.
- **AC-3** — Pagination: 20 per page.
- **AC-4** — Empty state: "مفيش إشعارات | No notifications".

### Permissions

- ✅ كل المستخدمين Authenticated (لـ notifications بتاعتهم بس)

### UI Hints

- Newest at top.
- Unread cards بـ background فاتح (highlight).
- Clean spacing.

---

## NT-05 — Bell icon + Unread badge 🔴

**As a** User
**I want** أشوف عدد الإشعارات الجديدة من أي صفحة
**So that** ما أفوّتش حاجة.

### Acceptance Criteria

- **AC-1** — Bell icon ظاهر في الـ Top Nav من أي صفحة authenticated.
- **AC-2** — `Given` `unread_count > 0`، `Then` Badge أحمر بالعدد فوق الـ bell.
  - لو > 99: يظهر "99+".
- **AC-3** — `Given` ضغطت على bell، `Then`:
  - Dropdown صغير يظهر فيه آخر 5 unread (Quick Preview).
  - زرار "View All" → `/notifications`.

### Permissions

- ✅ كل المستخدمين Authenticated

### UI Hints

- Pulse animation لو في unread جديدة (آخر دقيقة).
- Sound notification (اختياري) — تركتها OFF بالديفولت.

---

## NT-06 — Filter بـ category 🔴

**As a** User
**I want** أفلتر إشعاراتي
**So that** ألاقي اللي محتاجه.

### Acceptance Criteria

- **AC-1** — Filter chips فوق الـ list:
  - "الكل | All"
  - "الحرجة | Critical"
  - "العادية | Normal"
  - "تسويقية | Marketing"
  - "غير مقروءة | Unread"
- **AC-2** — `Given` ضغطت chip، `Then` Front-end يعمل request:
  - `GET /api/notifications?filter={category}&page=1`
- **AC-3** — Active chip يبقى highlighted.
- **AC-4** — Counter بجوار كل chip (للـ unread).

### Permissions

- ✅ كل المستخدمين

---

## NT-07 — Mark all as read 🔴

**As a** User
**I want** أعلّم كل إشعاراتي كـ مقروءة دفعة واحدة
**So that** أنظف الـ badge.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "Mark all as read"، `Then`:
  - Confirmation سريع: "هتعلم {N} إشعار كـ مقروء؟" (بس لو > 10)
  - لو ≤ 10: يتنفّذ مباشرة بدون confirmation.
- **AC-2** — Backend:
  - `UPDATE notifications SET is_read = true, read_at = NOW() WHERE recipient_user_id = ? AND is_read = false`
  - Returns: `{"updated_count": N}`
- **AC-3** — Front-end:
  - Refresh للـ list.
  - Badge counter يرجع لـ 0.
  - Toast: "تم ✓ | Done ✓"

### Permissions

- ✅ كل المستخدمين (لـ notifications بتاعتهم)

---

## NT-08 — Auto-mark-as-read on click 🔴

**As a** User
**I want** الإشعار يبقى مقروء أوتوماتيك لما أضغط عليه
**So that** ما اضطرش أعلّمه يدوي.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت على notification card (أو على action_url)، `Then`:
  - Frontend: `PATCH /api/notifications/{id}/read`
  - `is_read = true`, `read_at = NOW()`
  - Indicator (نقطة زرقا) يختفي.
- **AC-2** — لو في `action_url`، redirect للـ URL بعد التعليم.
- **AC-3** — لو الإشعار مقروء قبل كده، الـ click ما يعملش request (no-op).

### Permissions

- ✅ كل المستخدمين

---

# 🅲 Automatic System Notifications

## NT-09 — Triggers من Attendance entity 🔴

**As a** System
**I want** أبعت إشعارات تلقائية لأحداث Attendance
**So that** الطلاب وأولياء الأمور متابعين.

### Acceptance Criteria

- **AC-1** — Triggers من Attendance:
  - **Student Absent** → Parent (category: `critical`)
    - Title: "غياب ابنك | Your child was absent"
    - Body: "ابنك {Name} ما حضرش حصة {Group} اليوم {Date}"
  - **Absence Threshold** (3 غيابات متتالية) → Parent (`critical`)
    - "تنبيه: ابنك غاب 3 حصص متتالية | Alert: 3 consecutive absences"
  - **Cancelled Session** → Students + Parents (`critical`)
    - "تم إلغاء حصة {Group} يوم {Date}"
- **AC-2** — كل trigger بيكتب record جديد في `notifications` + يعمل enqueue للـ Email job.

### Permissions

- 🤖 System

### Notes

- التفاصيل في `@docs/ar/attendance.md` (AT-12, AT-13, AT-14).

---

## NT-10 — Triggers من Assignment entity 🔴

**As a** System
**I want** أبعت إشعارات لأحداث Assignment
**So that** الطلاب وأولياء الأمور متابعين.

### Acceptance Criteria

- **AC-1** — Triggers من Assignment:
  - **Assignment Published** → Student (`normal`)
    - "📚 واجب جديد: {Title} | New Assignment: {Title}"
  - **Reminder 24h before deadline** → Student (`normal`) — لو لسه ما سلّمش
    - "⏰ {Title} deadline في 24 ساعة"
  - **Assignment Graded** → Parent (`normal`)
    - "📊 درجة ابنك في {Title}: {X/Y}"
  - **Assignment Missed** → Parent (`critical`)
    - "⚠️ ابنك ما سلّمش واجب {Title}. الدرجة 0"
- **AC-2** — تفاصيل: راجع `@docs/ar/assignment.md`.

### Permissions

- 🤖 System

---

## NT-11 — Triggers من Exam entity 🔴

**As a** System
**I want** أبعت إشعارات لأحداث Exam
**So that** الطلاب وأولياء الأمور متابعين.

### Acceptance Criteria

- **AC-1** — Triggers من Exam:
  - **Exam Opened** → Student (`critical`)
    - "📝 امتحان {Title} فتح. التايمر {duration} دقيقة"
  - **Exam Missed** → Parent (`critical`)
    - "⚠️ ابنك ما دخلش امتحان {Title}. الدرجة 0"
  - **Exam Cancelled** → Student + Parent (`critical`)
    - "تم إلغاء امتحان {Title}"
  - **Exam Extended (closes_at)** → Student (`normal`)
    - "تم تمديد امتحان {Title} لـ {new closes_at}"
- **AC-2** — تفاصيل: راجع `@docs/ar/exam.md`.

### Permissions

- 🤖 System

---

## NT-12 — Triggers من Payment entity 🔴

**As a** System
**I want** أبعت إشعارات لأحداث Payment
**So that** الفواتير والإشتراكات تتابع.

### Acceptance Criteria

- **AC-1** — Triggers من Payment:
  - **Invoice Created** → Parent (`normal`)
    - "💰 فاتورة جديدة لـ {Group}: {amount}"
  - **Payment Due (3 days before)** → Parent (`critical`)
    - "⏰ فاتورة {Group} مستحقة بعد 3 أيام"
  - **Payment Overdue** → Parent + Student (`critical`)
    - "❗ فاتورة {Group} متأخرة. الاشتراك هيتوقف بعد {grace} يوم"
  - **Payment Confirmed** → Parent (`normal`)
    - "✅ تم استلام دفعتك بقيمة {amount}"
  - **Subscription Suspended** → Parent + Student (`critical`)
    - "اشتراكك في {Group} متوقف. سدّد للاستمرار"
- **AC-2** — تفاصيل: راجع `@docs/PRD-AR.md` Phase 6/7.

### Permissions

- 🤖 System

---

## NT-13 — Triggers من System events 🔴

**As a** System
**I want** أبعت إشعارات لأحداث الأمان والحساب
**So that** المستخدم متابع.

### Acceptance Criteria

- **AC-1** — Triggers:
  - **Login من device جديد** → User (`critical`)
    - "🔒 دخول جديد من {Device} في {Location}. لو مش انت، اعمل reset password"
  - **Password Changed** → User (`critical`)
    - "✅ تم تغيير كلمة السر"
  - **Account Suspended** → User (`critical`)
    - "حسابك متوقف. اتواصل مع السنتر"
  - **Profile Updated** → User (`normal`)
    - "تم تحديث بيانات حسابك"
- **AC-2** — System events ما تعتمدش على center_id (cross-system).

### Permissions

- 🤖 System

---

# 🅳 Broadcasts

## NT-14 — Owner/Admin يبعت broadcast لكل السنتر 🔴

**As a** Center Owner / Admin
**I want** أبعت إعلان لكل المستخدمين في سنتري
**So that** أوصل معلومة عامة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في `إدارة السنتر → الإعلانات`، `When` أضغط "إعلان جديد"، `Then` form يفتح:
  - `title_ar` (إجباري — 5-200 حرف)
  - `title_en` (إجباري — 5-200 حرف)
  - `body_ar` (إجباري — 10-2000 حرف)
  - `body_en` (إجباري — 10-2000 حرف)
  - `category` (radio: Critical / Normal — مفيش Marketing من الإدارة)
  - `target_audience` (radio: All Users / Parents Only / Students Only / Teachers Only)
  - `send_email` (checkbox — افتراضي ON لو Critical، OFF لو Normal)
- **AC-2** — `Given` ضغطت "إرسال"، `Then`:
  - Confirmation: "هترسل لـ {N} مستخدم. تأكيد؟"
- **AC-3** — `Given` "تأكيد"، `Then`:
  - Backend job يجيب الـ users المطابقين.
  - يعمل insert في `notifications` لكل user.
  - لو `send_email = true`، يعمل enqueue لـ email jobs.
  - Toast: "تم الإرسال لـ {N} مستخدم ✓"
- **AC-4** — يتسجّل في `Activity_Log` (action: `broadcast.sent`).

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `title_ar`, `title_en` | 5-200 حرف |
| `body_ar`, `body_en` | 10-2000 حرف |
| `target_audience` | enum value |

### Error Messages

| السبب | الرسالة |
|---|---|
| Title قصير | "العنوان لازم يكون 5 حروف على الأقل" |
| Body فاضي | "محتوى الإعلان لازم يكون 10 حروف على الأقل" |

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ Teacher (يستخدم NT-15)
- ❌ Assistant / Student / Parent

### UI Hints

- Preview قبل الإرسال (يعرض الإعلان زي ما المستلم هيشوفه).
- Counter "هيوصل لـ {N} مستخدم" يتحدّث live حسب target_audience.

### Notes

- مفيش Schedule في MVP (الإعلان يطلع فوراً).
- Phase 2: Schedule + Edit/Delete sent broadcasts.

---

## NT-15 — Teacher يبعت broadcast لمجموعاته 🔴

**As a** Teacher
**I want** أبعت إعلان لطلاب مجموعاتي
**So that** أوصلهم معلومة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة `مجموعاتي`، `When` أضغط "إعلان للمجموعة"، `Then` نفس form NT-14 لكن:
  - `target_audience` = list of my groups (multi-select)
  - target يتطابق مع students في الـ groups المختارة
  - مفيش "All Users" — Teacher مقيّد بمجموعاته.
- **AC-2** — `category` يقدر يكون `normal` بس (مش Critical — Critical للإدارة).
- **AC-3** — Email optional (checkbox OFF بالديفولت).
- **AC-4** — يتسجّل في `Activity_Log`.

### Permissions

- ✅ Teacher (لمجموعاته)
- ✅ Assistant (لو الصلاحية ON — راجع AT-01 / EX-01 / QB-01)
- ❌ غيرهم

### UI Hints

- Group selector multi-select.
- Counter "هيوصل لـ {N} طالب".

---

## NT-16 — Recipient يستقبل broadcast 🔴

**As a** Recipient (Student/Parent/Teacher)
**I want** أستقبل الإعلانات
**So that** أعرف أخبار السنتر.

### Acceptance Criteria

- **AC-1** — `Given` Owner/Admin/Teacher أرسل broadcast، `Then` كل recipient يستلم في:
  - In-App (دايماً)
  - Email (لو `send_email = true`)
- **AC-2** — Notification في صفحة Notifications:
  - Icon: 📢 (broadcast)
  - Source: "إعلان من {sender_role}: {sender_name}"
- **AC-3** — Action URL = صفحة الإعلان كاملة (لو طويل).

### Permissions

- ✅ Recipients (حسب target_audience)

---

# 🅴 Email Delivery

## NT-17 — Email Provider integration 🔴

**As a** Backend
**I want** أستخدم email provider موثوق
**So that** الإيميلات توصل بدون spam.

### Acceptance Criteria

- **AC-1** — Backend يستخدم email provider (SendGrid / AWS SES / Resend — TBD).
- **AC-2** — Email job queue (BullMQ على Redis):
  - Queue: `email-notifications`
  - Worker: يقرا الـ job، يعمل render للـ template، يبعت عبر provider.
- **AC-3** — Retry policy:
  - 3 retries مع exponential backoff (1m, 5m, 30m).
  - بعد 3 failures، job يروح لـ DLQ + `Notification.email_status = 'failed'`.
- **AC-4** — Webhook من provider:
  - `delivered` → `email_status = 'delivered'`
  - `bounced` → `email_status = 'bounced'` + trigger NT-19
  - `spam_complaint` → `email_status = 'failed'` + log
- **AC-5** — Email rate (للأمان):
  - Provider quota: 1000 emails/hour في MVP (يكبر مع الـ scale).

### Permissions

- 🤖 System

### Notes

- Email provider TBD: مرشحين SendGrid / AWS SES / Resend / Postmark.
- لازم Domain Verification + SPF + DKIM + DMARC للسنتر (custom domain) — Phase 2.
- في MVP: كل الإيميلات من `noreply@senters.app` بـ "via Senters" branding.

---

## NT-18 — Unsubscribe link في Marketing emails 🔴

**As a** Recipient
**I want** ألغي اشتراكي من الـ marketing emails
**So that** ما يجيليش spam.

### Acceptance Criteria

- **AC-1** — `Given` email category = `marketing`، `Then` Footer يحتوي على زرار "Unsubscribe | إلغاء الاشتراك".
- **AC-2** — `Given` Recipient ضغط على Unsubscribe، `Then`:
  - Browser يفتح `https://senters.app/unsubscribe?token={JWT}`
  - الصفحة تأكّد: "تم إلغاء اشتراكك في الإيميلات التسويقية ✓"
  - `User.marketing_emails_enabled = false`
- **AC-3** — `Given` `marketing_emails_enabled = false`، `Then` ما يتبعتش marketing emails من أي سنتر تاني للـ user.
- **AC-4** — User يقدر يفعّل تاني من Settings.
- **AC-5** — الـ Critical/Normal emails ما بتتأثرش (compliance: التواصل التجاري function، مش marketing).

### Permissions

- ✅ Recipient (انفسه)

### Error Messages

| السبب | الرسالة |
|---|---|
| Token expired | "الرابط منتهي. ادخل Settings → Notifications" |
| Invalid token | "الرابط غير صالح" |

### Notes

- متطلبات قانونية: GDPR + CAN-SPAM Act.
- يتسجّل في `Activity_Log` (action: `marketing_unsubscribed`).

---

# 🅵 Edge Cases

## NT-19 — Email Bounce handling 🔴

**As a** Platform
**I want** أتعامل مع emails فشلت في الوصول
**So that** ننبّه المستخدم.

### Acceptance Criteria

- **AC-1** — `Given` Provider بعت webhook `bounced` لـ email، `Then`:
  - `Notification.email_status = 'bounced'`
  - `User.email_bounce_count += 1`
- **AC-2** — `Given` `email_bounce_count >= 3`، `Then`:
  - `User.email_invalid = true`
  - الـ user يستلم In-App notification (`critical`):
    - "📧 إيميلك ({email}) ما بيوصلش له رسائل. حدّثه من Settings"
  - الـ Backend يوقف email delivery لهذا الـ user (يفضل بس In-App).
- **AC-3** — `Given` المستخدم حدّث الإيميل، `Then`:
  - `email_bounce_count = 0`
  - `email_invalid = false`
  - Email delivery يستأنف.

### Permissions

- 🤖 System

### Notes

- يتسجّل في `Activity_Log` (action: `email.bounced` + `email.invalid_marked`).

---

## NT-20 — Account Deleted/Suspended → stop notifications 🔴

**As a** Platform
**I want** أوقف الإشعارات للحسابات المتوقفة
**So that** ما نبعتش spam.

### Acceptance Criteria

- **AC-1** — `Given` `User.status = 'deleted'` (soft delete)، `Then`:
  - الـ Notifications المتراكمة في الـ queue للـ user يتم cancel.
  - لا email جديد يتبعت.
  - Notifications history للـ user تفضل (للـ recovery لو رجع).
- **AC-2** — `Given` `User.status = 'suspended'`، `Then`:
  - Notifications المتعلقة بـ suspension reason بس تتبعت.
  - Marketing/Normal تتجمد.
- **AC-3** — `Given` المستخدم رجع (`status = 'active'`)، `Then` notifications تستأنف.
- **AC-4** — `Given` `User.status = 'hard_deleted'` (after 90 days)، `Then`:
  - كل notifications للـ user تتمسح من DB.

### Permissions

- 🤖 System

---

## NT-21 — Cross-Tenant Security 🔴

**As a** Platform
**I want** أضمن إن الإشعارات ما تتسربش بين السنترات
**So that** privacy محفوظة.

### Acceptance Criteria

- **AC-1** — كل notification لازم تحمل `center_id`.
- **AC-2** — API endpoint:
  - `GET /api/notifications` يفلتر بـ `recipient_user_id = current_user.id` AND `center_id IN (current_user.linked_centers)`.
  - User في 3 سنترات يشوف notifications من كل الـ 3.
- **AC-3** — لو user اتشال من سنتر (left)، notifications من السنتر ده ما يشوفهاش (filter بـ active centers).
- **AC-4** — Admin من سنتر A ما يقدرش يشوف أو يبعت notifications لـ سنتر B.

### Permissions

- 🤖 System

### Error Messages

| السبب | الرسالة |
|---|---|
| Cross-tenant access | "غير موجود" (404) |

---

## NT-22 — حذف notifications بعد 30 يوم 🔴

**As a** Platform
**I want** أمسح الـ notifications القديمة
**So that** الـ DB ما يبقاش بطيء.

### Acceptance Criteria

- **AC-1** — Background job (يومي):
  - `DELETE FROM notifications WHERE created_at < NOW() - INTERVAL '30 days'`
- **AC-2** — Job يطبع log: "Deleted {N} notifications older than 30 days".
- **AC-3** — Hard delete (مفيش soft).
- **AC-4** — لو في notifications مرتبطة بـ Critical events محتاجة retention أطول (مثلاً للتوثيق القانوني)، تتنقل لـ archive table قبل الحذف (Phase 2).

### Permissions

- 🤖 System

### Notes

- Cron schedule: يومياً 3am (off-peak).

---

## 🔗 Dependencies & References

- `@docs/ar/attendance.md` — Triggers من Attendance (NT-09)
- `@docs/ar/assignment.md` — Triggers من Assignment (NT-10)
- `@docs/ar/exam.md` — Triggers من Exam (NT-11)
- `@docs/PRD-AR.md` — Phase 10 (Communications & Notifications)
- `@docs/DATA-MODEL.md` — Domain 7 — `Notification`
- `@docs/PERMISSIONS-MATRIX.md` — Section 🔔 Notifications (لازم نضيفه)

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup & Infrastructure | 3 | 🔴 |
| User Page | 5 | 🔴 |
| Auto System Triggers | 5 | 🔴 |
| Broadcasts | 3 | 🔴 |
| Email Delivery | 2 | 🔴 |
| Edge Cases | 4 | 🔴 |
| **الإجمالي** | **22** | **All MVP** |

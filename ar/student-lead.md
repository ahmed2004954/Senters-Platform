# 🎯 User Stories — Entity: Student_Lead (طلبات الالتحاق)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/student-lead.md`](../en/student-lead.md)
> **آخر تحديث**: 2026-04-28
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Student_Lead** entity = الزائر اللي بيعبّر عن اهتمامه بسنتر/مدرّس/مجموعة قبل ما يصبح طالب مسجّل. ده الـ **funnel** من الـ Marketplace لـ Enrollment الفعلي.

كل Lead:
- بينتمي لـ **سنتر واحد** (center_id) — لكن الـ visitor مش بالضرورة عنده حساب.
- بيحمل: `Lead_ID, center_id, name, phone, subject_of_interest, source, source_id, status, notes, ip_address, created_at, contacted_at, converted_at, converted_user_id`.
- مفيش `user_id` لما الـ visitor بدون حساب — بيتربط بـ user بس بعد الـ Conversion.

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **مين يقدّم Lead** | Public Visitor (بدون تسجيل) |
| **حقول الفورم** | Minimal: Name + Phone + Subject |
| **Sources** | Center Page + Group Page + Teacher Page + Manual entry |
| **Workflow** | New → Contacted → Converted/Lost (3 statuses) |
| **Managers** | Center Owner + Admin بس |
| **Conversion** | Manual (admin يضغط Convert) |
| **Anti-Spam** | Rate Limit by IP (max 5/hour) |
| **Notification** | Daily Digest Email لـ Owner/Admin |
| **Retention** | 6 شهور للـ unconverted (Converted تفضل دائم) |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | SL-01 | Student_Lead Schema (Data Model) | 🔴 MVP |
| 2 | SL-02 | Lead Form Component (reusable) | 🔴 MVP |
| 3 | SL-03 | Visitor يبعت Lead من Center Page | 🔴 MVP |
| 4 | SL-04 | Visitor يبعت Lead من Group Page | 🔴 MVP |
| 5 | SL-05 | Visitor يبعت Lead من Teacher Page | 🔴 MVP |
| 6 | SL-06 | Owner/Admin يضيف Lead يدوي | 🔴 MVP |
| 7 | SL-07 | Rate Limit by IP | 🔴 MVP |
| 8 | SL-08 | Owner/Admin يشوف Leads list | 🔴 MVP |
| 9 | SL-09 | Filters & Search | 🔴 MVP |
| 10 | SL-10 | Lead Detail Page | 🔴 MVP |
| 11 | SL-11 | تغيير Status (New → Contacted → Lost) | 🔴 MVP |
| 12 | SL-12 | إضافة Notes للـ Lead | 🔴 MVP |
| 13 | SL-13 | Convert Lead to Student (Manual) | 🔴 MVP |
| 14 | SL-14 | Conversion لـ user موجود (Existing User) | 🔴 MVP |
| 15 | SL-15 | Daily Digest Email للـ Owner/Admin | 🔴 MVP |
| 16 | SL-16 | Duplicate Lead Detection | 🔴 MVP |
| 17 | SL-17 | Multi-Center Lead | 🔴 MVP |
| 18 | SL-18 | Cross-Tenant isolation | 🔴 MVP |
| 19 | SL-19 | Visitor فاتت الفورم نص | 🔴 MVP |
| 20 | SL-20 | Retention job (6 months cleanup) | 🔴 MVP |

---

# 🅰️ Setup & Schema

## SL-01 — Student_Lead Schema (Data Model) 🔴

**As a** Backend Developer
**I want** schema موحّد للـ leads
**So that** كل الـ sources تستخدمه بنفس الطريقة.

### Acceptance Criteria

- **AC-1** — Table `student_leads`:
  ```
  - id (UUID, PK)
  - center_id (FK → centers.id, indexed) — السنتر اللي الـ lead جاي له
  - name (varchar 100, required)
  - phone (varchar 20, required, indexed)
  - subject_of_interest (varchar 200, required) — text أو reference لـ subject
  - source: enum('center_page', 'group_page', 'teacher_page', 'manual_entry')
  - source_id (UUID, nullable) — group_id أو teacher_id حسب الـ source
  - status: enum('new', 'contacted', 'converted', 'lost') (default 'new', indexed)
  - notes (jsonb, default []) — array of {note: text, by_user_id, created_at}
  - ip_address (inet, nullable) — لو public submission
  - user_agent (varchar 500, nullable)
  - referrer (varchar 500, nullable)
  - converted_user_id (FK → users.id, nullable) — لو status=converted
  - converted_at (timestamp, nullable)
  - contacted_at (timestamp, nullable) — أول مرة الـ status بقى 'contacted'
  - created_at (timestamp, indexed)
  - updated_at (timestamp)
  ```
- **AC-2** — Indexes:
  - `(center_id, status, created_at DESC)` — للـ Owner queries
  - `(phone, center_id)` — لـ Duplicate Detection
  - `(created_at)` — للـ retention job
- **AC-3** — Constraints:
  - `phone` validation: Egyptian mobile (010, 011, 012, 015) + 11 digits.
  - `status` transitions: مفيش `converted` → `lost` (one-way).

### Permissions

- 🤖 System (Schema)

### Notes

- مفيش `email` field في MVP (Minimal form).
- `notes` jsonb عشان نقدر نضيف notes متعددة بدون JOIN.

---

## SL-02 — Lead Form Component (reusable) 🔴

**As a** Frontend Developer
**I want** component موحّد للـ Lead form
**So that** أستخدمه في كل الـ pages.

### Acceptance Criteria

- **AC-1** — Component `<LeadForm />` يقبل props:
  - `center_id` (إجباري)
  - `source` (enum: 'center_page' | 'group_page' | 'teacher_page')
  - `source_id` (اختياري — لو group/teacher page)
  - `default_subject` (اختياري — pre-fill)
- **AC-2** — Form fields:
  - **الاسم | Name** (إجباري — 2-100 حرف)
  - **رقم الموبايل | Phone** (إجباري — Egyptian mobile validation)
  - **المادة | Subject** (إجباري — dropdown من subjects السنتر، أو text لو "أخرى")
- **AC-3** — Submit button: "ابعت الطلب | Send Request" — disabled لحد ما الفورم valid.
- **AC-4** — Success state:
  - Form يختفي.
  - Message: "✓ تم استلام طلبك. السنتر هيتواصل معاك قريب".
  - بدون redirect (الـ visitor يفضل في نفس الصفحة).
- **AC-5** — Error states:
  - Inline validation messages تحت كل field.
  - General error toast لو الـ submit فشل.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `name` | 2-100 حرف، Arabic + English allowed |
| `phone` | Egyptian mobile: ^01[0125][0-9]{8}$ |
| `subject_of_interest` | 2-200 حرف |

### Error Messages

| السبب | الرسالة |
|---|---|
| الاسم قصير | "الاسم لازم يكون حرفين على الأقل" |
| رقم غلط | "رقم الموبايل لازم يكون رقم مصري صحيح (مثال: 01012345678)" |
| المادة فاضية | "اختار المادة" |
| Rate limit hit | "تم استلام عدد كبير من الطلبات من شبكتك. حاول بعد ساعة" |

### Permissions

- ✅ Public (بدون تسجيل) — راجع SL-07 لـ rate limiting

### UI Hints

- Form بسيطة: 3 fields كبيرة + زرار submit واضح.
- Phone field بـ Egypt flag prefix.
- Subject dropdown مع "أخرى → text input" لو السنتر مش بيدرّس المادة.

---

# 🅱️ Lead Submission

## SL-03 — Visitor يبعت Lead من Center Page 🔴

**As a** Public Visitor
**I want** أبعت طلب التحاق لسنتر شفته في Marketplace
**So that** السنتر يتواصل معايا.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة سنتر (`/c/{center-slug}`)، `Then` يظهر زرار "اطلب معلومات | Request Info" واضح في hero section.
- **AC-2** — `When` أضغط الزرار، `Then` Modal يفتح فيه `<LeadForm source="center_page" />`.
- **AC-3** — `Given` ملأت الفورم وضغطت Submit، `Then`:
  - Backend يعمل Duplicate check (راجع SL-16).
  - لو مش Duplicate، insert في `student_leads` مع:
    - `center_id`
    - `source = 'center_page'`
    - `source_id = null`
    - `status = 'new'`
    - `ip_address` + `user_agent` + `referrer`
- **AC-4** — Backend يبعت notification (راجع SL-15).
- **AC-5** — Front-end يعرض success message.

### Validation Rules

- نفس SL-02.
- Cross-tenant isolation: lead يتربط بالـ center الصح من الـ URL.

### Permissions

- ✅ Public Visitor

### UI Hints

- زرار "Request Info" بـ primary color + hover effect.
- Modal animated open/close.

---

## SL-04 — Visitor يبعت Lead من Group Page 🔴

**As a** Public Visitor
**I want** أبعت طلب التحاق لمجموعة محددة
**So that** السنتر يعرف أنا مهتم بالمجموعة دي.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة مجموعة (`/c/{center}/g/{group-slug}`)، `Then` يظهر زرار "انضم للمجموعة | Join Group".
- **AC-2** — `When` أضغط، `Then` Modal بـ `<LeadForm source="group_page" source_id="{group_id}" default_subject="{group.subject_name}" />`.
- **AC-3** — `Given` Submit، `Then` يتسجّل lead بـ:
  - `source = 'group_page'`
  - `source_id = group_id`
  - `subject_of_interest = group.subject_name` (pre-filled، قابل للتعديل).
- **AC-4** — في صفحة الـ Lead detail عند الـ Owner، يظهر link للـ group اللي اتضربت.

### Permissions

- ✅ Public Visitor

### Notes

- لو الـ group `enrollment_open = false` (مغلق)، الزرار يبقى disabled مع رسالة: "المجموعة دي غير متاحة للتسجيل حالياً".

---

## SL-05 — Visitor يبعت Lead من Teacher Page 🔴

**As a** Public Visitor
**I want** أبعت طلب لمدرّس محدد
**So that** السنتر يحط الـ lead على المدرّس ده.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة مدرّس (`/c/{center}/t/{teacher-slug}`)، `Then` يظهر زرار "اطلب درس | Request Lesson".
- **AC-2** — `When` أضغط، `Then` Modal بـ `<LeadForm source="teacher_page" source_id="{teacher_id}" />`.
- **AC-3** — `Given` Submit، `Then`:
  - `source = 'teacher_page'`
  - `source_id = teacher_id`
- **AC-4** — في الـ Lead detail، link للـ teacher profile.

### Permissions

- ✅ Public Visitor

### Notes

- المدرّس نفسه ما يشوفش الـ lead في MVP (Owner/Admin فقط — راجع SL-08).

---

## SL-06 — Owner/Admin يضيف Lead يدوي 🔴

**As a** Center Owner / Admin
**I want** أضيف lead يدوي (مكالمة، walk-in)
**So that** كل الـ leads في مكان واحد.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة Leads، `When` أضغط "Add Lead Manually"، `Then` form يفتح بنفس fields الـ public form + extra:
  - **الاسم** (إجباري)
  - **الموبايل** (إجباري)
  - **المادة** (إجباري)
  - **Source**: "Phone Call" / "Walk-in" / "WhatsApp" / "Other"
  - **Initial Note** (اختياري — يتسجّل كـ first note)
- **AC-2** — `Given` Submit، `Then`:
  - Lead يتسجّل بـ `source = 'manual_entry'`
  - `source_id = null`
  - أول note يحمل `by_user_id = current_admin.id` + النص.
- **AC-3** — Center Admin/Owner يقدر بعدها يحدّث status طبيعي.

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ Teacher / Assistant / Student / Parent

### UI Hints

- Form بسيطة في drawer من الجنب.
- Pre-fill الـ source dropdown على "Phone Call" بالديفولت.

### Notes

- يتسجّل في `Activity_Log` (action: `lead.created_manual`).

---

## SL-07 — Rate Limit by IP 🔴

**As a** Platform
**I want** أمنع spam الـ leads
**So that** السنترات ما تتلخبطش.

### Acceptance Criteria

- **AC-1** — Rate limit:
  - **Per IP**: max 5 leads / 1 hour.
  - **Per IP**: max 20 leads / 24 hours.
- **AC-2** — `Given` IP وصل للـ limit، `Then`:
  - Backend response: 429 Too Many Requests.
  - Frontend: "تم استلام عدد كبير من الطلبات من شبكتك. حاول بعد ساعة".
- **AC-3** — Counter يعمل reset بعد الفترة (sliding window).
- **AC-4** — Manual entries (SL-06) **مش متأثرة** بالـ rate limit (Owner/Admin authenticated).

### Permissions

- 🤖 System

### Notes

- استخدم Redis للـ counters.
- يتسجّل في Activity_Log (action: `lead.rate_limited`) مع IP.

---

# 🅲 Lead Management

## SL-08 — Owner/Admin يشوف Leads list 🔴

**As a** Center Owner / Admin
**I want** أشوف كل الـ leads بتاعتي
**So that** أتابع.

### Acceptance Criteria

- **AC-1** — `Given` أنا في `إدارة السنتر → Leads`، `Then` table فيها:
  - **Date**: متى وصل الـ lead
  - **Name**: اسم الـ visitor
  - **Phone**: clickable لفتح call أو WhatsApp
  - **Subject**: المادة
  - **Source**: badge ملوّن (Center / Group / Teacher / Manual)
  - **Status**: badge ملوّن (New=أزرق / Contacted=أصفر / Converted=أخضر / Lost=رمادي)
  - **Actions**: زرار Edit / Convert / Mark Lost
- **AC-2** — Default sort: Newest first.
- **AC-3** — Default filter: New + Contacted (الـ active leads). الـ Converted/Lost في tab منفصل.
- **AC-4** — Pagination: 20 per page.
- **AC-5** — Counters في الـ header:
  - "New: X | Contacted: Y | Converted (this month): Z | Lost: W"

### Permissions

- ✅ Center Owner
- ✅ Center Admin
- ❌ غيرهم

### UI Hints

- Phone column: click → opens `tel:` link (mobile) أو copies to clipboard (desktop).
- Status badges مع icons.

---

## SL-09 — Filters & Search 🔴

**As a** Owner / Admin
**I want** أفلتر leads
**So that** ألاقي اللي محتاجه.

### Acceptance Criteria

- **AC-1** — Filter chips:
  - **Status**: All / New / Contacted / Converted / Lost
  - **Source**: All / Center / Group / Teacher / Manual
  - **Date Range**: Today / Last 7 / Last 30 / Custom
  - **Source Detail**: لو اخترت "Group" → dropdown بمجموعاتي
- **AC-2** — Search bar: free-text في `name`, `phone`, `subject_of_interest`, `notes`.
- **AC-3** — URL params: filters تنحفظ في URL (deep linkable).
- **AC-4** — Live counter: "{N} matching".

### Permissions

- ✅ Owner / Admin

### UI Hints

- Reset filters button.
- Highlight matches في search results.

---

## SL-10 — Lead Detail Page 🔴

**As a** Owner / Admin
**I want** أشوف تفاصيل lead معيّن
**So that** أتعامل معاه.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت row في الـ list، `Then` تفتح صفحة detail (أو drawer كبيرة):
  - **Header**: Name + Status badge + Phone (callable)
  - **Info**: Subject + Source (clickable لو group/teacher) + Created date
  - **Quick Actions**: Mark Contacted / Convert / Mark Lost / Delete
  - **Notes Timeline**: list of notes مع by_user + timestamp + text
  - **Add Note**: textarea + زرار "Add Note"
  - **Visitor Metadata**: IP + Referrer + User-Agent (collapsible — للـ debug)
- **AC-2** — لو الـ status = `converted`:
  - Section إضافي: "Converted to Student: [link to user]"
  - تاريخ الـ conversion + by_admin.
- **AC-3** — لو الـ status = `lost`:
  - Reason للـ Lost (لو موجود).

### Permissions

- ✅ Owner / Admin

### UI Hints

- Phone بـ click-to-call icon + WhatsApp shortcut.
- Notes timeline زي Linear/Jira.

---

## SL-11 — تغيير Status (New → Contacted → Lost) 🔴

**As a** Owner / Admin
**I want** أحدّث status الـ lead
**So that** أتتبع الـ funnel.

### Acceptance Criteria

- **AC-1** — `Given` lead status = `new`، `When` أضغط "Mark as Contacted"، `Then`:
  - `status = 'contacted'`
  - `contacted_at = now()`
  - Note auto-added: "تم تسجيل التواصل بواسطة {Admin}".
- **AC-2** — `Given` لـ status = `contacted` أو `new`، `When` "Mark as Lost"، `Then` Modal يطلب reason:
  - "السبب (اختياري): [text]"
  - زرار "Cancel" / "Confirm Lost".
  - `status = 'lost'`, Note محدّث بـ reason.
- **AC-3** — `Given` `status = 'converted'`, `Then` ما يقدرش يرجع `lost` أو `new` (one-way من الـ converted).
- **AC-4** — `Given` `status = 'lost'`، Owner يقدر يرجعه `new` لو غلطة (within 7 days).

### Validation Rules

- Forbidden transitions: `converted → *` (مفيش رجوع).
- Allowed transitions:
  - `new → contacted`
  - `new → lost`
  - `contacted → converted` (راجع SL-13)
  - `contacted → lost`
  - `lost → new` (within 7 days only)

### Permissions

- ✅ Owner / Admin

### Notes

- يتسجّل في Activity_Log (action: `lead.status_changed`) مع before/after.

---

## SL-12 — إضافة Notes للـ Lead 🔴

**As a** Owner / Admin
**I want** أكتب ملاحظات على الـ lead
**So that** team أعرف اللي حصل.

### Acceptance Criteria

- **AC-1** — في صفحة الـ Lead Detail، textarea + زرار "Add Note".
- **AC-2** — `Given` كتبت text وضغطت Add، `Then`:
  - Note يضاف للـ `notes` jsonb array:
    - `{ note: text, by_user_id, by_user_name, created_at }`
  - Timeline يتحدّث فوراً.
- **AC-3** — Validation:
  - Note 1-1000 حرف.
- **AC-4** — Notes ما تتعدّلش بعد الإضافة (immutable).
- **AC-5** — Auto notes (من status changes أو conversion) يتعلّموا بـ "🤖 System".

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `note` | 1-1000 حرف |

### Error Messages

| السبب | الرسالة |
|---|---|
| Note فاضي | "اكتب ملاحظة" |
| Note طويل | "أقصى عدد حروف 1000" |

### Permissions

- ✅ Owner / Admin (يقدروا يضيفوا)
- ❌ ما حدّش يقدر يعدّل أو يحذف

---

# 🅳 Conversion

## SL-13 — Convert Lead to Student (Manual) 🔴

**As a** Owner / Admin
**I want** أحوّل lead لطالب فعلي
**So that** يبقى enrolled في مجموعة.

### Acceptance Criteria

- **AC-1** — `Given` lead status = `new` أو `contacted`، `When` أضغط "Convert to Student"، `Then` form يفتح:
  - بيانات الـ lead pre-filled:
    - Name, Phone, Subject of Interest
  - حقول إضافية:
    - **Group** (إجباري — dropdown بمجموعات الـ subject)
    - **Parent Phone** (اختياري — لو الـ visitor طالب)
    - **Initial Fee** (اختياري — لو في deposit)
- **AC-2** — Backend logic:
  - Check لو في user بنفس الـ phone (راجع SL-14).
  - لو مفيش، create new user (role=student) بـ phone من الـ lead.
  - Send Phone OTP للـ user عشان يفعّل الحساب.
  - Create Enrollment record للـ Group.
  - Update lead:
    - `status = 'converted'`
    - `converted_at = now()`
    - `converted_user_id = new_user.id`
- **AC-3** — Note auto: "✅ تم التحويل لطالب في مجموعة {Group} بواسطة {Admin}".
- **AC-4** — Toast: "تم التحويل بنجاح ✓ تم إرسال OTP للطالب".

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `group` | لازم يكون من مجموعات السنتر و subject = lead.subject أو نفس الـ category |
| `phone` | Egyptian mobile |

### Error Messages

| السبب | الرسالة |
|---|---|
| الـ phone موجود في user تاني | "الرقم ده مسجّل قبل كده — استخدم 'Link Existing User' بدل" |
| Group ممتلئ | "المجموعة دي ممتلئة. اختار مجموعة تانية" |

### Permissions

- ✅ Owner / Admin

### UI Hints

- Form يكون wizard من خطوتين: (1) تأكيد بيانات الـ lead → (2) اختيار Group.
- Preview قبل الـ submit.

### Notes

- يتسجّل في Activity_Log (action: `lead.converted`).

---

## SL-14 — Conversion لـ user موجود 🔴

**As a** Owner / Admin
**I want** أحوّل lead لـ user موجود (نفس الـ phone)
**So that** ما نعملش حسابات مكررة.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "Convert" وفي user بنفس الـ phone، `Then`:
  - System detect ويعرض warning: "في user موجود بنفس الرقم: {existing user info}".
  - زرار "Link to existing user" + زرار "Cancel".
- **AC-2** — `Given` ضغطت "Link to existing user"، `Then`:
  - بدل create user جديد، link الـ lead بـ existing user.
  - Add enrollment للـ user في الـ group.
  - `lead.converted_user_id = existing_user.id`
  - الـ user ياخد notification: "تم تسجيلك في مجموعة {Group} في سنتر {Center}".
- **AC-3** — لو الـ user من سنتر آخر، الـ enrollment يضاف لكن الـ user يفضل user واحد cross-center.

### Permissions

- ✅ Owner / Admin

### Notes

- ده يدعم حالة الـ user عنده multiple enrollments في multiple centers.

---

# 🅴 Notifications

## SL-15 — Daily Digest Email للـ Owner/Admin 🔴

**As a** Owner / Admin
**I want** أعرف الـ leads الجديدة اللي وصلت
**So that** أتواصل في وقت معقول.

### Acceptance Criteria

- **AC-1** — Background job يومي (8pm Egypt time):
  - يجمع كل الـ leads `status = 'new'` اللي وصلوا في آخر 24 ساعة لكل سنتر.
  - يبعت email digest للـ Owner + Admin.
- **AC-2** — Email content:
  - Subject: "📊 ملخّص اليوم: {N} طلب جديد لـ {Center Name}"
  - Body: list of leads مع Name + Phone + Subject + Source + click link "View in Dashboard".
  - لو فيه > 20 leads، يعرض top 10 + link "View All".
- **AC-3** — `Given` مفيش leads جديدة، الـ email **ما يتبعتش** (تجنب noise).
- **AC-4** — Owner يقدر يطفي digest من Settings (Phase 2).
- **AC-5** — In-App notification (NT-04): تظهر في الـ bell بـ count = N (`category: critical`).

### Permissions

- 🤖 System (background job)

### Notes

- Cron schedule: `0 20 * * *` (8pm daily).
- Phase 2: Configurable digest time per center.

---

# 🅵 Edge Cases

## SL-16 — Duplicate Lead Detection 🔴

**As a** Platform
**I want** ما أعملش lead مكرر لنفس الرقم في نفس السنتر
**So that** الـ Owner ما يلخبطش.

### Acceptance Criteria

- **AC-1** — `Given` Visitor قدّم lead بـ phone X لـ center Y، `When` نفس الـ phone قدّم lead تاني لنفس الـ center خلال 30 يوم، `Then`:
  - **مفيش lead جديد**.
  - الـ original lead `updated_at = now()`.
  - Auto-note يضاف للـ original: "🔁 تكرار محاولة تواصل في {date} (Source: {new_source})".
  - الـ visitor يشوف نفس success message العادي (ما يعرفش إنه duplicate).
- **AC-2** — `Given` بعد 30 يوم، lead جديد بنفس الـ phone، `Then` lead جديد ينعمل (treated as fresh).
- **AC-3** — Manual entry (SL-06): Admin يشوف warning لو الـ phone موجود في lead recent، بس يقدر يكمل لو عايز.

### Permissions

- 🤖 System

### Notes

- Duplicate window: 30 يوم من `created_at` للـ original lead.

---

## SL-17 — Multi-Center Lead 🔴

**As a** Platform
**I want** الـ visitor يبعت leads لسنترات مختلفة بدون مشاكل
**So that** السنترات ما تتلخبطش.

### Acceptance Criteria

- **AC-1** — `Given` Visitor بنفس الـ phone قدّم lead لسنتر A وسنتر B، `Then`:
  - 2 leads مستقلين في `student_leads` (واحد لكل center).
  - كل سنتر يشوف الـ lead بتاعه بس.
- **AC-2** — مفيش "global view" بالـ phone (privacy).
- **AC-3** — Cross-tenant isolation: السنتر A ما يشوفش lead السنتر B (راجع SL-18).

### Permissions

- 🤖 System

---

## SL-18 — Cross-Tenant isolation 🔴

**As a** Platform
**I want** أضمن إن lead سنتر ما يتسربش لسنتر تاني
**So that** الـ privacy محفوظة.

### Acceptance Criteria

- **AC-1** — كل query من Owner/Admin بتفلتر بـ:
  - `WHERE center_id = current_user.center_id`
- **AC-2** — لو Admin حاول يفتح URL لـ lead من سنتر تاني → 404 (مش 403).
- **AC-3** — API endpoint بيرفض cross-tenant access.
- **AC-4** — Auto-tests للـ cross-tenant isolation في QA.

### Permissions

- ✅ Owner / Admin (سنترهم)
- ✅ Super Admin (cross-tenant — نادر)

### Error Messages

| السبب | الرسالة |
|---|---|
| Cross-tenant access | "غير موجود" (404) |

---

## SL-19 — Visitor فاتت الفورم نص 🔴

**As a** Platform
**I want** ما أحفظش lead نص (incomplete)
**So that** الـ data clean.

### Acceptance Criteria

- **AC-1** — `Given` Visitor فتح الفورم وملا حاجة بس مضغطش submit، `Then`:
  - **مفيش data بتنحفظ في `student_leads`**.
  - Form state ضايع لو الـ tab اتقفل.
- **AC-2** — مفيش "save draft" feature (Minimal MVP).
- **AC-3** — لو الـ visitor فتح الفورم لـ 2nd time خلال نفس الـ session، الـ form يبدأ فاضي (ما نحفظش في localStorage).

### Permissions

- 🤖 System (defensive design)

### Notes

- Phase 2: ممكن نضيف "Save my progress" لو الفورم بقت أطول.

---

# 🅖 Lifecycle

## SL-20 — Retention job (6 months cleanup) 🔴

**As a** Platform
**I want** أمسح leads قديمة غير محوّلة
**So that** الـ DB ما يبقاش متخم.

### Acceptance Criteria

- **AC-1** — Background job يومي (3am Egypt):
  ```sql
  DELETE FROM student_leads
  WHERE status IN ('new', 'lost')
    AND created_at < NOW() - INTERVAL '180 days';
  ```
- **AC-2** — `Converted` leads **ما تتمسحش** أبداً (جزء من سجل الطالب).
- **AC-3** — Notes الـ tied بالـ leads المحذوفة تتمسح cascade.
- **AC-4** — Activity_Log يسجّل: `action: 'lead.auto_purged', payload: { count: N }`.
- **AC-5** — لو فيه conversion رحلة من قبل (lead → user) لكن الـ lead نفسه `lost`، الـ converted_user_id بيفضل في `users` table، بس الـ lead record بيتمسح.

### Permissions

- 🤖 System

### Notes

- Cron schedule: `0 3 * * *`.
- Lifetime: `created_at + 180 days`.
- Phase 2: Owner يقدر يـ archive قبل الحذف لو عايز re-engage بعدين.

---

## 🔗 Dependencies & References

- `@docs/PRD-AR.md` — Phase 11 (Marketplace Discovery)
- `@docs/DATA-MODEL.md` — Domain 10 — `StudentLead`
- `@docs/PERMISSIONS-MATRIX.md` — Section 🎯 Leads (لازم نضيفه)
- `@docs/ar/notification.md` — Daily Digest (NT-15)
- `@docs/ar/activity-log.md` — Lead actions logged

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup & Schema | 2 | 🔴 |
| Lead Submission | 5 | 🔴 |
| Lead Management | 5 | 🔴 |
| Conversion | 2 | 🔴 |
| Notifications | 1 | 🔴 |
| Edge Cases | 4 | 🔴 |
| Lifecycle | 1 | 🔴 |
| **الإجمالي** | **20** | **All MVP** |

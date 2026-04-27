# 📋 User Stories — Entity: Activity_Log (سجل الأنشطة)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/activity-log.md`](../en/activity-log.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Activity_Log** entity = audit trail بيتسجّل فيه كل الـ **Critical Actions** على المنصة (مش كل CRUD). الهدف:
1. **Accountability**: نعرف مين عمل ايه ومتى.
2. **Security**: تتبع محاولات التلاعب أو الاختراق.
3. **Troubleshooting**: نعرف كيف وصلت بيانات لحالتها الحالية.
4. **Compliance**: متطلبات قانونية (GDPR audit trail).

كل log record:
- بينتمي لـ **سنتر واحد** (center_id) — أو `null` لو System action.
- بيحمل: `Log_ID, actor_user_id, impersonator_user_id, action, target_type, target_id, before_snapshot, after_snapshot, reason, ip_address, user_agent, status, created_at`.
- **Append-only**: مفيش UPDATE ولا DELETE من Application code. الحذف الوحيد من retention job.

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **Scope** | Critical Actions بس |
| **Viewers** | Super Admin (cross-tenant) + Center Owner (سنتره بس) |
| **Retention** | 1 سنة → Hard Delete |
| **Tamper Resistance** | Append-Only صارم (DB-level constraint) |
| **Fields** | Basic + Before/After + Reason (اختياري) |
| **UI** | Table + Filters + Search + Drill-down |
| **Export** | CSV (max 30 يوم / 50K records) |
| **Write Mode** | Sync (نفس DB transaction) |
| **PII Policy** | Hash (SHA-256) للحقول الحساسة |
| **Edge Cases** | System Actions + Impersonation tracking + Failed Actions |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | AL-01 | Activity_Log Schema (Data Model) | 🔴 MVP |
| 2 | AL-02 | Sync Write helper | 🔴 MVP |
| 3 | AL-03 | Append-Only DB constraints | 🔴 MVP |
| 4 | AL-04 | Authentication actions logged | 🔴 MVP |
| 5 | AL-05 | Permission changes logged | 🔴 MVP |
| 6 | AL-06 | Entity CRUD actions logged | 🔴 MVP |
| 7 | AL-07 | Payment actions logged | 🔴 MVP |
| 8 | AL-08 | System auto-actions logged | 🔴 MVP |
| 9 | AL-09 | Super Admin يشوف cross-tenant log | 🔴 MVP |
| 10 | AL-10 | Center Owner يشوف سجل سنتره | 🔴 MVP |
| 11 | AL-11 | Filters & Search في الـ Log | 🔴 MVP |
| 12 | AL-12 | Drill-down على record (Details modal) | 🔴 MVP |
| 13 | AL-13 | CSV Export | 🔴 MVP |
| 14 | AL-14 | Rate limiting على Export | 🔴 MVP |
| 15 | AL-15 | PII Hashing | 🔴 MVP |
| 16 | AL-16 | Cross-Tenant isolation | 🔴 MVP |
| 17 | AL-17 | Append-Only enforcement | 🔴 MVP |
| 18 | AL-18 | System Actions (no actor) | 🔴 MVP |
| 19 | AL-19 | Impersonation tracking | 🔴 MVP (Schema) / 🟡 (Feature Phase 2) |
| 20 | AL-20 | Failed Actions tracking | 🔴 MVP |
| 21 | AL-21 | Retention job (1 year cleanup) | 🔴 MVP |

---

# 🅰️ Setup & Schema

## AL-01 — Activity_Log Schema (Data Model) 🔴

**As a** Backend Developer
**I want** schema موحّد للـ audit log
**So that** كل الـ entities تستخدمه بنفس الطريقة.

### Acceptance Criteria

- **AC-1** — Table `activity_logs`:
  ```
  - id (UUID, PK)
  - actor_user_id (FK → users.id, nullable, indexed) — null للـ System
  - impersonator_user_id (FK → users.id, nullable) — لو Super Admin اتصرف باسم user
  - center_id (FK → centers.id, nullable, indexed) — null للـ System actions cross-tenant
  - action (varchar 100, indexed) — مثل: 'attendance.recorded', 'exam.created', 'user.login'
  - target_type (varchar 50, nullable, indexed) — مثل: 'attendance', 'exam', 'user'
  - target_id (UUID, nullable, indexed) — ID للـ entity المتأثر
  - before_snapshot (jsonb, nullable) — لو UPDATE، الحالة قبل (مع PII hashed)
  - after_snapshot (jsonb, nullable) — لو UPDATE، الحالة بعد (مع PII hashed)
  - reason (text, nullable) — السبب اللي كتبه الـ actor (اختياري)
  - ip_address (inet, nullable)
  - user_agent (varchar 500, nullable)
  - status: enum('success', 'failed') (default 'success', indexed)
  - failure_reason (text, nullable) — لو status='failed'
  - created_at (timestamp, indexed)
  ```
- **AC-2** — Indexes:
  - `(center_id, created_at DESC)` — للـ Owner queries
  - `(actor_user_id, created_at DESC)` — لـ "أعمال user معيّن"
  - `(action, created_at DESC)` — لفلترة بالـ action type
  - `(target_type, target_id)` — لـ "history of an entity"
  - `(status, created_at DESC)` — للـ failed actions
  - `(created_at)` — للـ retention job
- **AC-3** — Partitioning (Phase 2): table partitioned by month عشان الأداء يفضل سريع مع الـ scale.

### Permissions

- 🤖 System (Schema)

### Notes

- `action` بيتبع naming convention: `{entity}.{verb}` (مثل: `exam.deleted`, `user.password_changed`).
- Schema بيدعم Impersonation (Phase 2 feature) من البداية عشان مايتكسرش.

---

## AL-02 — Sync Write helper 🔴

**As a** Backend Developer
**I want** function موحّدة لكتابة logs
**So that** كل الـ services تستخدمها بنفس الطريقة.

### Acceptance Criteria

- **AC-1** — `ActivityLog.write(transaction, options)`:
  - `transaction` (Prisma transaction أو DB client)
  - `options`: `{ actor, action, target, before?, after?, reason?, status?, failure_reason? }`
- **AC-2** — Helper بيعمل:
  - Hash لـ PII fields (راجع AL-15).
  - Inject الـ `ip_address` + `user_agent` من الـ request context.
  - Insert في `activity_logs` table.
- **AC-3** — لو الـ action نفسه فشل (rollback)، الـ transaction كله بيـ rollback (الـ log ما بيتكتبش).
- **AC-4** — Failed actions: لو الـ action رفض (مثل 403 Forbidden)، helper بيكتب record بـ `status='failed'` + `failure_reason`.

### Permissions

- 🤖 System

### Notes

- استخدام في كل service:
  ```ts
  await prisma.$transaction(async (tx) => {
    await tx.exam.delete({ where: { id } });
    await ActivityLog.write(tx, {
      actor: currentUser,
      action: 'exam.deleted',
      target: { type: 'exam', id },
      before: examData,
      reason: req.body.reason,
    });
  });
  ```

---

## AL-03 — Append-Only DB constraints 🔴

**As a** Platform
**I want** الـ table يبقى append-only على مستوى DB
**So that** ما يقدرش حد يلاعب الـ logs.

### Acceptance Criteria

- **AC-1** — DB role/user:
  - الـ application user عنده INSERT + SELECT بس على `activity_logs`.
  - مفيش UPDATE ولا DELETE permissions.
- **AC-2** — Trigger في DB:
  - `BEFORE UPDATE` → `RAISE EXCEPTION 'activity_logs is append-only'`
  - `BEFORE DELETE` → `RAISE EXCEPTION 'activity_logs is append-only'`
  - استثناء: DELETE من `retention_job` user (راجع AL-21).
- **AC-3** — لو حصلت محاولة UPDATE/DELETE من application code (بالغلط)، تظهر error واضحة.

### Permissions

- 🤖 System (DB Admin)

### Notes

- ده يضمن إن حتى لو فيه bug في الكود، الـ logs محمية.
- في PostgreSQL: استخدم `CREATE TRIGGER`.

---

# 🅱️ Logged Actions Catalog

## AL-04 — Authentication actions logged 🔴

**As a** Platform
**I want** أسجّل أحداث الـ Authentication
**So that** أتتبع نشاط الـ users.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `user.login_success` — login ناجح
  - `user.login_failed` — login فشل (wrong password)
  - `user.logout` — تسجيل خروج
  - `user.password_changed` — تغيير كلمة السر
  - `user.password_reset_requested` — طلب reset
  - `user.password_reset_completed` — reset تم
  - `user.email_changed` — تغيير email
  - `user.phone_changed` — تغيير phone
  - `user.2fa_enabled` / `user.2fa_disabled` — تفعيل/إلغاء (Phase 2)
- **AC-2** — كل log يحمل: `actor_user_id`, `ip_address`, `user_agent`.
- **AC-3** — لو login من device جديد (IP مختلف عن آخر 5 logins)، تتسجل بـ `payload: { new_device: true }`.

### Permissions

- 🤖 System

### Notes

- Failed login tracking مهم للـ brute-force detection (Phase 2).

---

## AL-05 — Permission changes logged 🔴

**As a** Platform
**I want** أسجّل تغييرات الصلاحيات
**So that** نعرف مين أعطى صلاحية ولمين.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `permission.granted` — صلاحية اتفعّلت لـ user
  - `permission.revoked` — صلاحية اتشالت من user
  - `role.assigned` — دور اتعيّن لـ user
  - `role.removed` — دور اتشال من user
  - `assistant.appointed` — مدرّس عيّن أسيستانت
  - `assistant.terminated` — مدرّس شال أسيستانت
- **AC-2** — كل log يحمل في `before/after`:
  - الصلاحيات قبل/بعد.
- **AC-3** — `reason` مطلوب (إجباري) لـ:
  - `assistant.terminated`
  - `permission.revoked` (لو الـ permission كانت critical)

### Permissions

- 🤖 System

---

## AL-06 — Entity CRUD actions logged 🔴

**As a** Platform
**I want** أسجّل CRUD للـ Critical entities
**So that** يكون فيه audit trail كامل.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `attendance.bulk_recorded` — مدرّس سجّل حضور كامل لحصة
  - `attendance.modified` — تعديل سجل (نادر — عادة مفيش تعديل)
  - `assignment.created` / `assignment.published` / `assignment.deleted`
  - `assignment.graded` — مدرّس ادخل درجة
  - `exam.created` / `exam.published` / `exam.deleted`
  - `exam.extended` — تمديد closes_at
  - `question_bank.created` / `question_bank.deleted`
  - `question.created` / `question.updated` / `question.deleted`
  - `student.enrolled` / `student.removed_from_group`
  - `group.created` / `group.deleted`
  - `subject.created` / `subject.deleted`
- **AC-2** — `before/after` snapshots للـ UPDATE actions.
- **AC-3** — `reason` إجباري لـ:
  - أي action بكلمة `deleted` أو `removed`.
- **AC-4** — Read actions **مش بتتسجّل** (per scope decision).

### Permissions

- 🤖 System

---

## AL-07 — Payment actions logged 🔴

**As a** Platform
**I want** أسجّل كل أحداث الدفع
**So that** يكون فيه full financial audit trail.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `invoice.created` — فاتورة جديدة
  - `invoice.cancelled` — إلغاء فاتورة
  - `payment.received` — دفعة وصلت (cash أو online)
  - `payment.refunded` — refund
  - `payment.disputed` — نزاع (Phase 2)
  - `payout.completed` — تحويل للسنتر
  - `subscription.suspended` — تعليق اشتراك
  - `subscription.reactivated` — إعادة تفعيل
- **AC-2** — Payment actions **دايماً sync** (مش async) — الدقة critical.
- **AC-3** — `reason` إجباري لـ:
  - `payment.refunded`
  - `payment.disputed`
  - `invoice.cancelled`

### Permissions

- 🤖 System

### Notes

- Financial audit trail = compliance requirement.

---

## AL-08 — System auto-actions logged 🔴

**As a** Platform
**I want** أسجّل actions اللي الـ background jobs بتعملها
**So that** نعرف إيه اللي حصل أوتوماتيك.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `exam.auto_submitted` — auto-submit بعد timer
  - `assignment.auto_missed` — تسجيل missed بعد deadline
  - `subscription.auto_suspended` — تعليق بعد grace period
  - `notification.auto_sent` — إرسال إشعارات (bulk)
  - `data.auto_purged` — حذف بيانات بعد retention
  - `bank.ownership_transferred` — نقل بنوك (QB-19)
- **AC-2** — `actor_user_id = null`، `payload: { source: 'cron_job', job_name: '...' }`.
- **AC-3** — Center Owner يقدر يشوف System actions في سنتره.

### Permissions

- 🤖 System

---

# 🅲 Viewing & Filtering

## AL-09 — Super Admin يشوف cross-tenant log 🔴

**As a** Super Admin
**I want** أشوف Activity Log لكل السنترات
**So that** أراقب المنصة.

### Acceptance Criteria

- **AC-1** — `Given` أنا Super Admin في `Admin Console → Activity Log`، `Then` تظهر table:
  - Date | Center | Actor | Action | Target | IP | Status
- **AC-2** — Columns:
  - **Date**: timestamp.
  - **Center**: اسم السنتر (clickable).
  - **Actor**: اسم الـ user + role.
  - **Action**: human-readable description (مثل: "حذف امتحان الرياضيات").
  - **Target**: clickable link للـ entity (مثل: "Exam: Math Final").
  - **IP**: المصدر.
  - **Status**: success / failed (icon).
- **AC-3** — Default sort: Newest first.
- **AC-4** — Pagination: 50 per page.
- **AC-5** — Total count badge في الـ header.

### Permissions

- ✅ Super Admin
- ❌ غيره

### UI Hints

- Clean table بـ alternating row colors.
- Failed actions بـ red highlight.

---

## AL-10 — Center Owner يشوف سجل سنتره 🔴

**As a** Center Owner
**I want** أشوف Activity Log لسنتري
**So that** أعرف إيه اللي بيحصل.

### Acceptance Criteria

- **AC-1** — `Given` أنا Owner في `إعدادات السنتر → سجل الأنشطة`، `Then` نفس table AL-09 لكن بدون عمود "Center" (مفلتر بسنتره بس).
- **AC-2** — Backend query:
  - `WHERE center_id = current_owner.center_id`
  - الـ Owner ما يشوفش System cross-tenant actions (مثل platform-wide jobs).
- **AC-3** — لو الـ Owner عنده > سنتر (Phase 2)، Filter بـ Center.

### Permissions

- ✅ Center Owner (لسنتره)
- ❌ Center Admin / Teacher / Assistant / Student / Parent

### Notes

- Center Admin مش له صلاحية في MVP (لو محتاج يبقى Phase 2 customization).

---

## AL-11 — Filters & Search في الـ Log 🔴

**As a** Owner / Super Admin
**I want** أفلتر الـ logs
**So that** ألاقي action معيّن بسرعة.

### Acceptance Criteria

- **AC-1** — Filter chips فوق الـ table:
  - **Date Range**: Custom (from/to) أو Quick (Today / Last 7 / Last 30).
  - **Actor**: dropdown بكل users (search-as-you-type).
  - **Action Type**: dropdown grouped by entity (Auth / Permissions / Attendance / Assignment / إلخ).
  - **Target**: text input بـ entity name أو ID.
  - **Status**: All / Success / Failed.
- **AC-2** — Filters بتتطبّق بـ AND logic.
- **AC-3** — Search bar: free-text search في `action`, `target_type`, `reason`.
- **AC-4** — URL params: الـ filters بتنحفظ في URL (deep linkable).
- **AC-5** — "Clear filters" button.

### Permissions

- ✅ Owner / Super Admin

### UI Hints

- Filter chips collapsible في mobile.
- Live count update.

---

## AL-12 — Drill-down على record (Details modal) 🔴

**As a** Owner / Super Admin
**I want** أشوف تفاصيل أي record كامل
**So that** أفهم كل ما حصل.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت row في الـ table، `Then` modal يفتح فيه:
  - **Header**: Date + Action + Status icon.
  - **Actor section**:
    - User name + role + avatar
    - User ID
    - IP address + Geolocation (Phase 2)
    - User-Agent (truncated، expandable)
    - Impersonator (لو موجود)
  - **Target section**:
    - Type + ID + clickable link للـ entity
    - Center
  - **Changes section** (لو UPDATE):
    - Side-by-side diff: Before | After
    - Changed fields highlighted
    - PII fields بتظهر بـ "Hashed" indicator (مش القيمة الفعلية).
  - **Reason section** (لو موجود):
    - النص الكامل اللي كتبه الـ actor.
  - **Failed?** (لو status=failed):
    - `failure_reason` بـ red.
- **AC-2** — Modal scrollable لو طويل.
- **AC-3** — Copy buttons لـ IDs.

### Permissions

- ✅ Owner / Super Admin

### UI Hints

- Diff viewer مشابه لـ GitHub diff (فيها lines خضرا/حمرا).

---

# 🅳 Export

## AL-13 — CSV Export 🔴

**As a** Owner / Super Admin
**I want** أنزّل الـ logs CSV
**So that** أحلّلها أو أقدّمها لجهة رسمية.

### Acceptance Criteria

- **AC-1** — `Given` Owner في صفحة Log، `When` يضغط "Export CSV"، `Then` modal يطلب:
  - `from_date` (إجباري)
  - `to_date` (إجباري)
  - Filters (نفس الـ filters الحالية في الـ UI)
- **AC-2** — Validation:
  - `to_date - from_date <= 30 days`
  - Total records في الـ range <= 50,000
- **AC-3** — `Given` الـ params صح، `Then`:
  - Backend يجمّع الـ records ويرفعهم في CSV.
  - الـ CSV يتولّد على Cloudflare R2 (signed URL).
  - Email للـ Owner: "Export جاهز: [Download Link]" (لو الـ generation > 30s).
  - أو Direct download لو الـ data خفيفة.
- **AC-4** — CSV columns:
  - Date | Actor (Name) | Actor (ID) | Action | Target Type | Target ID | Center | IP | Status | Reason
- **AC-5** — File name: `activity-log-{center}-{from}-to-{to}.csv`.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `from_date` | <= now() |
| `to_date` | > from_date AND <= from_date + 30 days |
| Total records | <= 50,000 |

### Error Messages

| السبب | الرسالة |
|---|---|
| Range > 30 يوم | "أقصى مدة للـ export 30 يوم" |
| Records > 50K | "النتائج كبيرة جداً ({N} record). ضيّق الفلاتر" |

### Permissions

- ✅ Owner (لسنتره)
- ✅ Super Admin (cross-tenant)

### Notes

- Signed URL تنتهي صلاحيته بعد 24 ساعة.
- يتسجّل في Activity_Log نفسه (action: `activity_log.exported`).

---

## AL-14 — Rate limiting على Export 🔴

**As a** Platform
**I want** أحدّ من spam الـ exports
**So that** أحمي الـ Backend.

### Acceptance Criteria

- **AC-1** — Rate limit per user:
  - Max 5 exports per day per Owner.
  - Max 20 per day per Super Admin.
- **AC-2** — `Given` الـ user وصل للـ limit، `Then`:
  - رسالة: "وصلت للحد اليومي للـ exports. حاول بكرة"
  - Rate limit reset بعد 24 ساعة.
- **AC-3** — كل export يتسجّل في Activity_Log.

### Permissions

- 🤖 System

---

# 🅴 Privacy & Security

## AL-15 — PII Hashing 🔴

**As a** Platform
**I want** أحمي الحقول الحساسة في الـ snapshots
**So that** ما تتسربش بيانات.

### Acceptance Criteria

- **AC-1** — Fields اللي يتعمل لها hash تلقائي قبل التخزين:
  - `password` (مش هيتخزن أصلاً، لكن لو ظهر بالغلط)
  - `password_hash`
  - `email` (لو في diff)
  - `phone` (لو في diff)
  - `national_id`
  - `payment_card_*`
  - `payment_token`
  - `otp_code`
  - `session_token`
  - `api_key`
- **AC-2** — Hashing:
  - SHA-256 + per-field salt (env-managed).
  - Hash يبقى deterministic (نفس القيمة = نفس الـ hash) عشان نقدر نعمل equality check.
- **AC-3** — في الـ snapshot:
  - `before: { email_hash: "abc123..." }` بدل `before: { email: "user@x.com" }`.
- **AC-4** — UI تعرض indicator: "📌 Hashed (PII)" بدل القيمة الفعلية.
- **AC-5** — Whitelist بدل blacklist:
  - Helper بيخزّن **بس الحقول الـ allowed** (whitelist per entity type) — أي حقل مش معروف يتعمل له hash by default.

### Permissions

- 🤖 System

### Notes

- Salt محفوظ في env variable + rotated periodically (Phase 2).

---

## AL-16 — Cross-Tenant isolation 🔴

**As a** Platform
**I want** Owner ما يشوفش logs سنترات تانية
**So that** privacy محفوظة.

### Acceptance Criteria

- **AC-1** — كل query من Owner لـ logs بتتفلتر بـ:
  - `WHERE center_id = current_owner.center_id`
- **AC-2** — Center_id لازم يكون موجود في كل log (إلا System cross-tenant — أصلاً مش بتظهر للـ Owner).
- **AC-3** — لو Owner حاول يستخدم filters لـ center_id آخر (في URL params)، 403.
- **AC-4** — Super Admin يشوف الكل (مفيش filter).

### Permissions

- ✅ Owner (سنتره)
- ✅ Super Admin (الكل)

---

## AL-17 — Append-Only enforcement 🔴

**As a** Platform
**I want** أضمن إن مفيش حد بيلاعب الـ logs
**So that** الـ audit trail يفضل reliable.

### Acceptance Criteria

- **AC-1** — DB triggers بيرفضوا UPDATE/DELETE (راجع AL-03).
- **AC-2** — Application code:
  - `ActivityLog` model في الـ ORM `readonly` (مفيش update/delete methods).
  - أي محاولة call `update()` أو `delete()` على `activity_logs` table بتفشل في compile-time.
- **AC-3** — Audit Log عن نفسه:
  - Hard delete بس من `retention_job` (راجع AL-21).
  - Retention job يكتب record في `activity_logs` نفسه (action: `activity_log.purged`، actor: SYSTEM، payload: count).

### Permissions

- 🤖 System

---

# 🅵 Edge Cases

## AL-18 — System Actions (no actor) 🔴

**As a** Platform
**I want** أميّز system actions عن user actions
**So that** الـ audit واضح.

### Acceptance Criteria

- **AC-1** — لـ background jobs:
  - `actor_user_id = null`
  - `payload: { source: 'system', job_name: 'exam_auto_submit', triggered_by: 'cron' }`
- **AC-2** — في الـ UI:
  - Actor column يعرض: "🤖 System (job_name)"
  - Filter "Show System Actions" toggle.

### Permissions

- 🤖 System

---

## AL-19 — Impersonation tracking 🔴 (Schema) / 🟡 (Feature Phase 2)

**As a** Platform
**I want** أتتبع لو Super Admin اتصرف باسم user
**So that** الـ accountability شفّاف.

### Acceptance Criteria

- **AC-1** — Schema بيدعم `impersonator_user_id` (Phase 1).
- **AC-2** — Phase 2: Super Admin يقدر يفعّل "Impersonate User" mode:
  - يدخل بحساب user للدعم الفني.
  - كل actions في الـ session دي تتسجّل بـ:
    - `actor_user_id = impersonated_user.id`
    - `impersonator_user_id = super_admin.id`
- **AC-3** — UI تعرض warning banner طول الوقت:
  - "🔒 You're impersonating {user_name}. All actions are logged."
- **AC-4** — في Activity Log UI:
  - لو record فيه `impersonator_user_id`، يظهر badge "👤 Impersonated by {Super Admin}".

### Permissions

- ✅ Super Admin (Phase 2)

### Notes

- في MVP: Schema جاهز، بس feature impersonation نفسها Phase 2.
- لما تتفعل، لازم legal terms للـ user (consent للـ impersonation).

---

## AL-20 — Failed Actions tracking 🔴

**As a** Platform
**I want** أسجّل محاولات فاشلة
**So that** أكتشف security threats.

### Acceptance Criteria

- **AC-1** — Failed actions logged:
  - `user.login_failed` — wrong password
  - `permission.denied` — user حاول يعمل action مش له صلاحية
  - `cross_tenant.access_denied` — user حاول يوصل لـ resource في center آخر
  - `rate_limit.exceeded` — user تجاوز rate limit
  - `validation.failed` (اختياري — قد يبقى noisy جداً)
- **AC-2** — `status='failed'` + `failure_reason` يحمل التفاصيل.
- **AC-3** — Filter "Failed Actions Only" في الـ UI.
- **AC-4** — Alert (Phase 2):
  - لو > 5 `user.login_failed` لنفس الـ user في 10 دقائق، Email للـ user + Owner.

### Permissions

- 🤖 System

### Notes

- Failed actions = security signal مهم.

---

# 🅖 Lifecycle

## AL-21 — Retention job (1 year cleanup) 🔴

**As a** Platform
**I want** أمسح الـ logs بعد سنة
**So that** الـ DB ما يبقاش ضخم.

### Acceptance Criteria

- **AC-1** — Background job يومي (3am Egypt time):
  ```sql
  DELETE FROM activity_logs
  WHERE created_at < NOW() - INTERVAL '365 days'
  USING role 'retention_job';
  ```
- **AC-2** — Job يكتب record في activity_logs:
  - action: `activity_log.purged`
  - actor: SYSTEM
  - payload: `{ deleted_count: N, oldest_deleted: date }`
- **AC-3** — لو الـ Job فشل، Email تنبيه للـ Super Admin.
- **AC-4** — Phase 2: قبل الحذف، archive للـ S3 Glacier (cold storage).

### Permissions

- 🤖 System (DB role: `retention_job`)

### Notes

- Cron schedule: `0 3 * * *` (3am daily).

---

## 🔗 Dependencies & References

- جميع الـ entities في النظام تستخدم Activity_Log:
  - `@docs/ar/attendance.md`
  - `@docs/ar/assignment.md`
  - `@docs/ar/exam.md`
  - `@docs/ar/question-bank.md`
  - `@docs/ar/notification.md`
- `@docs/PRD-AR.md` — Phase 13 (Permissions Matrix)
- `@docs/DATA-MODEL.md` — Domain 9 — `ActivityLog`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📋 Activity Log

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup & Schema | 3 | 🔴 |
| Logged Actions Catalog | 5 | 🔴 |
| Viewing & Filtering | 4 | 🔴 |
| Export | 2 | 🔴 |
| Privacy & Security | 3 | 🔴 |
| Edge Cases | 3 | 🔴 (1 partial Phase 2) |
| Lifecycle | 1 | 🔴 |
| **الإجمالي** | **21** | **All MVP** |

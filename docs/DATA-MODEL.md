# Data Model (ERD) — منصة سناتر

> **Phase 17** — حوالي **50 Entity** موزعين على **10 Domains**.  
> الديجرامز بصيغة **Mermaid erDiagram**. كل Domain ليه ERD منفصل + جدول وصف.

---

## فهرس Domains

1. [Identity & Access](#d-1)
2. [Centers & Branches](#d-2)
3. [Subjects & Groups](#d-3)
4. [Schedule & Sessions](#d-4)
5. [Attendance](#d-5)
6. [Payments & Invoicing](#d-6)
7. [Content](#d-7)
8. [Assessments](#d-8)
9. [Communications](#d-9)
10. [SaaS, Reviews & Audit](#d-10)

---

<a id="d-1"></a>

## Domain 1 — Identity & Access

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : assigned
    USER ||--o| STUDENT_PROFILE : extends
    USER ||--o| TEACHER_PROFILE : extends
    USER ||--o| PARENT_PROFILE : extends
    USER ||--o{ AUTH_SESSION : owns
    USER ||--o{ OTP_CODE : receives
    PARENT_PROFILE ||--o{ PARENT_STUDENT_LINK : links
    STUDENT_PROFILE ||--o{ PARENT_STUDENT_LINK : linked

    USER {
        uuid id PK
        string mobile UK
        string email UK
        string password_hash
        string first_name
        string second_name
        string third_name
        string fourth_name
        string photo_url
        string status "active|pending|suspended|deleted"
        timestamp created_at
        timestamp deleted_at
    }
    ROLE {
        int id PK
        string code "super_admin|center_owner|teacher|..."
        string name_ar
        string name_en
    }
    USER_ROLE {
        uuid id PK
        uuid user_id FK
        int role_id FK
        uuid scope_center_id "nullable"
    }
    STUDENT_PROFILE {
        uuid user_id PK_FK
        string school
        string governorate
        string gender
        string grade
        string section
        string father_mobile
        string mother_mobile
        string parent_profession
    }
    TEACHER_PROFILE {
        uuid user_id PK_FK
        string bio
        string cv_url
        string id_card_url
        boolean verified
    }
    PARENT_PROFILE {
        uuid user_id PK_FK
    }
    PARENT_STUDENT_LINK {
        uuid id PK
        uuid parent_user_id FK
        uuid student_user_id FK
        boolean confirmed
    }
    AUTH_SESSION {
        uuid id PK
        uuid user_id FK
        string token_hash
        string ip
        string user_agent
        timestamp expires_at
    }
    OTP_CODE {
        uuid id PK
        uuid user_id FK
        string code_hash
        string purpose "login|signup|reset"
        timestamp expires_at
        boolean used
    }
```

---

<a id="d-2"></a>

## Domain 2 — Centers & Branches

```mermaid
erDiagram
    CENTER ||--o{ BRANCH : has
    BRANCH ||--o{ ROOM : contains
    CENTER ||--|| CENTER_SETTINGS : configures
    CENTER ||--o{ CENTER_MEMBER : employs
    USER ||--o{ CENTER_MEMBER : member_of

    CENTER {
        uuid id PK
        string slug UK
        string name
        string description
        string logo_url
        string license_number
        string license_doc_url
        string status "pending|active|suspended|closed"
        uuid owner_user_id FK
        int saas_plan_id FK
        timestamp created_at
    }
    BRANCH {
        uuid id PK
        uuid center_id FK
        string name
        string address
        string governorate
        string district
        decimal lat
        decimal lng
        boolean is_main
    }
    ROOM {
        uuid id PK
        uuid branch_id FK
        string name
        int capacity
    }
    CENTER_SETTINGS {
        uuid center_id PK_FK
        int min_cancel_notice_hours
        string cancel_money_policy "credit|makeup|none"
        int payment_grace_days
        json brand_colors
        string primary_color
        string secondary_color
    }
    CENTER_MEMBER {
        uuid id PK
        uuid center_id FK
        uuid user_id FK
        string role "owner|admin|teacher|assistant"
        json permissions
        string status "active|invited|removed"
        timestamp joined_at
    }
```

---

<a id="d-3"></a>

## Domain 3 — Subjects & Groups

```mermaid
erDiagram
    SUBJECT ||--o{ GROUP : taught_in
    CENTER ||--o{ SUBJECT : offers
    USER ||--o{ GROUP : teacher
    GROUP ||--o{ GROUP_MEMBER : enrolls
    USER ||--o{ GROUP_MEMBER : student
    GROUP ||--o{ GROUP_SCHEDULE_SLOT : has
    ROOM ||--o{ GROUP_SCHEDULE_SLOT : occupies

    SUBJECT {
        uuid id PK
        uuid center_id FK
        string name
        string grade
        string language
        json tags
    }
    GROUP {
        uuid id PK
        uuid center_id FK
        uuid subject_id FK
        uuid teacher_user_id FK
        string name
        int capacity
        decimal price
        string pricing_model "per_session|per_month|per_term"
        date start_date
        date end_date
        string visibility "public|private"
        string status "active|paused|closed"
    }
    GROUP_MEMBER {
        uuid id PK
        uuid group_id FK
        uuid student_user_id FK
        string status "pending|enrolled|removed"
        timestamp enrolled_at
    }
    GROUP_SCHEDULE_SLOT {
        uuid id PK
        uuid group_id FK
        int weekday "0-6"
        time start_time
        int duration_minutes
        uuid room_id FK
    }
```

---

<a id="d-4"></a>

## Domain 4 — Schedule & Sessions

```mermaid
erDiagram
    GROUP ||--o{ SESSION : generates
    SESSION ||--o{ SESSION_CHANGE : tracks
    USER ||--o{ SESSION : substitute
    ROOM ||--o{ SESSION : held_in

    SESSION {
        uuid id PK
        uuid group_id FK
        date session_date
        time start_time
        int duration_minutes
        uuid room_id FK
        uuid teacher_user_id FK
        uuid substitute_user_id FK "nullable"
        string status "scheduled|cancelled|rescheduled|completed"
        timestamp generated_at
    }
    SESSION_CHANGE {
        uuid id PK
        uuid session_id FK
        string change_type "cancel|reschedule|substitute|merge"
        timestamp old_start
        timestamp new_start
        string reason
        uuid changed_by_user_id FK
        timestamp changed_at
    }
```

---

<a id="d-5"></a>

## Domain 5 — Attendance

```mermaid
erDiagram
    SESSION ||--o{ ATTENDANCE : records
    SESSION ||--o{ QR_TOKEN : issues
    USER ||--o{ ATTENDANCE : student

    QR_TOKEN {
        uuid id PK
        uuid session_id FK
        string token_value UK
        timestamp issued_at
        timestamp expires_at
        boolean used
    }
    ATTENDANCE {
        uuid id PK
        uuid session_id FK
        uuid student_user_id FK
        string status "present|absent|excused"
        string marked_by "qr|manual"
        uuid marked_by_user_id FK "nullable"
        timestamp marked_at
        string scan_failure_reason "nullable"
    }
```

---

<a id="d-6"></a>

## Domain 6 — Payments & Invoicing

```mermaid
erDiagram
    USER ||--o{ INVOICE : owes
    GROUP ||--o{ INVOICE : for
    INVOICE ||--o{ PAYMENT : settled_by
    INVOICE ||--o{ INVOICE_DISCOUNT : applies
    DISCOUNT ||--o{ INVOICE_DISCOUNT : used_in
    PAYMENT_GATEWAY ||--o{ PAYMENT : processes

    INVOICE {
        uuid id PK
        uuid student_user_id FK
        uuid group_id FK
        uuid center_id FK
        decimal amount
        decimal balance_due
        date issue_date
        date due_date
        string period_label "Sept|Oct|Term1|..."
        string status "issued|paid|partial|overdue|cancelled"
    }
    PAYMENT {
        uuid id PK
        uuid invoice_id FK
        decimal amount
        string method "cash|paymob|fawry|instapay|visa"
        string gateway_ref
        string status "success|failed|pending"
        timestamp paid_at
        uuid recorded_by_user_id FK "nullable"
    }
    DISCOUNT {
        uuid id PK
        uuid center_id FK
        string code UK
        string type "siblings|coupon|multi_subject|manual"
        decimal value
        string value_type "percent|fixed"
        date valid_from
        date valid_to
    }
    INVOICE_DISCOUNT {
        uuid id PK
        uuid invoice_id FK
        uuid discount_id FK
        decimal applied_amount
    }
    PAYMENT_GATEWAY {
        uuid id PK
        uuid center_id FK
        string provider
        string api_key_encrypted
        boolean active
    }
```

---

<a id="d-7"></a>

## Domain 7 — Content

```mermaid
erDiagram
    USER ||--o{ CONTENT : uploads
    GROUP ||--o{ CONTENT_SCOPE : exposes
    CONTENT ||--o{ CONTENT_SCOPE : visible_in
    SESSION ||--o{ CONTENT : attached_to
    USER ||--o{ CONTENT_VIEW : views
    CONTENT ||--o{ CONTENT_VIEW : viewed_by

    CONTENT {
        uuid id PK
        uuid uploaded_by_user_id FK
        uuid session_id FK "nullable"
        string title
        string content_type "video|pdf|image|external_link"
        string storage_type "self|external"
        string url
        bigint size_bytes
        boolean watermark_enabled
        string status "processing|ready|failed"
        timestamp created_at
    }
    CONTENT_SCOPE {
        uuid id PK
        uuid content_id FK
        string scope_type "single_group|multi_groups|public_marketing"
        uuid group_id FK "nullable"
    }
    CONTENT_VIEW {
        uuid id PK
        uuid content_id FK
        uuid student_user_id FK
        boolean watched
        int progress_percent
        timestamp last_viewed_at
    }
```

---

<a id="d-8"></a>

## Domain 8 — Assessments

```mermaid
erDiagram
    USER ||--o{ QUESTION : authors
    SUBJECT ||--o{ QUESTION : about
    QUESTION ||--o{ QUESTION_CHOICE : has
    QUIZ ||--o{ QUIZ_ATTEMPT : taken
    QUIZ ||--o{ QUIZ_QUESTION : includes
    QUESTION ||--o{ QUIZ_QUESTION : appears_in
    QUIZ_ATTEMPT ||--o{ ATTEMPT_ANSWER : answers
    QUIZ_QUESTION ||--o{ ATTEMPT_ANSWER : for_question
    GROUP ||--o{ QUIZ : assigned_to

    QUESTION {
        uuid id PK
        uuid teacher_user_id FK
        uuid subject_id FK
        string lesson
        string difficulty "easy|medium|hard"
        string question_type "mcq|tf"
        string question_text
        int points
        int time_estimate_seconds
        json tags
        boolean deleted
    }
    QUESTION_CHOICE {
        uuid id PK
        uuid question_id FK
        string choice_text
        boolean is_correct
        int order_index
    }
    QUIZ {
        uuid id PK
        uuid group_id FK
        uuid teacher_user_id FK
        string title
        string mode "online|paper_grade|paper_photo"
        int total_questions
        int total_points
        int time_limit_minutes
        boolean random_order
        boolean lockdown_mode
        string late_policy "hard_cutoff"
        string feedback_type "full|partial|score_only"
        string release_timing "immediate|after_deadline|after_all_submit"
        timestamp open_at
        timestamp deadline_at
    }
    QUIZ_QUESTION {
        uuid id PK
        uuid quiz_id FK
        uuid question_id FK
        int order_index
    }
    QUIZ_ATTEMPT {
        uuid id PK
        uuid quiz_id FK
        uuid student_user_id FK
        timestamp started_at
        timestamp submitted_at
        int seconds_used
        decimal score
        decimal max_score
        string status "in_progress|submitted|auto_submitted|graded"
        int warnings_count
    }
    ATTEMPT_ANSWER {
        uuid id PK
        uuid attempt_id FK
        uuid quiz_question_id FK
        uuid choice_id FK "nullable"
        boolean is_correct
        decimal points_awarded
    }
```

---

<a id="d-9"></a>

## Domain 9 — Communications

```mermaid
erDiagram
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ ANNOUNCEMENT : authors
    ANNOUNCEMENT ||--o{ ANNOUNCEMENT_TARGET : targets
    USER ||--o{ NOTIFICATION_PREFERENCE : configures

    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        string event_type
        string title
        string body
        json payload
        string channel "in_app|email|sms"
        boolean read
        timestamp created_at
    }
    ANNOUNCEMENT {
        uuid id PK
        uuid sender_user_id FK
        uuid center_id FK
        string scope "group|teacher_groups|center|grade"
        string title
        string body
        timestamp created_at
    }
    ANNOUNCEMENT_TARGET {
        uuid id PK
        uuid announcement_id FK
        uuid group_id FK "nullable"
        string grade "nullable"
    }
    NOTIFICATION_PREFERENCE {
        uuid user_id PK_FK
        string level "all|critical_only"
        boolean email_enabled
        boolean in_app_enabled
    }
```

---

<a id="d-10"></a>

## Domain 10 — SaaS, Reviews & Audit

```mermaid
erDiagram
    SAAS_PLAN ||--o{ CENTER : subscribed_by
    CENTER ||--o{ SAAS_INVOICE : pays
    USER ||--o{ REVIEW : authors
    CENTER ||--o{ REVIEW : reviewed
    USER ||--o{ REVIEW : about_teacher
    REVIEW ||--o| REVIEW_REPLY : has
    USER ||--o{ DISPUTE : opens
    USER ||--o{ AUDIT_LOG : performs

    SAAS_PLAN {
        int id PK
        string code "free|basic|pro|enterprise"
        decimal monthly_price
        int max_students
        int max_teachers
        int max_branches
        bigint storage_bytes
        boolean videos_allowed
        boolean marketplace_listing
        boolean api_access
    }
    SAAS_INVOICE {
        uuid id PK
        uuid center_id FK
        int plan_id FK
        decimal amount
        string period "monthly|yearly"
        date period_start
        date period_end
        string status "paid|pending|failed|refunded"
    }
    REVIEW {
        uuid id PK
        uuid student_user_id FK
        uuid center_id FK
        uuid teacher_user_id FK "nullable"
        int overall_rating "1-5"
        int teaching_quality
        int facility
        int value_for_money
        int communication
        string comment
        string moderation_status "pending|published|rejected"
        timestamp created_at
    }
    REVIEW_REPLY {
        uuid id PK
        uuid review_id FK UK
        uuid replied_by_user_id FK
        string body
        timestamp created_at
    }
    DISPUTE {
        uuid id PK
        uuid opened_by_user_id FK
        uuid center_id FK
        string dispute_type "refund|service_quality|misconduct"
        string description
        json evidence_urls
        string status "new|in_review|resolved|rejected"
        uuid resolved_by_admin_id FK "nullable"
        string resolution_note
        timestamp created_at
        timestamp resolved_at
    }
    AUDIT_LOG {
        uuid id PK
        uuid user_id FK
        string action
        string entity_type
        uuid entity_id
        string ip
        json before_state
        json after_state
        timestamp created_at
    }
    BLACKLIST {
        uuid id PK
        uuid user_id FK
        string reason
        timestamp blocked_at
    }
```

---

## ملاحظات تنفيذية

1. **Soft Delete** على Entities الحساسة (User, Center, Group) — الـ `deleted_at` بدل ما تتحذف فعلاً.
2. **Audit Log** على كل Action حساس (دفع، إلغاء، حذف، تغيير صلاحيات).
3. **PII Anonymization**: لما User يتحذف نهائياً، أي records مرتبطة بيه تستبدل الاسم/الموبايل/الإيميل بـ `Deleted User`.
4. **Multi-tenancy**: كل Entity مرتبط بسنتر بيحمل `center_id` كـ Foreign Key — Row-Level Security ممكن تتفعّل على الباكإند.
5. **Indexing Recommendations**:
   - `(center_id, status)` على `GROUP`, `INVOICE`, `SESSION`.
   - `(student_user_id, group_id)` على `GROUP_MEMBER`, `ATTENDANCE`.
   - `(session_id, expires_at)` على `QR_TOKEN`.
   - `(user_id, read, created_at)` على `NOTIFICATION`.

---

**End of file — DATA-MODEL.md**

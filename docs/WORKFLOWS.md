# Workflows — منصة سناتر

> **Phase 16** — 8 سير عمل أساسية بصيغة **Mermaid**.  
> اللي بيعرض الـ Markdown على GitHub أو VS Code (مع Mermaid extension) هيشوف الديجرامز جاهزة.

---

## فهرس Workflows

1. [Center Onboarding](#wf-1)
2. [Student Sign-up & Center Join](#wf-2)
3. [Group Enrollment](#wf-3)
4. [Session Lifecycle (Schedule → Attendance)](#wf-4)
5. [Online Payment](#wf-5)
6. [Late Payment & Lockout](#wf-6)
7. [Quiz Lifecycle](#wf-7)
8. [Dispute Resolution](#wf-8)

---

<a id="wf-1"></a>

## 1) Center Onboarding

```mermaid
flowchart TD
    A[Center Owner يدخل Marketplace] --> B[يضغط Register Center]
    B --> C[Sign-up: بيانات شخصية + بيانات السنتر]
    C --> D[رفع البطاقة + رخصة السنتر]
    D --> E[Phone OTP Verification]
    E --> F{Super Admin Review}
    F -- Approved --> G[Center Owner يدخل Setup Wizard]
    F -- Rejected --> X[إشعار بالسبب + إمكانية إعادة الإرسال]
    G --> H[إنشاء الفرع الرئيسي + الغرف]
    H --> I[ضبط سياسات الإلغاء والدفع]
    I --> J[ربط Payment Gateway]
    J --> K[اختيار SaaS Plan]
    K --> L{Free أم Paid?}
    L -- Free --> M[تفعيل بإمكانيات محدودة]
    L -- Paid --> N[دفع SaaS]
    N --> O[تفعيل كامل + Subdomain جاهز]
    M --> P[السنتر شغّال]
    O --> P
```

---

<a id="wf-2"></a>

## 2) Student Sign-up & Center Join

```mermaid
flowchart TD
    A[Public Visitor يدخل Marketplace] --> B[بيتصفح بدون Login]
    B --> C[يختار سنتر معيّن]
    C --> D[Center Profile Page]
    D --> E[يضغط Request to Join]
    E --> F{مسجّل؟}
    F -- لا --> G[Sign-up Form: 4 أسماء + موبايلات + بيانات الطالب]
    F -- نعم --> H[تأكيد طلب الانضمام]
    G --> I[Phone OTP]
    I --> J[تأكيد الإنشاء]
    J --> H
    H --> K[Status: Pending Review]
    K --> L{Center Admin Reviews}
    L -- Approve --> M[إشعار قبول للطالب]
    L -- Reject --> N[إشعار رفض + سبب]
    M --> O[الطالب يدخل Center Dashboard]
    O --> P[يبدأ يختار مادة + مجموعة]
```

---

<a id="wf-3"></a>

## 3) Group Enrollment

```mermaid
flowchart TD
    A[الطالب داخل Center Dashboard] --> B[Subjects Page]
    B --> C[يختار مادة]
    C --> D[List of Teachers للمادة]
    D --> E[يختار مدرّس]
    E --> F[List of Groups للمدرّس]
    F --> G[يختار مجموعة]
    G --> H{Capacity Available?}
    H -- No --> I[رسالة: المجموعة Full]
    H -- Yes --> J[Submit Request to Join]
    J --> K{Subscription Active?}
    K -- No --> L[إشعار: ادفع أولاً]
    K -- Yes --> M[Status: Pending Approval]
    M --> N{Teacher / Assistant Approves}
    N -- Approve --> O[Status: Enrolled]
    N -- Reject --> P[إشعار رفض + سبب]
    O --> Q[Auto-generate Sessions in Calendar]
    Q --> R[Auto-generate Invoice]
    R --> S[Notification to Student + Parent]
```

---

<a id="wf-4"></a>

## 4) Session Lifecycle (Schedule → Attendance)

```mermaid
flowchart TD
    A[Group Created] --> B[System Generates Sessions من start إلى end]
    B --> C[Session Scheduled]
    C --> D[1h Before: Reminder للطلاب]
    D --> E[Teacher يدخل القاعة]
    E --> F{أي قرار؟}
    F -- Cancel --> G[Cancel Reason] --> H[Notify Students + Parents]
    F -- Reschedule --> I[New Slot] --> J[Conflict Check] --> K[Notify + 24h Reminder Later]
    F -- Continue --> L[Generate Dynamic QR]
    L --> M[QR Token Rotates كل 30s]
    M --> N[Student يسكن QR]
    N --> O{Multi-Layer Check}
    O -- Token Invalid --> P[Reject Scan]
    O -- Not Enrolled --> P
    O -- Subscription Inactive --> P
    O -- Wrong Time --> P
    O -- All Pass --> Q[Mark Attendance: Present]
    Q --> R[Update Attendance Log]
    R --> S[15min after start: لو مفيش Scan → Absent]
    S --> T[Notify Parent]
    L --> U[Session Ends]
    U --> V[Teacher يقدر يرفع Recording]
    V --> W[Watermarking في الباكإند]
    W --> X[Content available للطلاب]
```

---

<a id="wf-5"></a>

## 5) Online Payment

```mermaid
flowchart TD
    A[Student يفتح Invoice] --> B[يضغط Pay Online]
    B --> C{اختيار طريقة}
    C -- Paymob --> D[Redirect to Paymob]
    C -- Fawry --> E[Redirect to Fawry]
    C -- Instapay --> F[Redirect to Instapay]
    D --> G[Student يدخل بيانات الدفع]
    E --> G
    F --> G
    G --> H{Gateway Confirms?}
    H -- Failed --> I[Failure Page + Retry Option]
    H -- Success --> J[Webhook to Senters Backend]
    J --> K[Direct Payout للسنتر]
    K --> L[Update Invoice: Paid]
    L --> M[Generate Receipt PDF]
    M --> N[Notify Student + Parent]
    N --> O[Unlock Content & QR Access]
```

---

<a id="wf-6"></a>

## 6) Late Payment & Lockout

```mermaid
flowchart TD
    A[Invoice Issued] --> B[Due Date Approaching]
    B --> C[Reminder 3 days قبل Due]
    C --> D[Reminder on Due Date]
    D --> E{Paid?}
    E -- Yes --> F[Mark Paid + Done]
    E -- No --> G[Enter Grace Period]
    G --> H[Daily Reminders خلال Grace]
    H --> I{Paid قبل نهاية Grace?}
    I -- Yes --> F
    I -- No --> J[Lock Content Access]
    J --> K[Lock QR Attendance]
    K --> L[Notify Student + Parent]
    L --> M{Student يدفع لاحقاً?}
    M -- Yes --> N[Auto-Unlock Content & QR]
    N --> F
    M -- No --> O[يفضل في Lockout]
    O --> P[Center Admin يقدر يفصل الطالب يدوياً]
```

---

<a id="wf-7"></a>

## 7) Quiz Lifecycle

```mermaid
flowchart TD
    A[Teacher Creates Quiz] --> B[يحدد Settings: time, lessons, count, difficulty]
    B --> C[Random Generation per Student]
    C --> D[Notify Students]
    D --> E[Student يفتح Quiz]
    E --> F{قبل Deadline?}
    F -- لا --> G[Score = 0 إلا لو Reopened]
    F -- نعم --> H[Lockdown Mode? → Full-Screen]
    H --> I[Timer يبدأ]
    I --> J[Student يجاوب]
    J --> K[Auto-Save Each Change]
    K --> L{Tab Switch / Disconnect?}
    L -- Tab Switch --> M[Warning يتسجل]
    L -- Disconnect --> N[الطالب يدخل تاني]
    N --> O[Timer يكمّل من اللي وقف عنده]
    O --> J
    M --> J
    J --> P{Time Up أو Submit؟}
    P -- Time Up --> Q[Auto-Submit]
    P -- Submit --> Q
    Q --> R[Auto-Grading للـ MCQ/TF]
    R --> S{Grade Release Timing?}
    S -- Immediately --> T[Show Score + Feedback]
    S -- After Deadline --> U[Wait + Show Later]
    S -- After All Submit --> V[Wait Until Last]
    T --> W[Notify Student + Parent]
    U --> W
    V --> W
```

---

<a id="wf-8"></a>

## 8) Dispute Resolution

```mermaid
flowchart TD
    A[User encounters Issue] --> B{نوع النزاع؟}
    B -- Refund --> C[Open Refund Dispute]
    B -- Service Quality --> D[Open Service Complaint]
    B -- Misconduct --> E[Report Misconduct]
    C --> F[Form: Amount + Reason + Evidence]
    D --> F
    E --> G[Anonymous Option + Evidence]
    F --> H[Submit to Super Admin]
    G --> H
    H --> I[Status: New]
    I --> J[Super Admin Investigates]
    J --> K[Contact Center / User للحصول على ردود]
    K --> L{Decision}
    L -- For User --> M[Force Action: Refund / Warning / Ban]
    L -- For Center --> N[Reject Dispute + Reason]
    L -- Compromise --> O[Mediated Settlement]
    M --> P[Notify Both Parties + Status: Resolved]
    N --> P
    O --> P
    P --> Q{Severe Misconduct?}
    Q -- Yes --> R[Add Owner to Blacklist]
    Q -- No --> S[Close Case]
    R --> S
```

---

**End of file — WORKFLOWS.md**

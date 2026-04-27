# 📅 User Stories — Entity: Attendance (الحضور)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/attendance.md`](../en/attendance.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Attendance** entity بيتتبّع حضور الطلاب في الـ Sessions. كل سجل حضور:

- بينتمي لـ **طالب واحد** (Student) و **حصة واحدة** (Session).
- بيحمل **Status** (Present أو Absent).
- بيحمل **Attendance_Mode** (QR_Scan أو Manual).
- بيحمل **Recorded_By** (User_ID للشخص اللي سجّل، أو System لو الـ grace period علّمه أوتوماتيك).

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **Status** | Present / Absent بس (مفيش Late) |
| **Attendance_Mode** | Manual / QR_Scan بس (مفيش Online) |
| **Grace Period** | `absence_grace_minutes` في `CenterPolicy` (افتراضي 15 دقيقة) |
| **تنبيه التراكم** | `absence_alert_threshold` في `CenterPolicy` (افتراضي 3 غيابات) |
| **تعديل بعد الحصة** | المدرّس مايقدرش — Center Admin/Owner بس (مع Audit Log) |
| **Geofencing** | مفيش (الـ dynamic QR كفاية) |
| **Bulk Operations** | مفيش (تسجيل فردي بس) |
| **حصة Cancelled + scan** | الـ scan يترفض برسالة "الحصة ملغية" |
| **سجلات الطالب الساحب** | تفضل 6 شهور وبعدكده تتمسح أوتوماتيك |
| **Substitute Teacher** | مايقدرش يسجّل — Center Admin بس |
| **تنبيه التراكم** | إشعار فقط (مش تعليق) |
| **صلاحية الأسيستانت** | ON بالديفولت (في Default Permissions) |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | AT-01 | ضبط Grace Period للسنتر | 🔴 MVP |
| 2 | AT-02 | ضبط حد تنبيه تراكم الغياب | 🔴 MVP |
| 3 | AT-03 | تخصيص صلاحية الحضور للأسيستانت | 🔴 MVP |
| 4 | AT-04 | المدرّس يبدأ الحصة ويعرض QR ديناميكي | 🔴 MVP |
| 5 | AT-05 | الطالب يسجّل حضوره بـ QR Scan | 🔴 MVP |
| 6 | AT-06 | تسجيل حضور يدوي (Manual) | 🔴 MVP |
| 7 | AT-07 | عرض الحضور Real-time أثناء الحصة | 🔴 MVP |
| 8 | AT-08 | تسجيل غياب أوتوماتيك بعد Grace Period | 🔴 MVP |
| 9 | AT-09 | الطالب يشوف سجل حضوره | 🔴 MVP |
| 10 | AT-10 | ولي الأمر يشوف سجل حضور ابنه | 🔴 MVP |
| 11 | AT-11 | المدرّس يشوف سجل حضور طلابه | 🔴 MVP |
| 12 | AT-12 | تقارير الحضور لـ Center Admin/Owner | 🔴 MVP |
| 13 | AT-13 | إشعار غياب فوري لولي الأمر | 🔴 MVP |
| 14 | AT-14 | تنبيه تراكم الغياب | 🔴 MVP |
| 15 | AT-15 | تعديل سجل الحضور بعد الحصة | 🔴 MVP |
| 16 | AT-16 | منع المدرّس من التعديل بعد الحصة | 🔴 MVP |
| 17 | AT-17 | رفض QR Scan لحصة ملغية | 🔴 MVP |
| 18 | AT-18 | رفض QR Scan لحصة مش حصة الطالب | 🔴 MVP |
| 19 | AT-19 | رفض QR Scan لطالب مش مسدد | 🔴 MVP |
| 20 | AT-20 | منع الـ Substitute Teacher من التسجيل | 🔴 MVP |
| 21 | AT-21 | حذف سجلات الطالب الساحب بعد 6 شهور | 🔴 MVP |
| 22 | AT-22 | رفض QR Token المنتهي صلاحيته | 🔴 MVP |
| 23 | AT-23 | تصدير تقرير الحضور (PDF/Excel) | 🟡 Phase 2 |

---

# 🅰️ Setup & Configuration

## AT-01 — ضبط Grace Period للسنتر 🔴

**As a** Center Owner
**I want** أضبط مدة الـ grace period قبل ما النظام يعلّم الطلاب Absent تلقائياً
**So that** أتحكّم في مرونة التأخير حسب طبيعة سنتري.

### Acceptance Criteria

- **AC-1** — `Given` أنا Center Owner ودخلت على شاشة `إعدادات السنتر → سياسات الحضور`، `When` أعدّل القيمة `absence_grace_minutes`، `Then` النظام يحفظ القيمة في `CenterPolicy.absence_grace_minutes`.
- **AC-2** — `Given` السنتر ما ضبطش القيمة، `Then` النظام يستخدم القيمة الافتراضية = **15 دقيقة**.
- **AC-3** — `Given` Center Owner غيّر القيمة، `When` يحفظ، `Then` التغيير ينطبق على **الحصص الجاية فقط** (مش على حصص جارية أو منتهية).

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `absence_grace_minutes` | عدد صحيح بين 0 و 60 |

### Error Messages

| السبب | الرسالة |
|---|---|
| القيمة سالبة أو > 60 | "مدة Grace Period لازم تكون بين 0 و 60 دقيقة" |
| القيمة فاضية | "لازم تحدّد مدة Grace Period" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (لو الـ Owner فعّل صلاحية "ضبط السياسات")
- ❌ كل الباقي

### UI Hints

- شاشة `إعدادات السنتر → الحضور`.
- حقل رقمي + helper text: "عدد الدقائق من بداية الحصة قبل ما يتعلّم الطلاب اللي ما سجّلوش غياب."
- زرار "حفظ التغييرات" + Toast notification بعد الحفظ.

### Notes

- أي تغيير لازم يتسجّل في `Activity_Log` (action: `policy.attendance_grace.updated`).
- لو السنتر حدد القيمة = 0، الغياب يتعلّم فوراً مع بداية الحصة (مش مستحب لكن مسموح).

---

## AT-02 — ضبط حد تنبيه تراكم الغياب 🔴

**As a** Center Owner
**I want** أحدّد عدد الغيابات اللي بعدها يتبعت تنبيه تراكم
**So that** الأهالي والمدرّسين يتدخّلوا قبل ما الطالب يبعد عن المسار.

### Acceptance Criteria

- **AC-1** — `Given` أنا Center Owner، `When` أعدّل `absence_alert_threshold` في إعدادات السنتر، `Then` القيمة تتحفظ في `CenterPolicy`.
- **AC-2** — `Given` ما اتحددتش، `Then` القيمة الافتراضية = **3 غيابات** متتالية أو غير متتالية في نفس المجموعة خلال شهر.
- **AC-3** — `Given` طالب وصل للحد، `When` يتعلّم غياب جديد يساوي/يتجاوز الحد، `Then` يتبعت إشعار (راجع AT-14).

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `absence_alert_threshold` | عدد صحيح ≥ 1 (الحد الأعلى = 30) |

### Error Messages

| السبب | الرسالة |
|---|---|
| القيمة < 1 | "حد التنبيه لازم يكون 1 على الأقل" |
| القيمة > 30 | "حد التنبيه لازم يكون 30 أو أقل" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (لو فعّلت صلاحية ضبط السياسات)

### UI Hints

- نفس شاشة AT-01.
- Helper text: "عدد الغيابات اللي بعدها يتبعت تنبيه لولي الأمر والمدرّس."

---

## AT-03 — تخصيص صلاحية الحضور للأسيستانت 🔴

**As a** Teacher
**I want** أتحكّم لو الأسيستانت بتاعي يقدر يسجّل حضور ولا لأ
**So that** أقسّم المهام حسب اللي بيفيد مجموعتي.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس عيّنت أسيستانت جديد، `Then` صلاحية `attendance.record` تكون **ON بالديفولت**.
- **AC-2** — `Given` دخلت على شاشة `أسيستانتي → [اسم الأسيستانت]`، `When` أعطّل التيك بتاع `تسجيل الحضور`، `Then` الأسيستانت ما يقدرش يفتح شاشة الحضور للحصص بعد كده.
- **AC-3** — `Given` غيّرت الصلاحية، `Then` التغيير يبدأ فوري على الـ Sessions الجاية (الجارية كمان).

### Permissions

- ✅ Teacher (للأسيستانت بتوعه فقط)
- ❌ كل الباقي

### UI Hints

- شاشة `أسيستانتي`.
- Checkbox "تسجيل حضور الطلاب" تحت قسم "الصلاحيات".
- لو الـ checkbox OFF والأسيستانت دخل شاشة الحضور، Toast: "ما عندكش صلاحية تسجيل الحضور لهذه المجموعة".

### Notes

- صلاحيات الأسيستانت الافتراضية حسب Phase 13: حضور + رفع محتوى + إدخال درجات.
- التغيير يتسجّل في `Activity_Log` (action: `assistant.permission.changed`).

---

# 🅱️ تسجيل الحضور Live

## AT-04 — المدرّس يبدأ الحصة ويعرض QR ديناميكي 🔴

**As a** Teacher
**I want** أبدأ الحصة وأعرض QR متغيّر للطلاب يسحبوه
**So that** أسجّل حضورهم بسرعة وأمن.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس، `When` الوقت ضمن نطاق الـ Session (من 5 دقايق قبل start_time لحد end_time)، `Then` يظهرلي زرار "ابدأ الحصة" في صفحة الحصة.
- **AC-2** — `Given` ضغطت "ابدأ الحصة"، `Then` النظام:
  - يغيّر حالة الحصة من `scheduled` لـ `in_progress`.
  - يولّد `SessionQRToken` صالح لمدة 30 ثانية.
  - يعرض QR على الشاشة بحجم كبير + Counter "ينتهي خلال X ثانية".
- **AC-3** — `Given` الـ token قارب على الانتهاء، `When` يتبقى ≤ 5 ثوانٍ، `Then` يتولّد token جديد تلقائياً ويتحدّث الـ QR من غير ما المدرّس يعمل refresh.
- **AC-4** — `Given` الحصة في حالة `in_progress`، `Then` المدرّس يقدر يضغط "إنهاء الحضور" في أي وقت ليقفل التسجيل قبل انتهاء الـ grace period.
- **AC-5** — `Given` الحصة منتهية أو ملغية، `Then` زرار "ابدأ الحصة" مايظهرش.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| Session status | لازم تكون `scheduled` |
| Time | لازم يكون ضمن `start_time - 5min` لـ `end_time` |
| Teacher identity | لازم يكون نفس `Session.teacher_id` (مش substitute) |

### Error Messages

| السبب | الرسالة |
|---|---|
| الحصة لسه ما حانش معادها | "الحصة لسه ما بدأتش، استنّى لحد {start_time}" |
| الحصة خلصت | "ميعاد الحصة انتهى، مش هتقدر تبدأ" |
| الحصة ملغية | "الحصة دي ملغية، مفيش تسجيل حضور" |
| المدرّس مش الأصلي (Substitute) | "الـ substitute teacher ما يقدرش يسجّل حضور — تواصل مع إدارة السنتر" |

### Permissions

- ✅ Teacher (الأصلي بس)
- ✅ Teacher Assistant (لو الصلاحية ON)
- ❌ Substitute Teacher
- ❌ Student / Parent / Visitor

### UI Hints

- شاشة `حصصي → [الحصة] → الحضور`.
- الـ QR يظهر full-screen على ضغطة، ويرجع normal على Esc.
- تحت الـ QR: عداد "ينتهي خلال {X}s" + لائحة الحاضرين الجارية.

### Notes

- الـ QR Token = string عشوائي مشفّر يحتوي `session_id` + `nonce` + `expires_at`. مش بيتشفر JWT بس عشان نمنع Reverse engineering.
- لو المدرّس قفل الصفحة، الـ QR يبطل التولّد لكن التوكنات اللي اتولدت قبل كده تفضل صالحة لـ 30ث.

---

## AT-05 — الطالب يسجّل حضوره بـ QR Scan 🔴

**As a** Student
**I want** أمسح QR الحصة من موبايلي عشان أسجّل حضوري
**So that** ما اتأخّرش في صف ولا أعتمد على المدرّس يكتب اسمي يدوي.

### Acceptance Criteria

- **AC-1** — `Given` أنا طالب فاتح المنصة على موبايلي، `When` ضغطت "سجّل حضور"، `Then` يفتح ماسح كاميرا داخل الـ web app (PWA).
- **AC-2** — `Given` مسحت QR صالح، `Then` النظام يفحص بالترتيب:
  1. الـ QR Token موجود وما انتهتش صلاحيته.
  2. الطالب enrolled في الـ group بتاعة الحصة (`Enrollment.status = 'active'`).
  3. الـ Session في حالة `in_progress`.
  4. الطالب عنده فاتورة مدفوعة للفترة الجارية (مش `overdue` بعد `grace_period`).
  5. مفيش `Attendance` record موجود مسبقاً للطالب في نفس الحصة.
- **AC-3** — `Given` كل الـ checks اتعدّت، `Then` يتسجّل `Attendance` بـ:
  - `status = 'present'`
  - `attendance_mode = 'qr_scan'`
  - `recorded_by = student_user_id`
  - `marked_at = now()`
- **AC-4** — `Given` التسجيل تم، `Then` رسالة نجاح "تم تسجيل حضورك ✓" + إضافة الطالب في لائحة الحاضرين عند المدرّس real-time.

### Validation Rules

| الحالة | السلوك |
|---|---|
| QR Token expired | رفض + رسالة (راجع AT-22) |
| طالب مش enrolled | رفض (راجع AT-18) |
| حصة ملغية | رفض (راجع AT-17) |
| طالب مش مسدد | رفض (راجع AT-19) |
| سجل موجود مسبقاً | رفض برسالة "أنت مسجل حضور بالفعل" |

### Error Messages

| السبب | الرسالة |
|---|---|
| كاميرا مش متاحة | "متقدرش نوصل لكاميرا الموبايل. اطلب من المدرّس يسجّل حضورك يدوياً" |
| QR Token expired | "الكود انتهت صلاحيته، اطلب من المدرّس يجدّد" |
| QR من حصة تانية | "الكود ده مش حصتك، اتأكد إنك سحبت كود حصتك الحالية" |
| سجل موجود مسبقاً | "أنت مسجل حضور بالفعل في الحصة دي ✓" |

### Permissions

- ✅ Student (لنفسه فقط)
- ❌ كل الباقي

### UI Hints

- زرار "سجّل حضوري" في أعلى Dashboard الطالب.
- الكاميرا full-screen مع إطار توجيهي للـ QR.
- Haptic feedback (اهتزاز) عند نجاح المسح.
- Sound feedback اختياري.

### Notes

- لو الموبايل أوفلاين، الـ scan يفشل برسالة واضحة "ما فيش إنترنت — اطلب تسجيل يدوي".
- الـ scan لازم يحصل من **device الطالب** نفسه (مش من device صديقه) — التحقق ضمني عبر الـ session JWT.

---

## AT-06 — تسجيل حضور يدوي (Manual) 🔴

**As a** Teacher / Teacher Assistant
**I want** أسجّل حضور طالب يدوياً
**So that** الطلاب اللي موبايلهم مش معاهم أو الكاميرا فاشلة يقدروا يحضروا.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس/أسيستانت في شاشة الحضور، `Then` تظهرلي لائحة كل الطلاب المسجّلين في المجموعة مع status: `present` / `absent` / `not_marked`.
- **AC-2** — `When` أضغط على طالب status = `not_marked`، `Then` يتحوّل لـ `present` بـ:
  - `attendance_mode = 'manual'`
  - `recorded_by = teacher/assistant_user_id`
- **AC-3** — `Given` الطالب status = `present` (سواء بـ QR أو Manual)، `When` المدرّس ضغط عليه تاني، `Then` يطلب confirm "إلغاء حضور الطالب؟" — لو وافق، يتحوّل لـ `not_marked`.
- **AC-4** — `Given` Session في حالة `completed` (انتهت)، `Then` المدرّس مايقدرش يعمل تعديل (راجع AT-16).

### Validation Rules

- Session status = `in_progress` (مش `completed` ولا `cancelled`).
- المستخدم لازم يكون عنده صلاحية `attendance.record` على الـ session/group دي.

### Error Messages

| السبب | الرسالة |
|---|---|
| Session منتهية | "الحصة خلصت، مش هتقدر تعدّل الحضور دلوقتي. اتواصل مع إدارة السنتر" |
| الأسيستانت مش معاه صلاحية | "ما عندكش صلاحية تسجيل حضور لهذه المجموعة" |

### Permissions

- ✅ Teacher (لمجموعاته)
- ✅ Teacher Assistant (لو الصلاحية ON)
- ❌ Substitute Teacher
- ❌ Student / Parent

### UI Hints

- لائحة الطلاب بالأسماء + صور صغيرة + status icons (✓ أخضر للحاضر، ✗ أحمر للغايب، رمادي لـ not_marked).
- عند الضغط، tooltip سريع "تم التسجيل ✓".
- زرار "إنهاء الحضور" بأعلى الصفحة (راجع AT-08).

---

## AT-07 — عرض الحضور Real-time أثناء الحصة 🔴

**As a** Teacher / Teacher Assistant
**I want** أشوف لائحة الحاضرين بتتحدّث لحظياً وأنا بعرض الـ QR
**So that** أعرف عدد المتأخرين وأقدر أتدخّل لو في مشكلة.

### Acceptance Criteria

- **AC-1** — `Given` الحصة `in_progress`، `Then` الشاشة تعرض:
  - عداد `حاضر / إجمالي` (مثلاً 12/20).
  - لائحة الحاضرين بترتيب وقت التسجيل (الأحدث فوق).
  - لائحة الـ not_marked تحت.
- **AC-2** — `Given` طالب جديد سحب QR أو سُجّل manually، `Then` لائحة الحاضرين تتحدّث خلال أقل من ثانية (WebSocket / Server-Sent Events).
- **AC-3** — `Given` المدرّس عمل sort/filter (مثلاً "الغيابات بس")، `Then` التحديث الـ real-time يحترم الفلتر.

### Permissions

- ✅ Teacher / Assistant (للحصة بتاعتهم)
- ✅ Center Owner / Admin (لأي حصة بالسنتر)

### UI Hints

- بادج Live بأعلى الشاشة لتأكيد إن الاتصال شغال.
- Animation بسيط لكل سجل جديد (Slide in من اليمين).

### Notes

- لو الـ WebSocket انقطع، Polling fallback كل 5 ثوانٍ.

---

## AT-08 — تسجيل غياب أوتوماتيك بعد Grace Period 🔴

**As a** System
**I want** أعلّم اللي ما سجلوش حضور Absent تلقائياً بعد انتهاء الـ grace period
**So that** سجلات الغياب تكون كاملة من غير تدخّل يدوي للمدرّس.

### Acceptance Criteria

- **AC-1** — `Given` Session في حالة `in_progress`، `When` يمر `start_time + absence_grace_minutes`، `Then` Background job يفحص كل الطلاب المسجّلين في المجموعة (`Enrollment.status='active'`).
- **AC-2** — `Given` طالب ما عندوش `Attendance` record للحصة، `Then` يتسجّل تلقائياً بـ:
  - `status = 'absent'`
  - `attendance_mode = 'manual'` (لإن مفيش mode أوتوماتيك)
  - `recorded_by = NULL` أو `system_user_id` خاص
- **AC-3** — `Given` الطالب اتسجّل غياب أوتوماتيك، `Then` يتبعت إشعار غياب لولي الأمر (راجع AT-13).
- **AC-4** — `Given` المدرّس ضغط "إنهاء الحضور" قبل انتهاء الـ grace period، `Then` نفس الـ logic يشتغل فوراً (مش بعد الـ grace).
- **AC-5** — `Given` الحصة منتهية (تم end_time)، `Then` Session.status يتحوّل لـ `completed` ولا أي تعديل أوتوماتيك بعد كده.

### Validation Rules

- الـ background job يشتغل كل دقيقة.
- مايعلّمش غياب لطلاب status = `not_active` (مثلاً اللي غادروا المجموعة قبل الحصة).

### Permissions

- 🤖 System فقط

### Notes

- ده بيشتغل even لو المدرّس قفل صفحة الحصة.
- الـ job يستخدم Idempotency keys عشان مايعلمش نفس الطالب مرتين.

---

# 🅲 العرض والمتابعة

## AT-09 — الطالب يشوف سجل حضوره 🔴

**As a** Student
**I want** أشوف سجل حضوري الكامل عبر الزمن
**So that** أتابع التزامي وأشوف نسبة حضوري في كل مجموعة.

### Acceptance Criteria

- **AC-1** — `Given` أنا طالب في صفحة `سجل حضوري`، `Then` تظهرلي قايمة كل الحصص اللي أنا مسجل فيها مرتبة من الأحدث للأقدم.
- **AC-2** — كل صف يحتوي:
  - تاريخ الحصة + اليوم
  - اسم المجموعة + المدرّس
  - Status badge (حاضر ✓ / غايب ✗)
  - Mode (QR / يدوي) — معلومة ثانوية صغيرة
- **AC-3** — `Given` فلترت بمجموعة واحدة، `Then` تظهر:
  - نسبة الحضور (مثلاً 87%).
  - عدد الحاضر / الإجمالي (مثلاً 13/15).
- **AC-4** — `Given` فلترت بـ "غيابات بس"، `Then` تظهر الغيابات فقط.

### Permissions

- ✅ Student (لسجله فقط)

### UI Hints

- Tabs: "كل المجموعات" / "لكل مجموعة على حدة".
- Calendar view اختياري (Phase 2).

### Notes

- البيانات تتقفل بعد 6 شهور من ترك المجموعة (راجع AT-21).

---

## AT-10 — ولي الأمر يشوف سجل حضور ابنه 🔴

**As a** Parent
**I want** أشوف سجل حضور ابني
**So that** أتابعه وأتدخّل لو في تراخي.

### Acceptance Criteria

- **AC-1** — `Given` أنا ولي أمر مربوط بحساب طالب، `Then` تظهرلي نفس واجهة AT-09 لكن للطالب المرتبط.
- **AC-2** — `Given` عندي أكتر من ابن مربوط، `Then` تظهرلي قائمة منسدلة لاختيار الطفل.

### Permissions

- ✅ Parent (لطفله/أطفاله المرتبطين)

### UI Hints

- نفس واجهة AT-09 + مؤشّر "أنت بتشوف سجل {اسم الطفل}".

---

## AT-11 — المدرّس يشوف سجل حضور طلابه 🔴

**As a** Teacher
**I want** أشوف سجلات حضور كل طلابي
**So that** أرصد المتغيّبين بكثرة وأتدخّل.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس، `When` أدخل على `طلابي → [اسم الطالب]`، `Then` تظهرلي صفحة الطالب فيها sub-tab "الحضور".
- **AC-2** — Sub-tab الحضور يعرض:
  - نسبة الحضور الإجمالية (في كل مجموعاتي معاه).
  - بعد تقسيم حسب المجموعة لو الطالب في أكتر من مجموعة معاه.
  - قائمة كاملة بالحصص (بنفس format AT-09).
- **AC-3** — `Given` المدرّس عمل sort بالنسبة الأقل أولاً، `Then` الطلاب اللي حضورهم ضعيف يظهروا على الأول.

### Permissions

- ✅ Teacher (لطلاب مجموعاته فقط)

### UI Hints

- Heatmap calendar (Phase 2).

---

## AT-12 — تقارير الحضور لـ Center Admin/Owner 🔴

**As a** Center Owner / Admin
**I want** أشوف تقارير الحضور على مستوى السنتر
**So that** أراقب الأداء التشغيلي.

### Acceptance Criteria

- **AC-1** — `Given` أنا Center Owner/Admin، `When` أدخل `التقارير → الحضور`، `Then` تظهر:
  - معدّل الحضور العام للسنتر (هذا الأسبوع / الشهر / Custom range).
  - أعلى/أقل المجموعات معدّل حضوراً.
  - أعلى/أقل المدرّسين معدّل حضوراً.
  - أكتر 10 طلاب غياباً.
- **AC-2** — `Given` ضغطت على مجموعة، `Then` تفتح تفاصيل المجموعة (نفس AT-11 لكن متوسّعة).

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (لو الصلاحية مفعّلة)

### UI Hints

- Charts: bar + line.
- زرار Export → PDF/Excel (Phase 2 — راجع AT-23).

---

# 🅳 الإشعارات

## AT-13 — إشعار غياب فوري لولي الأمر 🔴

**As a** Parent
**I want** أستلم إشعار فوري لما ابني يتعلّم غياب
**So that** أعرف بسرعة لو في مشكلة.

### Acceptance Criteria

- **AC-1** — `Given` طالب اتسجّل عليه `Attendance.status='absent'` (سواء أوتوماتيك أو يدوي)، `Then` يتبعت إشعار خلال 60 ثانية.
- **AC-2** — الإشعار يروح عبر:
  - **In-App Notification** (دايماً)
  - **Email** (دايماً، لو ولي الأمر فعّل الإيميل)
- **AC-3** — Body الإشعار: "ابنك {اسم الطالب} اتسجّل غياب في حصة {اسم المجموعة} يوم {التاريخ} الساعة {الوقت}".
- **AC-4** — الإشعار عليه CTA "اتصل بالمدرّس" يفتح dialer (لو الموبايل) أو يعرض رقم المدرّس.
- **AC-5** — `Given` ولي الأمر مفضّل `notifications.mode = 'critical_only'`، `Then` إشعار الغياب يعتبر critical ويوصل.

### Permissions

- ✅ Parent (لطفله)
- ✅ Student (لنفسه — كنسخة)

### Notes

- المدرّس **مش** بيستلم إشعار لكل غياب (عشان مايتزحمش)، بس بيستلم تنبيه تراكم (راجع AT-14).
- الإشعار يحفظ في `Notification` table (راجع entity Notification).

---

## AT-14 — تنبيه تراكم الغياب 🔴

**As a** Parent / Teacher / Center Admin
**I want** أستلم تنبيه لما الطالب يتجاوز حد الغيابات
**So that** أتدخل بسرعة قبل ما الموقف يسوء.

### Acceptance Criteria

- **AC-1** — `Given` طالب اتعلّم عليه غياب جديد، `When` عدد غياباته في المجموعة دي خلال آخر 30 يوم >= `absence_alert_threshold`، `Then` يتبعت إشعار تنبيه تراكم.
- **AC-2** — التنبيه يروح لـ:
  - ولي الأمر
  - المدرّس صاحب المجموعة
  - Center Admin / Owner
- **AC-3** — Body: "⚠️ الطالب {اسم} وصل لـ {N} غيابات في مجموعة {اسم المجموعة} خلال آخر 30 يوم".
- **AC-4** — التنبيه يتبعت **مرّة واحدة** لما الحد يتعدى — مش كل غياب بعد كده. لو الطالب رجع للمستوى الطبيعي (نزل تحت الحد) ثم تعدى تاني، يتبعت مرّة جديدة.
- **AC-5** — التنبيه ما يقفلش حساب الطالب، مفيش تعليق تلقائي (راجع القرار: إشعار فقط).

### Permissions

- 🤖 System

### Notes

- الـ logic يعتمد على عدد `Attendance.status='absent'` في آخر 30 يوم لكل (student, group) pair.
- ضمن `Notification.category='attendance_alert'`.

---

# 🅴 التعديل والتصحيح

## AT-15 — تعديل سجل الحضور بعد الحصة 🔴

**As a** Center Owner / Admin
**I want** أعدّل سجل حضور بعد انتهاء الحصة لو حصل خطأ
**So that** السجلات تكون دقيقة.

### Acceptance Criteria

- **AC-1** — `Given` أنا Center Owner/Admin (وعندي صلاحية)، `When` أدخل `الحصة → سجل الحضور`، `Then` لكل طالب يظهرلي زرار "تعديل".
- **AC-2** — `Given` ضغطت تعديل لطالب، `Then` يفتح dialog فيه:
  - Status الحالي
  - Status الجديد (Present / Absent)
  - حقل Reason (إجباري — مثلاً "الطالب جه متأخر بـ 5 دقايق وكان مع المدرّس")
- **AC-3** — `Given` حفظت التعديل، `Then`:
  - `Attendance` record يتحدّث.
  - يتسجّل entry في `Activity_Log` (action: `attendance.modified`) فيه:
    - `old_data` = الـ Attendance قبل التعديل
    - `new_data` = الـ Attendance بعد التعديل
    - `reason` = اللي اتكتب
    - `user_id` = اللي عدّل
- **AC-4** — `Given` التعديل من Absent → Present، `Then` يتبعت إشعار تصحيح لولي الأمر "تم تعديل سجل غياب ابنك في حصة {اسم} لـ حضور بناءً على {السبب}".

### Validation Rules

| الحقل | القاعدة |
|---|---|
| Reason | مش فاضي، طول ≥ 10 حروف |
| New status | لازم يكون مختلف عن الـ old status |

### Error Messages

| السبب | الرسالة |
|---|---|
| Reason قصير أو فاضي | "السبب لازم يكون 10 حروف على الأقل عشان نوثّق التعديل" |
| Status مش متغيّر | "اختار status مختلف عن الحالي" |

### Permissions

- ✅ Center Owner
- 🔧 Center Admin (لو الصلاحية مفعّلة)
- ❌ Teacher / Assistant / كل الباقي

### UI Hints

- Dialog مع warning icon: "تعديل السجلات يتم تتبّعه في Activity Log".
- اللوج يظهر تحت السجل في صفحة الحضور: "آخر تعديل: {اسم الـ user} يوم {التاريخ} — السبب: {...}".

### Notes

- مفيش timeout — Center Admin يقدر يعدّل أي سجل قديم.
- Audit Log retention حسب سياسة الـ Activity_Log entity.

---

## AT-16 — منع المدرّس من التعديل بعد الحصة 🔴

**As a** Platform
**I want** أمنع المدرّس من تعديل سجلات الحضور بعد انتهاء الحصة
**So that** نمنع التلاعب أو الأخطاء غير الموثّقة.

### Acceptance Criteria

- **AC-1** — `Given` Session.status = `completed`، `When` المدرّس فتح صفحة الحضور، `Then` كل أزرار التعديل تكون disabled.
- **AC-2** — `Given` المدرّس حاول من الـ API مباشرةً، `Then` الـ Backend يرفض الـ request برسالة 403 + الرسالة المناسبة.
- **AC-3** — `Given` المدرّس عاوز يعدّل، `Then` يظهر CTA: "تواصل مع إدارة السنتر لتصحيح السجل".

### Error Messages

| السبب | الرسالة |
|---|---|
| Teacher يحاول تعديل بعد الحصة | "الحصة خلصت، التعديل من خلال إدارة السنتر فقط" |

### Permissions

- ❌ Teacher (بعد الـ session.completed)
- ❌ Teacher Assistant
- ✅ Center Owner / Admin

### Notes

- نفس الـ rule ينطبق على الـ Substitute Teacher (بدون استثناء).

---

# 🅵 حالات الحافة (Edge Cases)

## AT-17 — رفض QR Scan لحصة ملغية 🔴

**As a** Platform
**I want** أرفض أي scan لحصة ملغية برسالة واضحة
**So that** الطلاب يفهموا الموقف من غير ما يحتاروا.

### Acceptance Criteria

- **AC-1** — `Given` Session.status = `cancelled`، `When` المدرّس فتح صفحة الحصة، `Then` زرار "ابدأ الحصة" مايظهرش (راجع AT-04).
- **AC-2** — لو في QR token قديم لسه valid (نظرياً يعني)، `When` الطالب حاول scan، `Then` الـ Backend يرفض ويرجّع رسالة "الحصة دي ملغية".
- **AC-3** — الإشعار اللي بيتبعت للطلاب وقت الإلغاء (Phase 6) لازم يقول صراحة "ما تجيش السنتر".

### Permissions

- 🤖 System

---

## AT-18 — رفض QR Scan لحصة مش حصة الطالب 🔴

**As a** Platform
**I want** أتأكد إن الطالب بيمسح QR لمجموعة هو فيها بس
**So that** نمنع التلاعب.

### Acceptance Criteria

- **AC-1** — `Given` الطالب مسح QR لـ session تابعة لمجموعة هو **مش enrolled فيها**، `When` يضرب الـ Backend، `Then` يترفض برسالة "الحصة دي مش حصتك".
- **AC-2** — `Given` الطالب enrolled لكن `Enrollment.status != 'active'` (يعني leftout أو removed)، `Then` نفس الرفض.

### Error Messages

| السبب | الرسالة |
|---|---|
| Not enrolled | "الكود ده مش لمجموعة من مجموعاتك" |
| Enrollment غير نشطة | "اشتراكك في المجموعة دي متوقف، اتواصل مع إدارة السنتر" |

---

## AT-19 — رفض QR Scan لطالب مش مسدد 🔴

**As a** Platform
**I want** أرفض scan الطلاب اللي مدفوعاتهم متأخرة بعد الـ grace period
**So that** أحفّز السداد ومنحفظش العدالة بين الطلاب.

### Acceptance Criteria

- **AC-1** — `Given` الطالب عنده فاتورة جارية، `When` يحاول scan، `Then` النظام يفحص حالة الفاتورة:
  - `paid` → يسمح
  - `pending` و `due_date` لسه ما حانش → يسمح
  - `overdue` و قبل انتهاء `late_payment_grace_days` → يسمح + warning في الـ UI "فاتورتك متأخرة، سدّد قبل {تاريخ}"
  - `overdue` بعد grace → يرفض
- **AC-2** — لو الـ scan اترفض لسبب الدفع، الرسالة تكون واضحة وودودة.

### Error Messages

| السبب | الرسالة |
|---|---|
| Overdue + grace انتهت | "اشتراكك متوقف لتأخّر الدفع. تواصل مع إدارة السنتر للتسوية" |

### Notes

- `late_payment_grace_days` بييجي من `CenterPolicy`.
- نفس الـ rule بيعمل قفل المحتوى — راجع Workflow 7.

---

## AT-20 — منع الـ Substitute Teacher من التسجيل 🔴

**As a** Platform
**I want** أمنع المدرّس البديل من تسجيل الحضور
**So that** سجلات الحضور تتم من قِبل أشخاص موثّقين فقط.

### Acceptance Criteria

- **AC-1** — `Given` Session.actual_teacher_id != Session.original_teacher_id (يعني في substitute)، `When` الـ substitute حاول يفتح شاشة الحضور، `Then` الشاشة تظهر "ما عندكش صلاحية تسجيل حضور هذه الحصة. تواصل مع إدارة السنتر".
- **AC-2** — `Given` substitute حاول يضرب الـ API، `Then` يترفض بـ 403.
- **AC-3** — في الحالة دي، `Center Admin` بس هو اللي يقدر يسجّل الحضور (يدوياً، لإن مفيش QR).
- **AC-4** — لو الـ Center Admin مش موجود، السنتر يستخدم زرار "تسجيل من قِبَل الإدارة" من حسابه على tablet/desktop داخل السنتر.

### Permissions

- ❌ Substitute Teacher
- ✅ Center Owner / Admin

### Error Messages

| السبب | الرسالة |
|---|---|
| Substitute يحاول | "أنت مدرّس بديل، تسجيل الحضور لهذه الحصة يتم من إدارة السنتر فقط" |

### Notes

- في حالة غياب Center Admin، السنتر بيخسر الـ QR auto لكن مفيش بديل. ده trade-off مقصود لمنع التلاعب.

---

## AT-21 — حذف سجلات الطالب الساحب بعد 6 شهور 🔴

**As a** Platform
**I want** أحذف سجلات الحضور بعد 6 شهور من ترك الطالب للمجموعة
**So that** نوازن بين الـ retention والـ data minimization.

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.status = 'left'` أو `'removed'`، `When` يمر 180 يوم من `Enrollment.left_at`، `Then` Background job يمسح كل `Attendance` records للطالب في الـ Group دي.
- **AC-2** — `Given` السجلات اتمسحت، `Then` `Activity_Log` يتسجّل (action: `attendance.purged`) بـ:
  - `entity_type = 'enrollment'`
  - `entity_id = enrollment_id`
  - `metadata = { records_count, student_id, group_id }`
  - **بدون** البيانات الفعلية (مش هنحتفظ بها)
- **AC-3** — `Given` سجلات الطالب اتمسحت، `Then` صفحة "سجل حضوري" بتاعت الطالب لمجموعة معيّنة تظهر فاضية بـ note: "السجلات أقدم من 6 شهور تم أرشفتها".
- **AC-4** — التقارير الإجمالية (مثلاً نسبة الحضور التاريخية للسنتر) تتأثّر — مفيش حساب في السجلات الممسوحة.

### Permissions

- 🤖 System

### Notes

- الـ purge يحصل في batches (مثلاً كل ليلة).
- لو الطالب رجع للمجموعة قبل الـ 180 يوم، الـ purge يتلغي والسجلات تفضل.

---

## AT-22 — رفض QR Token المنتهي صلاحيته 🔴

**As a** Platform
**I want** أرفض QR Tokens القديمة عشان أمنع share screenshots
**So that** الـ scan يكون من داخل السنتر فقط.

### Acceptance Criteria

- **AC-1** — كل `SessionQRToken` فيه `expires_at = generated_at + 30s`.
- **AC-2** — `Given` الطالب مسح token expired، `Then` الـ Backend يرفض ويرجّع رسالة "الكود انتهت صلاحيته".
- **AC-3** — Frontend الطالب لو شاف الرسالة، يطلب من الكاميرا تعمل re-scan.
- **AC-4** — Token قديم ما ينفعش يُستخدم حتى لو الـ session لسه `in_progress`.

### Error Messages

| السبب | الرسالة |
|---|---|
| Token expired | "الكود انتهت صلاحيته، صوّر الكود الجديد" |
| Token invalid (مش موجود في DB) | "الكود غير صالح" |

### Notes

- توليد الـ tokens هيكون في الـ Backend بـ cryptographic random (مش UUID v4 لأنه predictable في بعض implementations).

---

# 🅖 Phase 2

## AT-23 — تصدير تقرير الحضور (PDF/Excel) 🟡 Phase 2

**As a** Center Admin
**I want** أصدّر تقرير الحضور كـ PDF/Excel
**So that** أبعته لولي الأمر أو أحفظه للأرشيف.

### Acceptance Criteria

- **AC-1** — زرار "تصدير" في صفحة تقارير الحضور.
- **AC-2** — اختيار من القائمة: PDF / Excel / CSV.
- **AC-3** — اختيار النطاق: مجموعة واحدة / كل المجموعات / مدرّس / صف.
- **AC-4** — اختيار الفترة: This week / This month / Custom range.

### Permissions

- ✅ Center Owner / Admin
- ✅ Teacher (لمجموعاته بس)

### Notes

- Background job + Email للـ user عند الانتهاء.

---

## 🔗 Dependencies & References

- `@docs/PERMISSIONS-MATRIX.md` — Section 📅 Sessions & Attendance
- `@docs/WORKFLOWS.md` — Workflow 4 (QR Attendance)
- `@docs/DATA-MODEL.md` — Domain 4 (Sessions & Attendance)
- `@docs/USER-STORIES.md` — Epic 5 (نظرة عامة)
- Notification entity (للتفاصيل: `@docs/ar/notification.md` لاحقاً)
- Activity_Log entity (للتفاصيل: `@docs/ar/activity-log.md` لاحقاً)

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup & Configuration | 3 | 🔴 |
| Recording (Live) | 5 | 🔴 |
| Viewing | 4 | 🔴 |
| Notifications | 2 | 🔴 |
| Editing | 2 | 🔴 |
| Edge Cases | 6 | 🔴 |
| Phase 2 | 1 | 🟡 |
| **الإجمالي** | **23** | — |

# 📚 User Stories — Entity: Assignment (الواجبات)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/assignment.md`](../en/assignment.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Assignment** entity = واجب/تكليف بيصدّره المدرّس لمجموعة معيّنة. الطالب بيرفع حله (صورة/PDF) على المنصة قبل الـ due_date، والمدرّس بيراجع ويدخل درجة.

كل Assignment:
- بينتمي لـ **مجموعة واحدة** (Group) و **مدرّس واحد** (Teacher).
- بيحمل: `Assignment_ID`, `name`, `start_date`, `due_date`, `description`, `total_grade`, `attachments`.

كل Submission:
- بينتمي لـ **طالب واحد** (Student) و **Assignment واحد**.
- بيحمل: ملفات الطالب + درجة المدرّس + status.

---

## ⚠️ تعديل على Phase 9

Phase 9 الأصلي محسوم: "Quiz + Exam بس، مفيش Homework منفصل". القرار الجديد بيوسّع Phase 9 ليضيف **Assignment** كنوع تالت (واجب بتسليم رقمي على المنصة).

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **النوع** | واجب بتسليم على المنصة (صورة/PDF) |
| **أنواع الفايل** | JPG / PNG / PDF فقط |
| **الحد الأقصى للتسليم** | 5 فايلات × 5MB = 25MB |
| **Late Submission** | Hard Cutoff (درجة = 0 لو missed) |
| **Resubmission** | مسموح قبل ما المدرّس يصحّح |
| **Grading** | درجة بسيطة (X/Y) |
| **Feedback** | بس درجة (مفيش feedback نصي) |
| **مين ينشئ** | المدرّس + الأسيستانت (Custom permission) |
| **Visibility للتسليم** | Private (الطالب + المدرّس). ولي الأمر يشوف الدرجة فقط |
| **Attachments من المدرّس** | وصف نصي + لغاية 3 attachments |
| **إشعار النشر** | للطالب فقط |
| **التذكير** | قبل due_date بـ 24 ساعة (للي ما سلّمش) |
| **إشعار missed** | لولي الأمر |
| **إشعار الدرجة** | للطالب + ولي الأمر |
| **تعديل/حذف بعد النشر** | مسموح بقواعد |
| **Retention** | 6 شهور بعد سحب الطالب من المجموعة |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | AS-01 | تخصيص صلاحية إنشاء Assignment للأسيستانت | 🔴 MVP |
| 2 | AS-02 | المدرّس ينشئ Assignment جديد | 🔴 MVP |
| 3 | AS-03 | المدرّس يضيف Description + Attachments | 🔴 MVP |
| 4 | AS-04 | تنبيه نشر الـ Assignment للطلاب | 🔴 MVP |
| 5 | AS-05 | الطالب يشوف Assignment الجديد | 🔴 MVP |
| 6 | AS-06 | الطالب يرفع تسليم (Submission) | 🔴 MVP |
| 7 | AS-07 | Validation للملفات المرفوعة | 🔴 MVP |
| 8 | AS-08 | Resubmission قبل التصحيح | 🔴 MVP |
| 9 | AS-09 | Hard Cutoff عند الـ due_date | 🔴 MVP |
| 10 | AS-10 | تذكير قبل الـ due_date بـ 24 ساعة | 🔴 MVP |
| 11 | AS-11 | إشعار missed لولي الأمر | 🔴 MVP |
| 12 | AS-12 | المدرّس يشوف لائحة التسليمات | 🔴 MVP |
| 13 | AS-13 | المدرّس يفتح ويعرض تسليم طالب | 🔴 MVP |
| 14 | AS-14 | المدرّس يدخل درجة وينشر | 🔴 MVP |
| 15 | AS-15 | إشعار نشر الدرجة | 🔴 MVP |
| 16 | AS-16 | الطالب يشوف Assignments بتاعته | 🔴 MVP |
| 17 | AS-17 | ولي الأمر يشوف درجات أبنه | 🔴 MVP |
| 18 | AS-18 | المدرّس يعدّل Assignment قبل أول تسليم | 🔴 MVP |
| 19 | AS-19 | المدرّس يمدّ الـ due_date بعد أول تسليم | 🔴 MVP |
| 20 | AS-20 | المدرّس يحذف Assignment (مع التأكيد) | 🔴 MVP |
| 21 | AS-21 | منع الطالب الـ overdue من رفع تسليم | 🔴 MVP |
| 22 | AS-22 | منع الطالب من تعديل بعد التصحيح | 🔴 MVP |
| 23 | AS-23 | منع الـ Visitor / غير المسجل في المجموعة | 🔴 MVP |
| 24 | AS-24 | حذف بيانات الطالب الساحب بعد 6 شهور | 🔴 MVP |
| 25 | AS-25 | تقارير Assignment للسنتر | 🟡 Phase 2 |

---

# 🅰️ Setup & Permissions

## AS-01 — تخصيص صلاحية إنشاء Assignment للأسيستانت 🔴

**As a** Teacher
**I want** أتحكّم لو الأسيستانت بتاعي يقدر ينشئ ويصحح Assignments
**So that** أقسّم المهام حسب ثقتي فيه.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس عيّنت أسيستانت جديد، `Then` صلاحية `assignment.create` تكون **OFF بالديفولت** (مختلفة عن `attendance.record` اللي ON).
- **AC-2** — `When` أفعّل التيك "إنشاء وتصحيح Assignment"، `Then` الأسيستانت يقدر ينشئ assignments + يفتح صفحة التصحيح + يدخل درجة.
- **AC-3** — لو الـ checkbox OFF والأسيستانت حاول، Toast: "ما عندكش صلاحية إنشاء Assignment لهذه المجموعة".

### Permissions

- ✅ Teacher (للأسيستانت بتوعه فقط)

### Notes

- التغيير يتسجّل في `Activity_Log` (action: `assistant.permission.changed`).
- صلاحيات منفصلة: `assignment.create` و `assignment.grade` ممكن يكونوا منفصلين (Phase 2).

---

# 🅱️ إنشاء ونشر Assignment

## AS-02 — المدرّس ينشئ Assignment جديد 🔴

**As a** Teacher / Teacher Assistant (with permission)
**I want** أنشئ Assignment جديد لمجموعتي
**So that** أكلف الطلاب بواجب يسلّموه على المنصة.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس في صفحة `مجموعاتي → [المجموعة] → التكليفات`، `When` أضغط "Assignment جديد"، `Then` يفتح dialog/screen فيه الحقول:
  - `name` (إجباري)
  - `description` (اختياري)
  - `start_date` + `start_time` (إجباري — متى يبدأ يظهر للطلاب)
  - `due_date` + `due_time` (إجباري)
  - `total_grade` (إجباري — رقم صحيح)
  - `attachments` (اختياري — لغاية 3 ملفات)
- **AC-2** — `Given` ملأت كل البيانات وضغطت "نشر"، `Then`:
  - يتعمل `Assignment` record.
  - الـ status يبقى `published` لو `now() >= start_date`، أو `scheduled` لو لسه بدري.
  - يتبعت إشعار "نشر" لكل طلاب المجموعة (راجع AS-04).
- **AC-3** — `Given` ضغطت "حفظ كمسودة" بدل "نشر"، `Then` الـ status يبقى `draft` ومايتبعتش إشعار.
- **AC-4** — `Given` الـ Assignment في حالة `draft` أو `scheduled`، `Then` المدرّس يقدر يعدل أي حاجة بحرية.
- **AC-5** — `Given` `start_date` وصل، `When` background job يتنفّذ، `Then` `Assignment.status` يتحوّل من `scheduled` لـ `published` ويتبعت إشعار.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `name` | 3-100 حرف، مش فاضي |
| `description` | اختياري، 0-2000 حرف |
| `start_date` | لازم يكون >= now() (مش في الماضي) |
| `due_date` | لازم يكون > `start_date` بـ 30 دقيقة على الأقل |
| `total_grade` | رقم صحيح بين 1 و 1000 |
| `attachments` | لغاية 3 ملفات (PDF/JPG/PNG)، 5MB لكل ملف |

### Error Messages

| السبب | الرسالة |
|---|---|
| اسم فاضي/قصير | "اسم الـ Assignment لازم يكون من 3 لـ 100 حرف" |
| start_date في الماضي | "تاريخ البداية لازم يكون في المستقبل" |
| due_date <= start_date | "تاريخ التسليم لازم يكون بعد تاريخ البداية" |
| due_date < start_date + 30min | "ميعاد التسليم قريب جداً، خلي مدة كافية للطلاب" |
| total_grade خارج النطاق | "الدرجة الإجمالية لازم تكون بين 1 و 1000" |
| Attachment > 5MB | "كل ملف لازم يكون 5MB أو أقل. الملف '{اسم}' حجمه {X}MB" |
| Attachment > 3 | "ممكن ترفق لغاية 3 ملفات بس" |
| نوع الملف غير مدعوم | "النوع المدعوم: PDF / JPG / PNG فقط" |

### Permissions

- ✅ Teacher (لمجموعاته بس)
- ✅ Teacher Assistant (لو `assignment.create` ON)
- ❌ كل الباقي

### UI Hints

- زر "Assignment جديد" بأعلى صفحة `التكليفات`.
- معاينة الـ attachments قبل الرفع (thumbnails للصور، أيقونة PDF).
- زرّين: "نشر" (primary) و "حفظ كمسودة" (secondary).

### Notes

- الـ Assignment يتسجّل في `Activity_Log` (action: `assignment.created`).

---

## AS-03 — المدرّس يضيف Description + Attachments 🔴

**As a** Teacher
**I want** أضيف وصف نصي ومرفقات (نموذج، أسئلة، إرشادات) للـ Assignment
**So that** الطالب يفهم المطلوب بدقة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في dialog إنشاء Assignment، `Then` يظهرلي Editor للـ description (Rich Text بسيط: bold + bullet + link).
- **AC-2** — `Given` ضغطت "إضافة مرفق"، `Then` يفتح file picker مقفول على PDF/JPG/PNG.
- **AC-3** — كل مرفق يظهر فيه:
  - Thumbnail / أيقونة
  - اسم الملف
  - الحجم
  - زر إزالة (X)
- **AC-4** — لو حاولت أرفع رابع مرفق، يترفض بالرسالة المناسبة.

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- الـ description Editor فيه placeholder: "اكتب التعليمات للطلاب هنا...".
- Drag & Drop للمرفقات + زر "اختيار ملف".

---

## AS-04 — تنبيه نشر الـ Assignment للطلاب 🔴

**As a** System
**I want** أبعت إشعار نشر الـ Assignment لكل طلاب المجموعة
**So that** الطلاب يعرفوا فوراً.

### Acceptance Criteria

- **AC-1** — `Given` `Assignment.status` تحوّل لـ `published` (سواء فوراً أو من scheduled)، `Then` يتبعت إشعار لكل طالب في الـ Group بـ status = `'active'`.
- **AC-2** — Body: "📚 Assignment جديد في {اسم المجموعة}: {name}. التسليم قبل {due_date} الساعة {due_time}".
- **AC-3** — Channels: In-App + Email (حسب تفضيلات الطالب — `notifications.mode`).
- **AC-4** — ولي الأمر **مايستلمش** إشعار نشر (بس درجة بعد التصحيح — راجع AS-15).
- **AC-5** — الإشعار عليه CTA "افتح Assignment" يوديه على الصفحة مباشرة.

### Permissions

- 🤖 System

### Notes

- الإشعار يتسجّل في `Notification` table (category: `assignment_published`).

---

## AS-05 — الطالب يشوف Assignment الجديد 🔴

**As a** Student
**I want** أشوف الـ Assignments الجديدة في dashboard بتاعي
**So that** ما أنساش أو أتأخّر.

### Acceptance Criteria

- **AC-1** — `Given` أنا طالب في صفحة `Dashboard`، `Then` تظهرلي بطاقة "Assignments نشطة" فيها:
  - الـ Assignments اللي `status = 'published'` ومسلّمتش بعد.
  - مرتبة حسب الـ due_date الأقرب.
  - كل بطاقة فيها: الاسم + المجموعة + due_date + countdown ("متبقي 3 أيام").
- **AC-2** — `Given` ضغطت على Assignment، `Then` تفتح صفحة تفاصيل فيها:
  - الـ description
  - المرفقات (download/view)
  - Total grade
  - زرار "ارفع تسليم" أو "عدّل تسليمي" (لو رفعت قبل كده وما اتصححش)
- **AC-3** — Filters: All / Active / Submitted / Graded / Missed.

### Permissions

- ✅ Student (للمجموعات اللي هو enrolled فيها بس)

### UI Hints

- Color coding: أخضر للجاي بـ 3+ أيام، برتقالي ل ≤ 24س، أحمر ل ≤ 6 ساعات.
- Calendar view (Phase 2).

---

# 🅲 التسليم (Submission)

## AS-06 — الطالب يرفع تسليم (Submission) 🔴

**As a** Student
**I want** أرفع حلي (صورة/PDF) للـ Assignment على المنصة
**So that** المدرّس يصحح ويدّيني درجة.

### Acceptance Criteria

- **AC-1** — `Given` أنا طالب في صفحة Assignment، `When` أضغط "ارفع تسليم"، `Then` يفتح file picker.
- **AC-2** — `Given` اخترت ملفات وضغطت "تأكيد الرفع"، `Then`:
  - الملفات تترفع لـ Storage.
  - يتعمل `Submission` record بـ:
    - `student_id` = أنا
    - `assignment_id` = الـ Assignment
    - `files` = الملفات المرفوعة
    - `status` = `submitted`
    - `submitted_at` = `now()`
  - Toast: "تم رفع تسليمك ✓".
- **AC-3** — `Given` رفعت قبل كده، `When` أرفع تاني، `Then` الـ submission ينحدّث (راجع AS-08).
- **AC-4** — الـ progress bar يبيّن نسبة الرفع لكل ملف.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| File type | PDF / JPG / PNG فقط |
| File size | <= 5MB لكل ملف |
| Files count | 1-5 فايلات |
| due_date | الـ now() <= due_date (راجع AS-09) |
| Subscription | الطالب مسدد (راجع AS-21) |

### Error Messages

| السبب | الرسالة |
|---|---|
| نوع غير مدعوم | "نوع الملف غير مدعوم. ارفع PDF أو JPG أو PNG" |
| ملف > 5MB | "الملف '{اسم}' حجمه {X}MB. الحد الأقصى 5MB" |
| > 5 ملفات | "ممكن ترفع 5 ملفات بحد أقصى" |
| due_date فات | "ميعاد التسليم انتهى، مفيش تسليم بعد كده" |
| فاتورة overdue | "اشتراكك متوقف لتأخّر الدفع. سدّد عشان تقدر تسلّم" |

### Permissions

- ✅ Student (للـ Assignments اللي هو في مجموعاتها)

### UI Hints

- Drag & Drop area كبيرة + زر "اختيار ملفات".
- Preview للصور قبل الرفع.
- زرار "تأكيد الرفع" (primary) + "إلغاء".

### Notes

- الملفات تتخزّن في storage بـ path: `assignments/{assignment_id}/submissions/{submission_id}/{filename}`.
- لو الرفع فشل في النص، الـ submission ما يتحفظش (atomic).

---

## AS-07 — Validation للملفات المرفوعة 🔴

**As a** Platform
**I want** أرفض الملفات اللي ما تحققش الشروط
**So that** نمنع الـ abuse ونحافظ على الـ storage.

### Acceptance Criteria

- **AC-1** — Validation client-side قبل الرفع (file size + type) — Fast feedback.
- **AC-2** — Validation server-side تاني عند الرفع (mime type check حقيقي مش بس extension) — Security.
- **AC-3** — `Given` ملف فيه virus/malware (لو في scanner مفعّل)، `Then` الرفع يترفض.
- **AC-4** — `Given` Storage السنتر تعدّى الـ quota، `Then` الرفع يترفض برسالة "السنتر مش قادر يستضيف ملفات جديدة، اتواصل مع إدارة السنتر".

### Permissions

- 🤖 System

### Notes

- File scanning ممكن يبقى Phase 2 (مش MVP).
- الـ mime type check إجباري في الـ MVP لأمان أساسي.

---

## AS-08 — Resubmission قبل التصحيح 🔴

**As a** Student
**I want** أعدل/أستبدل تسليمي قبل ما المدرّس يصحّحه
**So that** أحسّن حلي لو لقيت غلط.

### Acceptance Criteria

- **AC-1** — `Given` `Submission.status = 'submitted'` و `graded_at IS NULL`، `Then` الطالب يقدر:
  - يضيف ملفات جديدة (طالما العدد الإجمالي <= 5).
  - يحذف ملفات قديمة.
  - يستبدل ملف بآخر.
- **AC-2** — `Given` المدرّس صحح ودخل درجة (`graded_at IS NOT NULL`)، `Then` الـ submission يتقفل:
  - الطالب مايقدرش يعدّل.
  - الزرار "عدّل تسليمي" يختفي.
  - الواجهة تعرض "تم تصحيح تسليمك" + الدرجة.
- **AC-3** — `Given` الطالب عدّل، `Then` يتسجّل `last_modified_at` ولا يتسجّل submission ثاني.

### Permissions

- ✅ Student (لتسليمه فقط، قبل التصحيح)

### Error Messages

| السبب | الرسالة |
|---|---|
| محاولة تعديل بعد التصحيح | "اتصحح تسليمك بالفعل. ما تقدرش تعدله" |

---

## AS-09 — Hard Cutoff عند الـ due_date 🔴

**As a** Platform
**I want** أقفل الـ submission نهائياً عند الـ due_date
**So that** نضمن المساواة بين الطلاب.

### Acceptance Criteria

- **AC-1** — `Given` `now() >= Assignment.due_date`، `Then` كل محاولات الرفع/التعديل تترفض.
- **AC-2** — `Given` الطالب رفع قبل الـ due_date، `Then` الـ submission يفضل صالح للتصحيح.
- **AC-3** — `Given` الطالب ما رفعش قبل الـ due_date، `Then` يتعمل `Submission` record بـ:
  - `status = 'missed'`
  - `student_grade = 0`
  - `files = []`
- **AC-4** — Background job يشتغل كل دقيقة لإغلاق الـ assignments المنتهية.
- **AC-5** — يتبعت إشعار missed لولي الأمر (راجع AS-11).

### Permissions

- 🤖 System

### Notes

- لو الطالب فتح الـ Assignment بعد الـ due_date، يلاقي صفحة "ميعاد التسليم انتهى" + درجته 0.

---

## AS-10 — تذكير قبل الـ due_date بـ 24 ساعة 🔴

**As a** System
**I want** أذكّر الطلاب اللي ما سلّموش قبل الـ due_date بـ 24 ساعة
**So that** نقلّل نسبة الـ missed.

### Acceptance Criteria

- **AC-1** — `Given` `Assignment.due_date - now() = 24h` (تقريبي، margin ±10 دقايق)، `Then` يتبعت إشعار لكل طالب في المجموعة:
  - عنده `Submission.status != 'submitted'` (يعني مسلّمش)
  - مش `Submission.status = 'graded'`
- **AC-2** — Body: "⏰ تذكير: Assignment {اسم} في {اسم المجموعة} لسه ما اتسلّمش. التسليم قبل {due_date} ({remaining} ساعة متبقية)".
- **AC-3** — التذكير يتبعت **مرّة واحدة بس** للطالب (مش كرر).

### Permissions

- 🤖 System

---

## AS-11 — إشعار missed لولي الأمر 🔴

**As a** Parent
**I want** أعرف لو ابني ما سلّمش Assignment
**So that** أتدخّل وأكلمه.

### Acceptance Criteria

- **AC-1** — `Given` Assignment closed (due_date فات) و الطالب `Submission.status = 'missed'`، `Then` يتبعت إشعار لولي الأمر خلال 60 ثانية.
- **AC-2** — Body: "⚠️ ابنك {اسم} ما سلّمش Assignment {اسم Assignment} في مجموعة {اسم المجموعة}. الدرجة المسجلة 0/{total_grade}".
- **AC-3** — Channels: In-App + Email.
- **AC-4** — ده يعتبر critical notification (يوصل حتى لو ولي الأمر مفعّل `critical_only`).

### Permissions

- 🤖 System (Recipient: Parent)

### Notes

- الطالب نفسه ما يستلمش "missed" notification (عشان مش مفيد له بعد فوت الميعاد).

---

# 🅳 التصحيح (Grading)

## AS-12 — المدرّس يشوف لائحة التسليمات 🔴

**As a** Teacher / Assistant (with permission)
**I want** أشوف لائحة التسليمات لكل Assignment
**So that** أصحّح بسرعة وأتابع اللي ما سلّموش.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة Assignment، `Then` تظهرلي tab "التسليمات" فيها:
  - عداد عام: `{X} سلّم / {Y} في المجموعة`.
  - لائحة بكل الطلاب مع status لكل واحد:
    - `submitted` (لسه ما اتصححش)
    - `graded` (اتصحّح + الدرجة)
    - `missed` (ما سلّمش بعد الـ due_date)
    - `not_yet` (لسه في وقت)
- **AC-2** — Filters: الكل / لسه ما اتصحّح / مصحّح / Missed.
- **AC-3** — Sorting: حسب وقت التسليم / الاسم / الدرجة.

### Permissions

- ✅ Teacher (لمجموعاته)
- ✅ Assistant (لو `assignment.grade` ON)

### UI Hints

- زرار "صحّح اللي بعدها" بسرعة الانتقال بين التسليمات.

---

## AS-13 — المدرّس يفتح ويعرض تسليم طالب 🔴

**As a** Teacher
**I want** أفتح تسليم طالب وأعاين الملفات
**So that** أصحح الحل.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت على طالب status = `submitted`، `Then` تفتح صفحة فيها:
  - بيانات الطالب
  - الملفات المرفوعة (preview للصور / PDF viewer)
  - ميعاد التسليم
  - حقل "الدرجة" (input رقمي)
  - زرار "نشر الدرجة"
- **AC-2** — `Given` الـ submission `graded`، `Then` تظهر الدرجة و read-only (مفيش تعديل في MVP).
- **AC-3** — Image viewer فيه zoom + rotate.
- **AC-4** — PDF viewer inline.

### Permissions

- ✅ Teacher / Assistant (with grading permission)

### UI Hints

- Image viewer كبير + thumbnails جانبية للملفات.

---

## AS-14 — المدرّس يدخل درجة وينشر 🔴

**As a** Teacher
**I want** أدخل الدرجة وأنشرها
**So that** الطالب وولي الأمر يعرفوا.

### Acceptance Criteria

- **AC-1** — `Given` أدخلت `student_grade` (رقم بين 0 و total_grade) وضغطت "نشر الدرجة"، `Then`:
  - `Submission.student_grade = الرقم`
  - `Submission.graded_at = now()`
  - `Submission.graded_by = teacher/assistant_user_id`
  - `Submission.status = 'graded'`
- **AC-2** — يتبعت إشعار للطالب + ولي الأمر (راجع AS-15).
- **AC-3** — الـ submission يتقفل ضد التعديل من الطالب.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `student_grade` | رقم >= 0 و <= total_grade |

### Error Messages

| السبب | الرسالة |
|---|---|
| الدرجة سالبة | "الدرجة لازم تكون 0 على الأقل" |
| الدرجة > total_grade | "الدرجة لازم تكون {total_grade} كحد أقصى" |
| الحقل فاضي | "أدخل درجة قبل النشر" |

### Permissions

- ✅ Teacher (لمجموعاته)
- ✅ Assistant (لو `assignment.grade` ON)

### UI Hints

- Confirmation dialog قبل النشر: "هتنشر درجة {X}/{Y} للطالب {اسم}. تأكيد؟"

### Notes

- يتسجّل في `Activity_Log` (action: `assignment.graded`).

---

## AS-15 — إشعار نشر الدرجة 🔴

**As a** Student / Parent
**I want** أستلم إشعار لما الدرجة تنشر
**So that** أعرف أدائي بسرعة.

### Acceptance Criteria

- **AC-1** — `Given` الدرجة اتنشرت، `Then` يتبعت إشعار خلال 60 ثانية لـ:
  - الطالب
  - ولي الأمر (لو موجود)
- **AC-2** — Body للطالب: "✅ تم تصحيح Assignment {اسم}. درجتك: {X}/{Y}".
- **AC-3** — Body لولي الأمر: "📊 درجة Assignment لابنك {اسم الطالب}: {X}/{Y} في {اسم المجموعة}".
- **AC-4** — Channels: In-App + Email.

### Permissions

- 🤖 System

### Notes

- ولي الأمر يستلم **الدرجة بس** (مش الفايل المرفوع — راجع Visibility).

---

# 🅴 العرض

## AS-16 — الطالب يشوف Assignments بتاعته 🔴

**As a** Student
**I want** أشوف كل Assignments بتاعتي مع الحالة والدرجة
**So that** أتابع تقدّمي.

### Acceptance Criteria

- **AC-1** — صفحة "Assignments" فيها 4 tabs:
  - **نشطة** (`published` ولسه ما اتسلّمتش / `submitted`)
  - **مصحّحة** (`graded`)
  - **Missed**
  - **الكل**
- **AC-2** — لكل assignment يظهر:
  - الاسم + المجموعة
  - due_date / submitted_at / graded_at
  - الدرجة (لو graded)
  - Status badge
- **AC-3** — `Given` ضغطت على assignment graded، `Then` تظهر الدرجة + الفايلات اللي رفعتها (مش feedback لإن مفيش feedback نصي).

### Permissions

- ✅ Student

---

## AS-17 — ولي الأمر يشوف درجات أبنه 🔴

**As a** Parent
**I want** أشوف درجات Assignments بتاعت ابني
**So that** أتابع أداءه.

### Acceptance Criteria

- **AC-1** — صفحة Parent → "تقارير الابن → Assignments".
- **AC-2** — لكل assignment يظهر:
  - الاسم + المجموعة
  - due_date
  - Status (submitted / graded / missed)
  - الدرجة لو graded
- **AC-3** — **ولي الأمر مايقدرش يفتح الفايلات اللي رفعها الابن** (Privacy decision).
- **AC-4** — رسوم بيانية: متوسط الدرجات للابن في كل مجموعة (Phase 2).

### Permissions

- ✅ Parent (للأبناء المرتبطين)

### Error Messages

| السبب | الرسالة |
|---|---|
| محاولة فتح فايل | "تسليمات Assignments خاصة بالطالب والمدرّس بس" |

---

# 🅵 التعديل والحذف

## AS-18 — المدرّس يعدّل Assignment قبل أول تسليم 🔴

**As a** Teacher
**I want** أعدّل Assignment قبل ما حد يسلّم
**So that** أصحح أي خطأ في التكليف.

### Acceptance Criteria

- **AC-1** — `Given` الـ Assignment لسه ما اتسلّمش عليه ولا واحد، `Then` المدرّس يقدر يعدّل أي حقل (الاسم/الوصف/start/due/total_grade/attachments).
- **AC-2** — التعديل بيتعمل في place (مش بيتعمل assignment جديد).
- **AC-3** — لو الـ start_date اتغيّر، الإشعارات اللي اتبعتت قبل كده ما تتلغش (المدرّس يقدر يعمل announcement يدوي).

### Permissions

- ✅ Teacher / Assistant (with permission)

### UI Hints

- زرار "تعديل" بأعلى صفحة Assignment.

---

## AS-19 — المدرّس يمدّ الـ due_date بعد أول تسليم 🔴

**As a** Teacher
**I want** أمدّ الـ due_date بعد أول تسليم لو حصلت ظروف
**So that** أعطي مرونة للطلاب.

### Acceptance Criteria

- **AC-1** — `Given` فيه >= 1 submission على الـ Assignment، `Then` المدرّس **يقدر بس** يعدّل:
  - `due_date` (يمدّه — مش يقصّره)
- **AC-2** — كل الحقول التانية (الاسم/الوصف/total_grade/attachments) read-only.
- **AC-3** — `Given` المدرّس مدّ الـ due_date، `Then`:
  - الـ Assignments status اللي كانت `missed` ترجع `published` لو الـ submission_at = NULL.
  - يتبعت إشعار "تم مدّ ميعاد Assignment {اسم}. التسليم الجديد: {due_date}".

### Validation Rules

| الحقل | القاعدة |
|---|---|
| New due_date | لازم يكون > current due_date |

### Error Messages

| السبب | الرسالة |
|---|---|
| due_date أقدم من الحالي | "ما تقدرش تقصّر الميعاد بعد ما الطلاب بدأوا يسلّموا" |
| محاولة تعديل حقل تاني | "بعد أول تسليم، تقدر تمدّ الميعاد بس. اتواصل مع إدارة السنتر لو محتاج تغيير أكبر" |

### Permissions

- ✅ Teacher / Assistant

---

## AS-20 — المدرّس يحذف Assignment (مع التأكيد) 🔴

**As a** Teacher
**I want** أحذف Assignment لو عملته بالغلط
**So that** الطلاب ما يتلخبطوش.

### Acceptance Criteria

- **AC-1** — `Given` الـ Assignment في حالة `draft` أو `scheduled`، `Then` الحذف يتم على طول.
- **AC-2** — `Given` الـ Assignment `published` ومفيهوش submissions، `Then`:
  - يطلب تأكيد: "هتحذف Assignment {اسم}. الطلاب اللي شافوه هيلاقوه اتمسح. تأكيد؟"
  - يتبعت إشعار للطلاب: "Assignment {اسم} اتم إلغاؤه".
- **AC-3** — `Given` فيه submissions عليه (1+):
  - يطلب تأكيد قوي: "فيه {N} تسليم. لو حذفت، البيانات هتتمسح نهائياً (مع الـ submissions). تأكيد بكتابة 'حذف'."
  - يتبعت إشعار للطلاب اللي سلّموا: "Assignment {اسم} اتم إلغاؤه. تسليمك ما يتحسبش".
- **AC-4** — الحذف Soft Delete (مش hard) في الـ MVP — البيانات تفضل في الـ DB بـ `deleted_at` لـ 30 يوم لـ recovery.

### Permissions

- ✅ Teacher (لمجموعاته بس)
- ❌ Assistant (مش معاه صلاحية حذف)
- ✅ Center Owner / Admin (في حالات استثنائية)

### Error Messages

| السبب | الرسالة |
|---|---|
| تأكيد الحذف غلط | "اكتب 'حذف' بالظبط للتأكيد" |

### Notes

- يتسجّل في `Activity_Log` (action: `assignment.deleted`).

---

# 🅖 حالات الحافة

## AS-21 — منع الطالب الـ overdue من رفع تسليم 🔴

**As a** Platform
**I want** أرفض تسليم الطلاب اللي اشتراكهم متأخر بعد الـ grace period
**So that** نحفّز السداد.

### Acceptance Criteria

- **AC-1** — نفس logic AT-19 (لكن لـ Assignment submission بدلاً من QR scan).
- **AC-2** — لو الطالب overdue + grace انتهت، صفحة Assignment تعرض message + زرار "ادفع الآن" بدل "ارفع تسليم".

### Error Messages

| السبب | الرسالة |
|---|---|
| Overdue + grace انتهت | "اشتراكك متوقف لتأخّر الدفع. سدّد عشان تقدر تسلّم Assignments" |

### Notes

- لو الطالب سدد بعد فوات الـ due_date، الـ Assignment status يبقى `missed` (مش بيتغير).

---

## AS-22 — منع الطالب من تعديل بعد التصحيح 🔴

(تكرار من AS-08 — مذكور هنا للـ completeness)

**As a** Platform
**I want** أمنع الطالب من تعديل تسليمه بعد التصحيح
**So that** سجلات التصحيح موثوقة.

### Acceptance Criteria

- **AC-1** — `Given` `Submission.graded_at IS NOT NULL`، `Then` الـ submission يتقفل ضد أي تعديل من الطالب.
- **AC-2** — UI يخفي الزرار، Backend يرفض الـ API call.

### Permissions

- ❌ Student (بعد التصحيح)
- ✅ Center Owner / Admin (في حالات استثنائية، مع Audit Log)

---

## AS-23 — منع الـ Visitor / غير المسجل من رؤية Assignment 🔴

**As a** Platform
**I want** أمنع غير المسجلين في المجموعة من رؤية الـ Assignments
**So that** المحتوى يفضل private للمجموعة.

### Acceptance Criteria

- **AC-1** — `Given` Visitor ما عندوش حساب، `When` يحاول يفتح Assignment URL، `Then` redirect لـ login.
- **AC-2** — `Given` Student مش enrolled في الـ Group، `Then` 404 (مش 403 — ما نكشفش وجود الـ Assignment).
- **AC-3** — Public marketing assignments مش موجودة في الـ MVP — كل assignments private للمجموعة.

### Permissions

- ❌ Visitor / غير الـ enrolled

---

## AS-24 — حذف بيانات الطالب الساحب بعد 6 شهور 🔴

**As a** Platform
**I want** أحذف بيانات تسليمات الطالب اللي ساب المجموعة بعد 6 شهور
**So that** نوازن بين الـ retention والـ data minimization (نفس logic AT-21).

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.left_at` مرّ عليه 180 يوم، `Then` Background job يمسح:
  - كل `Submission` records للطالب في الـ Group.
  - كل الفايلات المرفوعة من الـ Storage.
- **AC-2** — `Activity_Log` يتسجّل بدون البيانات الفعلية.
- **AC-3** — لو الطالب رجع للمجموعة قبل 180 يوم، الحذف يتلغي.

### Permissions

- 🤖 System

---

# 🅷 Phase 2

## AS-25 — تقارير Assignment للسنتر 🟡 Phase 2

**As a** Center Owner / Admin
**I want** أشوف تقارير عن أداء الطلاب في Assignments
**So that** أتابع المدرّسين والصفوف.

### Acceptance Criteria

- **AC-1** — Dashboard فيه:
  - عدد الـ Assignments نشطة / مكتملة لكل مجموعة.
  - متوسط الدرجات لكل مدرّس / مجموعة / صف.
  - معدّل التسليم (% اللي سلموا).
  - أعلى/أقل الـ Assignments أداءً.

### Permissions

- ✅ Center Owner / Admin

---

## 🔗 Dependencies & References

- `@docs/PRD-AR.md` — Phase 9 (الأصلي)
- `@docs/DATA-MODEL.md` — Domain 6 (Assessments) — محتاج إضافة `Assignment` و `Submission` entities
- `@docs/PERMISSIONS-MATRIX.md` — Section 📝 Assessments (محتاج تحديث لـ Assignment)
- Notification entity — للتفاصيل لاحقاً
- Activity_Log entity — للتفاصيل لاحقاً

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup | 1 | 🔴 |
| Creating | 4 | 🔴 |
| Submission | 6 | 🔴 |
| Grading | 4 | 🔴 |
| Viewing | 2 | 🔴 |
| Editing/Delete | 3 | 🔴 |
| Edge Cases | 4 | 🔴 |
| Phase 2 | 1 | 🟡 |
| **الإجمالي** | **25** | — |

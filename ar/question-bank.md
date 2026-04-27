# 📚 User Stories — Entity: Question_Bank (بنك الأسئلة)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/question-bank.md`](../en/question-bank.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Question_Bank** entity = مستودع أسئلة **private** بيملكه مدرّس واحد، بيغذي الـ Exams بأسئلة عشوائية حسب فلاتر الـ tags و difficulty.

كل Bank:
- بينتمي لـ **مدرّس واحد** (Teacher) و **سنتر واحد** (Center).
- مفيش مشاركة بين المدرّسين (Private).
- بيحتوي على عدد **غير محدود** من الأسئلة.
- بيحمل: `Bank_ID, teacher_id, center_id, name, description, created_at, deleted_at (soft)`.

كل Question:
- بينتمي لـ **بنك واحد** (Bank).
- نوعه: **MCQ** أو **True/False** بس.
- بيحمل: `Question_ID, bank_id, question_type, question_text, image_url, difficulty, tags, choices, correct_answer, explanation`.

---

## 📋 القرارات الحاكمة (Reference)

| البند | القرار |
|---|---|
| **الملكية** | Teacher-Owned فقط (Private) |
| **عدد البنوك** | متعددة (unlimited) — المدرّس يقرر |
| **أنواع الأسئلة** | MCQ + True/False بس |
| **حقول السؤال** | text + choices + correct_answer + type + difficulty + tags + image + explanation |
| **اختيارات MCQ** | متغير 2-6 |
| **طرق الإضافة** | يدوية واحد واحد بس (مفيش Bulk Import / Duplicate / AI) |
| **التعديل/الحذف** | Snapshot Protection + Block لو في Exam active/scheduled |
| **حد الأسئلة** | بدون حد |
| **صلاحية الأسيستانت** | `question_bank.manage` (OFF بالديفولت) |
| **حذف البنك** | Block + Soft Delete (30 يوم recovery) |
| **Preview** | للسؤال الواحد بس |
| **Re-grading** | Phase 2 |

---

## 🗂️ فهرس Stories

| # | ID | العنوان | Priority |
|---|---|---|---|
| 1 | QB-01 | تخصيص صلاحية إدارة البنوك للأسيستانت | 🔴 MVP |
| 2 | QB-02 | المدرّس ينشئ بنك جديد | 🔴 MVP |
| 3 | QB-03 | المدرّس يشوف list of banks بتاعته | 🔴 MVP |
| 4 | QB-04 | المدرّس يعدّل اسم/وصف البنك | 🔴 MVP |
| 5 | QB-05 | المدرّس يحذف بنك | 🔴 MVP |
| 6 | QB-06 | المدرّس يضيف سؤال MCQ | 🔴 MVP |
| 7 | QB-07 | المدرّس يضيف سؤال True/False | 🔴 MVP |
| 8 | QB-08 | رفع صورة للسؤال | 🔴 MVP |
| 9 | QB-09 | المدرّس يعدّل سؤال | 🔴 MVP |
| 10 | QB-10 | المدرّس يحذف سؤال | 🔴 MVP |
| 11 | QB-11 | Preview سؤال (زي الطالب) | 🔴 MVP |
| 12 | QB-12 | Filter & Search داخل البنك | 🔴 MVP |
| 13 | QB-13 | Counter للأسئلة المتاحة (Stats) | 🔴 MVP |
| 14 | QB-14 | Sort & Pagination | 🔴 MVP |
| 15 | QB-15 | إدارة tags (إضافة/حذف لسؤال) | 🔴 MVP |
| 16 | QB-16 | Bulk edit tags | 🔴 MVP |
| 17 | QB-17 | Bulk delete أسئلة | 🔴 MVP |
| 18 | QB-18 | تصحيح سؤال غلط + Re-grade | 🟡 Phase 2 |
| 19 | QB-19 | حذف حساب المدرّس → fate of banks | 🔴 MVP |
| 20 | QB-20 | البنك فاضي عند ربطه بـ Exam | 🔴 MVP |
| 21 | QB-21 | Recovery من Soft Delete | 🔴 MVP |
| 22 | QB-22 | منع غير المالك من رؤية البنك | 🔴 MVP |

---

# 🅰️ Setup & Permissions

## QB-01 — تخصيص صلاحية إدارة البنوك للأسيستانت 🔴

**As a** Teacher
**I want** أتحكّم لو الأسيستانت بتاعي يقدر يدير بنوك الأسئلة
**So that** أحدد ثقتي فيه.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس عيّنت أسيستانت جديد، `Then` صلاحية `question_bank.manage` تكون **OFF بالديفولت**.
- **AC-2** — `When` أفعّل التيك "إدارة بنوك الأسئلة"، `Then` الأسيستانت يقدر:
  - ينشئ بنوك جديدة (تحت اسم المدرّس).
  - يضيف/يعدّل/يحذف أسئلة في البنوك.
  - يحذف البنوك (مع Block لو في Exam شغال).
- **AC-3** — `Given` الصلاحية OFF، `Then` الأسيستانت ما يشوفش tab "بنوك الأسئلة" أصلاً.
- **AC-4** — التغيير يتسجّل في `Activity_Log` (action: `permission.changed`).

### Permissions

- ✅ Teacher (للأسيستانت بتوعه)
- ❌ Assistant ما يقدرش يغيّر صلاحياته بنفسه

### Notes

- لو الأسيستانت أنشأ بنك، الـ `teacher_id` يبقى الـ owner المدرّس (مش الأسيستانت) — الأسيستانت "agent" بس.
- لو الأسيستانت اتشال (terminated)، البنوك تفضل ملك المدرّس.

---

# 🅱️ Bank CRUD

## QB-02 — المدرّس ينشئ بنك جديد 🔴

**As a** Teacher / Assistant (with permission)
**I want** أنشئ بنك أسئلة جديد
**So that** أنظّم أسئلتي بحسب الموضوع/المرحلة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة `بنوك الأسئلة`، `When` أضغط "بنك جديد"، `Then` يفتح dialog بحقول:
  - `name` (إجباري — 3-100 حرف)
  - `description` (اختياري — max 500 حرف)
- **AC-2** — `Given` البيانات صح، `Then` Bank record يتعمل:
  - `teacher_id` = current user's teacher_id
  - `center_id` = current center
  - `created_at = now()`
  - `deleted_at = null`
- **AC-3** — `Given` تم الإنشاء، `Then` redirect لصفحة البنك (فاضية، عداد "0 سؤال").

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `name` | 3-100 حرف، unique per teacher (مش global) |
| `description` | اختياري، max 500 حرف |

### Error Messages

| السبب | الرسالة |
|---|---|
| اسم قصير | "اسم البنك لازم يكون من 3 لـ 100 حرف" |
| اسم متكرر | "عندك بنك بنفس الاسم. اختار اسم تاني" |
| الوصف طويل | "الوصف لازم يكون أقل من 500 حرف" |

### Permissions

- ✅ Teacher
- ✅ Assistant (لو `question_bank.manage` ON)
- ❌ Student / Parent / Visitor

### UI Hints

- Modal dialog بسيط: 2 حقل بس + زرار "إنشاء".
- Toast نجاح: "تم إنشاء البنك ✓".

### Notes

- يتسجّل في `Activity_Log` (action: `bank.created`).

---

## QB-03 — المدرّس يشوف list of banks بتاعته 🔴

**As a** Teacher
**I want** أشوف كل بنوكي في قائمة
**So that** أنتقل بسرعة بينها.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة `بنوك الأسئلة`، `Then` تظهر cards/rows لكل بنك:
  - `name` (clickable → يدخل البنك)
  - `description` (truncated)
  - عدد الأسئلة (Total)
  - توزيع difficulty: "Easy: X | Medium: Y | Hard: Z"
  - عدد Exams اللي مربوطة بالبنك
  - تاريخ آخر تعديل
  - زرار menu (3 dots): Edit / Delete
- **AC-2** — `Given` مفيش بنوك، `Then` Empty state: "ما عندكش بنوك. ابدأ بإنشاء بنك جديد".
- **AC-3** — Search bar فوق: يدور بـ name.
- **AC-4** — Sort: by name (A-Z), by created_at (newest first), by question count.

### Permissions

- ✅ Teacher (يشوف بنوكه بس)
- ✅ Assistant (يشوف بنوك المدرّس لو الصلاحية ON)
- ❌ مدرّسين تانيين / Center Admin / Owner ما يشوفوش بنوك مدرّس تاني (Privacy)

### UI Hints

- Card layout responsive (Grid على desktop، list على mobile).
- لو بنك فيه > 100 سؤال، Badge "🔥 Popular".

---

## QB-04 — المدرّس يعدّل اسم/وصف البنك 🔴

**As a** Teacher
**I want** أعدّل اسم أو وصف البنك
**So that** أحدّث المعلومات.

### Acceptance Criteria

- **AC-1** — `Given` أنا على بنك من بنوكي، `When` أضغط "تعديل"، `Then` يفتح dialog بنفس form الـ Create لكن مملوء.
- **AC-2** — `Given` غيّرت الاسم/الوصف وحفظت، `Then`:
  - `Bank.name` و `Bank.description` يتحدّثوا
  - `Bank.updated_at = now()`
  - الأسئلة الجوة ما تتأثرش
- **AC-3** — التعديل ما يأثرش على Exams تاريخية (لأن الـ snapshots محفوظة).

### Validation Rules

- نفس قواعد QB-02.

### Permissions

- ✅ Teacher (لبنوكه)
- ✅ Assistant (لو الصلاحية ON)

### Notes

- يتسجّل في `Activity_Log` (action: `bank.updated`).

---

## QB-05 — المدرّس يحذف بنك 🔴

**As a** Teacher
**I want** أحذف بنك ما بقتش محتاجه
**So that** الواجهة تفضل نظيفة.

### Acceptance Criteria

- **AC-1** — `Given` أنا على بنك، `When` أضغط "حذف"، `Then` النظام يفحص:
  - **هل في Exam active أو scheduled مربوط بالبنك؟**
- **AC-2** — `Given` نعم في Exam شغال، `Then` Block:
  - رسالة: "ما تقدرش تحذف. فيه {N} امتحان شغال على البنك ({list of exam names}). ألغي/أنهي الامتحانات الأول".
  - زرار "Cancel" بس.
- **AC-3** — `Given` مفيش Exam شغال (بس ممكن في Exam مكتملة قديمة)، `Then` Confirmation dialog:
  - "هتحذف بنك {name} وكل أسئلته ({N} سؤال). الـ Exams التاريخية ما تتأثرش (snapshots محفوظة). تأكيد؟"
  - زرار "Cancel" + "تأكيد الحذف".
- **AC-4** — `Given` "تأكيد"، `Then`:
  - `Bank.deleted_at = now()` (soft delete)
  - كل الـ Questions الجوة `deleted_at = now()` كمان (cascade soft delete)
  - البنك يختفي من القوائم
  - يفضل مسترجع لـ 30 يوم (راجع QB-21)
- **AC-5** — بعد 30 يوم، Background job يعمل **Hard Delete** للبنك والأسئلة.

### Error Messages

| السبب | الرسالة |
|---|---|
| Exam active مربوط | "ما تقدرش تحذف. فيه {N} امتحان شغال على البنك" |
| الـ user مش owner | "البنك ده مش بتاعك" |

### Permissions

- ✅ Teacher (لبنوكه)
- ✅ Assistant (لو الصلاحية ON)
- ✅ Center Owner (استثنائي، مع تسجيل في Activity_Log)

### UI Hints

- زرار "حذف" أحمر.
- Confirmation dialog يعرض list of exams لو في exams active.

### Notes

- يتسجّل في `Activity_Log` (action: `bank.deleted`).
- Hard delete يتم بعد 30 يوم بالضبط.

---

# 🅲 Question Management

## QB-06 — المدرّس يضيف سؤال MCQ 🔴

**As a** Teacher
**I want** أضيف سؤال اختيار من متعدد للبنك
**So that** يستخدمه الـ Exams.

### Acceptance Criteria

- **AC-1** — `Given` أنا داخل بنك، `When` أضغط "سؤال جديد" → "MCQ"، `Then` يفتح form بحقول:
  - `question_text` (إجباري — Rich Text — 5-2000 حرف)
  - `image_url` (اختياري — راجع QB-08)
  - `difficulty` (إجباري — Easy / Medium / Hard — افتراضي Medium)
  - `tags` (اختياري — multi-input — max 10 tags)
  - `choices` (إجباري — 2-6 اختيارات، كل اختيار 1-300 حرف)
  - `correct_answer` (إجباري — radio button بجانب الـ choices)
  - `explanation` (اختياري — max 500 حرف)
- **AC-2** — `Given` ضغطت "إضافة اختيار"، `Then` يضاف input جديد للاختيارات (لحد 6 max).
- **AC-3** — `Given` ضغطت "حذف اختيار"، `Then` الاختيار يتشال (مع تحذير لو هو الـ correct_answer).
- **AC-4** — `Given` البيانات صح، `When` أضغط "حفظ"، `Then`:
  - Question record يتعمل
  - Counter البنك يتحدّث ("Y → Y+1 سؤال")
  - Form ينضف ويفضل مفتوح (لإضافة سؤال تاني بسرعة)
  - Toast: "تم إضافة السؤال ✓"

### Validation Rules

| الحقل | القاعدة |
|---|---|
| `question_text` | 5-2000 حرف |
| `choices` | array length: 2-6 |
| كل choice | 1-300 حرف |
| `correct_answer` | لازم يكون index موجود في الـ choices |
| `tags` | array، max 10 elements، كل tag 1-30 حرف |
| `explanation` | max 500 حرف |

### Error Messages

| السبب | الرسالة |
|---|---|
| نص قصير | "نص السؤال لازم يكون 5 حروف على الأقل" |
| نص طويل | "نص السؤال لازم يكون أقل من 2000 حرف" |
| اختيارات قليلة | "لازم على الأقل اختيارين" |
| اختيارات كتير | "أقصى عدد اختيارات 6" |
| مفيش correct | "اختار الإجابة الصحيحة" |
| اختيار فاضي | "كل اختيار لازم يكون فيه نص" |
| اختيار طويل | "كل اختيار لازم يكون أقل من 300 حرف" |
| tags كتير | "أقصى عدد tags هو 10" |

### Permissions

- ✅ Teacher
- ✅ Assistant (لو الصلاحية ON)

### UI Hints

- Form layout: Question text (large textarea) → Image upload → Difficulty (radio chips) → Tags (chip input) → Choices (dynamic list with radio for correct) → Explanation.
- "Add Choice" button.
- Submit options: "حفظ" / "حفظ وإضافة آخر".

### Notes

- يتسجّل في `Activity_Log` (action: `question.created`).

---

## QB-07 — المدرّس يضيف سؤال True/False 🔴

**As a** Teacher
**I want** أضيف سؤال صح وغلط
**So that** أنوّع الأسئلة.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "سؤال جديد" → "True/False"، `Then` يفتح form أبسط:
  - `question_text` (إجباري — 5-2000 حرف)
  - `image_url` (اختياري)
  - `difficulty` (إجباري)
  - `tags` (اختياري)
  - `correct_answer` (إجباري — radio: "صح" / "غلط")
  - `explanation` (اختياري)
- **AC-2** — مفيش `choices` (النظام يحطها internally بـ ["صح", "غلط"]).
- **AC-3** — حفظ زي QB-06.

### Validation Rules

- نفس قواعد QB-06 ما عدا الـ choices.

### Permissions

- ✅ Teacher / Assistant

---

## QB-08 — رفع صورة للسؤال 🔴

**As a** Teacher
**I want** أرفق صورة مع السؤال
**So that** أعرض رسومات/معادلات.

### Acceptance Criteria

- **AC-1** — `Given` أنا في form السؤال، `When` أضغط "إضافة صورة"، `Then` File picker يفتح.
- **AC-2** — Validation للصورة:
  - Type: JPG, PNG, WebP بس
  - Size: max 2MB
  - Dimensions: max 2000x2000 px
- **AC-3** — `Given` الصورة اتقبلت، `Then`:
  - تترفع لـ Cloudflare R2 في path: `centers/{center_id}/banks/{bank_id}/questions/{question_id}/{filename}`
  - `Question.image_url` = signed URL للـ object
  - Preview للصورة يظهر في الـ form
- **AC-4** — زرار "حذف الصورة" يشيلها قبل ما تتحفظ.
- **AC-5** — لو السؤال محفوظ مع صورة، تظهر في Preview للطالب فوق نص السؤال.

### Validation Rules

| الحقل | القاعدة |
|---|---|
| File type | JPG / PNG / WebP |
| File size | <= 2MB |
| Dimensions | <= 2000x2000 px |

### Error Messages

| السبب | الرسالة |
|---|---|
| نوع غير مدعوم | "الصورة لازم تكون JPG أو PNG أو WebP" |
| حجم كبير | "الصورة أكبر من 2MB. اضغطها وحاول تاني" |
| أبعاد كبيرة | "الصورة كبيرة جداً (max 2000x2000)" |

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Drag & Drop area.
- Compression hint: "حجم مثالي: < 500KB".

### Notes

- لو السؤال اتحذف، الصورة تتحذف من R2 (background job).
- الصور watermarked بشكل تلقائي مع `center_id` (متسق مع باقي المنصة).

---

## QB-09 — المدرّس يعدّل سؤال 🔴

**As a** Teacher
**I want** أعدّل سؤال موجود
**So that** أصلّح غلطة.

### Acceptance Criteria

- **AC-1** — `Given` أنا على سؤال في البنك، `When` أضغط "تعديل"، `Then` يفتح form بنفس البيانات.
- **AC-2** — `Given` غيّرت أي حقل وحفظت، `Then`:
  - `Question.updated_at = now()`
  - **Snapshot Protection**: الـ ExamAttempts اللي قبل التعديل تفضل بنسختها القديمة (في الـ snapshot).
  - الـ Exams الـ scheduled (لسه ما اتولّدتش لها attempts) تستخدم النسخة الجديدة.
  - الـ Exams الـ active اللي عندها attempts شغالة، الطلاب اللي بدأوا قبل ما تعدّل هيكملوا بالنسخة القديمة.
- **AC-3** — لو السؤال مرتبط بـ Exam **active وعدد attempts > 0**، يظهر تحذير قبل الحفظ:
  - "⚠️ السؤال ده موجود في امتحان شغال ({Exam name}). التعديل ما هيأثرش على {N} طالب بدأوا، بس هيأثر على الجدد. تأكيد؟"
- **AC-4** — لو الـ user عدّل `correct_answer`، تحذير إضافي:
  - "⚠️ تغيير الإجابة الصحيحة! ده ممكن يلخبط التقارير. هتعدّل؟"

### Validation Rules

- نفس قواعد QB-06/QB-07.

### Permissions

- ✅ Teacher / Assistant

### Notes

- يتسجّل في `Activity_Log` (action: `question.updated`) مع `before` و `after` snapshots.

---

## QB-10 — المدرّس يحذف سؤال 🔴

**As a** Teacher
**I want** أحذف سؤال غلط
**So that** ما يستخدمش في امتحانات جديدة.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "حذف" على سؤال، `Then` النظام يفحص: هل السؤال مرتبط بـ Exam **active أو scheduled**؟
  - "مرتبط" = `bank_id` بتاع الـ Exam = bank الحالي + filters تطابق السؤال (في الواقع: snapshots ممكن يكونوا شالوه قبل التعديل).
- **AC-2** — `Given` نعم Exam شغال، `Then` Block:
  - "ما تقدرش تحذف. السؤال ده ممكن يستخدم في امتحان شغال ({Exam name}). أنهي الامتحان الأول".
- **AC-3** — `Given` مفيش Exam شغال:
  - Confirmation: "هتحذف السؤال نهائي؟ الـ attempts التاريخية محمية بالـ snapshots".
  - `Question.deleted_at = now()` (soft delete).
  - بعد 90 يوم، Hard delete (background job).
- **AC-4** — Counter البنك يتحدّث.

### Error Messages

| السبب | الرسالة |
|---|---|
| Exam active مرتبط | "ما تقدرش تحذف. السؤال في امتحان شغال" |

### Permissions

- ✅ Teacher / Assistant

### Notes

- Soft delete period 90 يوم (أطول من البنك نفسه عشان يدي مرونة لو المدرّس ندم).
- يتسجّل في `Activity_Log` (action: `question.deleted`).

---

## QB-11 — Preview سؤال (زي الطالب) 🔴

**As a** Teacher
**I want** أشوف السؤال زي ما الطالب هيشوفه
**So that** أتأكد من صياغته.

### Acceptance Criteria

- **AC-1** — `Given` أنا على سؤال، `When` أضغط "Preview"، `Then` modal يفتح يعرض:
  - السؤال بـ rendering هيخرج بيه للطالب (نص + صورة لو موجودة)
  - الاختيارات (للـ MCQ) أو "صح/غلط" (للـ T/F)
  - **مفيش highlight للإجابة الصحيحة** في الـ Preview
- **AC-2** — زرار "إظهار الإجابة" → بيكشف الإجابة الصحيحة + الـ explanation.
- **AC-3** — Preview ما يأثرش على state أو يعمل records.

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Modal كبير (يحاكي شاشة الامتحان).
- Toggle: "Preview Mode (الطالب)" / "Edit Mode".

---

# 🅳 Browsing & Filtering

## QB-12 — Filter & Search داخل البنك 🔴

**As a** Teacher
**I want** أبحث عن سؤال بالنص أو الـ tags
**So that** ألاقيه بسرعة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة البنك، `Then` Search bar فوق + Filter chips:
  - Difficulty (Easy / Medium / Hard — multi-select)
  - Type (MCQ / True_False — multi-select)
  - Tags (multi-select من الـ tags الموجودة في البنك)
- **AC-2** — Search: بيدور بـ `question_text` (case-insensitive، Arabic + English).
- **AC-3** — Filters تطبيقها بـ AND logic (كل الفلاتر معاً).
- **AC-4** — Counter يتحدّث live: "{N} سؤال مطابق".
- **AC-5** — Empty state: "مفيش أسئلة مطابقة. خفّف الفلاتر".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Filter chips قابلة للإزالة بسهولة (X icon).
- Reset all button.
- Highlight match في الـ search results.

---

## QB-13 — Counter للأسئلة المتاحة (Stats) 🔴

**As a** Teacher
**I want** أشوف إحصائيات بنكي
**So that** أعرف لو محتاج أضيف أكتر.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة البنك، `Then` يظهر **Stats panel** فوق:
  - **إجمالي**: X سؤال
  - **Difficulty**: Easy: A | Medium: B | Hard: C
  - **Type**: MCQ: D | True/False: E
  - **Top 5 Tags**: list (مع counts)
- **AC-2** — الـ stats real-time (تتحدّث لما تضيف/تحذف سؤال).

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Pills/Badges ملوّنة (Easy=أخضر، Medium=أصفر، Hard=أحمر).

---

## QB-14 — Sort & Pagination 🔴

**As a** Teacher
**I want** أرتّب الأسئلة وأتنقل بينهم
**So that** أتعامل مع بنك كبير.

### Acceptance Criteria

- **AC-1** — Sort options: Newest first (default) / Oldest first / Difficulty / Last modified.
- **AC-2** — Pagination: 20 سؤال per page.
- **AC-3** — Page navigation: << < 1 2 3 ... > >>.
- **AC-4** — Quick jump: "اذهب للصفحة #" input.

### Permissions

- ✅ Teacher / Assistant

---

# 🅴 Tags Management

## QB-15 — إدارة tags لسؤال 🔴

**As a** Teacher
**I want** أضيف/أحذف tags لسؤال
**So that** أنظّم أسئلتي.

### Acceptance Criteria

- **AC-1** — في form السؤال، Tag input حر + autocomplete من tags موجودة في البنك.
- **AC-2** — Validation: max 10 tags، كل tag 1-30 حرف.
- **AC-3** — Tags case-insensitive في الـ matching ("Algebra" = "algebra").

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Chip input مع X لإزالة tag.
- Suggestions dropdown.

---

## QB-16 — Bulk edit tags 🔴

**As a** Teacher
**I want** أضيف/أشيل tags لمجموعة أسئلة معاً
**So that** أوفّر وقت.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة البنك، `When` أحدّد عدة أسئلة (checkboxes)، `Then` Action bar يظهر:
  - "إضافة tag" / "إزالة tag"
- **AC-2** — `When` أضغط "إضافة tag"، `Then` modal يفتح:
  - Input لاسم الـ tag الجديد
  - زرار "تطبيق على {N} سؤال"
- **AC-3** — `When` "تطبيق"، `Then` كل الأسئلة المحدّدة `tags` يتحدّثوا (الـ tag يضاف للـ array، مفيش duplicate).
- **AC-4** — Toast: "تم تحديث {N} سؤال ✓".

### Permissions

- ✅ Teacher / Assistant

### Notes

- يتسجّل في `Activity_Log` (action: `bulk_question.tags_updated`) مع list IDs.

---

# 🅵 Bulk Operations

## QB-17 — Bulk delete أسئلة 🔴

**As a** Teacher
**I want** أحذف عدة أسئلة دفعة واحدة
**So that** أوفّر وقت.

### Acceptance Criteria

- **AC-1** — `Given` حدّدت عدة أسئلة + ضغطت "حذف"، `Then` النظام يفحص لكل سؤال: هل في Exam active مرتبط؟
- **AC-2** — `Given` بعض الأسئلة محمية، `Then` Confirmation:
  - "{X} سؤال هيتحذف. {Y} سؤال محمي ومش هيتحذف (في امتحانات شغالة). تأكيد؟"
- **AC-3** — `Given` "تأكيد"، `Then`:
  - الأسئلة الـ deletable يبقى لها `deleted_at = now()`.
  - الـ protected يتسبتوا، Toast: "تم حذف {X}. {Y} اتخطّوا".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Confirmation dialog يعرض list of protected questions (لو فيه).

### Notes

- يتسجّل في `Activity_Log` (action: `bulk_question.deleted`).

---

# 🅖 Wrong Question Recovery

## QB-18 — تصحيح سؤال غلط + Re-grade 🟡 Phase 2

**As a** Teacher
**I want** أصلح سؤال غلط بعد ما الـ Exam خلص + يعيد حساب الدرجات
**So that** الطلاب ما يخسروش بسبب غلطتي.

### Acceptance Criteria

- **AC-1** — `Given` Exam مكتمل + اكتشفت إن `correct_answer` لسؤال غلط، `When` أعدّل السؤال + أعمل tick "إعادة حساب الدرجات للـ Exams السابقة"، `Then`:
  - النظام يجيب كل ExamAttempts اللي السؤال موجود في الـ snapshot بتاعهم (في النسخة القديمة).
  - يعيد grading: لو الطالب اختار الإجابة "اللي بقت صح دلوقتي" → بيكسب الدرجة.
  - الـ score يتحدّث.
- **AC-2** — Confirmation قوي:
  - "⚠️ ده هيغيّر درجات {N} طالب في {M} امتحان. الإشعارات هتطلع. تأكيد؟"
  - الـ teacher يكتب "re-grade" للتأكيد.
- **AC-3** — إشعارات للطلاب اللي اتغيرت درجاتهم:
  - "📊 تم تعديل سؤال في امتحان {Exam name}. درجتك بقت {new score} (كانت {old score})".
- **AC-4** — إشعار لولي الأمر كمان (لأن الدرجة في تقاريره).
- **AC-5** — يتسجّل في `Activity_Log` بكل التفاصيل (audit trail).

### Permissions

- ✅ Teacher (لبنوكه و Exams)

### UI Hints

- Strong warning dialog (قبل ما يضغط Apply).
- Preview للتأثير: "هيتأثر {N} طالب: {list of names + impact}".

### Notes

- ده feature complex، فمؤجل لـ Phase 2.
- في Phase 1، المدرّس يقدر يعدّل السؤال (في QB-09) بس الـ Re-grade ما يتمش تلقائي.

---

# 🅷 Edge Cases

## QB-19 — حذف حساب المدرّس → fate of banks 🔴

**As a** Platform
**I want** أتعامل مع البنوك لو المدرّس غادر/اتمسح
**So that** البيانات ما تتفقدش بشكل غلط.

### Acceptance Criteria

- **AC-1** — `Given` المدرّس قرر يغادر السنتر (`Teacher.left_at = now()`)، `Then` Background job:
  - بنوك المدرّس **تتحوّل لـ Center Owner ownership** (تلقائي).
  - `Bank.teacher_id = null`، `Bank.center_owner_id = center_owner_id`.
  - الـ Center Owner يقدر يشوفها ويستخدمها أو يحذفها.
- **AC-2** — Email للـ Center Owner:
  - "المدرّس {Teacher Name} غادر السنتر. {N} بنك أسئلة اتنقلوا لإدارتك".
- **AC-3** — `Given` المدرّس عمل soft-delete لحسابه (account.deleted)، `Then` بنوكه تتحوّل لـ Center Owner كمان (مش يتمسحوا).
- **AC-4** — `Given` Center Owner قرر يحذف بنك مدرّس مغادر، `Then` نفس logic QB-05 (Block + Soft Delete).
- **AC-5** — الـ snapshots في الـ Exams التاريخية تفضل سليمة (مستقلة عن الـ bank).

### Permissions

- 🤖 System
- ✅ Center Owner (بعد التحويل)

### Notes

- يتسجّل في `Activity_Log` (action: `bank.ownership_transferred`).

---

## QB-20 — البنك فاضي عند ربطه بـ Exam 🔴

**As a** Platform
**I want** أمنع المدرّس من ربط بنك فاضي بـ Exam
**So that** ما يحصلش error وقت الـ Lazy generation.

### Acceptance Criteria

- **AC-1** — `Given` المدرّس في خطوة "ربط البنك" في إنشاء Exam، `When` يختار بنك فيه `0` أسئلة، `Then` Block:
  - "البنك ده فاضي. ما تقدرش تستخدمه".
- **AC-2** — `Given` البنك فيه أسئلة بس بعد الفلاتر `0`، `Then` Warning زي EX-03:
  - "البنك بعد الفلاتر مايكفيش".

### Permissions

- ✅ Teacher / Assistant (Exam creation context)

---

## QB-21 — Recovery من Soft Delete 🔴

**As a** Teacher
**I want** أرجّع بنك حذفته بالغلط (خلال 30 يوم)
**So that** ما أخسرش الشغل.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة "الأرشيف / المحذوفات" (إعدادات البنوك)، `Then` تظهر بنوك `deleted_at` خلال آخر 30 يوم.
- **AC-2** — لكل بنك: name + تاريخ الحذف + counter "هيتمسح نهائي خلال {X} يوم".
- **AC-3** — زرار "استعادة" → `Bank.deleted_at = null` + كل الأسئلة الجوة كذلك.
- **AC-4** — Toast: "تم استعادة البنك ✓".
- **AC-5** — بعد 30 يوم: Hard delete (Background job).

### Permissions

- ✅ Teacher (لبنوكه)
- ✅ Assistant (لو الصلاحية ON)

### UI Hints

- Tab مخصصة "الأرشيف" أو menu item.

---

## QB-22 — منع غير المالك من رؤية البنك 🔴

**As a** Platform
**I want** أمنع أي حد مش المدرّس مالك البنك من رؤيته
**So that** الخصوصية محفوظة.

### Acceptance Criteria

- **AC-1** — Teacher تاني (في نفس السنتر) يحاول يفتح URL للبنك → 404 (مش 403).
- **AC-2** — Center Admin/Owner يحاول يفتح بنك → 404 (إلا في حالة QB-19).
- **AC-3** — Student/Parent ما يشوفش entry للبنوك أصلاً (route hidden).
- **AC-4** — Visitor → redirect للـ login.
- **AC-5** — API endpoint يرفض أي request مش من الـ owner أو الأسيستانت أو السيستم.

### Error Messages

| السبب | الرسالة |
|---|---|
| Cross-tenant access | "غير موجود" (404) |

### Permissions

- ✅ Owner Teacher + Assistant (مع الصلاحية)
- ❌ أي حد تاني

### Notes

- يتسجّل في `Activity_Log` (action: `bank.unauthorized_access`) لو في محاولة وصول.

---

## 🔗 Dependencies & References

- `@docs/ar/exam.md` — كل الـ Exam stories تعتمد على Question_Bank
- `@docs/PRD-AR.md` — Phase 9 (الأصلي + التعديل)
- `@docs/DATA-MODEL.md` — Domain 6 — `QuestionBank` و `Question`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📚 Question Banks (لازم نضيفه)
- Notification entity — لاحقاً (للـ Re-grading notifications)
- Activity_Log entity — لاحقاً

---

## 🔄 تحديثات لازمة على Exam Stories

بناءً على قرار "مفيش Lesson/Chapter":

| Story | التحديث |
|---|---|
| `EX-02` | شيل سطر "Question Bank size" filter for `lesson` |
| `EX-03` | شيل "الدرس / الفصل (lesson/chapter — multi-select)" من فلاتر AC-2 |

---

## 📌 ملخّص الـ MVP scope

| الفئة | عدد Stories | Priority |
|---|:-:|---|
| Setup & Permissions | 1 | 🔴 |
| Bank CRUD | 4 | 🔴 |
| Question Management | 6 | 🔴 |
| Browsing & Filtering | 3 | 🔴 |
| Tags Management | 2 | 🔴 |
| Bulk Operations | 1 | 🔴 |
| Wrong Question Recovery | 1 | 🟡 Phase 2 |
| Edge Cases | 4 | 🔴 |
| **الإجمالي** | **22** | **(21 MVP + 1 Phase 2)** |

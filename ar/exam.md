# 📝 User Stories — Entity: Exam (الامتحانات)

> **اللغة**: عربي (مع مصطلحات تقنية بالإنجليزي)
> **النسخة الإنجليزية**: [`@docs/en/exam.md`](../en/exam.md)
> **آخر تحديث**: 2026-04-27
> **الحالة**: مسودة للمراجعة

---

## 🎯 نطاق الـ Entity

الـ **Exam** entity = امتحان أونلاين تلقائي التصحيح بيتم بناءً على بنك أسئلة. الموديل المستخدم:

- **Exam (Template)**: المدرّس بينشئه مرة واحدة، فيه إعدادات الامتحان + filters للبنك.
- **ExamAttempt (Per Student)**: محاولة الطالب الفردية، فيها الأسئلة المحددة له + إجاباته + درجته.

كل Exam:

- بينتمي لـ **مجموعة واحدة** (Group) و **مدرّس واحد** (Teacher) و **سنتر واحد** (Center).
- بيستخدم **بنك أسئلة واحد** (Question_Bank) من نفس السنتر.
- بيحمل: `Exam_ID, name, total_grade, opens_at, closes_at, duration_minutes, num_questions, bank_filters, feedback_timing, feedback_mode, shuffle_questions, shuffle_choices`.

كل ExamAttempt:

- بينتمي لـ **طالب واحد** + **Exam واحد**.
- بيحمل: `Attempt_ID, student_id, exam_id, questions_snapshot, answers, score, started_at, submitted_at, status`.

---

## 📋 القرارات الحاكمة (Reference)

| البند                 | القرار                                          |
| --------------------- | ----------------------------------------------- |
| **الموديل**           | Template + Attempt                              |
| **توليد الأسئلة**     | Lazy — لما الطالب يضغط "ابدأ"                   |
| **Delivery Mode**     | Online بس (مفيش Paper)                          |
| **أنواع الأسئلة**     | MCQ + True/False بس                             |
| **التصحيح**           | أوتوماتيك 100%                                  |
| **عدد المحاولات**     | محاولة واحدة بس                                 |
| **Anti-Cheating**     | Timer + Random shuffle (بدون Lockdown Mode)     |
| **متى يشوف الإجابات** | المدرّس يختار (feedback_timing + feedback_mode) |
| **Auto-Save**         | كل إجابة + التايمر بيعدي على السيرفر            |
| **Hard Cutoff**       | تسليم تلقائي + الأسئلة الفاضية = غلط            |
| **مين ينشئ**          | المدرّس + الأسيستانت (Custom)                   |
| **Missed (مش دخل)**   | درجة = 0 + إشعار لولي الأمر                     |
| **التذكيرات**         | إشعار واحد عند فتح الامتحان                     |
| **Retention**         | 6 شهور بعد سحب الطالب من المجموعة               |

---

## 🗂️ فهرس Stories

| #   | ID    | العنوان                                 | Priority   |
| --- | ----- | --------------------------------------- | ---------- |
| 1   | EX-01 | تخصيص صلاحية إنشاء Exam للأسيستانت      | 🔴 MVP     |
| 2   | EX-02 | المدرّس ينشئ Exam جديد (template)       | 🔴 MVP     |
| 3   | EX-03 | المدرّس يربط Exam ببنك أسئلة + filters  | 🔴 MVP     |
| 4   | EX-04 | حفظ Exam كمسودة                         | 🔴 MVP     |
| 5   | EX-05 | نشر Exam (publish)                      | 🔴 MVP     |
| 6   | EX-06 | إشعار للطلاب عند فتح الامتحان           | 🔴 MVP     |
| 7   | EX-07 | الطالب يشوف Exam المتاح ويبدأ           | 🔴 MVP     |
| 8   | EX-08 | Lazy Generation للأسئلة                 | 🔴 MVP     |
| 9   | EX-09 | Random Shuffle للأسئلة والإجابات        | 🔴 MVP     |
| 10  | EX-10 | Timer أثناء الامتحان                    | 🔴 MVP     |
| 11  | EX-11 | Auto-Save لكل إجابة                     | 🔴 MVP     |
| 12  | EX-12 | الطالب يضغط Submit                      | 🔴 MVP     |
| 13  | EX-13 | Hard Cutoff + Auto-Submit               | 🔴 MVP     |
| 14  | EX-14 | Auto-Grading أوتوماتيك                  | 🔴 MVP     |
| 15  | EX-15 | Feedback Timing (متى تظهر النتيجة)      | 🔴 MVP     |
| 16  | EX-16 | Feedback Mode (مستوى تفاصيل النتيجة)    | 🔴 MVP     |
| 17  | EX-17 | تسجيل Missed لمن ما دخلش                | 🔴 MVP     |
| 18  | EX-18 | الطالب يشوف نتيجته                      | 🔴 MVP     |
| 19  | EX-19 | ولي الأمر يشوف درجة ابنه                | 🔴 MVP     |
| 20  | EX-20 | المدرّس يشوف نتائج كل الطلاب            | 🔴 MVP     |
| 21  | EX-21 | تحليلات الـ Exam للمدرّس                | 🟡 Phase 2 |
| 22  | EX-22 | المدرّس يعدّل Exam قبل أول attempt      | 🔴 MVP     |
| 23  | EX-23 | المدرّس يمدّ closes_at بعد بدء أول طالب | 🔴 MVP     |
| 24  | EX-24 | المدرّس يحذف Exam (مع التأكيد)          | 🔴 MVP     |
| 25  | EX-25 | Resume بعد قطع الإنترنت                 | 🔴 MVP     |
| 26  | EX-26 | منع الطالب الـ overdue من الدخول        | 🔴 MVP     |
| 27  | EX-27 | منع الـ Visitor / غير enrolled          | 🔴 MVP     |
| 28  | EX-28 | حذف بيانات الطالب الساحب بعد 6 شهور     | 🔴 MVP     |

---

# 🅰️ Setup & Permissions

## EX-01 — تخصيص صلاحية إنشاء Exam للأسيستانت 🔴

**As a** Teacher
**I want** أتحكّم لو الأسيستانت بتاعي يقدر ينشئ Exams
**So that** أحدد ثقتي فيه.

### Acceptance Criteria

- **AC-1** — `Given` أنا مدرّس عيّنت أسيستانت جديد، `Then` صلاحية `exam.create` **OFF بالديفولت**.
- **AC-2** — `When` أفعّل التيك "إنشاء Exams"، `Then` الأسيستانت يقدر ينشئ Exams لمجموعاتي.
- **AC-3** — التصحيح أوتوماتيك فمافيش صلاحية تصحيح منفصلة.

### Permissions

- ✅ Teacher (للأسيستانت بتوعه)

### Notes

- التغيير يتسجّل في `Activity_Log`.

---

# 🅱️ Creating Exam

## EX-02 — المدرّس ينشئ Exam جديد (template) 🔴

**As a** Teacher / Assistant (with permission)
**I want** أنشئ Exam جديد لمجموعتي
**So that** أقيّم الطلاب على فهمهم.

### Acceptance Criteria

- **AC-1** — `Given` أنا في `مجموعاتي → [المجموعة] → Exams`، `When` أضغط "Exam جديد"، `Then` يفتح dialog بحقول:
  - `name` (إجباري)
  - `description` (اختياري)
  - `opens_at` + `closes_at` (إجباري)
  - `duration_minutes` (إجباري — مدة الامتحان لكل طالب)
  - `total_grade` (إجباري)
  - `num_questions` (إجباري — عدد الأسئلة المطلوب توليدها لكل طالب)
  - Question Bank reference (راجع EX-03)
  - `shuffle_questions` (boolean — افتراضي true)
  - `shuffle_choices` (boolean — افتراضي true)
  - `feedback_timing`: `immediate` / `after_close` (افتراضي `after_close`)
  - `feedback_mode`: `full` / `score_only` / `wrong_only` (افتراضي `score_only`)
- **AC-2** — `Given` ملأت كل البيانات، `Then` أقدر:
  - "حفظ كمسودة" → الـ status = `draft`.
  - "نشر" → الـ status = `scheduled` لو `now() < opens_at`، أو `active` لو `now() >= opens_at`.

### Validation Rules

| الحقل              | القاعدة                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| `name`             | 3-100 حرف                                                               |
| `opens_at`         | >= now()                                                                |
| `closes_at`        | > opens_at + duration_minutes (يعني فيه فترة تكفي لطالب واحد على الأقل) |
| `duration_minutes` | 5-180 دقيقة                                                             |
| `total_grade`      | 1-1000                                                                  |
| `num_questions`    | 1-100                                                                   |
| Question Bank size | عدد الأسئلة في البنك (بعد الفلاتر) >= num_questions                     |

### Error Messages

| السبب                           | الرسالة                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------- |
| اسم قصير                        | "اسم Exam لازم يكون 3-100 حرف"                                                    |
| opens_at في الماضي              | "ميعاد الفتح لازم يكون في المستقبل"                                               |
| closes_at قريب جداً من opens_at | "ميعاد الإغلاق لازم يكون بعد الفتح بمدة المدة الكافية ({duration_minutes} دقيقة)" |
| duration كبير                   | "مدة الامتحان لازم تكون من 5 لـ 180 دقيقة"                                        |
| عدد الأسئلة في البنك أقل        | "البنك المختار فيه {X} سؤال (بعد الفلاتر). محتاج على الأقل {num_questions}"       |

### Permissions

- ✅ Teacher / Assistant (مع الصلاحية)

### UI Hints

- Stepper UI: (1) إعدادات أساسية → (2) ربط البنك + الفلاتر → (3) المراجعة → (4) نشر.
- Preview: "الـ Exam هيتولّد لكل طالب {num_questions} سؤال عشوائي من {bank_size} سؤال متاح بعد الفلاتر".

### Notes

- يتسجّل في `Activity_Log` (action: `exam.created`).

---

## EX-03 — المدرّس يربط Exam ببنك أسئلة + filters 🔴

**As a** Teacher
**I want** أختار بنك أسئلة وأطبّق فلاتر (الصعوبة/tags)
**So that** الامتحان يتولّد من أسئلة محددة.

### Acceptance Criteria

- **AC-1** — `Given` أنا في خطوة "ربط البنك"، `Then` تظهرلي قائمة ببنوكي الخاصة (فقط بنوك المدرّس الحالي — راجع `@docs/ar/question-bank.md`)
- **AC-2** — `Given` اخترت بنك، `Then` تظهر فلاتر:
  - الصعوبة (Easy / Medium / Hard — multi-select)
  - tags (multi-select)

> **ملاحظة**: مفيش فلتر `Lesson/Chapter` لأن السؤال في الـ Question_Bank ما بيحملش الحقل ده — راجع `@docs/ar/question-bank.md`.

- **AC-3** — `Given` طبّقت فلاتر، `Then` يظهر counter "متاح: {X} سؤال" في real-time.
- **AC-4** — `Given` `X < num_questions`، `Then` تحذير: "البنك بعد الفلاتر مايكفيش. خفّف الفلاتر أو اقلّل عدد الأسئلة".

### Permissions

- ✅ Teacher / Assistant

### UI Hints

- Filter chips قابلة للإزالة بسهولة.
- Live counter للأسئلة المتاحة.

---

## EX-04 — حفظ Exam كمسودة 🔴

**As a** Teacher
**I want** أحفظ Exam كمسودة قبل ما أنشره
**So that** أرتاح وأرجع أكمل بعدين.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "حفظ كمسودة"، `Then`:
  - `Exam.status = 'draft'`
  - مايتبعتش إشعار.
  - الطلاب مايشوفوش الـ Exam.
- **AC-2** — المسودة قابلة للتعديل بحرية كاملة.
- **AC-3** — `Given` المسودة موجودة من فترة طويلة (30+ يوم)، `Then` يظهر تنبيه "Draft من فترة. استخدمه أو احذفه".

### Permissions

- ✅ Teacher / Assistant

---

## EX-05 — نشر Exam (publish) 🔴

**As a** Teacher
**I want** أنشر Exam جاهز
**So that** الطلاب يقدروا يدخلوا في الميعاد.

### Acceptance Criteria

- **AC-1** — `Given` ضغطت "نشر"، `Then`:
  - `Exam.status = 'scheduled'` لو `now() < opens_at`
  - `Exam.status = 'active'` لو `now() >= opens_at`
  - مايتبعتش إشعار للطلاب لحد الـ opens_at (راجع EX-06).
- **AC-2** — `Given` الـ status `scheduled`، `When` يحل الـ opens_at، `Then` background job يحوّل status لـ `active` ويبعت إشعار.

### Permissions

- ✅ Teacher / Assistant

---

# 🅲 Notifications & Student Access

## EX-06 — إشعار للطلاب عند فتح الامتحان 🔴

**As a** System
**I want** أبعت إشعار للطلاب لما الامتحان يفتح
**So that** يدخلوا فوراً.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.opens_at` وصل، `Then` يتبعت إشعار لكل طلاب المجموعة بـ `Enrollment.status='active'`:
  - Body: "📝 امتحان {اسم Exam} فتح دلوقتي في مجموعة {اسم المجموعة}. التايمر {duration} دقيقة. ينغلق {closes_at}".
- **AC-2** — Channels: In-App + Email.
- **AC-3** — CTA: "ابدأ الامتحان" يفتح صفحة الامتحان مباشرة.
- **AC-4** — مايتبعتش إشعار لولي الأمر (الإشعار للطالب بس).

### Permissions

- 🤖 System

---

## EX-07 — الطالب يشوف Exam المتاح ويبدأ 🔴

**As a** Student
**I want** أشوف الـ Exams المتاحة وأبدأ واحد
**So that** أحلّه قبل ما يقفل.

### Acceptance Criteria

- **AC-1** — `Given` أنا طالب في صفحة `Exams`، `Then` تظهرلي 4 tabs:
  - **متاحة دلوقتي** (Exam.status = `active` ومش بدأت بعد)
  - **في طريقها** (Exam.status = `scheduled`)
  - **منتهية** (closes_at فات أو سلّمت)
  - **النتائج**
- **AC-2** — `Given` ضغطت على Exam متاح، `Then` تفتح صفحة فيها:
  - الاسم + المجموعة + المدرّس
  - عدد الأسئلة + Total grade + Duration
  - Countdown ("متاح لحد {closes_at}")
  - زرار **"ابدأ الامتحان"**
  - تحذير: "مفيش رجوع — لما تبدأ، التايمر يبدأ والمحاولة محدودة بواحدة".
- **AC-3** — `Given` ضغطت "ابدأ"، `Then` Confirmation dialog: "متأكد إنك جاهز؟ التايمر هيبدأ من اللحظة دي". لو "تأكيد" → ينتقل للـ Exam.

### Permissions

- ✅ Student (للمجموعات اللي هو enrolled فيها)

### UI Hints

- زرار "ابدأ" pulsing عشان يكون واضح.
- صفحة المعلومات clean ومركّزة.

---

# 🅳 Taking Exam

## EX-08 — Lazy Generation للأسئلة 🔴

**As a** System
**I want** أولّد أسئلة عشوائية للطالب لحظة ضغطه "ابدأ"
**So that** كل طالب ياخد set مختلف بدون تخزين زائد.

### Acceptance Criteria

- **AC-1** — `Given` الطالب ضغط "ابدأ"، `Then`:
  - النظام يعمل `ExamAttempt` record جديد بـ:
    - `student_id`, `exam_id`
    - `started_at = now()`
    - `status = 'in_progress'`
  - يطلع `num_questions` سؤال عشوائي من البنك بعد الفلاتر.
  - يتعمل snapshot من الأسئلة (نص السؤال + الاختيارات + الإجابة الصحيحة) في `ExamAttempt.questions_snapshot`.
- **AC-2** — `Given` الـ shuffle مفعّلة (مفيش الـ shuffle العام)، `Then`:
  - الأسئلة تترتب عشوائي
  - الاختيارات في كل سؤال ترتب عشوائي
- **AC-3** — `Given` فيه ExamAttempt قديم للطالب (status='in_progress')، `When` ضغط "ابدأ" تاني، `Then` لا يعمل attempt جديد — يكمّل القديم.
- **AC-4** — Lazy generation لو فشلت (مثلاً البنك انخفض)، Toast: "في مشكلة، اتواصل مع المدرّس" + الـ attempt مايتعملش.

### Permissions

- 🤖 System (triggered by Student)

### Notes

- الـ snapshot ضروري لو البنك اتغير بعدين (المدرّس مسح سؤال) — الطالب يكمّل أسئلته بدون مشاكل.

---

## EX-09 — Random Shuffle للأسئلة والإجابات 🔴

**As a** Platform
**I want** أرتب الأسئلة والإجابات بشكل عشوائي لكل طالب
**So that** نمنع الغش بين الطلاب.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.shuffle_questions = true`، `Then` ترتيب الـ `questions_snapshot` يبقى عشوائي.
- **AC-2** — `Given` `Exam.shuffle_choices = true`، `Then` لكل MCQ، الـ choices ترتيبها عشوائي.
- **AC-3** — `Given` المدرّس عطّل shuffle، `Then` ترتيب البنك الأصلي يفضل (نادر).
- **AC-4** — الـ shuffle deterministic per attempt (يعني لو الطالب رجع، يلاقي نفس الترتيب).

### Permissions

- 🤖 System

---

## EX-10 — Timer أثناء الامتحان 🔴

**As a** Student
**I want** أشوف التايمر بوضوح وأعرف الوقت المتبقي
**So that** أقسّم وقتي.

### Acceptance Criteria

- **AC-1** — `Given` بدأت الامتحان، `Then` يظهر Timer أعلى الشاشة:
  - بصيغة `mm:ss` لو < ساعة، أو `hh:mm:ss` لو >= ساعة
  - Color coding: أخضر، أصفر آخر 5 دقايق، أحمر آخر دقيقة
- **AC-2** — التايمر يحسب من الـ server time (مش الـ client) — لمنع التلاعب.
- **AC-3** — Front-end بيحدّث display كل ثانية، بس الـ source of truth هو الـ server.
- **AC-4** — `Given` `now() - started_at >= duration_minutes`، `Then` Auto-submit (راجع EX-13).

### Permissions

- ✅ Student

### UI Hints

- Sticky header (التايمر دايماً ظاهر).
- Sound notification في آخر دقيقة.

---

## EX-11 — Auto-Save لكل إجابة 🔴

**As a** Student
**I want** إجاباتي تتحفظ تلقائياً لما أختار
**So that** ما أخسرش حاجة لو الإنترنت قطع.

### Acceptance Criteria

- **AC-1** — `Given` الطالب اختار إجابة، `Then` خلال ثانية واحدة، الإجابة تتبعت للـ Backend وتتحفظ في `ExamAttempt.answers`.
- **AC-2** — `Given` الإنترنت قطع، `Then` Front-end يحاول retry تلقائي 3 مرات.
- **AC-3** — `Given` كل المحاولات فشلت، `Then` Banner تحذير: "في مشكلة في الإنترنت، إجاباتك ممكن ما تتحفظش".
- **AC-4** — `Given` الإنترنت رجع، `Then` Front-end يبعت الإجابات المتأخرة + يخفي الـ Banner.

### Validation Rules

- كل إجابة لازم تكون لـ سؤال موجود في الـ snapshot.
- الإجابة لازم تكون من ضمن الـ choices المتاحة.

### Permissions

- ✅ Student

### Notes

- الـ Auto-Save بيستخدم debounce 300ms عشان مايفيضش الـ Backend.

---

## EX-12 — الطالب يضغط Submit 🔴

**As a** Student
**I want** أضغط Submit لما أخلص
**So that** أنهي الامتحان رسمياً.

### Acceptance Criteria

- **AC-1** — `Given` الطالب ضغط "Submit"، `Then` Confirmation dialog: "متأكد؟ مفيش رجوع بعد الـ submit".
- **AC-2** — `Given` "تأكيد"، `Then`:
  - `ExamAttempt.status = 'submitted'`
  - `ExamAttempt.submitted_at = now()`
  - Auto-grading يشتغل فوراً (راجع EX-14)
  - يظهر للطالب: نتيجة فورية أو "النتيجة هتظهر بعد إغلاق الامتحان" حسب `feedback_timing`.
- **AC-3** — `Given` الطالب لسه ما جاوبش على بعض الأسئلة، `Then` Confirmation: "في {X} سؤال ما اتجاوبش، هيعدّوا غلط. متأكد؟"

### Permissions

- ✅ Student

### UI Hints

- زرار "Submit" أحمر/قوي عشان يكون واضح.
- ملخص قبل الـ submit: "{X} مجاوب / {Y} الإجمالي".

---

## EX-13 — Hard Cutoff + Auto-Submit 🔴

**As a** Platform
**I want** أعمل auto-submit لما التايمر يخلص أو الـ closes_at يفوت
**So that** نضمن العدالة.

### Acceptance Criteria

- **AC-1** — `Given` الطالب لسه `in_progress`، `When` `now() - started_at >= duration_minutes` OR `now() >= closes_at`، `Then`:
  - Backend يعمل auto-submit للـ attempt.
  - الإجابات المحفوظة (لو في) بتتحسب.
  - الأسئلة الفاضية = غلط (0).
  - `status = 'submitted'`, `submitted_at = now()`.
- **AC-2** — `Given` Front-end شاف التايمر خلص، `Then` يعرض overlay "انتهى الوقت — جاري التسليم..." + يضغط submit تلقائي.
- **AC-3** — Background job يجي كل دقيقة يفحص الـ attempts اللي عدت الوقت ولسه `in_progress` ويعمل لها auto-submit (في حالة الطالب قفل التاب).

### Permissions

- 🤖 System

---

# 🅴 Grading & Results

## EX-14 — Auto-Grading أوتوماتيك 🔴

**As a** System
**I want** أحسب درجة الطالب فوراً بعد الـ submit
**So that** النتيجة جاهزة بدون تدخل بشري.

### Acceptance Criteria

- **AC-1** — `Given` `ExamAttempt.status = 'submitted'`، `Then` النظام يحسب:
  - لكل سؤال: `correct = (student_answer == correct_answer)`
  - الدرجة = `(correct_count / total_questions) × total_grade`
  - يقرّب لـ 2 decimal places.
- **AC-2** — `ExamAttempt.score = الدرجة`.
- **AC-3** — `ExamAttempt.graded_at = now()`.
- **AC-4** — لو في غلط حسابي (نادر)، Activity_Log يسجّل، والمدرّس يقدر يعدّل يدوي.

### Permissions

- 🤖 System

---

## EX-15 — Feedback Timing 🔴

**As a** Teacher
**I want** أتحكم متى يشوف الطالب الإجابات الصحيحة
**So that** أمنع التسريب بين الطلاب.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.feedback_timing = 'immediate'`:
  - بعد الـ submit، الطالب يشوف الدرجة + الـ feedback (حسب feedback_mode) فوراً.
- **AC-2** — `Given` `Exam.feedback_timing = 'after_close'`:
  - بعد الـ submit، الطالب يشوف "تم التسليم. النتيجة هتظهر بعد {closes_at}".
  - بعد `closes_at`، يقدر يفتح ويشوف الدرجة + الـ feedback.

### Permissions

- 🤖 System (driven by teacher's setting)

---

## EX-16 — Feedback Mode 🔴

**As a** Teacher
**I want** أتحكم في تفاصيل اللي الطالب يشوفه في النتيجة
**So that** أوازن بين التعلّم ومنع التسريب.

### Acceptance Criteria

- **AC-1** — `feedback_mode = 'full'`:
  - يشوف: الدرجة + كل سؤال + إجابته + الإجابة الصحيحة + هل صح ولا غلط.
- **AC-2** — `feedback_mode = 'wrong_only'`:
  - يشوف: الدرجة + الأسئلة اللي حلّها غلط + الإجابات الصحيحة لها بس.
- **AC-3** — `feedback_mode = 'score_only'`:
  - يشوف: الدرجة بس (X/Y) من غير تفاصيل أسئلة.

### Permissions

- 🤖 System

### UI Hints

- في صفحة النتيجة: rendering مختلف حسب الـ mode.

---

## EX-17 — تسجيل Missed لمن ما دخلش 🔴

**As a** System
**I want** أعمل ExamAttempt افتراضي بـ score=0 للطلاب اللي ما دخلوا
**So that** التقارير دقيقة.

### Acceptance Criteria

- **AC-1** — `Given` `Exam.closes_at` فات، `When` background job يشتغل، `Then` لكل طالب نشط في المجموعة ما عندوش `ExamAttempt`:
  - يتعمل attempt بـ:
    - `status = 'missed'`
    - `score = 0`
    - `questions_snapshot = []`
    - `answers = {}`
- **AC-2** — يتبعت إشعار لولي الأمر:
  - "⚠️ ابنك {اسم الطالب} ما دخلش امتحان {اسم Exam} في {اسم المجموعة}. الدرجة المسجلة 0/{total_grade}".
- **AC-3** — Channels: In-App + Email (treated as critical).

### Permissions

- 🤖 System

---

# 🅵 Viewing Results

## EX-18 — الطالب يشوف نتيجته 🔴

**As a** Student
**I want** أشوف نتيجتي ومراجعتها
**So that** أتعلم من أخطائي.

### Acceptance Criteria

- **AC-1** — `Given` الـ feedback متاح حسب الـ timing، `Then` الطالب يفتح صفحة النتيجة فيها:
  - الدرجة (X/Y) + النسبة المئوية
  - الـ feedback حسب الـ mode (راجع EX-16)
  - وقت البدء + وقت التسليم + المدة المستهلكة
- **AC-2** — `Given` الـ feedback مش متاح بعد، `Then` رسالة: "النتيجة هتظهر بعد {closes_at}".
- **AC-3** — صفحة النتيجة قابلة للطباعة (Print-friendly).

### Permissions

- ✅ Student (لـ attempt هو بس)

---

## EX-19 — ولي الأمر يشوف درجة ابنه 🔴

**As a** Parent
**I want** أشوف درجة ابني في الـ Exams
**So that** أتابع تقدمه.

### Acceptance Criteria

- **AC-1** — `Given` أنا ولي أمر مربوط، `Then` صفحة "تقارير الابن → Exams" تظهر:
  - كل Exams لكل المجموعات
  - لكل Exam: الاسم + المجموعة + التاريخ + الدرجة (X/Y) + النسبة
  - متوسط الدرجات (Phase 2)
- **AC-2** — ولي الأمر **ما يقدرش يفتح تفاصيل الإجابات** (Privacy + لمنع التسريب لو الـ feedback after_close).

### Permissions

- ✅ Parent (للأبناء المرتبطين)

### Error Messages

| السبب                      | الرسالة                            |
| -------------------------- | ---------------------------------- |
| محاولة فتح تفاصيل الإجابات | "تفاصيل الامتحان متاحة للطالب فقط" |

---

## EX-20 — المدرّس يشوف نتائج كل الطلاب 🔴

**As a** Teacher
**I want** أشوف نتائج كل الطلاب
**So that** أراجع الأداء.

### Acceptance Criteria

- **AC-1** — `Given` أنا في صفحة Exam → tab "النتائج"، `Then` تظهر table بكل الطلاب:
  - الاسم + الدرجة + النسبة + وقت التسليم + status (submitted / missed / in_progress / auto_submitted)
- **AC-2** — Filters: الكل / مصحّح / Missed / In Progress.
- **AC-3** — Sort by: الاسم / الدرجة / وقت التسليم.
- **AC-4** — Click على طالب → تفاصيل attempt كاملة (الأسئلة + إجاباته + الصح/الغلط).

### Permissions

- ✅ Teacher (لمجموعاته)
- ✅ Assistant (لو الصلاحية ON)

---

## EX-21 — تحليلات الـ Exam للمدرّس 🟡 Phase 2

**As a** Teacher
**I want** أشوف تحليلات للـ Exam (المتوسط، أصعب سؤال، توزيع الدرجات)
**So that** أحسّن من تدريسي.

### Acceptance Criteria

- **AC-1** — Dashboard فيه:
  - Average score
  - Median score
  - Highest / Lowest
  - Distribution histogram
  - Hardest question (الأقل نسبة إجابات صحيحة)
  - Easiest question (الأعلى)
  - Time analytics (متوسط وقت التسليم)

### Permissions

- ✅ Teacher

---

# 🅖 Editing & Deleting

## EX-22 — المدرّس يعدّل Exam قبل أول attempt 🔴

**As a** Teacher
**I want** أعدّل الـ Exam قبل ما حد يبدأ
**So that** أصلح أخطاء.

### Acceptance Criteria

- **AC-1** — `Given` مفيش `ExamAttempt` على الـ Exam، `Then` المدرّس يقدر يعدّل أي حقل بحرية.
- **AC-2** — `Given` الـ status `scheduled`، `Then` التعديل يحدّث الـ background job المسئول عن الإشعارات.

### Permissions

- ✅ Teacher / Assistant (with permission)

---

## EX-23 — المدرّس يمدّ closes_at بعد بدء أول طالب 🔴

**As a** Teacher
**I want** أمدّ ميعاد الإغلاق لو حصلت ظروف
**So that** أعطي مرونة.

### Acceptance Criteria

- **AC-1** — `Given` فيه >= 1 ExamAttempt، `Then` المدرّس **يقدر بس** يعدّل:
  - `closes_at` (يمدّه — مش يقصّره)
- **AC-2** — كل الحقول التانية read-only.
- **AC-3** — لو closes_at اتمدّ، `missed` attempts ترجع لو الـ student ما اتعملش له attempt في الفترة الجديدة.
- **AC-4** — يتبعت إشعار: "تم تمديد ميعاد إغلاق امتحان {اسم Exam} لـ {الميعاد الجديد}".

### Validation Rules

| الحقل         | القاعدة                       |
| ------------- | ----------------------------- |
| New closes_at | لازم يكون > current closes_at |

### Error Messages

| السبب          | الرسالة                                      |
| -------------- | -------------------------------------------- |
| closes_at أقدم | "ما تقدرش تقصّر الميعاد بعد ما الطلاب بدأوا" |

### Permissions

- ✅ Teacher / Assistant

---

## EX-24 — المدرّس يحذف Exam 🔴

**As a** Teacher
**I want** أحذف Exam لو عملته بالغلط
**So that** الطلاب ما يتلخبطوش.

### Acceptance Criteria

- **AC-1** — `Given` الـ Exam في `draft`، `Then` الحذف يتم على طول.
- **AC-2** — `Given` `scheduled` ومفيهوش attempts:
  - تأكيد: "هتحذف Exam {اسم}. تأكيد؟"
  - يتبعت إشعار "Exam {اسم} اتم إلغاؤه".
- **AC-3** — `Given` فيه attempts (1+):
  - Strong confirm: "فيه {N} طالب بدأ. الحذف هيلغي درجاتهم. اكتب 'حذف'".
  - Notification: "Exam {اسم} اتم إلغاؤه. درجاتك ما تتحسبش".
- **AC-4** — Soft delete (30 يوم recovery).

### Permissions

- ✅ Teacher (لمجموعاته)
- ❌ Assistant
- ✅ Center Owner / Admin (استثنائي)

---

# 🅷 Edge Cases

## EX-25 — Resume بعد قطع الإنترنت 🔴

**As a** Student
**I want** أكمل الامتحان لو الإنترنت قطع ورجع
**So that** ما أخسرش وقتي.

### Acceptance Criteria

- **AC-1** — `Given` الطالب رجع بعد قطع الإنترنت، `When` يفتح الامتحان تاني، `Then`:
  - النظام يلاقي `ExamAttempt.status = 'in_progress'`.
  - يعرض نفس الأسئلة (من الـ snapshot).
  - يحمّل الإجابات اللي اتحفظت قبل القطع.
  - الـ Timer يكمّل من الوقت اللي بقى **حسب الـ server time** (مش الـ client) — يعني الوقت اللي ضاع في القطع لا يرجع.
- **AC-2** — Toast: "تم استئناف الامتحان. ضاع لك {X} دقيقة من القطع".

### Permissions

- ✅ Student

### Notes

- ده القرار: التايمر بيعدي على السيرفر — الطالب مايستفيدش من القطع.

---

## EX-26 — منع الطالب الـ overdue من الدخول 🔴

**As a** Platform
**I want** أرفض دخول الطلاب اللي اشتراكهم متأخر
**So that** نحفّز السداد.

### Acceptance Criteria

- **AC-1** — نفس logic AT-19 (لكن لـ Exam).
- **AC-2** — لو الطالب overdue + grace انتهت، صفحة Exam تعرض "اشتراكك متوقف" + زرار "ادفع الآن" بدل "ابدأ".

### Error Messages

| السبب   | الرسالة                                                    |
| ------- | ---------------------------------------------------------- |
| Overdue | "اشتراكك متوقف لتأخّر الدفع. سدّد عشان تقدر تدخل الامتحان" |

---

## EX-27 — منع الـ Visitor / غير enrolled 🔴

**As a** Platform
**I want** أمنع غير المسجلين من رؤية Exams
**So that** الامتحانات تفضل private.

### Acceptance Criteria

- **AC-1** — Visitor → redirect لـ login.
- **AC-2** — Student مش enrolled → 404 (مش 403).

### Permissions

- ❌ Visitor / غير الـ enrolled

---

## EX-28 — حذف بيانات الطالب الساحب بعد 6 شهور 🔴

**As a** Platform
**I want** أحذف ExamAttempts للطالب الساحب بعد 6 شهور
**So that** نوازن الـ retention والـ data minimization.

### Acceptance Criteria

- **AC-1** — `Given` `Enrollment.left_at` مرّ عليه 180 يوم، `Then` Background job يمسح كل `ExamAttempt` records للطالب في الـ Group.
- **AC-2** — `Activity_Log` بدون البيانات الفعلية.
- **AC-3** — لو الطالب رجع، الحذف يتلغي.

### Permissions

- 🤖 System

---

## 🔗 Dependencies & References

- `@docs/PRD-AR.md` — Phase 9 (الأصلي + التعديل)
- `@docs/DATA-MODEL.md` — Domain 6 — `Assessment` و `AssessmentInstance` يكونوا `Exam` و `ExamAttempt`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📝 Assessments
- `@docs/ar/question-bank.md` — لاحقاً (Entity 4)
- Notification entity — لاحقاً
- Activity_Log entity — لاحقاً

---

## 📌 ملخّص الـ MVP scope

| الفئة                  |  عدد Stories  | Priority |
| ---------------------- | :-----------: | -------- |
| Setup & Permissions    |       1       | 🔴       |
| Creating               |       4       | 🔴       |
| Notifications & Access |       2       | 🔴       |
| Taking Exam            |       6       | 🔴       |
| Grading & Results      |       4       | 🔴       |
| Viewing                | 4 (1 Phase 2) | 🔴/🟡    |
| Editing & Deleting     |       3       | 🔴       |
| Edge Cases             |       4       | 🔴       |
| **الإجمالي**           |    **28**     | —        |

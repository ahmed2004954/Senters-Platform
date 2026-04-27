# 📚 كل User Stories — مبسّط (7 Entities)

> **اللغة**: عربي | **الإنجليزي**: [`@docs/en/all-stories.md`](../en/all-stories.md)
> **آخر تحديث**: 2026-04-28 | **الإجمالي**: 161 story

> **ملحوظة**: ده ملف موحّد مبسّط. للتفاصيل الكاملة (Validation Rules, Error Messages, UI Hints, Edge Cases الكاملة) راجع الملف المخصص لكل entity.

---

## 🗂️ فهرس Entities

| # | Entity | عدد | الملف الكامل |
|:-:|---|:-:|---|
| 1 | Attendance | 23 | [`attendance.md`](attendance.md) |
| 2 | Assignment | 25 | [`assignment.md`](assignment.md) |
| 3 | Exam | 28 | [`exam.md`](exam.md) |
| 4 | Question_Bank | 22 | [`question-bank.md`](question-bank.md) |
| 5 | Notification | 22 | [`notification.md`](notification.md) |
| 6 | Activity_Log | 21 | [`activity-log.md`](activity-log.md) |
| 7 | Student_Lead | 20 | [`student-lead.md`](student-lead.md) |

**Priority**: 🔴 MVP | 🟡 Phase 2

---

# 1️⃣ Attendance (23)

**القرارات**: Status (present/absent بس) | Mode (Onsite QR + Manual) | Grace Period قابل للضبط | مفيش تعديل بعد الحصة | مفيش Geofencing.

| ID | عنوان | Story (As/I want/So that) | Permissions | Pri |
|---|---|---|---|:-:|
| AT-01 | صلاحية الحضور للأسيستانت | Teacher يتحكّم لو الأسيستانت يسجّل حضور — صلاحية ON بالديفولت + Toggle | Teacher | 🔴 |
| AT-02 | Grace Period | Owner يحدد دقائق grace في إعدادات السنتر (default 10، range 0-30) | Owner | 🔴 |
| AT-03 | QR ديناميكي | Teacher يولّد QR Code جديد كل حصة — يبقى صالح للحصة + grace + refresh button | Teacher / Assistant | 🔴 |
| AT-04 | الطالب يمسح QR | Student يمسح QR من الـ app/web — token صح + enrolled = present تلقائي | Student | 🔴 |
| AT-05 | تسجيل يدوي | Teacher يسجّل حضور يدوي للطلاب اللي معندهومش موبايل — Roster table + Toggle | Teacher / Assistant | 🔴 |
| AT-06 | قفل السجل بعد الحصة | بعد session_end + grace، السجل read-only — مفيش تعديل من المدرّس | 🤖 System | 🔴 |
| AT-07 | Center Admin يعدّل (استثنائي) | تعديل سجل غلط مع Reason إجباري + يتسجّل في Activity_Log | Center Admin / Owner | 🔴 |
| AT-08 | منع QR لحصة ملغية | لو Session.status=cancelled، الـ scan يفشل + Toast | 🤖 System | 🔴 |
| AT-09 | Substitute Teacher | Center Admin يعيّن substitute يستخدم نفس flow الـ QR/Manual | Center Admin | 🔴 |
| AT-10 | الطالب يشوف سجله | "حضوري": table بـ Group/Date/Status + total stats (X/Y, Z%) | Student | 🔴 |
| AT-11 | ولي الأمر يشوف حضور ابنه | نفس AT-10 لكن للأبناء المرتبطين | Parent | 🔴 |
| AT-12 | إشعار غياب لولي الأمر | يتبعت بعد قفل السجل (In-App + Email) — Body: "ابنك ما حضرش حصة X" | 🤖 System | 🔴 |
| AT-13 | تنبيه غيابات متتالية | بعد 3 غيابات متتالية، إشعار critical لولي الأمر | 🤖 System | 🔴 |
| AT-14 | إشعار إلغاء حصة | للطلاب وأولياء الأمور فوراً (In-App + Email) | 🤖 System | 🔴 |
| AT-15 | المدرّس يشوف نسب الحضور | Table: Student/Attended/Total/% — sort by % | Teacher | 🔴 |
| AT-16 | تقرير حضور السنتر للـ Owner | Dashboard بـ averages, trends, low attenders + filters | Owner | 🔴 |
| AT-17 | Export CSV | Teacher يحمّل سجل حضور المجموعة CSV بـ date range | Teacher / Owner | 🔴 |
| AT-18 | منع غير المسجلين | Routes محمية + cross-tenant isolation (طالب A ما يشوفش سجل B) | ❌ Visitor | 🔴 |
| AT-19 | منع الـ overdue | لو Subscription.status=suspended، QR scan يفشل + رسالة "اشتراكك متوقف" | 🤖 System | 🔴 |
| AT-20 | حذف بيانات الساحب بعد 6 شهور | Background job بعد Enrollment.left_at + 180 يوم | 🤖 System | 🔴 |
| AT-21 | Offline sync | Local cache (IndexedDB) + sync لما الإنترنت يرجع + indicator "Pending" | Teacher / Assistant | 🔴 |
| AT-22 | تنبيه المدرّس لو نسي يفتح حصة | بعد 10 دقائق من session_start بدون افتتاح، إشعار | 🤖 System | 🔴 |
| AT-23 | Bulk import | ❌ مرفوض في القرار الأصلي (مفيش Bulk operations) | — | ❌ |

---

# 2️⃣ Assignment (25)

**القرارات**: Type (تسليم على المنصة - صورة/PDF) | Files (5 × 5MB) | Late (Hard Cutoff) | Resubmission (مسموح قبل التصحيح) | Grading (X/Y بدون feedback نصي).

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| AS-01 | صلاحية إنشاء Assignment للأسيستانت | OFF بالديفولت | Teacher | 🔴 |
| AS-02 | المدرّس ينشئ Assignment | Form: title + description + deadline + total_grade + attachments(max 3) — draft/publish | Teacher / Assistant | 🔴 |
| AS-03 | وصف + attachments | description (rich, max 2000) + 3 files max (PDF/Image/Video link) | Teacher / Assistant | 🔴 |
| AS-04 | حفظ مسودة | status=draft، ما يظهر للطلاب، قابل للتعديل بحرية | Teacher / Assistant | 🔴 |
| AS-05 | نشر | status=published + إشعار للطلاب | Teacher / Assistant | 🔴 |
| AS-06 | الطالب يشوف Assignments | Tabs: Pending/Submitted/Graded/Missed + counter | Student | 🔴 |
| AS-07 | الطالب يفتح assignment | تفاصيل + countdown + attachments + زرار تسليم | Student | 🔴 |
| AS-08 | رفع صورة/PDF | max 5 files × 5MB، JPG/PNG/PDF، progress indicator | Student | 🔴 |
| AS-09 | Resubmission قبل التصحيح | لو graded_at=null، replace مسموح | Student | 🔴 |
| AS-10 | Hard Cutoff | لو now() > deadline، API يرفض | 🤖 System | 🔴 |
| AS-11 | تسجيل Missed | Background job بعد deadline يعمل score=0 | 🤖 System | 🔴 |
| AS-12 | المدرّس يشوف submissions | Table: Student/Submitted At/Files/Status + filters | Teacher | 🔴 |
| AS-13 | إشعار للطالب عند النشر | "📚 واجب جديد: {Title}" (In-App + Email) | 🤖 System | 🔴 |
| AS-14 | Reminder قبل deadline 24h | يتبعت للطلاب اللي ما سلّموش بس | 🤖 System | 🔴 |
| AS-15 | المدرّس يصحّح | Modal: files preview + score input (0-total_grade) | Teacher / Assistant | 🔴 |
| AS-16 | إشعار درجة لولي الأمر | "📊 درجة ابنك في {Title}: X/Y" بعد التصحيح | 🤖 System | 🔴 |
| AS-17 | إشعار missed لولي الأمر | critical بعد deadline + 1 ساعة | 🤖 System | 🔴 |
| AS-18 | الطالب يشوف نتيجته | Score (X/Y) + percentage + timestamps | Student | 🔴 |
| AS-19 | ولي الأمر يشوف الدرجات | List لكل assignments — مايقدرش يفتح تفاصيل الإجابات | Parent | 🔴 |
| AS-20 | المدرّس يعدّل قبل أول تسليم | لو 0 submissions تعديل حر، غير كده deadline بس (يمدّه) | Teacher / Assistant | 🔴 |
| AS-21 | المدرّس يحذف Assignment | Soft delete 30 يوم + strong confirm لو في submissions + إشعار للطلاب | Teacher | 🔴 |
| AS-22 | منع overdue من التسليم | نفس logic AT-19 | 🤖 System | 🔴 |
| AS-23 | منع Visitor / non-enrolled | Visitor → login، Student مش enrolled → 404 | ❌ Visitor | 🔴 |
| AS-24 | Resume upload | Resumable chunked upload + retry تلقائي | Student | 🔴 |
| AS-25 | حذف بيانات الساحب بعد 6 شهور | يحذف files من R2 + records | 🤖 System | 🔴 |

---

# 3️⃣ Exam (28)

**القرارات**: Template + Attempt | Lazy generation | Online بس | MCQ + True/False | محاولة واحدة | Timer + Random shuffle | Hard Cutoff + Auto-Submit | Auto-Save + server-side timer | Feedback configurable.

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| EX-01 | صلاحية إنشاء Exam للأسيستانت | OFF بالديفولت | Teacher | 🔴 |
| EX-02 | المدرّس ينشئ Exam | Form: name + opens/closes + duration + total_grade + num_questions + bank ref + shuffle + feedback | Teacher / Assistant | 🔴 |
| EX-03 | ربط Exam ببنك أسئلة + filters | Filters: Difficulty + Tags بس (مفيش Lesson/Chapter) + live counter | Teacher / Assistant | 🔴 |
| EX-04 | حفظ Exam كمسودة | status=draft | Teacher / Assistant | 🔴 |
| EX-05 | نشر Exam | scheduled أو active حسب opens_at | Teacher / Assistant | 🔴 |
| EX-06 | إشعار عند فتح الامتحان | لكل طلاب المجموعة (In-App + Email) | 🤖 System | 🔴 |
| EX-07 | الطالب يشوف ويبدأ Exam | 4 tabs (متاحة/في طريقها/منتهية/النتائج) + confirmation قبل البدء | Student | 🔴 |
| EX-08 | Lazy Generation | لما الطالب يضغط "ابدأ" — يعمل ExamAttempt + snapshot للأسئلة | 🤖 System | 🔴 |
| EX-09 | Random Shuffle | shuffle_questions + shuffle_choices flags، deterministic per attempt | 🤖 System | 🔴 |
| EX-10 | Timer | Sticky header + server-side time + color coding (green/yellow/red) | Student | 🔴 |
| EX-11 | Auto-Save | Save on change مع debounce 300ms + retry 3x لو الإنترنت قطع | Student | 🔴 |
| EX-12 | Submit | Confirmation dialog + summary + auto-grading فوراً | Student | 🔴 |
| EX-13 | Hard Cutoff + Auto-Submit | Backend job كل دقيقة + الأسئلة الفاضية = غلط | 🤖 System | 🔴 |
| EX-14 | Auto-Grading | score = (correct/total) × total_grade — 2 decimals | 🤖 System | 🔴 |
| EX-15 | Feedback Timing | immediate / after_close (المدرّس يختار) | 🤖 System | 🔴 |
| EX-16 | Feedback Mode | full / wrong_only / score_only | 🤖 System | 🔴 |
| EX-17 | Missed registration | Background job بعد closes_at — score=0 + إشعار critical لولي الأمر | 🤖 System | 🔴 |
| EX-18 | الطالب يشوف نتيجته | Score + percentage + feedback per mode + Print-friendly | Student | 🔴 |
| EX-19 | ولي الأمر يشوف درجة ابنه | List مع scores — مايقدرش يفتح تفاصيل الإجابات | Parent | 🔴 |
| EX-20 | المدرّس يشوف نتائج الكل | Table مع filters/sort + click يفتح attempt details | Teacher / Assistant | 🔴 |
| EX-21 | تحليلات الـ Exam | متوسط، أصعب سؤال، توزيع الدرجات | Teacher | 🟡 |
| EX-22 | تعديل قبل أول attempt | لو attempts=0 تعديل حر | Teacher / Assistant | 🔴 |
| EX-23 | تمديد closes_at | يقدر يمدّ بس (مش يقصّر) + إشعار للطلاب | Teacher / Assistant | 🔴 |
| EX-24 | حذف Exam | Strong confirm لو في attempts + soft delete 30 يوم | Teacher / Owner | 🔴 |
| EX-25 | Resume بعد قطع الإنترنت | نفس snapshot + الإجابات المحفوظة + التايمر يكمّل من server time (الوقت ضايع) | Student | 🔴 |
| EX-26 | منع overdue | نفس logic AT-19 | 🤖 System | 🔴 |
| EX-27 | منع Visitor / non-enrolled | Visitor → login، Student مش enrolled → 404 | ❌ Visitor | 🔴 |
| EX-28 | حذف ExamAttempts الساحب بعد 6 شهور | Background job | 🤖 System | 🔴 |

---

# 4️⃣ Question_Bank (22)

**القرارات**: Teacher-Owned فقط (Private) | بنوك متعددة per teacher (unlimited) | MCQ + True/False بس | اختيارات MCQ (2-6) | حقول السؤال: text + choices + difficulty + tags + image + explanation (مفيش Lesson/Chapter) | يدوي بس (مفيش Bulk Import) | Re-grading Phase 2.

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| QB-01 | صلاحية إدارة البنوك للأسيستانت | `question_bank.manage` OFF بالديفولت | Teacher | 🔴 |
| QB-02 | إنشاء بنك | Form: name (3-100) + description (optional) | Teacher / Assistant | 🔴 |
| QB-03 | List of banks | Cards: name + description + question count + difficulty distribution | Teacher / Assistant | 🔴 |
| QB-04 | تعديل اسم/وصف | نفس form الـ create | Teacher / Assistant | 🔴 |
| QB-05 | حذف بنك | Block لو في Exam active + soft delete 30 يوم | Teacher / Owner | 🔴 |
| QB-06 | إضافة سؤال MCQ | text + choices(2-6) + correct + difficulty + tags + image + explanation | Teacher / Assistant | 🔴 |
| QB-07 | إضافة سؤال True/False | choices = ["True","False"] internally | Teacher / Assistant | 🔴 |
| QB-08 | رفع صورة للسؤال | JPG/PNG/WebP, max 2MB, max 2000x2000px على Cloudflare R2 | Teacher / Assistant | 🔴 |
| QB-09 | تعديل سؤال | Snapshot Protection + Warning لو السؤال في Exam active | Teacher / Assistant | 🔴 |
| QB-10 | حذف سؤال | Block لو في Exam active + soft delete 90 يوم | Teacher / Assistant | 🔴 |
| QB-11 | Preview سؤال | Modal بـ rendering للطالب + toggle "Show Answer" | Teacher / Assistant | 🔴 |
| QB-12 | Filter & Search | Filters: Difficulty + Type + Tags + free-text search | Teacher / Assistant | 🔴 |
| QB-13 | Stats panel | Total + difficulty distribution + type breakdown + top 5 tags | Teacher / Assistant | 🔴 |
| QB-14 | Sort & Pagination | 20 per page + sort options | Teacher / Assistant | 🔴 |
| QB-15 | إدارة tags | Free input + autocomplete، max 10 tags × 30 char | Teacher / Assistant | 🔴 |
| QB-16 | Bulk edit tags | Multi-select + add/remove tag dialog | Teacher / Assistant | 🔴 |
| QB-17 | Bulk delete | Confirmation مع protected count | Teacher / Assistant | 🔴 |
| QB-18 | تصحيح غلط + Re-grade | يعيد حساب الدرجات + إشعار للطلاب المتأثرين | Teacher | 🟡 |
| QB-19 | حذف حساب المدرّس | بنوكه تتحوّل لـ Center Owner ownership تلقائي | 🤖 System / Owner | 🔴 |
| QB-20 | بنك فاضي عند ربطه بـ Exam | Block + warning | 🤖 System | 🔴 |
| QB-21 | Recovery من Soft Delete | "Archive" tab + restore button (30 يوم) | Teacher / Assistant | 🔴 |
| QB-22 | منع غير المالك | Cross-tenant: 404. Student/Parent: route hidden | ❌ Non-owner | 🔴 |

---

# 5️⃣ Notification (22)

**القرارات**: Channels (In-App + Email بس) | Real-Time (Polling 30s) | Categories (critical/normal/marketing) | مفيش User Preferences (إلا Marketing Unsubscribe) | Storage 30 يوم | Email Center Branded + Bilingual | Broadcasts (Owner/Admin → كل السنتر، Teacher → مجموعاته) | مفيش Rate Limits ولا Quiet Hours.

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| NT-01 | Schema | Table notifications مع: recipient, center, category, source, title_ar/en, body_ar/en, action_url, payload, is_read, email_status | 🤖 System | 🔴 |
| NT-02 | Polling unread count | GET /api/notifications/unread-count كل 30s + يقف لما tab يقفل | Authenticated | 🔴 |
| NT-03 | Email Template | Center Branded (logo+name) + Bilingual + "Powered by Senters" footer + responsive | 🤖 System | 🔴 |
| NT-04 | Notifications page | List مرتب newest-first + filter chips + pagination 20 + empty state | Authenticated | 🔴 |
| NT-05 | Bell icon + badge | Top Nav من أي صفحة + count + dropdown آخر 5 + "View All" | Authenticated | 🔴 |
| NT-06 | Filter بـ category | All / Critical / Normal / Marketing / Unread | Authenticated | 🔴 |
| NT-07 | Mark all as read | UPDATE all unread + counter يرجع 0 + confirmation لو > 10 | Authenticated | 🔴 |
| NT-08 | Auto-mark on click | PATCH /read + redirect للـ action_url | Authenticated | 🔴 |
| NT-09 | Triggers من Attendance | absent / threshold / cancelled session (راجع AT-12,13,14) | 🤖 System | 🔴 |
| NT-10 | Triggers من Assignment | published / reminder 24h / graded / missed | 🤖 System | 🔴 |
| NT-11 | Triggers من Exam | opened / missed / cancelled / extended | 🤖 System | 🔴 |
| NT-12 | Triggers من Payment | invoice created / due / overdue / confirmed / suspended | 🤖 System | 🔴 |
| NT-13 | Triggers من System events | new device login / password changed / account suspended | 🤖 System | 🔴 |
| NT-14 | Owner/Admin Broadcast لكل السنتر | Form: title/body bilingual + category (Critical/Normal) + target audience + send_email | Owner / Admin | 🔴 |
| NT-15 | Teacher Broadcast لمجموعاته | نفس form لكن target = my groups + category=normal بس | Teacher / Assistant | 🔴 |
| NT-16 | Recipient يستقبل broadcast | In-App دايماً + Email لو send_email=true + icon 📢 | Recipients | 🔴 |
| NT-17 | Email Provider | SendGrid/SES/Resend (TBD) + BullMQ queue + retries (1m/5m/30m) + webhooks | 🤖 System | 🔴 |
| NT-18 | Unsubscribe Marketing | Footer link → JWT-token page → marketing_emails_enabled=false (Critical/Normal مش متأثرة) | Recipient | 🔴 |
| NT-19 | Email Bounce handling | bounce_count >= 3 → email_invalid=true + In-App warning + يوقف delivery | 🤖 System | 🔴 |
| NT-20 | Account Deleted/Suspended | تعليق كل الإشعارات + history يفضل (للـ recovery) | 🤖 System | 🔴 |
| NT-21 | Cross-Tenant Security | كل query يفلتر بـ recipient + center_id IN linked_centers | 🤖 System | 🔴 |
| NT-22 | حذف بعد 30 يوم | Background job يومي 3am — DELETE WHERE created_at < NOW() - 30 days | 🤖 System | 🔴 |

---

# 6️⃣ Activity_Log (21)

**القرارات**: Critical Actions بس | Viewers (Super Admin + Owner) | Retention 1 سنة | Append-Only صارم (DB-level) | Fields: Basic + Before/After + Reason | UI: Table + Filters + Drill-down | Export CSV (max 30d/50K) | Sync write | PII Hashing (SHA-256) | Edge Cases: System + Impersonation + Failed.

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| AL-01 | Schema | Table activity_logs: actor + impersonator + center + action + target + before/after + reason + ip + user_agent + status | 🤖 System | 🔴 |
| AL-02 | Sync Write helper | ActivityLog.write(tx, options) — hashes PII + injects ip/UA + insert | 🤖 System | 🔴 |
| AL-03 | Append-Only DB constraints | DB role: INSERT+SELECT بس + triggers ترفض UPDATE/DELETE من app | 🤖 System | 🔴 |
| AL-04 | Authentication actions | login_success/failed, logout, password_changed, password_reset, email/phone_changed | 🤖 System | 🔴 |
| AL-05 | Permission changes | granted/revoked, role.assigned/removed, assistant.appointed/terminated — reason إجباري للحساس | 🤖 System | 🔴 |
| AL-06 | Entity CRUD | attendance/assignment/exam/bank/group/subject CRUD — reason إجباري للـ delete | 🤖 System | 🔴 |
| AL-07 | Payment actions | invoice/payment/payout/subscription — دايماً sync — reason إجباري لـ refund/dispute | 🤖 System | 🔴 |
| AL-08 | System auto-actions | exam.auto_submitted, assignment.auto_missed, subscription.auto_suspended... — actor=null | 🤖 System | 🔴 |
| AL-09 | Super Admin cross-tenant view | Table: Date/Center/Actor/Action/Target/IP/Status | Super Admin | 🔴 |
| AL-10 | Owner يشوف سجل سنتره | نفس table بدون عمود Center، فلتر by current_owner.center_id | Owner | 🔴 |
| AL-11 | Filters & Search | Date range, actor, action type, target, status + free-text + URL params | Owner / Super Admin | 🔴 |
| AL-12 | Drill-down details modal | Actor + Target + Changes (diff) + Reason + Failure reason + Impersonator | Owner / Super Admin | 🔴 |
| AL-13 | CSV Export | from_date/to_date + filters → R2 signed URL + email لو > 30s — max 30d / 50K | Owner / Super Admin | 🔴 |
| AL-14 | Rate limiting Export | 5/day Owner، 20/day Super Admin | 🤖 System | 🔴 |
| AL-15 | PII Hashing | SHA-256 + per-field salt للـ password/email/phone/national_id/payment_card... | 🤖 System | 🔴 |
| AL-16 | Cross-Tenant isolation | كل query يفلتر بـ center_id + 403 لو مش owner للـ center | Owner / Super Admin | 🔴 |
| AL-17 | Append-Only enforcement | ORM model readonly + DB triggers + retention job يكتب record عن الحذف | 🤖 System | 🔴 |
| AL-18 | System Actions (no actor) | actor_user_id=null + payload: source/job_name + filter "Show System" | 🤖 System | 🔴 |
| AL-19 | Impersonation tracking | Schema جاهز (impersonator_user_id) — Feature Phase 2 | Super Admin | 🔴/🟡 |
| AL-20 | Failed Actions | login_failed, permission.denied, cross_tenant.access_denied, rate_limit.exceeded | 🤖 System | 🔴 |
| AL-21 | Retention job (1 year) | Daily 3am — DELETE > 365 days + يكتب record عن الحذف | 🤖 System | 🔴 |

---

# 7️⃣ Student_Lead (20)

**القرارات**: Public Visitor (بدون تسجيل) | Form Minimal (Name + Phone + Subject) | Sources (Center/Group/Teacher Pages + Manual) | Workflow (New → Contacted → Converted/Lost) | Managers (Owner + Admin بس) | Conversion Manual | Anti-Spam (Rate Limit by IP) | Daily Digest Email | Retention 6 شهور للـ unconverted.

| ID | عنوان | Story | Permissions | Pri |
|---|---|---|---|:-:|
| SL-01 | Schema | Table student_leads: center + name + phone + subject + source + source_id + status + notes(jsonb) + ip + converted_user_id | 🤖 System | 🔴 |
| SL-02 | Lead Form Component | Reusable: name (2-100) + phone (Egyptian mobile) + subject + success message | Public | 🔴 |
| SL-03 | Lead من Center Page | زرار "اطلب معلومات" + modal بالفورم + insert + notification | Public Visitor | 🔴 |
| SL-04 | Lead من Group Page | "انضم للمجموعة" — source=group_page + source_id=group + default_subject | Public Visitor | 🔴 |
| SL-05 | Lead من Teacher Page | "اطلب درس" — source=teacher_page + source_id=teacher | Public Visitor | 🔴 |
| SL-06 | Owner/Admin يضيف يدوي | Drawer form + source dropdown (Phone/Walk-in/WhatsApp) + initial note | Owner / Admin | 🔴 |
| SL-07 | Rate Limit by IP | 5/hour + 20/24h لكل IP — Manual entries مش متأثرة | 🤖 System | 🔴 |
| SL-08 | Leads list | Table: Date/Name/Phone/Subject/Source/Status/Actions + counters في الـ header | Owner / Admin | 🔴 |
| SL-09 | Filters & Search | Status + Source + Date range + Source detail + free-text search + URL params | Owner / Admin | 🔴 |
| SL-10 | Lead Detail Page | Header + info + quick actions + notes timeline + add note + visitor metadata | Owner / Admin | 🔴 |
| SL-11 | تغيير Status | new ↔ contacted ↔ lost (one-way من converted) + lost → new within 7d | Owner / Admin | 🔴 |
| SL-12 | إضافة Notes | textarea + add — immutable بعد الإضافة + auto-notes للـ status changes | Owner / Admin | 🔴 |
| SL-13 | Convert to Student | Form: pre-filled lead data + group + parent phone + initial fee → create user + OTP + enrollment | Owner / Admin | 🔴 |
| SL-14 | Conversion لـ existing user | لو phone موجود، link to existing user (بدل create) + add enrollment | Owner / Admin | 🔴 |
| SL-15 | Daily Digest Email | Cron 8pm — يجمّع leads جديدة لكل سنتر + email + In-App notification | 🤖 System | 🔴 |
| SL-16 | Duplicate Detection | نفس phone خلال 30 يوم لنفس center → دمج في الأصلي + auto-note | 🤖 System | 🔴 |
| SL-17 | Multi-Center Lead | نفس phone لـ centers مختلفة → 2 leads مستقلين، كل سنتر يشوف بتاعه | 🤖 System | 🔴 |
| SL-18 | Cross-Tenant isolation | Query فلتر بـ center_id + 404 لـ cross-tenant access | Owner / Admin | 🔴 |
| SL-19 | Visitor فاتت الفورم نص | مفيش data بتنحفظ + مفيش save draft + form يبدأ فاضي على reload | 🤖 System | 🔴 |
| SL-20 | Retention job (6 months) | Daily 3am — DELETE WHERE status IN (new, lost) AND created_at < NOW() - 180d. Converted تفضل دائم | 🤖 System | 🔴 |

---

## 📌 ملخّص الإجمالي

| Entity | MVP | Phase 2 | Total |
|---|:-:|:-:|:-:|
| Attendance | 23 | 0 | 23 |
| Assignment | 25 | 0 | 25 |
| Exam | 27 | 1 | 28 |
| Question_Bank | 21 | 1 | 22 |
| Notification | 22 | 0 | 22 |
| Activity_Log | 20 | 1* | 21 |
| Student_Lead | 20 | 0 | 20 |
| **الإجمالي** | **158** | **3** | **161** |

\* AL-19 schema MVP، feature Phase 2.

---

## 🔗 المراجع

- **PRD الكامل**: `@docs/PRD-AR.md`
- **Data Model**: `@docs/DATA-MODEL.md`
- **Permissions Matrix**: `@docs/PERMISSIONS-MATRIX.md`
- **Workflows**: `@docs/WORKFLOWS.md`
- **Edge Cases**: `@docs/EDGE-CASES.md`
- **Roadmap**: `@docs/ROADMAP.md`

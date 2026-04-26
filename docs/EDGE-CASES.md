# Edge Cases — حالات الحافة

> **Phase 14 موسعة** — السيناريوهات الاستثنائية اللي بتختبر صلابة النظام.  
> كل حالة فيها: السيناريو، الـ Trigger، السلوك المتوقع، الـ Mitigations، والـ Tests المطلوبة.

---

## فهرس الحالات

1. [Account Lifecycle](#cat-1)
2. [Center Lifecycle](#cat-2)
3. [Group & Session Edge Cases](#cat-3)
4. [Payment Edge Cases](#cat-4)
5. [Content Edge Cases](#cat-5)
6. [Assessment Edge Cases](#cat-6)
7. [Concurrency & Conflicts](#cat-7)
8. [Data Privacy & Security](#cat-8)
9. [Integration Failures](#cat-9)
10. [Disputes & Abuse](#cat-10)

---

<a id="cat-1"></a>

## 1) Account Lifecycle

### 1.1 — حذف حساب طالب فيه سجلات نشطة

**السيناريو**: طالب طلب حذف حسابه وعنده مدفوعات + درجات + حضور.

**السلوك**:
- تأكيد + 14 يوم Grace Period (يقدر يلغي الطلب).
- بعد الـ Grace:
  - PII (الاسم، الموبايل، الإيميل) تتحول لـ "Deleted User #{user_id}".
  - السجلات (Attendance, Grades, Payments) تفضل للأغراض الإحصائية للسنتر.
  - User can't login بعد الحذف.
- متوافق مع GDPR Right to be Forgotten.

**Mitigations**:
- Soft delete في Database (`deleted_at`) قبل Anonymization.
- Audit log entry بالعملية.
- Cron job يعمل الـ Anonymization الدورية.

---

### 1.2 — Center Owner بيحذف حسابه

**السيناريو**: Owner عاوز يحذف حسابه والسنتر شغّال.

**السلوك**:
- Block deletion إلا لو هو Transferred Ownership أولاً، أو Closed the Center.
- في حالة Force-Delete من Super Admin: السنتر يُغلق + Refund إجباري للطلاب (Phase 14 logic).

---

### 1.3 — مدرّس عنده حساب في 5 سناتر، حذفه

**السيناريو**: المدرّس بيحذف حسابه عام، عنده groups نشطة في 5 سناتر.

**السلوك**:
- إشعار لـ 5 Centers قبل الحذف بـ 30 يوم.
- كل Center يقرر: substitute / disband group / migrate to another teacher.
- بعد الـ 30 يوم، اسم المدرّس يتحول لـ "Former Teacher #{id}" على المحتوى القديم.

---

### 1.4 — تكرار رقم موبايل (Phone Uniqueness Violation)

**السيناريو**: شخص بيحاول يسجل بنفس الموبايل اللي عنده حساب.

**السلوك**:
- Reject مع message: "هذا الرقم مسجل بالفعل، حاول استرداد كلمة السر".
- Rate-limit (3 محاولات / دقيقة) لمنع enumeration attacks.

---

### 1.5 — استرداد كلمة سر بدون موبايل

**السيناريو**: المستخدم نسي كلمة السر و رقم الموبايل بيوصلش OTP.

**السلوك**:
- Fallback عبر الـ Email (لو كان مفعّل).
- Manual recovery flow: الطلب يروح لـ Center Admin (لو طالب) أو Super Admin (لو Center Owner).
- التحقق يدوياً من الهوية قبل تغيير الموبايل.

---

<a id="cat-2"></a>

## 2) Center Lifecycle

### 2.1 — Center Owner مش هيدفع SaaS بقاله شهر

**السيناريو**: انتهاء اشتراك بدون تجديد.

**السلوك**:
- Day 0: انتهاء الاشتراك → إشعار + Reminder.
- Day 1-3: Grace period.
- Day 4: Auto-downgrade إلى **Free Tier** (50 طلاب، PDFs بس، 1GB، بدون Marketplace).
- السنتر يقدر يكمّل شغله بإمكانيات محدودة.
- لو دفع لاحقاً، يرجع للـ Plan الأصلي.

**Mitigations**:
- Cron job يومي يفحص الاشتراكات.
- إشعارات قبل الانتهاء بـ 7 / 3 / 1 يوم.

---

### 2.2 — Center أعلن إغلاق وفيه طلاب دافعين فترات مستقبلية

**السيناريو**: السنتر بيقفل في منتصف التيرم.

**السلوك**:
- Force Refund للفترة غير المُستهلكة.
- Cron job بيحسب الـ pro-rata refund.
- لو السنتر رفض، Dispute → Super Admin → ممكن يحوّل المبلغ من ضمانة الـ SaaS أو يضع Owner في Blacklist.

---

### 2.3 — Center اتنقل لـ Owner تاني

**السيناريو**: Ownership transfer لأسباب تجارية / قانونية.

**السلوك**:
- New Owner يقبل عبر OTP + ID upload.
- Audit log entry بالعملية.
- كل المحتوى والمجموعات والطلاب يفضلوا.
- إشعار لكل المستخدمين بالتغيير.

---

### 2.4 — مدرّس خرج من سنتر

**السيناريو**: المدرّس قرر يخرج من سنتر A لكنه ما زال في سنتر B.

**السلوك**:
- المحتوى والمجموعات في سنتر A **تفضل للسنتر** (السنتر دفع لـ infrastructure).
- اسم المدرّس يفضل كـ Attribution على المحتوى القديم.
- المجموعات تتنقل لـ Substitute Teacher لو السنتر قرر يكمّلها.
- الطلاب يتاخدوا إشعار.

---

### 2.5 — السنتر بيغيّر الـ Subdomain

**السيناريو**: Owner عاوز يغيّر `slug` السنتر.

**السلوك**:
- مسموح مرة كل 6 شهور.
- 301 Redirect من القديم للجديد لمدة 90 يوم.
- إشعار لكل المستخدمين.

---

<a id="cat-3"></a>

## 3) Group & Session Edge Cases

### 3.1 — Group اتقفلت في منتصف التيرم

**السيناريو**: Teacher / Center قرر يقفل مجموعة.

**السلوك**:
- Status: `closed`.
- Cron يحسب pro-rata credit للطلاب.
- إشعار لكل الأعضاء + ولي الأمر.
- المحتوى يفضل متاح لمن دفع (read-only).

---

### 3.2 — Capacity تجاوز بسبب race condition

**السيناريو**: 2 طلاب طلبوا الانضمام في نفس الـ millisecond ولسة فيه مكان واحد.

**السلوك**:
- Database-level lock أثناء الـ approval.
- Optimistic concurrency control: لو الـ capacity اتجاوز، الثاني يبقى rejected automatically.
- إشعار للطالب: "المجموعة Full الآن".

---

### 3.3 — Conflict في الجدول

**السيناريو**: Teacher / Room محجوز في نفس الوقت لمجموعتين.

**السلوك**:
- Pre-check قبل save.
- لو تعارض، رسالة واضحة بالمجموعة المتعارضة.
- ممنوع save إلا لو Force Override من Owner (في حالات نادرة).

---

### 3.4 — حصة اتألغت ودخل الطالب على QR

**السيناريو**: Teacher ألغى الحصة لكن طالب وصل ومحاول يسكن.

**السلوك**:
- QR validation تشيك على status السيشن.
- لو cancelled → reject scan + رسالة "الحصة ملغية".

---

### 3.5 — الطالب سكن QR بعد الميعاد

**السيناريو**: Student وصل متأخر و QR لسة شغّال.

**السلوك**:
- لو في خلال 15 دقيقة → Present.
- بعد 15 دقيقة → Late (وضع جديد، ليس Absent).
- بعد نهاية الحصة → Absent (manual override only).

---

### 3.6 — مدرّس مرضان وأبلغ في آخر دقيقة

**السيناريو**: Center محتاج Substitute في 1 ساعة.

**السلوك**:
- Cancel Session مع reason "Teacher Sick".
- Center Admin يقدر يعمل reschedule بعد reduction للـ minimum-notice في حالة الطوارئ.
- إشعار فوري لكل الطلاب + ولي الأمر.

---

<a id="cat-4"></a>

## 4) Payment Edge Cases

### 4.1 — Payment في pending لمدة طويلة

**السيناريو**: طالب بدأ يدفع، الـ Gateway مش رد بـ webhook.

**السلوك**:
- Polling job كل 5 دقيقة لمدة ساعة.
- لو لسه pending بعد ساعة، اعتبره Failed.
- إشعار للطالب + Center Admin يقدر يعمل manual reconciliation.

---

### 4.2 — Double Charge

**السيناريو**: الطالب دفع مرتين بالغلط.

**السلوك**:
- Idempotency keys على كل transaction.
- Backend يكتشف الـ duplicate و يرجّع المبلغ تلقائياً.
- إشعار للسنتر.

---

### 4.3 — Refund بعد payout

**السيناريو**: طالب طلب refund بعد ما الفلوس راحت للسنتر.

**السلوك**:
- Center Admin manual refund (عبر الـ Gateway).
- لو السنتر رفض، Dispute.

---

### 4.4 — Discount Conflict

**السيناريو**: طالب عنده Siblings + Coupon + Multi-Subject في نفس الفاتورة.

**السلوك**:
- Stacking rule: max 2 discounts.
- الترتيب: Siblings → Multi-Subject → Coupon.
- المنطق ثابت ومُختبر.

---

### 4.5 — Currency Mismatch

**السيناريو**: المنصة بـ EGP لكن الطالب بيدفع من بطاقة دولية.

**السلوك**:
- Gateway بيحوّل تلقائياً.
- العملة المستلمة في حساب السنتر = EGP دائماً.
- Transparent fees في الـ Receipt.

---

### 4.6 — Late Payment ثم دفع جزئي

**السيناريو**: طالب متأخر ودفع نص المبلغ.

**السلوك**:
- Invoice status = `partial`.
- Lockout يفضل لحد كامل المبلغ.
- إمكانية Center Admin يعمل override يدوي (مع audit log).

---

<a id="cat-5"></a>

## 5) Content Edge Cases

### 5.1 — Video upload فشل في منتصف الـ Watermarking

**السيناريو**: BG job مات أثناء الـ FFmpeg.

**السلوك**:
- Job retry مرتين تلقائياً.
- لو فشل 3 مرات، content status = `failed`.
- إشعار للمدرّس مع Retry button.

---

### 5.2 — الطالب حاول يحمّل الفيديو بـ Browser DevTools

**السيناريو**: محاولة تجاوز الـ Watermark.

**السلوك**:
- HLS streaming + signed URLs مدتها قصيرة (5 دقايق).
- Refresh tokens لكل chunk.
- صعب جداً جمع كل الـ chunks بدون أدوات متقدمة.
- Watermark موجود في كل chunk فلا يمكن إزالته.

---

### 5.3 — Storage تجاوز الحد

**السيناريو**: السنتر على Basic (10GB) و رفع 11GB.

**السلوك**:
- Reject upload في 9.5GB (early warning).
- إشعار: "Upgrade to Pro للاستمرار".
- المحتوى الموجود يفضل، لكن مفيش uploads جديدة لحد ما يخفض أو يترقى.

---

### 5.4 — External link اتعطل

**السيناريو**: Teacher ربط YouTube link، الـ video اتمسح.

**السلوك**:
- Periodic check (أسبوعي) لـ external links.
- لو 404، notify Teacher + mark content as `broken`.
- Student بيشوف رسالة "Content unavailable, contact teacher".

---

### 5.5 — محتوى Public Marketing وخالف القواعد

**السيناريو**: Teacher رفع محتوى به محتوى غير لائق.

**السلوك**:
- Reporting button على كل content.
- Auto-flag لو reports >= 3.
- Super Admin reviews و يقدر يحذف + warn the teacher.
- Repeat offenders → suspended.

---

<a id="cat-6"></a>

## 6) Assessment Edge Cases

### 6.1 — الطالب فقد الانترنت في منتصف Quiz

**السيناريو**: Disconnect أثناء question 8 من 20.

**السلوك**:
- Auto-save على كل تغيير.
- الطالب يدخل تاني → previous answers محفوظة.
- Timer continues from where it stopped (server-side time tracking).
- لو الـ deadline عدى وهو offline → submit بآخر state.

---

### 6.2 — الطالب فتح Quiz في 2 tabs

**السيناريو**: محاولة تحايل.

**السلوك**:
- WebSocket detection.
- لو فتح Tab 2nd، Tab 1 يتقفل + Warning.
- لو فيه Lockdown Mode، الـ attempt يتعلّق.

---

### 6.3 — Server Crashed أثناء Auto-Submit

**السيناريو**: الـ Backend مات في الثانية الأخيرة من الـ deadline.

**السلوك**:
- WebSocket-based time tracking.
- Server-side timer مش client-side.
- لو الـ Backend مات، الـ attempts تتسجل بالـ last saved state.
- After recovery, جميع الـ attempts overdue تُسجَّل تلقائياً.

---

### 6.4 — Quiz أسئلة كلها أصعب الصعوبة لكن البنك مفيش قد كده

**السيناريو**: Teacher عاوز 50 سؤال Hard، البنك فيه 30 بس.

**السلوك**:
- Pre-validation عند Quiz creation.
- رسالة: "Question bank does not contain enough Hard questions. Please add more or reduce."
- Block creation إلا لو Teacher غيّر settings.

---

### 6.5 — Two students got the same questions by random

**السيناريو**: الـ randomization جاب نفس الترتيب لطالبين (احتمال نظري).

**السلوك**:
- Seeded randomization باستخدام `attempt_id` + `student_id`.
- احتمال صفر أن يحصل لطالبين نفس الـ Set.
- Even لو حصل، الـ choice ordering مختلف لكل طالب.

---

### 6.6 — Reopen attempt بعد ما الطالب صفر

**السيناريو**: Hard cutoff ولكن Teacher قرر يدّي فرصة.

**السلوك**:
- Reopen يحتاج reason mandatory.
- New deadline.
- الـ previous answers تتمسح أم تفضل (Teacher يختار).
- Audit log entry.

---

<a id="cat-7"></a>

## 7) Concurrency & Conflicts

### 7.1 — 100 Student بيحلوا Quiz بنفس الوقت

**السيناريو**: Class-wide simultaneous quiz.

**السلوك**:
- Database connection pooling.
- Cache للأسئلة (Redis).
- Auto-save batched كل 5 ثواني (مش كل keystroke).
- Backend تحمل 1000 RPS بسهولة.

---

### 7.2 — تعديل صلاحيات بينما الـ User شغّال

**السيناريو**: Center Admin شغّال و الـ Owner شال صلاحياته.

**السلوك**:
- JWT بـ short TTL (30 دقيقة).
- Permissions cache في Redis (TTL = 60 ثانية).
- Refresh على الـ next API call.

---

### 7.3 — Center Owner و Admin بيعدلوا نفس الـ Setting

**السيناريو**: Race condition على edit.

**السلوك**:
- Optimistic locking (`version` field).
- لو conflict، الثاني يشوف "Settings changed by another user. Refresh and try again."

---

<a id="cat-8"></a>

## 8) Data Privacy & Security

### 8.1 — Subdomain takeover

**السيناريو**: السنتر اتقفل، الـ Subdomain متاحة.

**السلوك**:
- Subdomain reserved لـ 12 شهر بعد الإغلاق.
- بعدها متاحة لـ owners جدد.

---

### 8.2 — User تسرّب الـ JWT token

**السيناريو**: Phishing attack.

**السلوك**:
- Short-lived access tokens (15 دقيقة).
- Refresh tokens مع IP fingerprint.
- لو IP تغيّر فجأة، Force re-auth.
- "Sign out everywhere" option للمستخدم.

---

### 8.3 — Bulk PII Export

**السيناريو**: Center Admin بيحاول يصدّر كل بيانات الطلاب.

**السلوك**:
- Export rate-limited (مرة كل أسبوع).
- Audit log entry.
- Watermarked PDF/Excel مع الـ user اللي عمل الـ export.

---

### 8.4 — Database breach

**السيناريو**: Worst case.

**السلوك**:
- Encryption at rest (AES-256).
- Passwords hashed (bcrypt cost 12).
- API keys encrypted in DB.
- Audit log immutable + replicated.
- Incident response plan جاهز.

---

<a id="cat-9"></a>

## 9) Integration Failures

### 9.1 — Paymob down

**السيناريو**: Payment Gateway مش متاح.

**السلوك**:
- Health check + Circuit breaker.
- Fallback: Cash payment + manual recording.
- إشعار للسنتر بالـ issue.

---

### 9.2 — SMS Provider down

**السيناريو**: Twilio outage.

**السلوك**:
- Fallback لـ secondary provider.
- لو الـ OTP فشل، fallback لـ Email OTP.

---

### 9.3 — S3 Storage down

**السيناريو**: Cloudflare R2 outage.

**السلوك**:
- Read-only fallback من CDN cached.
- Uploads queued في BullMQ → retry لما الـ service يرجع.
- إشعار للمستخدمين بالـ issue.

---

### 9.4 — Email delivery failed

**السيناريو**: User changed email و القديم bounced.

**السلوك**:
- Bounce detection + email status update.
- Fallback: SMS notification.
- Email re-verification request.

---

<a id="cat-10"></a>

## 10) Disputes & Abuse

### 10.1 — طالب تظاهر بانه ولي أمر لطالب آخر

**السيناريو**: محاولة الوصول لـ data طالب آخر.

**السلوك**:
- Parent-Student link يحتاج OTP confirmation من الطالب.
- مش ممكن الـ link يتم بدون موافقة.

---

### 10.2 — تقييم مفبرك (Fake review)

**السيناريو**: مدرّس بيشتري تقييمات إيجابية.

**السلوك**:
- Verified reviews only (4+ sessions حقيقية).
- Patterns detection (نفس IP، نفس الكلمات).
- Super Admin يقدر يحذف + warn.

---

### 10.3 — السنتر بيمنع الطلاب من التقييم السلبي

**السيناريو**: قسر معنوي.

**السلوك**:
- Reporting mechanism للطلاب.
- Anonymous reviews option (Phase 2).
- Super Admin investigation.

---

### 10.4 — Multi-accounting لتجنب الدفع

**السيناريو**: طالب يفتح حساب جديد بعد الـ Lockout.

**السلوك**:
- Phone uniqueness على مستوى المنصة.
- Email uniqueness.
- Device fingerprinting (Phase 2).
- لو detected، Super Admin يقدر يعمل ban.

---

### 10.5 — Center Admin أبيوز وظيفته

**السيناريو**: عمل خصومات لنفسه أو حذف فواتير.

**السلوك**:
- Audit log immutable.
- Center Owner يقدر يراجع كل الإجراءات.
- Suspicious activity alerts للـ Owner.

---

### 10.6 — Cyber attack (DDoS)

**السيناريو**: محاولة إسقاط المنصة.

**السلوك**:
- Cloudflare WAF + Rate limiting.
- DDoS protection على مستوى الـ CDN.
- Incident response plan.

---

## ملاحظات تنفيذية

### Test Coverage Required

- ✅ كل سيناريو فيه Unit Test + Integration Test.
- ✅ Chaos engineering في Staging (إيقاف services عمداً).
- ✅ Load testing (1000 concurrent users).
- ✅ Security testing (OWASP Top 10).

### Documentation للـ Support Team

كل edge case محتاج:
1. وصف السيناريو (للمدير).
2. الـ Standard Operating Procedure (للـ Support).
3. الـ Runbook الفني (للـ DevOps).

### Monitoring Alerts

- Refund failures > threshold.
- Payment failures spike.
- Auth failures spike (potential brute force).
- 5xx errors spike.
- Unusual data export volumes.

---

**End of file — EDGE-CASES.md**

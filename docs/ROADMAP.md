# Roadmap — منصة سناتر

> **MVP** متوزّع على **10 Sprints** (مدة الـ Sprint = أسبوعين). إجمالي المدة المتوقعة: **5 أشهر**.  
> بعد MVP: **Phase 2** (3 أشهر) + **Phase 3** (مفتوح للأبد).

---

## Timeline العام

```mermaid
gantt
    title Senters Platform — MVP Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Foundations
    Sprint 1 — Infra & Auth        :a1, 2026-01-01, 14d
    Sprint 2 — Centers & Branches  :a2, after a1, 14d
    Sprint 3 — Subjects & Groups   :a3, after a2, 14d
    section Operations
    Sprint 4 — Schedule & Sessions :b1, after a3, 14d
    Sprint 5 — Attendance & QR     :b2, after b1, 14d
    Sprint 6 — Payments            :b3, after b2, 14d
    section Learning
    Sprint 7 — Content             :c1, after b3, 14d
    Sprint 8 — Question Bank & Quiz:c2, after c1, 14d
    section Discovery
    Sprint 9 — Marketplace & Reviews:d1, after c2, 14d
    Sprint 10 — Reports & Polish   :d2, after d1, 14d
```

---

## Sprint 1 — Foundations & Authentication (Week 1-2)

### الأهداف

- Project skeleton (Frontend + Backend + DB).
- Multi-tenant routing (Subdomain detection).
- Authentication system (Phone OTP + Email + JWT).
- User & Role models.

### Deliverables

- Repo setup + CI/CD pipeline.
- Login/Sign-up screens.
- Database schema + migrations لـ Identity Domain.
- API endpoints: `/auth/signup`, `/auth/login`, `/auth/otp`, `/auth/reset-password`.
- Phone OTP integration (SMS provider).
- Super Admin account seeded.

### Success Criteria

- ✅ مستخدم يقدر يسجّل و يدخل بـ Phone OTP.
- ✅ Super Admin يدخل بـ Email + 2FA.
- ✅ JWT tokens مع Refresh Logic.

---

## Sprint 2 — Centers & Branches (Week 3-4)

### الأهداف

- Center registration + Manual verification flow.
- Branch & Room management.
- Center settings (cancellation, payments).

### Deliverables

- Center sign-up form (with ID + License upload).
- Super Admin dashboard لمراجعة Centers.
- Center setup wizard (branches, rooms, policies).
- Subdomain auto-provisioning.
- Brand customization (logo + colors).

### Success Criteria

- ✅ Center Owner يقدر يسجّل سنتر و يخش setup wizard.
- ✅ Subdomain (`{slug}.senters.com`) شغّال.
- ✅ Super Admin يقدر يقبل/يرفض السنتر.

---

## Sprint 3 — Subjects & Groups (Week 5-6)

### الأهداف

- Subject management.
- Group creation + Pricing models.
- Group enrollment flow (Subject → Teacher → Group).
- Conflict check (room + teacher).

### Deliverables

- Subjects CRUD.
- Groups CRUD مع validation.
- Student-side: browse subjects → teachers → groups → request to join.
- Teacher/Admin-side: approve/reject join requests.
- Capacity check enforcement.

### Success Criteria

- ✅ Teacher يقدر يفتح Group.
- ✅ Student يقدر يطلب Join.
- ✅ Conflict Check بيمنع overlap في الـ Schedule.

---

## Sprint 4 — Schedule & Sessions (Week 7-8)

### الأهداف

- Auto-generation للـ Sessions من الـ Group definition.
- Session Cancel / Reschedule / Substitute.
- Center-wide cancellation.

### Deliverables

- Sessions auto-generated من start إلى end للمجموعة.
- UI Calendar للسنتر و المدرّس و الطالب.
- Cancel session مع reason.
- Reschedule session مع conflict check.
- Substitute teacher assignment.
- إشعارات للأطراف المتأثرة.

### Success Criteria

- ✅ Session timeline ظاهر بشكل صحيح لكل دور.
- ✅ Cancel + Reschedule + Substitute كلهم شغالين.
- ✅ Reminders 1h before + 24h after reschedule.

---

## Sprint 5 — Attendance & QR (Week 9-10)

### الأهداف

- Dynamic QR generation + Token rotation.
- Multi-layer scan validation.
- Manual attendance fallback.
- Absence notifications.

### Deliverables

- Backend: QR Token rotation كل 30 ثانية (WebSocket).
- Frontend Teacher: عرض QR على البروجيكتور.
- Frontend Student: QR Scanner.
- Validation: token + enrollment + subscription + time.
- Manual marking interface.
- 15-minute absence detection + parent notification.
- Attendance log per student/group.

### Success Criteria

- ✅ Student يسكن QR و يبقى Present.
- ✅ Subscription غير مدفوع → scan rejected.
- ✅ Parent بياخد إشعار بعد 15 دقيقة من الغياب.

---

## Sprint 6 — Payments & Invoicing (Week 11-12)

### الأهداف

- Auto-invoice generation.
- Online payment gateway integration (Paymob first).
- Cash payment recording.
- Discounts (Siblings, Coupon, Multi-Subject, Manual).
- Late payment lockout.

### Deliverables

- Invoice generation عند enrollment.
- Paymob integration (Direct Payout).
- Cash payment recording UI لـ Center Admin.
- Discount engine.
- Reminders before due + during grace.
- Auto-lockout بعد grace period.
- Receipt generation (PDF).

### Success Criteria

- ✅ Student يدفع أونلاين والفلوس تروح للسنتر.
- ✅ Cash payment بيتسجل في Receipt.
- ✅ متأخر في الدفع → Content + QR locked.

---

## Sprint 7 — Educational Content (Week 13-14)

### الأهداف

- Content upload (Video / PDF / Image / External Link).
- Watermarking pipeline.
- Content scope (single / multi / public).
- Content viewing UI.

### Deliverables

- File upload service.
- Background watermarking job.
- Self-hosted player + protection (no right-click, no download).
- External link embedding.
- Per-session content page.
- Mark as Watched.
- Watch rate analytics للمدرّس.

### Success Criteria

- ✅ Teacher يرفع فيديو و يبقى محمي بـ Watermark.
- ✅ Student يفتح الفيديو في صفحة الحصة.
- ✅ Subscription expired → Content locked.

---

## Sprint 8 — Question Bank & Quizzes (Week 15-16)

### الأهداف

- Question Bank CRUD.
- Quiz creation with random generation.
- Online quiz taking + Auto-save + Lockdown mode.
- Auto-grading.
- Paper modes (manual grade / photo upload).

### Deliverables

- Question CRUD مع types (MCQ / TF).
- Quiz creation form مع settings.
- Random unique generation per student.
- Quiz taking UI مع Timer + Auto-save.
- Lockdown mode (Full-screen + tab-switch detection).
- Auto-grading engine.
- Paper modes UI.
- Feedback display (Full / Partial / Score Only).

### Success Criteria

- ✅ Teacher بيبني Quiz من الـ Bank.
- ✅ كل طالب بياخد أسئلة مختلفة.
- ✅ Disconnect → الطالب يرجع و يكمل من نفس النقطة.
- ✅ Hard cutoff شغّال.

---

## Sprint 9 — Marketplace & Reviews (Week 17-18)

### الأهداف

- Public marketplace pages.
- Search + Filters (location, subject, price, rating).
- Featured centers (Pro+).
- Review system (verified, multi-dimensional).
- Moderation flow.

### Deliverables

- Marketplace home page (Hybrid layout).
- Center / Teacher profile pages.
- Search engine + filters.
- Composite Score sorting.
- Review submission (4+ sessions verified).
- Multi-dimensional rating UI.
- Moderation dashboard لـ Super Admin.
- Center reply to review.

### Success Criteria

- ✅ Visitor يبحث ويفلتر بدون تسجيل.
- ✅ Verified Student يقدر يقيّم.
- ✅ Reviews تحت 3 نجوم تدخل moderation.

---

## Sprint 10 — Reports, Polish & Launch (Week 19-20)

### الأهداف

- Reporting dashboards (Center / Teacher / Parent / Super Admin).
- Notification preferences.
- Performance optimization.
- Security audit.
- Launch prep.

### Deliverables

- Center financial dashboard.
- Student distribution reports.
- Performance reports.
- Teacher daily dashboard.
- Parent dashboard.
- SaaS metrics for Super Admin.
- Audit log UI.
- Notification preferences UI.
- Performance optimization (DB indexes, caching).
- Security audit (OWASP top 10).
- Production deployment.
- Beta launch with 5 partner centers.

### Success Criteria

- ✅ كل الـ Dashboards شغالة.
- ✅ Performance: P95 page load < 2 seconds.
- ✅ Security audit مفيش High/Critical issues.
- ✅ 5 centers على Production.

---

## Phase 2 — Growth (Months 6-8)

### الميزات

| الميزة | المدة |
|---|---|
| Mobile App (React Native — iOS + Android) | 8 weeks |
| WhatsApp Business API integration | 2 weeks |
| SMS general notifications | 1 week |
| Installment / Payment Plans | 2 weeks |
| Registration Fees | 1 week |
| Make-up Sessions | 2 weeks |
| Excused / Unexcused Absences | 1 week |
| Marketing Reports + SaaS Funnel | 2 weeks |
| Content Bookmarks | 1 week |
| Bulk question import (CSV/Excel) | 1 week |

---

## Phase 3 — Scale (Months 9+)

### الميزات

- Live Streaming integration (لو الطلب موجود).
- AI-powered question recommendations.
- Predictive analytics (طلاب معرضين للتراجع).
- DRM للفيديوهات.
- Internal chat.
- Open-ended question grading (مع AI assistance).
- Multi-language (English + French).
- Mobile-first redesign.
- Advanced API + Public API marketplace.
- Plugin / Extension marketplace للسناتر الـ Enterprise.
- Custom integrations (Zoom, Google Classroom, إلخ).

---

## مؤشرات النجاح (KPIs)

### MVP Launch (End of Sprint 10)

| KPI | الهدف |
|---|---|
| Active Centers | 5 |
| Total Students | 500 |
| Successful Payments | 100 |
| Sessions Recorded | 200 |
| Reviews Posted | 50 |
| Crash Rate | < 0.5% |
| P95 Page Load | < 2s |

### Phase 2 End (Month 8)

| KPI | الهدف |
|---|---|
| Active Centers | 50 |
| Total Students | 10,000 |
| MRR (Monthly Recurring Revenue) | TBD |
| Mobile App Adoption | 60% |
| NPS Score | > 40 |

---

## Risk Register

| الخطر | الاحتمالية | التأثير | التخفيف |
|---|---|---|---|
| تأخير في Paymob integration | Medium | High | تأكيد Sandbox access مبكراً |
| Center Owners مش هيرفعوا License | High | Medium | Onboarding manual + Customer success team |
| QR Watermarking performance | Medium | Medium | Background processing + CDN |
| Multi-tenant DB performance | Low | High | Indexing + Read replicas من Sprint 6 |
| Compliance issues (Direct Payout) | Medium | Critical | استشارة قانونية مبكرة |
| Low marketplace adoption | Medium | Medium | Marketing campaign + Featured centers |

---

**End of file — ROADMAP.md**

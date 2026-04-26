# Permissions Matrix — منصة سناتر

> **Phase 13 — تفصيل** — ماتريس كاملة بالـ Actions × Roles.  
> الرموز: ✅ مسموح افتراضياً | 🔧 مسموح بشرط (Custom permission) | ❌ ممنوع | 👁 Read-only.

---

## الأدوار (Roles)

| الكود | الدور | السياق |
|---|---|---|
| **SA** | Super Admin | المنصة كاملة |
| **CO** | Center Owner | داخل سنتره |
| **CA** | Center Admin | داخل سنتره (بصلاحيات قابلة للتخصيص) |
| **TC** | Teacher | داخل مجموعاته |
| **TA** | Teacher Assistant | داخل مجموعات المدرّس اللي بيساعده |
| **ST** | Student | حسابه ومجموعاته |
| **PR** | Parent | حسابات أبنائه |
| **PV** | Public Visitor | المحتوى العام في Marketplace |

---

## 1) Authentication & Profile

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Sign-up | ❌ | ✅ | (Invite) | (Invite) | (Invite) | ✅ | ✅ | ✅ |
| Login | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Edit Own Profile | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Reset Own Password | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Delete Own Account | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Suspend Other User | ✅ | 🔧 | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| View Other User Profile | ✅ | ✅ | 🔧 | 👁 | 👁 | 👁 (in group) | 👁 (children) | ❌ |

---

## 2) Center Management

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Approve Center Registration | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Edit Center Profile | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Add / Edit Branch | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Add / Edit Room | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Configure Cancel Policies | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Configure Payment Policies | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Connect Payment Gateway | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage SaaS Subscription | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View Center Public Page | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 3) Staff Management

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Invite Center Admin | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Set Admin Permissions | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invite Teacher | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Remove Teacher | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invite Assistant | ❌ | ✅ | 🔧 | ✅ | ❌ | ❌ | ❌ | ❌ |
| Set Assistant Permissions | ❌ | 🔧 | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Remove Assistant | ❌ | ✅ | 🔧 | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## 4) Subjects & Groups

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Create / Edit Subject | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Create Group | ❌ | ✅ | 🔧 | ✅ | ❌ | ❌ | ❌ | ❌ |
| Edit Group Info | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Set Group Pricing | ❌ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |
| Set Group Visibility | ❌ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |
| Approve Join Request | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Move Student Between Groups | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Pause / Close Group | ❌ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |
| Browse Groups (Marketplace) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Request Join Group | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

---

## 5) Schedule & Sessions

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| View Group Schedule | ✅ | ✅ | ✅ | ✅ (own) | ✅ (assist) | ✅ (member) | ✅ (children) | 👁 (public) |
| Cancel Session | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Reschedule Session | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Assign Substitute | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Center-wide Cancellation | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Merge Two Groups | ❌ | ✅ | 🔧 | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## 6) Attendance

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Generate QR | ❌ | ❌ | ❌ | ✅ (own) | ✅ | ❌ | ❌ | ❌ |
| Scan QR | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Mark Attendance Manually | ❌ | 🔧 | 🔧 | ✅ (own) | ✅ | ❌ | ❌ | ❌ |
| Edit Attendance | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| View Own Attendance | — | — | — | — | — | ✅ | ✅ (children) | — |
| View Group Attendance | ✅ | ✅ | 🔧 | ✅ (own) | ✅ (assist) | ❌ | ❌ | ❌ |
| Cumulative Absence Alert | — | ✅ | 🔧 | ✅ (own) | 🔧 | 👁 | 👁 | — |

---

## 7) Payments & Invoicing

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| View Center Financial Reports | ✅ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| View Own Invoices | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (children) | — |
| Pay Online | — | — | — | — | — | ✅ | ✅ (children) | — |
| Record Cash Payment | ❌ | ✅ | 🔧 | 🔧 | 🔧 | ❌ | ❌ | ❌ |
| Apply Manual Discount | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage Coupons | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Issue Refund (Manual) | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Download Receipt | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | — |

---

## 8) Content

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Upload Content | ❌ | ✅ | 🔧 | ✅ (own) | ✅ | ❌ | ❌ | ❌ |
| Set Content Scope | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Edit / Delete Content | ❌ | ✅ | 🔧 | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Watch Self-Hosted Video | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (in scope) | ❌ | ❌ |
| Watch Public Marketing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mark as Watched | — | — | — | — | — | ✅ | ❌ | ❌ |
| View Watch Statistics | ✅ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |

---

## 9) Question Bank & Assessments

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Add Question | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Edit / Delete Question | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Create Quiz / Exam | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Configure Quiz Settings | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Take Quiz | — | — | — | — | — | ✅ | ❌ | ❌ |
| Submit Paper Photo | — | — | — | — | — | ✅ | ❌ | ❌ |
| Enter Manual Grade | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Reopen Attempt | ❌ | ❌ | ❌ | ✅ (own) | ❌ | ❌ | ❌ | ❌ |
| View Quiz Analytics | ✅ | ✅ | 🔧 | ✅ (own) | 🔧 | 👁 (own) | 👁 (children) | ❌ |
| View Own Grades | — | — | — | — | — | ✅ | ✅ (children) | — |
| Export Grades | ❌ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |

---

## 10) Communications

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Send Group Announcement | ❌ | ❌ | ❌ | ✅ (own) | 🔧 | ❌ | ❌ | ❌ |
| Send Center-wide Announcement | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Send Targeted by Grade | ❌ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| View Notifications | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Set Notification Preferences | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |

---

## 11) Marketplace & Reviews

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Browse Marketplace | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Search & Filter | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Write Review (Verified) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (4+ sessions) | ❌ | ❌ |
| Reply to Review | ❌ | ✅ | 🔧 | 🔧 | ❌ | ❌ | ❌ | ❌ |
| Moderate Reviews | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Report Review | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |

---

## 12) Reports & Analytics

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Center Financial Dashboard | ✅ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Student Distribution Reports | ✅ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Performance Reports | ✅ | ✅ | 🔧 | ✅ (own) | ❌ | ❌ | ❌ | ❌ |
| Teacher Daily Dashboard | — | — | — | ✅ (own) | 👁 | ❌ | ❌ | ❌ |
| Parent Dashboard | — | — | — | — | — | — | ✅ (children) | ❌ |
| SaaS Metrics | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## 13) Disputes & Audit

| Action | SA | CO | CA | TC | TA | ST | PR | PV |
|---|---|---|---|---|---|---|---|---|
| Open Refund Dispute | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Open Service Complaint | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Report Misconduct | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Resolve Dispute | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View Audit Log | ✅ | ✅ | 🔧 | ❌ | ❌ | ❌ | ❌ | ❌ |
| Add to Blacklist | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## ملاحظات تنفيذية

1. **Custom Permissions (🔧)**: متطبّقة في الـ Backend عبر JSON `permissions` على كل `CENTER_MEMBER`. الـ UI بيقرأها ويخفي/يظهر الـ Buttons.
2. **Role Scope**: الـ Teacher بيتاكد أنه عنده صلاحية على `group_id` معيّن قبل أي Action (أنه فعلاً مدرّس المجموعة دي).
3. **Backend Enforcement**: كل Action لازم يتشيك على الـ Backend مش بس في الـ UI. الصلاحيات في الـ UI تجميل، الـ Authoritative Check في Middleware.
4. **Audit Log**: كل Action مع 🔧 أو ✅ على Sensitive Data بيدخل `AUDIT_LOG`.
5. **Default Permissions**:
   - **Center Admin Default**: كل شيء ما عدا Staff Management + إدارة SaaS + ضبط السياسات.
   - **Assistant Default**: تسجيل حضور + رفع محتوى + إدخال درجات يدوية.

---

**End of file — PERMISSIONS-MATRIX.md**

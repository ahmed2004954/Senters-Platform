# Senters Platform — منصة سناتر

> A multi-tenant SaaS platform for Egyptian educational centers (Senters), combining a public marketplace, an internal ERP/LMS for each center, and an online companion for students.

## Project Status

🟡 **Discovery & Planning Phase** — Product requirements finalized across 17 phases. Ready to move to MVP development.

---

## What is Senters?

Senters Platform is a **hybrid SaaS solution** designed specifically for the Egyptian educational center (سنتر) market. It serves three audiences with one platform:

1. **Marketplace** — A public-facing discovery platform where students/parents browse centers, teachers, and groups across Egypt.
2. **ERP/LMS** — An internal operations system for each center to manage staff, students, attendance, payments, and content.
3. **Online Companion** — A digital layer for students to access recorded videos, take quizzes, view grades, and track their attendance.

### Key Decisions

- **Web-only** for MVP (no Mobile App in Phase 1)
- **Multi-tenant architecture** with subdomain per center (`elnokba.senters.com`)
- **SaaS revenue model** — Tiered subscriptions for centers (Free / Basic / Pro / Enterprise)
- **Direct payment payout** to centers (platform is not a financial intermediary)
- **In-person classes** with online video supplements (no live streaming in MVP)
- **8 user roles** with granular custom permissions

---

## Repository Structure

```
.
├── README.md                       # This file
├── .gitignore
├── PRD-AR.md                       # Product Requirements — Arabic
├── PRD-EN.md                       # Product Requirements — English
└── docs/
    ├── USER-STORIES.md             # 150+ user stories (Phase 15)
    ├── WORKFLOWS.md                # 8 Mermaid workflow diagrams (Phase 16)
    ├── DATA-MODEL.md               # ERD across 10 domains (Phase 17)
    ├── PERMISSIONS-MATRIX.md       # Full role × action matrix (Phase 13)
    ├── GLOSSARY.md                 # AR/EN terminology
    ├── ROADMAP.md                  # MVP sprint plan
    ├── TECH-STACK.md               # Technology recommendations
    └── EDGE-CASES.md               # Detailed edge case handling (Phase 14)
```

---

## Documentation Map

| Document | Purpose | Audience |
|---|---|---|
| `PRD-AR.md` | Full product specification (Arabic) | Stakeholders, Center Owners, Egyptian-speaking team |
| `PRD-EN.md` | Full product specification (English) | Engineers, Designers, International collaborators |
| `docs/USER-STORIES.md` | All user stories with acceptance criteria | Engineering, QA, Product |
| `docs/WORKFLOWS.md` | Sequence of operations for key scenarios | Engineering, Product |
| `docs/DATA-MODEL.md` | Database entities and relationships | Backend Engineering |
| `docs/PERMISSIONS-MATRIX.md` | Who can do what across roles | Security, Backend |
| `docs/GLOSSARY.md` | Bilingual term mapping | All team |
| `docs/ROADMAP.md` | Sprint-by-sprint MVP plan | Product, Engineering Leadership |
| `docs/TECH-STACK.md` | Technology choices and rationale | Engineering |
| `docs/EDGE-CASES.md` | Account closure, disputes, fraud, etc. | Backend, Product |

---

## High-Level Architecture (Conceptual)

```
┌────────────────────────────────────────────────────────────────┐
│                        SENTERS PLATFORM                         │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │   Marketplace    │  │  Center Portal    │  │  Student/Parent│  │
│  │  (Public Browse) │  │ (subdomain.senters)│  │   Dashboard    │  │
│  └────────┬─────────┘  └─────────┬─────────┘  └────────┬───────┘  │
│           │                       │                      │          │
│           └───────────────────────┼──────────────────────┘          │
│                                   │                                  │
│                   ┌───────────────┴────────────────┐                │
│                   │       Backend API Layer         │                │
│                   │  (Auth, Business Logic, RBAC)   │                │
│                   └───────────────┬────────────────┘                │
│                                   │                                  │
│      ┌────────────┬───────────────┼───────────────┬────────────┐   │
│      │            │               │               │            │   │
│  ┌───▼────┐  ┌────▼────┐  ┌──────▼─────┐  ┌─────▼──────┐  ┌──▼──┐│
│  │PostgreSQL│  │  S3 /   │  │  Payment   │  │ Email/SMS  │  │ CDN ││
│  │  (Data)  │  │ Bunny   │  │  Gateway   │  │   Service  │  │     ││
│  │          │  │(Content)│  │ (Paymob)   │  │            │  │     ││
│  └─────────┘  └─────────┘  └────────────┘  └────────────┘  └─────┘│
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

See `docs/TECH-STACK.md` for detailed technology choices.

---

## User Roles (8)

| # | Role (EN) | الدور (AR) |
|---|---|---|
| 1 | Super Admin | Platform Owner |
| 2 | Center Owner | مالك السنتر |
| 3 | Center Admin / Receptionist | موظف إداري |
| 4 | Teacher | المدرّس |
| 5 | Teacher Assistant | الأسيستانت |
| 6 | Student | الطالب |
| 7 | Parent / Guardian | ولي الأمر (اختياري) |
| 8 | Public Visitor | زائر مش مسجّل |

---

## SaaS Plans

| Plan | Students | Teachers | Branches | Storage | Marketplace | Subdomain |
|---|---|---|---|---|---|---|
| **Free** | 50 | 1 | 1 | 1 GB | ❌ | Generic |
| **Basic** | 200 | 5 | 1 | 10 GB | ✅ | Custom |
| **Pro** | 1,000 | 20 | 3 | 100 GB | ✅ + Featured | Custom + Logo |
| **Enterprise** | Unlimited | Unlimited | Unlimited | Unlimited | ✅ + Top Ranking | Full Branding |

> Pricing TBD during commercial launch planning.

---

## Glossary Quick Reference

| Term (EN) | المصطلح (AR) |
|---|---|
| Center | سنتر |
| Group | مجموعة |
| Session | حصة |
| Enrollment | تسجيل / انضمام |
| Marketplace | السوق العام |
| Subscription | اشتراك |
| Refund | استرداد |
| Credit (Wallet) | رصيد |
| Make-up Session | حصة تعويض |
| Watermark | علامة مائية |
| Lockdown Mode | وضع المنع (في الامتحان) |

See `docs/GLOSSARY.md` for the full glossary.

---

## Next Steps

1. **Sprint 0 — Setup**: Choose tech stack, set up infrastructure, design system.
2. **Sprint 1 — Authentication & Center Setup**: Build core auth, center registration, branch/room management.
3. **Sprint 2 — Subjects, Groups & Enrollment**: Build the enrollment flow.
4. **Sprint 3 — Attendance & Sessions**: QR-based attendance and session management.
5. **Sprint 4 — Payments**: Cash recording + online payment gateway integration.
6. **Sprint 5 — Content**: Video upload with watermarking.
7. **Sprint 6 — Assessments**: Quiz/Exam system with question banks.
8. **Sprint 7 — Marketplace & Reviews**: Public-facing search and reviews.
9. **Sprint 8 — Reports & Polish**: Dashboards and final QA.

See `docs/ROADMAP.md` for detailed sprint breakdown.

---

## License

Proprietary — All rights reserved.

---

## Contact

For product questions or contributions, contact the project owner.

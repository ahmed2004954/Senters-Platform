# Tech Stack Recommendations — منصة سناتر

> توصيات تقنية للـ MVP بناءً على المتطلبات: Multi-tenant SaaS + Marketplace + LMS + Real-time QR + Watermarking.  
> الهدف: **Stack بسيط + قابل للنمو + تكلفة معقولة لـ MVP**.

---

## نظرة عامة على الـ Architecture

```mermaid
flowchart LR
    A[Browser / Mobile Web] --> B[Cloudflare CDN + WAF]
    B --> C[Reverse Proxy: Nginx/Traefik]
    C --> D[Frontend: Next.js]
    C --> E[Backend API: NestJS]
    E --> F[(PostgreSQL Primary)]
    F --> G[(Read Replica)]
    E --> H[(Redis Cache + Queue)]
    E --> I[Object Storage: S3/MinIO]
    E --> J[Background Workers]
    J --> K[FFmpeg Watermarking]
    J --> L[Email/SMS Provider]
    E --> M[WebSocket Server]
    M --> A
```

---

## Frontend

### Framework: **Next.js 14+** (App Router)

**لماذا Next.js؟**
- **SSR + SEO**: حيوي للـ Marketplace (السنتر يظهر في Google).
- **Multi-tenancy via middleware**: subdomain detection سهل.
- **Internationalization built-in**: عربي + إنجليزي + RTL support.
- **API Routes**: لو احتجت endpoints مساعدة.
- **Image Optimization**: مهم للسناتر اللي بترفع كتير.

### الأدوات المساعدة

| الأداة | الاستخدام |
|---|---|
| **TypeScript** | Type safety |
| **TailwindCSS** | Styling سريع + responsive |
| **shadcn/ui** | Components جاهزة |
| **Lucide Icons** | Icon library |
| **TanStack Query** | Server state + caching |
| **Zustand** | Client state بسيط |
| **React Hook Form + Zod** | Forms + validation |
| **next-intl** | i18n عربي/إنجليزي + RTL |
| **Framer Motion** | Animations |
| **Recharts** | Charts للـ Dashboards |

---

## Backend

### Framework: **NestJS** (Node.js + TypeScript)

**لماذا NestJS؟**
- **Modular architecture**: مناسب لـ Multi-domain system (8+ domains).
- **TypeScript native**: نفس الـ types مع الفرونت.
- **Decorators للـ permissions / validation**: nice DX.
- **Built-in support**: لـ WebSockets, GraphQL, REST, Microservices.
- **Mature ecosystem**: Auth, ORM, Queue.

### البديل: **Django (Python)** أو **Laravel (PHP)** — لو الفريق متعوّد عليهم.

### الأدوات المساعدة

| الأداة | الاستخدام |
|---|---|
| **Prisma** أو **TypeORM** | ORM للـ PostgreSQL |
| **Passport.js + JWT** | Auth |
| **class-validator** | DTO validation |
| **BullMQ** | Background jobs (مع Redis) |
| **Socket.IO** | WebSockets للـ QR rotation + notifications |
| **Pino** | Logging |
| **Helmet + Rate Limiter** | Security |
| **Stripe / Paymob SDK** | Payments |
| **Nodemailer / Postmark** | Emails |
| **Twilio / Vonage** | SMS for OTP |

---

## Database

### Primary: **PostgreSQL 15+**

**لماذا PostgreSQL؟**
- **JSON support قوي**: للـ permissions الـ Custom + Settings.
- **Full-text search**: للـ Marketplace search.
- **Row-Level Security (RLS)**: لعزل بيانات السناتر (multi-tenant).
- **Reliability + Mature**: في production لمدة عقود.

### الـ Setup

```
- Primary instance (writes + critical reads)
- Read replica (للـ reports + dashboards)
- Daily backups + Point-in-Time Recovery
- Indexing strategy (راجع DATA-MODEL.md للـ recommended indexes)
```

### Cache: **Redis 7+**

| الاستخدام |
|---|
| Session storage |
| Permissions cache |
| QR token storage (TTL = 30 sec) |
| Rate limiting counters |
| Background queue (BullMQ) |
| Pub/Sub للـ WebSocket events |

### Search: **PostgreSQL Full-Text** للـ MVP، **Meilisearch** أو **Elasticsearch** في Phase 2 لو الـ catalog كبر.

---

## File Storage

### **S3-Compatible Object Storage**

- **AWS S3** (لو الميزانية تسمح).
- **MinIO** (Self-hosted، مناسب للـ MVP).
- **Cloudflare R2** (بديل مغرٍ - مفيش Egress fees).

### Structure

```
senters-storage/
├── centers/
│   └── {center_id}/
│       ├── logos/
│       ├── content/
│       │   ├── videos/
│       │   ├── pdfs/
│       │   └── images/
│       └── receipts/
├── users/
│   └── {user_id}/
│       └── profile/
└── system/
    └── temp/
```

### CDN: **Cloudflare** أو **AWS CloudFront**

- مهم للـ Marketplace (الفيديوهات Public Marketing).
- ضروري للـ Watermarked videos (تخزين النسخة المُعَدَّلَة).

---

## Video Processing

### Watermarking Pipeline

```mermaid
flowchart LR
    A[Teacher Uploads Raw Video] --> B[Upload to S3]
    B --> C[Trigger Background Job]
    C --> D[FFmpeg: Add Dynamic Watermark Per Student]
    D --> E[Output: HLS Adaptive Streaming]
    E --> F[Store in CDN]
    F --> G[Notify Teacher: Ready]
    
    H[Student Watches] --> I[Backend: Generate Signed URL]
    I --> J[CDN: Stream HLS Chunks]
```

### الأدوات

| الأداة | الاستخدام |
|---|---|
| **FFmpeg** | Watermarking + transcoding |
| **HLS / DASH** | Adaptive streaming |
| **Mux / Cloudflare Stream** | بديل managed (لو ميزانية تسمح) |

> ملاحظة: Watermarking لكل طالب على فيديو طويل = expensive. الحل البديل: **Watermark على JS overlay فوق الفيديو** بدل الـ Backend processing — أسرع و أرخص (لكن أقل أماناً نظرياً).

---

## Authentication & Security

### الأدوات

| الأداة | الاستخدام |
|---|---|
| **JWT (Access + Refresh)** | Token-based auth |
| **bcrypt / Argon2** | Password hashing |
| **TOTP (Google Authenticator)** | 2FA للـ Super Admin |
| **Helmet** | HTTP headers security |
| **express-rate-limit** | Rate limiting |
| **CORS** | Cross-origin |
| **CSP** | Content Security Policy |

### OWASP Top 10 Mitigation

- ✅ SQL Injection: Prisma/ORM only.
- ✅ XSS: React's auto-escaping + CSP.
- ✅ CSRF: SameSite cookies + CSRF tokens.
- ✅ Sensitive Data: Encryption at rest + TLS 1.3.
- ✅ Auth: bcrypt + JWT + 2FA.

---

## Real-Time

### **Socket.IO**

- QR token rotation (every 30s broadcast).
- Real-time notifications.
- Live attendance count.
- Active sessions tracking.

### البديل: **Server-Sent Events (SSE)** للـ one-way messages (notifications) — أبسط.

---

## Payments

### Egyptian Gateways

| Gateway | الموقع | المميزات |
|---|---|---|
| **Paymob** | egypt.paymob.com | الأكثر استخداماً، Visa/Mastercard/Wallets |
| **Fawry** | fawry.com | Cash payments via Fawry network + online |
| **Instapay** | banque.misr.com | Real-time bank transfers |
| **Vodafone Cash / Etisalat Cash** | عبر Paymob | E-wallets |

### الـ Architecture

- **Direct Payout** model: السنتر بيربط حسابه مباشرة، فلوس الطلاب تروح للسنتر مباشرة.
- المنصة تاخد عمولة SaaS بس (شهري/سنوي).
- **Webhooks**: لتأكيد الدفع.
- **Idempotency keys**: لمنع double-charge.

---

## Notifications

### Email: **Postmark** أو **SendGrid**

- Transactional emails.
- Templates مع DKIM + SPF.

### SMS (للـ OTP في الـ MVP): **Twilio** أو **Vonage** أو **مزود محلي مصري** (أرخص للـ Egyptian numbers).

### Push (Phase 2): **Firebase Cloud Messaging** (FCM).

### WhatsApp (Phase 2): **WhatsApp Business API via Meta** أو **Twilio**.

---

## Background Jobs

### **BullMQ** (Redis-based)

#### الـ Jobs المتوقعة

| الـ Job | الـ Frequency |
|---|---|
| Watermark video | On upload |
| Generate sessions for new groups | On group creation |
| Send pre-session reminders (1h before) | Every 5 min |
| Send absence notifications (15 min after) | Every minute |
| Send late payment reminders | Daily |
| Auto-lockout expired subscriptions | Hourly |
| Generate financial reports | Daily/weekly |
| Cleanup expired QR tokens | Every 5 min |

---

## Infrastructure

### Hosting

| Component | Provider |
|---|---|
| **Frontend (Next.js)** | Vercel أو Netlify (للـ MVP) ثم AWS ECS لاحقاً |
| **Backend (NestJS)** | DigitalOcean App Platform أو Railway للـ MVP |
| **Database** | DigitalOcean Managed Postgres أو Supabase |
| **Cache (Redis)** | Upstash أو DigitalOcean Managed Redis |
| **Object Storage** | Cloudflare R2 أو AWS S3 |
| **CDN** | Cloudflare |
| **Monitoring** | Sentry (errors) + Better Stack (uptime) |
| **Logs** | Logtail أو Loki + Grafana |
| **Analytics** | PostHog (Self-hosted) أو Mixpanel |

### CI/CD: **GitHub Actions**

- Lint + Type check.
- Unit tests + Integration tests.
- Build + Deploy on merge to `main`.
- Staging environment عبر Pull Requests.

### الـ Environment

```
- Development (local Docker Compose)
- Staging (auto-deploy من develop branch)
- Production (manual deploy من main)
```

---

## Testing

### Unit + Integration

| الأداة | الاستخدام |
|---|---|
| **Jest** | Unit tests |
| **Supertest** | API integration tests |
| **Vitest** | Frontend unit tests (سريع) |
| **Playwright** | E2E tests |

### Coverage Target: **70%+ للـ Critical paths** (Auth, Payments, Attendance).

---

## DevOps & Observability

### Monitoring Stack

| الأداة | الاستخدام |
|---|---|
| **Sentry** | Error tracking |
| **OpenTelemetry** | Distributed tracing |
| **Prometheus + Grafana** | Metrics |
| **Loki** | Log aggregation |
| **Better Stack / UptimeRobot** | Uptime monitoring |

### Alerts

- 5xx errors spike → PagerDuty.
- Database connections > 80% → Slack.
- Payment failures > threshold → Email.
- Disk usage > 85% → Slack.

---

## Cost Estimation (MVP — أول 6 أشهر)

| البند | التكلفة الشهرية المقدّرة (USD) |
|---|---|
| Vercel Pro (Frontend) | $20-50 |
| DigitalOcean Backend (App Platform) | $40-80 |
| DigitalOcean Postgres (Managed) | $30-60 |
| Upstash Redis | $10-30 |
| Cloudflare R2 (Storage) | $5-30 |
| Cloudflare CDN | $0-20 |
| Sentry (Errors) | $0-26 |
| Postmark (Emails) | $15-50 |
| Twilio SMS | $20-100 |
| Domain + SSL | $2-5 |
| **Total Estimate** | **$140-450/month** |

> الأرقام تقريبية وممكن تتراوح بناءً على الاستخدام.

---

## Final Recommendation

### الـ Recommended Stack للـ MVP

```yaml
Frontend:
  - Next.js 14 (App Router)
  - TypeScript + TailwindCSS + shadcn/ui
  - TanStack Query + Zustand
  - next-intl (i18n)

Backend:
  - NestJS (TypeScript)
  - Prisma ORM
  - Socket.IO
  - BullMQ (jobs)

Database:
  - PostgreSQL 15
  - Redis 7

Storage:
  - Cloudflare R2 (للـ MVP)
  - AWS S3 (لاحقاً لو احتجنا)

Hosting:
  - Vercel (Frontend)
  - DigitalOcean (Backend + DB)
  - Cloudflare (CDN + DNS + WAF)

Monitoring:
  - Sentry + Better Stack + PostHog
```

### مزايا الـ Stack دي

1. **Rapid Development**: Next.js + NestJS كلاهما TypeScript = velocity عالي.
2. **Cost-effective**: Free tiers + Usage-based pricing مناسبة للـ MVP.
3. **Scale-ready**: PostgreSQL + Redis + S3 architecture بتسكيل لـ Million+ users.
4. **Egyptian-friendly**: Cloudflare في القاهرة (low latency) + Paymob جاهز.
5. **Multi-tenant native**: Subdomain routing + RLS + Tenant context middleware.

---

**End of file — TECH-STACK.md**

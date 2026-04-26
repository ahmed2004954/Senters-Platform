# Product Requirements Document — Senters Platform

> **Version**: 1.0  
> **Date**: 2026  
> **Status**: Discovery & Planning Phase Complete  
> **Language**: English (Arabic version available in `PRD-AR.md`)

---

## Table of Contents

1. [Phase 1 — Vision & Scope](#phase-1)
2. [Phase 2 — Roles](#phase-2)
3. [Phase 3 — Authentication & Accounts](#phase-3)
4. [Phase 4 — Centers & Branches](#phase-4)
5. [Phase 5 — Subjects, Groups & Enrollment](#phase-5)
6. [Phase 6 — Attendance & Cancellation](#phase-6)
7. [Phase 7 — Payments](#phase-7)
8. [Phase 8 — Educational Content](#phase-8)
9. [Phase 9 — Assessments (Quiz/Exam)](#phase-9)
10. [Phase 10 — Communication & Notifications](#phase-10)
11. [Phase 11 — Marketplace & Reviews](#phase-11)
12. [Phase 12 — Reporting & Analytics](#phase-12)
13. [Phase 13 — Permissions](#phase-13)
14. [Phase 14 — Edge Cases](#phase-14)
15. [Proposed SaaS Plans](#saas-plans)

---

## Introduction

**Senters Platform** is a Multi-Tenant SaaS platform specialized in serving Egypt's educational centers ("Senters") market. It combines three functions in a single product:

1. **Public Marketplace** — visitors discover centers, teachers, and groups.
2. **Internal ERP/LMS** — each center manages its operations (staff, students, attendance, payments, content).
3. **Online Companion** — students access lesson recordings, take quizzes, and review their grades.

### Primary Goals

- **For the Center**: reduce manual work, increase transparency, track performance.
- **For the Teacher**: a unified interface for managing groups, content, and question banks.
- **For the Student**: easy access to content, exams, and grades.
- **For the Parent**: real-time visibility into the child's attendance and performance.
- **For the Platform Owner**: a scalable SaaS revenue model based on center subscriptions.

---

<a id="phase-1"></a>

## 🏛️ Phase 1 — Vision & Scope

| Item | Decision |
|---|---|
| **Platform Type** | Hybrid: Public Marketplace + Internal ERP/LMS + Online Companion |
| **Geographic Scope** | All Egypt with filters by Governorate / Region / District |
| **Educational Stages** | Primary + Preparatory + Secondary |
| **Curriculum** | Open — each center defines its own + a backend Tagging System |
| **Lesson Format** | In-person at the center + supplementary video recordings (no live streaming in MVP) |
| **Supported Platforms** | Responsive Web only (no native mobile app in MVP) |
| **Business Model** | SaaS — center subscription (Tiered Plans) |
| **Architecture** | Multi-tenant: shared marketplace + a subdomain per center, e.g. `elnokba.senters.com` |

### Rationale

- **Hybrid** rather than Marketplace-only or ERP-only: centers need internal operational tools, while students need discovery.
- **Web-only in MVP**: faster launch, lower cost. Mobile apps come in Phase 2.
- **No live streaming**: high technical complexity + strong product focus on truly in-person classes.
- **SaaS Multi-tenant**: scalable, isolated per-center data, branded subdomain per center.

---

<a id="phase-2"></a>

## 👥 Phase 2 — Roles

8 roles supported in the system:

| # | Role | Description |
|---|---|---|
| 1 | **Super Admin** | Manages the entire platform: subscriptions, approvals, disputes |
| 2 | **Center Owner** | Pays the SaaS subscription, holds full permissions inside their center |
| 3 | **Center Admin / Receptionist** | Handles daily operations with customizable permissions |
| 4 | **Teacher** | Delivers classes, uploads content, approves student enrollments |
| 5 | **Teacher Assistant** | Assists the teacher with customizable permissions |
| 6 | **Student** | Signs up, picks a center, enrolls in groups, attends, accesses content |
| 7 | **Parent / Guardian** | Optional account, follows attendance and performance |
| 8 | **Public Visitor** | Unregistered visitor browsing the marketplace (Public Browsing) |

---

<a id="phase-3"></a>

## 🔐 Phase 3 — Authentication & Accounts

### Core Relationships

| Relationship | Type | Note |
|---|---|---|
| **Teacher ↔ Center** | Many-to-Many | A teacher can belong to multiple centers using the same account |
| **Student ↔ Center** | Many-to-Many | A student can belong to multiple centers with one account |
| **Parent ↔ Student** | One Parent → Multiple Students | Optional account, links to children's accounts |

### Account Creation Mechanisms

| Role | Creation | Authentication | Verification |
|---|---|---|---|
| Super Admin | Manual by platform team | Email + Password + 2FA | — |
| Center Owner | Self sign-up + manual verification | Phone + OTP + Password | OTP + national ID + center license, reviewed manually |
| Center Admin | Invitation by owner via SMS link | Phone OTP | Phone OTP |
| Teacher | Invitation from a center | Phone OTP | Phone OTP + CV/ID |
| Teacher Assistant | Invitation from teacher / center | Phone OTP | Phone OTP |
| Parent | Self sign-up + link to student account | Phone OTP | Phone OTP |
| Student | Self sign-up from the marketplace | Phone OTP | Phone OTP |

### Student Sign-up Required Fields

- 4-part name: **First + Second + Third + Fourth/Last**
- Student mobile
- Father mobile
- Mother mobile
- Guardian's profession
- School name
- Governorate
- Gender (Male / Female)
- Grade
- Section/track (if the grade has tracks)
- Email
- Password
- Profile picture

### Important Rules

- **One mobile number = one account** (uniqueness)
- **One email = one account** (uniqueness)
- If a teacher already exists on the platform under another center, the inviting center sends a **Join Request** instead of creating a duplicate account.

---

<a id="phase-4"></a>

## 🏢 Phase 4 — Centers & Branches

| Item | Decision |
|---|---|
| **Default branches per center** | One branch |
| **Multi-branch** | Feature available on Pro and Enterprise plans |
| **Subdomain** | Per center, not per branch |

### Branch Details

Each branch stores:
- Branch name
- Full address
- Governorate + region/district
- Latitude/Longitude (for map display)
- "Is main branch?" flag
- List of rooms in the branch

### Rooms

Each room stores:
- Room name (Room 1, Meeting Room…)
- Capacity (number of seats)
- Used by the system in **Conflict Check** when scheduling groups.

---

<a id="phase-5"></a>

## 📚 Phase 5 — Subjects, Groups & Enrollment

### Subjects

- Each center defines its own subjects freely (no platform-imposed list).
- The backend uses a **Tagging System** to enable Cross-Center search.
- Example: "Math for Grade 12" in Center A can be matched to the same subject in Center B via tags.

### Marketplace Discovery

- **Fully public (Public Browsing)** — any visitor can browse, filter, and view full details before signing up.

### Center Join Flow

```
Visitor opens Marketplace
  ↓
Selects a center
  ↓
Clicks "Request to Join"
  ↓
Fills out the sign-up form (if not logged in)
  ↓
Submit → Status: Pending Review
  ↓
Center Admin reviews (identity + grade)
  ↓
Approve / Reject
  ↓
If Approved: the student becomes a member of the center and can access the center dashboard
```

### Group Selection Flow (Subject First)

```
Student inside a center
  ↓
Picks a subject
  ↓
Sees the list of teachers available for that subject
  ↓
Picks a teacher
  ↓
Sees the teacher's groups
  ↓
Requests to join a group
  ↓
Capacity check + teacher / assistant approval
  ↓
Approve → Enrolled
```

### Group Definition

**Group = Subject + Teacher + Grade + Schedule + Capacity + Pricing + Period**

| Field | Description |
|---|---|
| Subject | The subject taught |
| Teacher | The teacher |
| Grade | Educational grade |
| Schedule | Fixed weekly schedule (day + time + duration) |
| Capacity | Maximum number of students |
| Pricing | Price per session / month / term |
| Period | Start and end dates (e.g., September → June) |
| Room | Room within the branch |
| Visibility | Public (shown in Marketplace) or Private (Hidden) |
| Status | Active / Paused / Closed |

### Pricing Models

The center / teacher chooses per group:

| Model | Description | Common Usage |
|---|---|---|
| **Per Session** | Price per session | Drop-in students |
| **Per Month** | Fixed monthly fee | Most common in Egypt |
| **Per Term** | Price for a whole term | Discount for long-term commitment |

---

<a id="phase-6"></a>

## 📅 Phase 6 — Attendance & Cancellation

### Attendance Recording

- **Dynamic QR Code** for each session:
  - The teacher displays the QR on the projector.
  - It rotates roughly every 30 seconds (Token Rotation) to prevent leaks.
  - The student scans it through the platform on their phone.
- **Manual fallback**: the teacher / assistant can mark attendance manually if there's a technical issue.

### Multi-Layer Verification on QR Scan

The system verifies that:
1. The QR token is valid (not expired).
2. The student is actually enrolled in the group.
3. The student's current subscription is active (paid).
4. The session is happening now (not past or future).

If any check fails, the scan is rejected with a clear message.

### Absence

- **Immediate notification to the parent** X minutes after the session starts (e.g., 15 min).
- **Logged in the absence record** + reflected in reports.
- **Alert on cumulative absences** (e.g., after 5 absences) to teacher and parent.

❌ No **Make-up Sessions** in MVP.  
❌ No **Excused / Unexcused** distinction in MVP.

### Cancellation & Rescheduling

| Item | Decision |
|---|---|
| **Who can cancel** | Teacher + Center management (both) |
| **Cancellation types** | Cancel + Reschedule + Substitute Teacher |
| **Who picks the substitute** | Center management |
| **Min notice required** | Configurable per center (e.g., 1, 6, 12, 24 hours) |
| **Effect on money for cancellations** | Configurable: 3 policies (Wallet credit / Mandatory make-up / No effect) |
| **Reschedule constraints** | New time must fall within one week + Conflict Check (teacher + room) + Warning to students |
| **Teacher tardiness** | Recorded in the center's reports |
| **Center-wide cancellation** | Available (holidays / emergencies) — cancels all sessions of a day at once |
| **Group-wide cancellation** | Available (Group Disbanded) — students receive credit for the remaining period |
| **Merging two groups into one session** | Available |

### Cancellation Notifications

Sent to all affected parties:
- Student + Parent
- Center management
- Assistant

Through available channels (In-App + Email in MVP).

### Reminder Before the New Time

If a session is rescheduled, the system sends a reminder 24 hours before the new slot so the student doesn't miss it.

---

<a id="phase-7"></a>

## 💰 Phase 7 — Payments

| Item | Decision |
|---|---|
| **Payment methods** | Cash at the center + Online (both supported) |
| **Online money flow** | Direct Payout to the center (the platform is not a financial intermediary) |
| **Supported gateways** | Center connects its own Paymob / Fawry / Instapay / Visa account |
| **Standard refunds** | None (once paid to the center, the money is theirs) |
| **Refund on center closure** | Mandatory for the unconsumed period (see Phase 14) |

### Late Payment Flow

1. **Reminder before the due date** — sent to student and parent.
2. **After due date + grace period (defined by the center)**:
   - **Digital content is locked** (no access to videos and files).
   - **Center QR access is blocked** (student can't scan in).
3. Restrictions are lifted automatically once payment is made.

### Discounts

✅ Supported in MVP:
- **Siblings discount**
- **Coupon code**
- **Multi-Subject discount**
- **Manual discount** (Center Admin applies it to a specific invoice)

### Receipts

- Automatic receipt on the platform (downloadable PDF).
- WhatsApp / SMS delivery to the parent **in Phase 2** (In-App + Email in MVP).

### Not in MVP

❌ **Installments** — Phase 2.  
❌ **Registration Fees** — Phase 2.

---

<a id="phase-8"></a>

## 🎬 Phase 8 — Educational Content

### Supported Content Types

1. **Videos** — recorded sessions or supplementary explanations
2. **PDFs and files** — handouts, exam papers, slides
3. **Images** — board snapshots, infographics
4. **External links** — YouTube, Drive, Vimeo

### Who Can Upload?

- Teacher
- Teacher assistant
- Center management (general content such as instructions and announcements)

Every upload is recorded in an **Audit Trail** (who and when).

### Organization

- **Per Session** — each session has a complete page containing the video + handouts + homework + related images.
- The student browses **session by session** instead of a chronological timeline.

### Content Scope

The teacher chooses a scope per content item:
- **One specific group** only
- **Multiple groups** (e.g., all groups for grade 12)
- **Public Marketing** (visible in the Marketplace to visitors before signing up)

### Content Protection

- **Dynamic Watermark**: the student's name + ID is overlaid at random positions on the video and moves around.
- **Direct download blocked**: videos cannot play outside the platform; right-click is disabled.

❌ No **DRM** in MVP (high cost).  
❌ No **view count limits**.

### Storage (Hybrid)

- **Self-hosted on the platform** (protected with watermarking) — for sensitive videos.
- **External link** (YouTube / Drive) — for centers that prefer to save costs.

The teacher chooses per video.

### Content Access Duration

**Subscription-Based**: the student can access content **as long as the subscription is paid**. If they stop paying, the content is locked automatically (even for previously paid periods).

### Content Interaction

✅ In MVP:
- **Watched / Mark as Done** — the student marks a video as watched, and the teacher sees the watch rate.

❌ Not in MVP:
- Comments / Q&A
- Content rating
- Bookmarks

---

<a id="phase-9"></a>

## 📝 Phase 9 — Assessments (Quiz/Exam)

### Supported Types

- **Quiz** — short test (10–20 minutes)
- **Exam** — formal exam (longer time, higher weight)

❌ No separate Homework feature (use a Quiz if needed).  
❌ No Project / Research.

### Delivery Modes (Hybrid)

The center / teacher chooses per assessment:

1. **Fully online** — questions on the platform, auto-graded for MCQ/TF.
2. **Paper + manual grade entry** — paper at the center, teacher inputs the grade.
3. **Paper + photo upload** — student solves on paper, photographs it, uploads it, the teacher grades on the image.

### Question Types (Online)

- **MCQ** (Multiple Choice)
- **True/False**

All **Auto-Graded**.  
❌ No essay (open-ended) questions.  
❌ No Fill-in-the-Blank in MVP.

### Question Bank

Each teacher builds a private question bank. Each question stores:

| Field | Description |
|---|---|
| `question_text` | The question text |
| `question_type` | MCQ / True-False |
| `choices` + `correct_answer` | Options and the correct answer |
| `subject_id` | Subject |
| `lesson_id / chapter_id` | Lesson / Unit |
| `difficulty` | Easy / Medium / Hard |
| `tags` | Additional tags |
| `points` | Points |
| `time_estimate` | Estimated time to solve |

### Random Generation

- The bank holds N questions (e.g., 200).
- When creating a quiz, the teacher specifies:
  - Number of questions required (e.g., 20).
  - Lessons / units to draw from.
  - Difficulty.
- **The system generates a unique quiz per student** = 20 random questions out of 200.

### Auto-Save

- Whenever the student answers or changes an answer, the system saves automatically.
- If the internet drops / browser closes / phone dies:
  - The student logs back in and finds previous answers preserved.
  - **The timer continues from where it stopped** (not restarted).

### Anti-Cheating

- **Mandatory timer**: when time runs out, the attempt is auto-submitted.
- **Random ordering**: questions and choices are reordered per student.
- **Lockdown Mode**: the browser enters full-screen, and switching tabs or leaving the window is recorded as a warning or terminates the attempt.

### Grading System

- **Raw score over total** (e.g., 18/20).
- The backend computes percentages for analytics, but only X/Y is shown to the student.

### Feedback After Submission

The teacher chooses per assessment:
- **Full Feedback**: score + every wrong question + correct answer.
- **Partial**: score + the wrong questions only (without revealing the answer).
- **Score Only**: score only.

Plus the **release timing**:
- Immediately
- After the deadline
- After all students have submitted

### Late Submission

**Hard Cutoff** — if the deadline passes without a submission, the score = 0.  
The teacher must reopen manually to give a second chance.

### Notifications

The student + parent receive a grade notification (In-App + Email in MVP).

---

<a id="phase-10"></a>

## 💬 Phase 10 — Communication & Notifications

### Supported Channels

| Channel | MVP | Phase 2 |
|---|---|---|
| **In-App Notifications** | ✅ | — |
| **Email** | ✅ | — |
| **SMS (OTP only)** | ✅ | — |
| **SMS (general)** | ❌ | ✅ |
| **WhatsApp Business API** | ❌ | ✅ |

### Internal Chat

❌ **No internal chat** in MVP.

Reason: people use WhatsApp outside the platform. The platform focuses on data and notifications.

### Announcements

All announcement types are supported:

| Type | Sender | Audience |
|---|---|---|
| **Single group announcement** | Teacher | Group students |
| **All teacher's groups** | Teacher | All of their students |
| **Center-wide announcement** | Center management | All students |
| **Targeted by grade** | Center management | Students of that grade only |

### Notification Trigger Events

**Enrollment & membership**:
- Join request approved/rejected
- Joined a new group
- Removed from a group

**Payments & invoices**:
- Payment confirmation
- Reminder for an upcoming invoice
- Late-payment warning
- Account suspended
- Receipt after payment

**Sessions**:
- Reminder one hour before the session
- Cancellation / reschedule
- Room change
- Make-up session added
- New recording uploaded

**Assessments & attendance**:
- New Quiz/Exam available
- Deadline reminder
- Grade released
- Absence recorded
- Absence accumulation alert

### User Preferences

Simple toggle: **"All notifications"** or **"Critical only"** (payment / absence / class cancellation).

---

<a id="phase-11"></a>

## ⭐ Phase 11 — Marketplace & Reviews

### Marketplace Home

**Hybrid Layout**:
- Large search box at the top
- **Featured Centers** (Pro+ shown here)
- **Featured Teachers**
- **Popular Subjects**
- Browse links by governorate / grade

### Supported Filters

- **Geo location** (governorate + region/district + radius if GPS enabled)
- **Grade + subject**
- **Price range**
- **Rating** (e.g., 4+ stars)
- **Time of day** (Morning / Evening)
- **Free Slots** (groups still accepting students)

### Default Sorting (Composite Score)

The system sorts results based on a composite score:

```
Score = (Rating × W1) + (Proximity × W2) + (Activity × W3) + (Paid Plan × W4)
```

- Higher-rated centers rise to the top.
- Geographically closer centers rise.
- Centers actively uploading content / opening groups rise.
- Centers on Pro/Enterprise receive a ranking boost.

### Reviews & Ratings

#### Who Can Review?

**Verified Reviews only**: students who have actually attended at least 4 sessions in the center / group.

#### What's Rated?

- **The center** overall (place, service, organization)
- **The teacher** specifically (explanation, patience, dedication)

❌ No group-level rating (too granular).

#### Multi-Dimensional Rating

Each review asks the student for:
- **Overall Rating** (1–5)
- **Teaching Quality**
- **Facility / Location**
- **Value for Money**
- **Communication**

#### Moderation

- Reviews under 3 stars enter **Pending Moderation**.
- Super Admin reviews them before publishing (to prevent abuse).

#### Public Center Reply

- The center can publicly reply to any review (clarification or apology).
- The reply appears alongside the review on the page.

---

<a id="phase-12"></a>

## 📊 Phase 12 — Reporting & Analytics

### Center Reports (Owner / Admin)

| Category | Content |
|---|---|
| **Financial** | Revenue by month/week, due invoices, students with debt, revenue split per teacher |
| **Students** | Total count, distribution per grade/teacher/group, new joiners, churn |
| **Performance** | Capacity utilization, attendance rate, student grades per teacher, cancelled sessions per teacher |

❌ Marketing/marketplace metrics in Phase 2.

### Teacher Reports (Teacher Dashboard)

- **Today / week's sessions** + student count
- **Student performance** (grade averages + attendance rate + alerts on declining students)
- **Quiz analytics** (avg. scores, hardest question, easiest question, histogram)

### Student & Parent Reports

- **Today / week's sessions + reminders** (pending quizzes, invoices, new content)
- **Grade book** (with trend chart)
- **Attendance log**
- **Payment history** (with downloadable receipts)

### Super Admin Reports

Standard SaaS metrics:
- Total SaaS revenue
- Active vs. suspended centers
- Churn rate
- Top centers by activity
- Conversion funnel

---

<a id="phase-13"></a>

## 🔐 Phase 13 — Permissions

### Center Admin Permissions

**Custom Per User**: the Center Owner has a checkboxes UI to set each staff member's permissions individually.

**Default**: everything **except** staff management + SaaS subscription management + policy settings.

### Teacher Assistant Permissions

**Custom Per Assistant**: the teacher selects each assistant's permissions individually.

**Default**: attendance recording + content upload + manual grade entry.

### Audit Log

Every sensitive action is recorded in an **Audit Log**:
- Who performed it
- When
- On which entity
- IP address
- Before/After state

### Full Permissions Matrix

See `docs/PERMISSIONS-MATRIX.md` for the complete matrix of Actions × Roles.

---

<a id="phase-14"></a>

## ⚠️ Phase 14 — Edge Cases

### Teacher Leaves a Center

- **Content and groups stay with the center**.
- The teacher's name remains as **attribution** on the old content (for transparency).
- Groups are transferred to a substitute teacher if the center decides to continue them.

### Center Closure

- **Mandatory refund for the unused period** (the unconsumed portion).
- If the center refuses, students open a **Dispute** and the Super Admin investigates.
- If the refusal persists, the Owner is added to a **Blacklist** (cannot open another center).

### SaaS Subscription Expires Without Renewal

- **Automatic downgrade to Free Tier** (50 students, PDFs only, 1 GB, no public Marketplace presence).
- The center can keep operating with limited capabilities until they pay again.

### Account Deletion

- **Permanent anonymization**: PII is removed (name, mobile, email become "Deleted User").
- Records (grades, attendance, payments) remain with the center for statistical purposes.
- GDPR-compliant (Right to be Forgotten).

### Disputes

3 supported types:

1. **Refund dispute** — student claims the center refused a justified refund.
2. **Service quality dispute** — complaint about a teacher or center (excessive absences, neglect of responsibility).
3. **Misconduct report** — harassment, verbal abuse, cheating.

All routed to the **Super Admin Dashboard** for review.

❌ Grade disputes are resolved **inside the center only** (Student → Teacher → Center Admin).

### Anti-Fraud

- **Phone uniqueness**: one mobile = one account.
- **Email uniqueness**: one email = one account.
- **Center Owner verification**: ID + center license reviewed manually.
- **Teacher verification**: ID + CV at onboarding.

❌ Rate limiting (Phase 2).

---

<a id="saas-plans"></a>

## 🎯 Proposed SaaS Plans

| Item | Free | Basic | Pro | Enterprise |
|---|---|---|---|---|
| **Max students** | 50 | 200 | 1,000 | Unlimited |
| **Max teachers** | 1 | 5 | 20 | Unlimited |
| **Max branches** | 1 | 1 | 3 | Unlimited |
| **Storage** | 1 GB | 10 GB | 100 GB | Unlimited |
| **Video uploads** | ❌ (PDFs only) | ✅ | ✅ | ✅ |
| **Marketplace listing** | ❌ | ✅ | ✅ + Featured | ✅ + Top Ranking |
| **Subdomain** | Generic | Custom | Custom + Logo | Full Branding |
| **"Powered by Senters" watermark** | ✅ | ❌ | ❌ | ❌ |
| **Reply to reviews** | ❌ | ✅ | ✅ | ✅ |
| **Advanced reporting** | ❌ | Limited | Full | Full + Export |
| **API access** | ❌ | ❌ | ❌ | ✅ |
| **Custom integrations** | ❌ | ❌ | ❌ | ✅ |

> Final pricing to be defined later based on market research.

---

## Implementation Notes

### Related Technical Decisions

1. **Direct Payout** to the center means the platform must avoid any financial-services compliance scope. The center connects its own Paymob/Fawry account.

2. **Dynamic watermarking** requires backend processing for each video + real-time overlay so the watermark moves.

3. **QR Token rotation** every 30 seconds requires WebSockets or Server-Sent Events for real-time updates.

4. **Random question generation** requires backend logic that guarantees each student receives a unique set + tracking to avoid repetition across attempts.

5. **Multi-tenant subdomain routing** needs a reverse proxy (Nginx/Traefik) or cloud-level routing (Cloudflare Workers).

### Out of Scope in MVP

- ❌ Native mobile apps (iOS/Android)
- ❌ Live streaming
- ❌ Internal chat
- ❌ WhatsApp notifications (Phase 2)
- ❌ SMS notifications (only OTP in MVP)
- ❌ Make-up sessions
- ❌ Installments / payment plans
- ❌ Registration fees
- ❌ Open-ended quiz questions
- ❌ DRM for videos
- ❌ Comments / Q&A on content
- ❌ Bookmarks / personal notes
- ❌ Leaderboards
- ❌ Automatic refunds (handled manually by the center)

---

## Remaining Documentation

- 📄 `docs/USER-STORIES.md` — Phase 15 (150+ user stories)
- 📄 `docs/WORKFLOWS.md` — Phase 16 (8 Mermaid workflows)
- 📄 `docs/DATA-MODEL.md` — Phase 17 (~50 entities across 10 domains)
- 📄 `docs/PERMISSIONS-MATRIX.md` — Phase 13 (full matrix)
- 📄 `docs/EDGE-CASES.md` — Phase 14 expanded
- 📄 `docs/ROADMAP.md` — MVP broken down by sprint
- 📄 `docs/TECH-STACK.md` — technical recommendations
- 📄 `docs/GLOSSARY.md` — Arabic / English terms

---

**End of main document — PRD-EN.md**

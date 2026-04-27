# 📋 User Stories — Entity: Activity_Log

> **Language**: English
> **Arabic Version**: [`@docs/ar/activity-log.md`](../ar/activity-log.md)
> **Last Updated**: 2026-04-27
> **Status**: Draft for review

---

## 🎯 Entity Scope

The **Activity_Log** entity = audit trail recording every **Critical Action** on the platform (not every CRUD). Goals:
1. **Accountability**: who did what and when.
2. **Security**: track tampering or breach attempts.
3. **Troubleshooting**: understand how data reached its current state.
4. **Compliance**: legal requirements (GDPR audit trail).

Each log record:
- Belongs to **one center** (`center_id`) — or `null` for System actions.
- Carries: `Log_ID, actor_user_id, impersonator_user_id, action, target_type, target_id, before_snapshot, after_snapshot, reason, ip_address, user_agent, status, created_at`.
- **Append-only**: no UPDATE or DELETE from Application code. Only deletion is by retention job.

---

## 📋 Governing Decisions (Reference)

| Item | Decision |
|---|---|
| **Scope** | Critical Actions only |
| **Viewers** | Super Admin (cross-tenant) + Center Owner (their center only) |
| **Retention** | 1 year → Hard Delete |
| **Tamper Resistance** | Strict Append-Only (DB-level constraints) |
| **Fields** | Basic + Before/After + Reason (optional) |
| **UI** | Table + Filters + Search + Drill-down |
| **Export** | CSV (max 30 days / 50K records) |
| **Write Mode** | Sync (same DB transaction) |
| **PII Policy** | SHA-256 Hash for sensitive fields |
| **Edge Cases** | System Actions + Impersonation tracking + Failed Actions |

---

## 🗂️ Stories Index

| # | ID | Title | Priority |
|---|---|---|---|
| 1 | AL-01 | Activity_Log Schema (Data Model) | 🔴 MVP |
| 2 | AL-02 | Sync Write helper | 🔴 MVP |
| 3 | AL-03 | Append-Only DB constraints | 🔴 MVP |
| 4 | AL-04 | Authentication actions logged | 🔴 MVP |
| 5 | AL-05 | Permission changes logged | 🔴 MVP |
| 6 | AL-06 | Entity CRUD actions logged | 🔴 MVP |
| 7 | AL-07 | Payment actions logged | 🔴 MVP |
| 8 | AL-08 | System auto-actions logged | 🔴 MVP |
| 9 | AL-09 | Super Admin views cross-tenant log | 🔴 MVP |
| 10 | AL-10 | Center Owner views their center log | 🔴 MVP |
| 11 | AL-11 | Filters & Search in the Log | 🔴 MVP |
| 12 | AL-12 | Drill-down on a record (Details modal) | 🔴 MVP |
| 13 | AL-13 | CSV Export | 🔴 MVP |
| 14 | AL-14 | Rate limiting on Export | 🔴 MVP |
| 15 | AL-15 | PII Hashing | 🔴 MVP |
| 16 | AL-16 | Cross-Tenant isolation | 🔴 MVP |
| 17 | AL-17 | Append-Only enforcement | 🔴 MVP |
| 18 | AL-18 | System Actions (no actor) | 🔴 MVP |
| 19 | AL-19 | Impersonation tracking | 🔴 MVP (Schema) / 🟡 (Feature Phase 2) |
| 20 | AL-20 | Failed Actions tracking | 🔴 MVP |
| 21 | AL-21 | Retention job (1 year cleanup) | 🔴 MVP |

---

# 🅰️ Setup & Schema

## AL-01 — Activity_Log Schema (Data Model) 🔴

**As a** Backend Developer
**I want** a unified audit log schema
**So that** every entity uses it consistently.

### Acceptance Criteria

- **AC-1** — Table `activity_logs`:
  ```
  - id (UUID, PK)
  - actor_user_id (FK → users.id, nullable, indexed) — null for System
  - impersonator_user_id (FK → users.id, nullable) — when Super Admin impersonates
  - center_id (FK → centers.id, nullable, indexed) — null for cross-tenant System actions
  - action (varchar 100, indexed) — e.g., 'attendance.recorded', 'exam.created', 'user.login'
  - target_type (varchar 50, nullable, indexed) — e.g., 'attendance', 'exam', 'user'
  - target_id (UUID, nullable, indexed) — affected entity ID
  - before_snapshot (jsonb, nullable) — for UPDATE: state before (PII hashed)
  - after_snapshot (jsonb, nullable) — for UPDATE: state after (PII hashed)
  - reason (text, nullable) — actor-supplied reason (optional)
  - ip_address (inet, nullable)
  - user_agent (varchar 500, nullable)
  - status: enum('success', 'failed') (default 'success', indexed)
  - failure_reason (text, nullable) — when status='failed'
  - created_at (timestamp, indexed)
  ```
- **AC-2** — Indexes:
  - `(center_id, created_at DESC)` — for Owner queries
  - `(actor_user_id, created_at DESC)` — for "actions of a given user"
  - `(action, created_at DESC)` — to filter by action type
  - `(target_type, target_id)` — for "history of an entity"
  - `(status, created_at DESC)` — for failed actions
  - `(created_at)` — for retention job
- **AC-3** — Partitioning (Phase 2): table partitioned by month so performance scales.

### Permissions

- 🤖 System (Schema)

### Notes

- `action` follows naming convention: `{entity}.{verb}` (e.g., `exam.deleted`, `user.password_changed`).
- Schema supports Impersonation (Phase 2 feature) from day one to avoid breaking changes.

---

## AL-02 — Sync Write helper 🔴

**As a** Backend Developer
**I want** a unified function for writing logs
**So that** every service uses it the same way.

### Acceptance Criteria

- **AC-1** — `ActivityLog.write(transaction, options)`:
  - `transaction` (Prisma transaction or DB client)
  - `options`: `{ actor, action, target, before?, after?, reason?, status?, failure_reason? }`
- **AC-2** — Helper:
  - Hashes PII fields (see AL-15).
  - Injects `ip_address` + `user_agent` from request context.
  - Inserts into `activity_logs` table.
- **AC-3** — If the action itself fails (rollback), the entire transaction rolls back (the log isn't written).
- **AC-4** — Failed actions: if the action is rejected (e.g., 403 Forbidden), helper writes a record with `status='failed'` + `failure_reason`.

### Permissions

- 🤖 System

### Notes

- Usage in every service:
  ```ts
  await prisma.$transaction(async (tx) => {
    await tx.exam.delete({ where: { id } });
    await ActivityLog.write(tx, {
      actor: currentUser,
      action: 'exam.deleted',
      target: { type: 'exam', id },
      before: examData,
      reason: req.body.reason,
    });
  });
  ```

---

## AL-03 — Append-Only DB constraints 🔴

**As a** Platform
**I want** the table to be append-only at the DB level
**So that** no one can tamper with logs.

### Acceptance Criteria

- **AC-1** — DB role/user:
  - The application user has INSERT + SELECT only on `activity_logs`.
  - No UPDATE or DELETE permissions.
- **AC-2** — DB trigger:
  - `BEFORE UPDATE` → `RAISE EXCEPTION 'activity_logs is append-only'`
  - `BEFORE DELETE` → `RAISE EXCEPTION 'activity_logs is append-only'`
  - Exception: DELETE from `retention_job` user (see AL-21).
- **AC-3** — If an UPDATE/DELETE attempt happens from application code (by mistake), a clear error is raised.

### Permissions

- 🤖 System (DB Admin)

### Notes

- This ensures even with a code bug, logs remain protected.
- In PostgreSQL: use `CREATE TRIGGER`.

---

# 🅱️ Logged Actions Catalog

## AL-04 — Authentication actions logged 🔴

**As a** Platform
**I want** to log Authentication events
**So that** I can track user activity.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `user.login_success` — successful login
  - `user.login_failed` — failed login (wrong password)
  - `user.logout` — logout
  - `user.password_changed` — password change
  - `user.password_reset_requested` — reset request
  - `user.password_reset_completed` — reset completed
  - `user.email_changed` — email change
  - `user.phone_changed` — phone change
  - `user.2fa_enabled` / `user.2fa_disabled` — enable/disable (Phase 2)
- **AC-2** — Each log carries: `actor_user_id`, `ip_address`, `user_agent`.
- **AC-3** — If login is from a new device (IP differs from last 5 logins), record carries `payload: { new_device: true }`.

### Permissions

- 🤖 System

### Notes

- Failed login tracking is important for brute-force detection (Phase 2).

---

## AL-05 — Permission changes logged 🔴

**As a** Platform
**I want** to log permission changes
**So that** we know who granted permission to whom.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `permission.granted` — permission turned on for a user
  - `permission.revoked` — permission removed from a user
  - `role.assigned` — role assigned to a user
  - `role.removed` — role removed from a user
  - `assistant.appointed` — teacher appointed an assistant
  - `assistant.terminated` — teacher dismissed an assistant
- **AC-2** — Each log carries `before/after`:
  - Permissions before/after.
- **AC-3** — `reason` is required for:
  - `assistant.terminated`
  - `permission.revoked` (if the permission was critical)

### Permissions

- 🤖 System

---

## AL-06 — Entity CRUD actions logged 🔴

**As a** Platform
**I want** to log CRUD for Critical entities
**So that** we have a full audit trail.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `attendance.bulk_recorded` — teacher recorded full session attendance
  - `attendance.modified` — record edit (rare — usually no edits)
  - `assignment.created` / `assignment.published` / `assignment.deleted`
  - `assignment.graded` — teacher entered a grade
  - `exam.created` / `exam.published` / `exam.deleted`
  - `exam.extended` — closes_at extended
  - `question_bank.created` / `question_bank.deleted`
  - `question.created` / `question.updated` / `question.deleted`
  - `student.enrolled` / `student.removed_from_group`
  - `group.created` / `group.deleted`
  - `subject.created` / `subject.deleted`
- **AC-2** — `before/after` snapshots for UPDATE actions.
- **AC-3** — `reason` is required for:
  - any action with `deleted` or `removed`.
- **AC-4** — Read actions are **not logged** (per scope decision).

### Permissions

- 🤖 System

---

## AL-07 — Payment actions logged 🔴

**As a** Platform
**I want** to log all payment events
**So that** we have a full financial audit trail.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `invoice.created` — new invoice
  - `invoice.cancelled` — invoice cancelled
  - `payment.received` — payment received (cash or online)
  - `payment.refunded` — refund
  - `payment.disputed` — dispute (Phase 2)
  - `payout.completed` — payout to center
  - `subscription.suspended` — subscription suspended
  - `subscription.reactivated` — reactivated
- **AC-2** — Payment actions are **always sync** (not async) — accuracy is critical.
- **AC-3** — `reason` is required for:
  - `payment.refunded`
  - `payment.disputed`
  - `invoice.cancelled`

### Permissions

- 🤖 System

### Notes

- Financial audit trail = compliance requirement.

---

## AL-08 — System auto-actions logged 🔴

**As a** Platform
**I want** to log actions performed by background jobs
**So that** we know what happened automatically.

### Acceptance Criteria

- **AC-1** — Actions logged:
  - `exam.auto_submitted` — auto-submit after timer
  - `assignment.auto_missed` — missed status set after deadline
  - `subscription.auto_suspended` — suspension after grace period
  - `notification.auto_sent` — bulk notification dispatch
  - `data.auto_purged` — data deletion after retention
  - `bank.ownership_transferred` — bank transfer (QB-19)
- **AC-2** — `actor_user_id = null`, `payload: { source: 'cron_job', job_name: '...' }`.
- **AC-3** — Center Owner can see System actions in their center.

### Permissions

- 🤖 System

---

# 🅲 Viewing & Filtering

## AL-09 — Super Admin views cross-tenant log 🔴

**As a** Super Admin
**I want** to view Activity Log for all centers
**So that** I monitor the platform.

### Acceptance Criteria

- **AC-1** — `Given` I am Super Admin in `Admin Console → Activity Log`, `Then` a table appears:
  - Date | Center | Actor | Action | Target | IP | Status
- **AC-2** — Columns:
  - **Date**: timestamp.
  - **Center**: center name (clickable).
  - **Actor**: user name + role.
  - **Action**: human-readable description (e.g., "Deleted Math exam").
  - **Target**: clickable link to the entity (e.g., "Exam: Math Final").
  - **IP**: source.
  - **Status**: success / failed (icon).
- **AC-3** — Default sort: Newest first.
- **AC-4** — Pagination: 50 per page.
- **AC-5** — Total count badge in header.

### Permissions

- ✅ Super Admin
- ❌ Anyone else

### UI Hints

- Clean table with alternating row colors.
- Failed actions in red highlight.

---

## AL-10 — Center Owner views their center log 🔴

**As a** Center Owner
**I want** to view Activity Log for my center
**So that** I know what's happening.

### Acceptance Criteria

- **AC-1** — `Given` I am Owner in `Center Settings → Activity Log`, `Then` same table as AL-09 but without the "Center" column (filtered to their center only).
- **AC-2** — Backend query:
  - `WHERE center_id = current_owner.center_id`
  - The Owner does not see cross-tenant System actions (e.g., platform-wide jobs).
- **AC-3** — If the Owner has > 1 center (Phase 2), Center filter.

### Permissions

- ✅ Center Owner (for their center)
- ❌ Center Admin / Teacher / Assistant / Student / Parent

### Notes

- Center Admin has no permission in MVP (if needed, becomes Phase 2 customization).

---

## AL-11 — Filters & Search in the Log 🔴

**As a** Owner / Super Admin
**I want** to filter logs
**So that** I can find a specific action quickly.

### Acceptance Criteria

- **AC-1** — Filter chips above the table:
  - **Date Range**: Custom (from/to) or Quick (Today / Last 7 / Last 30).
  - **Actor**: dropdown of all users (search-as-you-type).
  - **Action Type**: dropdown grouped by entity (Auth / Permissions / Attendance / Assignment / etc.).
  - **Target**: text input by entity name or ID.
  - **Status**: All / Success / Failed.
- **AC-2** — Filters apply with AND logic.
- **AC-3** — Search bar: free-text search across `action`, `target_type`, `reason`.
- **AC-4** — URL params: filters persist in URL (deep-linkable).
- **AC-5** — "Clear filters" button.

### Permissions

- ✅ Owner / Super Admin

### UI Hints

- Filter chips collapsible on mobile.
- Live count update.

---

## AL-12 — Drill-down on a record (Details modal) 🔴

**As a** Owner / Super Admin
**I want** to see the full details of any record
**So that** I understand what happened.

### Acceptance Criteria

- **AC-1** — `Given` I clicked a row in the table, `Then` a modal opens with:
  - **Header**: Date + Action + Status icon.
  - **Actor section**:
    - User name + role + avatar
    - User ID
    - IP address + Geolocation (Phase 2)
    - User-Agent (truncated, expandable)
    - Impersonator (if any)
  - **Target section**:
    - Type + ID + clickable link to the entity
    - Center
  - **Changes section** (for UPDATE):
    - Side-by-side diff: Before | After
    - Changed fields highlighted
    - PII fields show "Hashed" indicator (not actual value).
  - **Reason section** (if any):
    - Full text supplied by the actor.
  - **Failed?** (if status=failed):
    - `failure_reason` in red.
- **AC-2** — Modal scrollable if long.
- **AC-3** — Copy buttons for IDs.

### Permissions

- ✅ Owner / Super Admin

### UI Hints

- Diff viewer similar to GitHub diff (green/red lines).

---

# 🅳 Export

## AL-13 — CSV Export 🔴

**As a** Owner / Super Admin
**I want** to download logs as CSV
**So that** I can analyze them or submit to authorities.

### Acceptance Criteria

- **AC-1** — `Given` Owner is on the Log page, `When` they click "Export CSV", `Then` a modal asks for:
  - `from_date` (required)
  - `to_date` (required)
  - Filters (same as the current UI filters)
- **AC-2** — Validation:
  - `to_date - from_date <= 30 days`
  - Total records in range <= 50,000
- **AC-3** — `Given` params are valid, `Then`:
  - Backend aggregates records and produces a CSV.
  - The CSV is uploaded to Cloudflare R2 (signed URL).
  - Email to Owner: "Export ready: [Download Link]" (if generation > 30s).
  - Or direct download if data is light.
- **AC-4** — CSV columns:
  - Date | Actor (Name) | Actor (ID) | Action | Target Type | Target ID | Center | IP | Status | Reason
- **AC-5** — File name: `activity-log-{center}-{from}-to-{to}.csv`.

### Validation Rules

| Field | Rule |
|---|---|
| `from_date` | <= now() |
| `to_date` | > from_date AND <= from_date + 30 days |
| Total records | <= 50,000 |

### Error Messages

| Reason | Message |
|---|---|
| Range > 30 days | "Maximum export range is 30 days" |
| Records > 50K | "Result set is too large ({N} records). Narrow filters" |

### Permissions

- ✅ Owner (their center)
- ✅ Super Admin (cross-tenant)

### Notes

- Signed URL expires after 24 hours.
- Logged in Activity_Log itself (action: `activity_log.exported`).

---

## AL-14 — Rate limiting on Export 🔴

**As a** Platform
**I want** to limit export spam
**So that** I protect the Backend.

### Acceptance Criteria

- **AC-1** — Rate limit per user:
  - Max 5 exports/day per Owner.
  - Max 20/day per Super Admin.
- **AC-2** — `Given` user reached the limit, `Then`:
  - Message: "You hit your daily export limit. Try tomorrow"
  - Limit resets after 24 hours.
- **AC-3** — Each export is logged in Activity_Log.

### Permissions

- 🤖 System

---

# 🅴 Privacy & Security

## AL-15 — PII Hashing 🔴

**As a** Platform
**I want** to protect sensitive fields in snapshots
**So that** data isn't leaked.

### Acceptance Criteria

- **AC-1** — Fields auto-hashed before storage:
  - `password` (won't be stored anyway, but in case it appears by mistake)
  - `password_hash`
  - `email` (when in diff)
  - `phone` (when in diff)
  - `national_id`
  - `payment_card_*`
  - `payment_token`
  - `otp_code`
  - `session_token`
  - `api_key`
- **AC-2** — Hashing:
  - SHA-256 + per-field salt (env-managed).
  - Hash is deterministic (same input = same hash) so we can do equality checks.
- **AC-3** — In the snapshot:
  - `before: { email_hash: "abc123..." }` instead of `before: { email: "user@x.com" }`.
- **AC-4** — UI shows indicator: "📌 Hashed (PII)" instead of the actual value.
- **AC-5** — Whitelist instead of blacklist:
  - Helper stores **only allowed fields** (whitelist per entity type) — any unknown field is hashed by default.

### Permissions

- 🤖 System

### Notes

- Salt stored in env variable + rotated periodically (Phase 2).

---

## AL-16 — Cross-Tenant isolation 🔴

**As a** Platform
**I want** Owner to never see other centers' logs
**So that** privacy is preserved.

### Acceptance Criteria

- **AC-1** — Every Owner query for logs is filtered by:
  - `WHERE center_id = current_owner.center_id`
- **AC-2** — Center_id must exist on every log (except cross-tenant System — already not visible to Owner).
- **AC-3** — If Owner tries to use filters for another center_id (in URL params), 403.
- **AC-4** — Super Admin sees all (no filter).

### Permissions

- ✅ Owner (their center)
- ✅ Super Admin (all)

---

## AL-17 — Append-Only enforcement 🔴

**As a** Platform
**I want** to ensure no one tampers with logs
**So that** the audit trail remains reliable.

### Acceptance Criteria

- **AC-1** — DB triggers reject UPDATE/DELETE (see AL-03).
- **AC-2** — Application code:
  - `ActivityLog` model is `readonly` in the ORM (no update/delete methods).
  - Any attempt to call `update()` or `delete()` on the `activity_logs` table fails at compile time.
- **AC-3** — Audit Log on itself:
  - Hard delete only via `retention_job` (see AL-21).
  - Retention job writes a record in `activity_logs` itself (action: `activity_log.purged`, actor: SYSTEM, payload: count).

### Permissions

- 🤖 System

---

# 🅵 Edge Cases

## AL-18 — System Actions (no actor) 🔴

**As a** Platform
**I want** to distinguish system actions from user actions
**So that** the audit is clear.

### Acceptance Criteria

- **AC-1** — For background jobs:
  - `actor_user_id = null`
  - `payload: { source: 'system', job_name: 'exam_auto_submit', triggered_by: 'cron' }`
- **AC-2** — In the UI:
  - Actor column shows: "🤖 System (job_name)"
  - "Show System Actions" toggle filter.

### Permissions

- 🤖 System

---

## AL-19 — Impersonation tracking 🔴 (Schema) / 🟡 (Feature Phase 2)

**As a** Platform
**I want** to track when Super Admin acts on behalf of a user
**So that** accountability is transparent.

### Acceptance Criteria

- **AC-1** — Schema supports `impersonator_user_id` (Phase 1).
- **AC-2** — Phase 2: Super Admin can enable "Impersonate User" mode:
  - Logs in as a user for support purposes.
  - All actions in the session are recorded with:
    - `actor_user_id = impersonated_user.id`
    - `impersonator_user_id = super_admin.id`
- **AC-3** — UI shows a warning banner the entire time:
  - "🔒 You're impersonating {user_name}. All actions are logged."
- **AC-4** — In the Activity Log UI:
  - If a record has `impersonator_user_id`, badge shows "👤 Impersonated by {Super Admin}".

### Permissions

- ✅ Super Admin (Phase 2)

### Notes

- In MVP: Schema is ready, but the impersonation feature itself is Phase 2.
- When activated, legal terms are required for the user (consent for impersonation).

---

## AL-20 — Failed Actions tracking 🔴

**As a** Platform
**I want** to log failed attempts
**So that** I can detect security threats.

### Acceptance Criteria

- **AC-1** — Failed actions logged:
  - `user.login_failed` — wrong password
  - `permission.denied` — user attempted an action they lack permission for
  - `cross_tenant.access_denied` — user tried accessing a resource in another center
  - `rate_limit.exceeded` — user exceeded rate limit
  - `validation.failed` (optional — may be too noisy)
- **AC-2** — `status='failed'` + `failure_reason` carries details.
- **AC-3** — "Failed Actions Only" filter in the UI.
- **AC-4** — Alert (Phase 2):
  - If > 5 `user.login_failed` for the same user in 10 minutes, Email to user + Owner.

### Permissions

- 🤖 System

### Notes

- Failed actions = important security signal.

---

# 🅖 Lifecycle

## AL-21 — Retention job (1 year cleanup) 🔴

**As a** Platform
**I want** to delete logs after 1 year
**So that** the DB doesn't grow huge.

### Acceptance Criteria

- **AC-1** — Daily background job (3am Egypt time):
  ```sql
  DELETE FROM activity_logs
  WHERE created_at < NOW() - INTERVAL '365 days'
  USING role 'retention_job';
  ```
- **AC-2** — Job writes a record in activity_logs:
  - action: `activity_log.purged`
  - actor: SYSTEM
  - payload: `{ deleted_count: N, oldest_deleted: date }`
- **AC-3** — If the job fails, alert Email to Super Admin.
- **AC-4** — Phase 2: before deletion, archive to S3 Glacier (cold storage).

### Permissions

- 🤖 System (DB role: `retention_job`)

### Notes

- Cron schedule: `0 3 * * *` (3am daily).

---

## 🔗 Dependencies & References

- All entities in the system use Activity_Log:
  - `@docs/en/attendance.md`
  - `@docs/en/assignment.md`
  - `@docs/en/exam.md`
  - `@docs/en/question-bank.md`
  - `@docs/en/notification.md`
- `@docs/PRD-EN.md` — Phase 13 (Permissions Matrix)
- `@docs/DATA-MODEL.md` — Domain 9 — `ActivityLog`
- `@docs/PERMISSIONS-MATRIX.md` — Section 📋 Activity Log

---

## 📌 MVP Scope Summary

| Category | Stories | Priority |
|---|:-:|---|
| Setup & Schema | 3 | 🔴 |
| Logged Actions Catalog | 5 | 🔴 |
| Viewing & Filtering | 4 | 🔴 |
| Export | 2 | 🔴 |
| Privacy & Security | 3 | 🔴 |
| Edge Cases | 3 | 🔴 (1 partial Phase 2) |
| Lifecycle | 1 | 🔴 |
| **Total** | **21** | **All MVP** |

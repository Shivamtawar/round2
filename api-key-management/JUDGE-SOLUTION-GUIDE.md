# KeyForge — Judge Solution Guide

**This file is for judges/graders only.** Do not share with candidates before or during the
challenge — it enumerates every intentional bug and gap with exact locations and fix guidance.

---

## 1. Expected Fixes (mapped to each Known Bug)

### Bug 1 — API key validation trust shortcut
**Where:** `backend/.../service/ApiKeyValidationService.java`, `resolveKey()`.

The visible key prefix (`keyPrefix`, e.g. `kf_live_ab12cd34`) is used to look up candidate keys
via `ApiKeyRepository.findAllByKeyPrefix`. When exactly one candidate is returned, the code trusts
it as authenticated **without ever comparing the full presented key against the stored hash**:
```java
if (candidates.size() == 1) {
    ApiKey candidate = candidates.get(0);
    return isUsable(candidate) ? Optional.of(candidate) : Optional.empty();
}
```
This means presenting just the 16-character visible prefix (which is not secret — it's shown in
the UI, logs, Slack messages, etc.) is sufficient to authenticate as that key, as long as no other
key shares the same prefix. This is a real-world-shaped vulnerability (short "identifiable" prefix
being conflated with the actual secret).

There's a secondary, more subtle issue in `ApiKeyGenerator.matches()`: it compares SHA-256 hex
digest strings with plain `String.equals()`, which is not constant-time and is theoretically
timing-attackable (lower severity than the above, but worth candidates noticing / calling out).

**Good fix:** Always hash the *full* presented key and compare the hash against `hashedKey` for
every candidate (or just query by `hashedKey` directly, since it's already a unique-indexed
column) — never treat prefix-uniqueness as authentication. For the timing side-channel, use
`MessageDigest.isEqual(...)` or `java.security.MessageDigest.isEqual` / a constant-time compare
utility instead of `String.equals()`.

---

### Bug 2 — N+1 queries
**Where:** `backend/.../service/ApiKeyService.java`, `listApiKeys()` → `toResponse()`.

`ApiKey.project` is `FetchType.LAZY`. `listApiKeys` fetches a `Page<ApiKey>` and maps each row
through `toResponse()`, which calls `apiKey.getProject().getId()` / `.getName()`. For a page of N
keys, this fires 1 (page query) + N (one per-row project fetch) queries. Same shape of problem
exists in `UsageAnalyticsService.getDashboardStats()`, which loops projects and issues a
`findAllByProjectId` call plus per-key count queries inside the loop — also worth flagging if
candidates catch it, though the primary intended target is `listApiKeys`.

**Good fix:** Use a `@Query` with `JOIN FETCH k.project` (mirroring the pattern already used in
`ProjectRepository.findAllByOrganizationIdWithOrganization` and
`OrganizationMembershipRepository.findAllByUserIdWithOrganization`), or apply
`@EntityGraph(attributePaths = "project")` on the repository method, or set
`spring.jpa.properties.hibernate.default_batch_fetch_size` (already set to 20 in
`application.yml` — candidates should notice batch fetching is already partially configured but
doesn't eliminate the extra roundtrips, just batches them).

---

### Bug 3 — Missing authorization / IDOR
**Where:** `backend/.../service/ApiKeyService.java`, `getApiKey()` and `revokeApiKey()`; wired
from `ApiKeyController` at `GET /api/keys/{apiKeyId}` and `POST /api/keys/{apiKeyId}/revoke`.

Both methods fetch the `ApiKey` by id and act on it — **no check that the calling user is a member
of the organization that owns the key's project.** Any authenticated user (any org, any role) who
knows or guesses an `apiKeyId` can view its metadata or revoke it outright. Contrast with
`UsageAnalyticsService.getKeyAnalytics`, which correctly re-derives the org from
`apiKey.getProject().getOrganization().getId()` and compares it against the path's
`organizationId` — that's the pattern that's missing here.

**Good fix:** Thread `organizationId` through these endpoints (matching the URL shape used
elsewhere, e.g. `/api/organizations/{organizationId}/keys/{apiKeyId}`), or, if keeping the
flatter `/api/keys/{apiKeyId}` URL, look up the key first and then call
`accessService.requireMembership(userId, apiKey.getProject().getOrganization().getId())` before
returning/mutating anything. Bonus points for candidates who also add a role check (`OWNER`/
`ADMIN`) on revoke specifically, since that's a destructive action.

---

### Bug 4 — Race condition in rate-limit counting
**Where:** `backend/.../service/ApiKeyValidationService.java`, `recordRequestAndCheckLimit()`.

Classic read-modify-write: reads `key.getCurrentWindowCount()` into a local variable, increments
in Java, then `apiKeyRepository.save(key)`. Under concurrent requests against the same key (very
plausible — a customer's production traffic hitting the demo/protected endpoint from multiple
threads/pods), two requests can both read count=N, both compute N+1, and both write N+1 — one
increment is lost. This makes the limit effectively higher than configured under load, and once
enforcement (currently missing, see Missing Features) is added, this directly undermines it.

**Good fix:** Use an atomic DB-level increment via a `@Modifying @Query("update ApiKey k set
k.currentWindowCount = k.currentWindowCount + 1 where k.id = :id")`, or wrap the read+write in a
pessimistic lock (`@Lock(LockModeType.PESSIMISTIC_WRITE)` on a `findById`-style query), or move to
a Redis-backed sliding window counter if candidates want to go further (nice bonus, not expected
in 3 hours).

---

### Bug 5 — Validation gap
**Where:** `backend/.../dto/apikey/CreateApiKeyRequest.java`.

`rateLimitPerMinute` has `@Max(10000)` but **no `@Min`**, so `0` or negative values pass Bean
Validation — a key could be created with a rate limit of `-5` or `0`, which is nonsensical (0
would mean "never allowed," negative is meaningless) and would misbehave once enforcement exists.
`expiresAt` has **no `@Future`** constraint at all — a key can be created with an expiry date in
the past, which should arguably be rejected outright (or at minimum immediately mark the key
`EXPIRED` rather than `ACTIVE`).

**Good fix:** Add `@Min(1)` (or a more realistic floor like `@Min(10)`) to `rateLimitPerMinute`.
Add `@Future` to `expiresAt` (candidates should notice the existing code comment rationalizing its
absence — that's intentional messiness, not a real justification, and part of the exercise is not
taking such comments at face value).

---

### Bug 6 — Create API Key dialog (three sub-bugs)
**Where:** `frontend/.../features/api-keys/create-api-key-dialog/create-api-key-dialog.component.ts`
and `.../key-created-dialog/key-created-dialog.component.ts`.

1. **Scope selection isn't a real `FormArray`.** Selected scopes are tracked in a plain
   `selectedScopes: Scope[]` array mutated from each checkbox's `(change)` handler, mirrored into
   a form control only for `Validators.required` to see. The checkboxes have no `[checked]`
   binding at all, so if the dialog is ever reopened, pre-populated, or the checkbox list
   re-renders, the visual checked state and `selectedScopes` can desync. It "works" on a fresh
   open because everything starts unchecked, which is exactly why this kind of bug survives to
   production.
2. **No `[min]` on the expiry datepicker** (`mat-datepicker` in the same component) — a user can
   pick a date in the past. Combined with Bug 5's missing `@Future` server-side, a "past-dated"
   key can be created as `ACTIVE`.
3. **Copy-to-clipboard has no failure feedback.** In `key-created-dialog.component.ts`,
   `navigator.clipboard.writeText(...)` is called with a `.then()` but no `.catch()` — if the
   browser denies clipboard permission or the page isn't in a secure context, the button silently
   does nothing and the user has no idea the copy failed (arguably the single most important
   button in the whole app, since the raw key is never shown again).

**Good fix:** Migrate scope selection to a real `FormArray<FormControl<boolean>>` (or
`FormControl<Scope[]>` with proper `[checked]`/`(change)` two-way sync derived from form state,
not a shadow array). Add `[min]="today"` to the datepicker and a matching Angular Validator.
Add `.catch()` to the clipboard call with a visible error state (e.g. a "copy failed — select and
copy manually" message) as a fallback.

---

### Bug 7 — Missing loading state
**Where:** `frontend/.../features/api-keys/api-key-list/api-key-list.component.ts`, `load()`.

No loading signal, no spinner, no skeleton — the table's data source is just an empty array until
the HTTP call resolves. Contrast with `ProjectListComponent`, which has a `loading` signal and
renders `<kf-loading-spinner>` — that's the pattern to replicate here.

**Good fix:** Add a `loading` signal, show `<kf-loading-spinner>` while `true`, guard the table
render behind it — same shape as `ProjectListComponent`.

(Separately, the Analytics page has a *related but distinct* bug — see item 9's frontend note
below / the "reactivity" issue — `loading` is set to `true` but never reset to `false` on the
success path, only on error, so the spinner and populated table both render after a successful
fetch. Worth flagging if candidates catch it; it's arguably bug 7's sibling.)

---

### Bug 8 — UI inconsistency + missing empty state
**Where:** `frontend/.../features/api-keys/api-key-list/api-key-list.component.ts`.

The whole component template uses inline `style="..."` attributes and hardcoded pixel values
instead of the shared `.kf-page` / `.kf-page-header` classes (defined in `src/styles.scss`) that
every other page uses. There's also a code comment at the top of the template that plausibly (but
weakly) rationalizes it — again, part of the exercise is not taking that at face value. This page
also has **no empty state** at all when a project has zero keys — the table just renders with a
header row and nothing else. Contrast with `ProjectListComponent`, which uses `<kf-empty-state>`
with a "create one to get started" CTA.

**Good fix:** Replace inline styles with the shared classes/conventions. Add an `@if (keys().length
=== 0)` branch rendering `<kf-empty-state>` with copy along the lines of "No API keys yet — create
one to get started," matching `ProjectListComponent`'s pattern (the `EmptyStateComponent` is
already built and importable).

---

### Bug 9 — Slow analytics query
**Where:** `backend/.../service/UsageAnalyticsService.java`, `getKeyAnalytics()`.

Loads **every** `ApiKeyUsageLog` row in the requested window
(`usageLogRepository.findAllByApiKeyIdAndOccurredAtAfter`) into a `List<ApiKeyUsageLog>`, then
groups/aggregates by day in a Java `HashMap` loop. Fine against seed data (a few hundred rows);
falls over — slow query, high memory, unnecessary row hydration — once a key has real production
volume (tens/hundreds of thousands of calls in a 30-day window).

**Good fix:** Replace with a JPQL or native `GROUP BY` aggregate query, e.g.:
```java
@Query("select function('date_trunc', 'day', u.occurredAt), count(u), " +
       "sum(case when u.statusCode >= 400 then 1 else 0 end) " +
       "from ApiKeyUsageLog u where u.apiKey.id = :apiKeyId and u.occurredAt >= :since " +
       "group by function('date_trunc', 'day', u.occurredAt) order by 1")
List<Object[]> aggregateDailyUsage(@Param("apiKeyId") String apiKeyId, @Param("since") Instant since);
```
(exact syntax will vary — native SQL with `date_trunc` is arguably cleaner in Postgres). The
`countByProjectIdSince` pattern already used in `ApiKeyUsageLogRepository` for the dashboard stats
count is a hint toward the expected direction. Full credit only if the fix actually moves
aggregation into SQL — reducing the in-memory window (e.g. "just fetch fewer columns") is a
partial fix at best.

---

### Bug 10 — Dead/legacy code
Three separate items:

1. **`@Deprecated` method still called.** `ApiKeyService.listAllApiKeysUnpaged()` is marked
   `@Deprecated` but is directly invoked by `ReportsController.exportKeys()`
   (`GET /api/reports/projects/{projectId}/keys/export`). A good fix either removes the dead
   endpoint/method pair if truly unused, or replaces the deprecated call with the paginated
   `listApiKeys` (aggregating pages) if the export functionality needs to stay.
2. **Unrouted component.** `frontend/.../features/key-rotation/key-rotation-panel.component.ts`
   is a complete, working standalone component that is never imported by any route or parent
   component — dead code. Either wire it into the key rotation flow (natural pairing with the
   "key rotation UI" missing feature) or remove it.
3. **Duplicate formatting helpers, each pair with different behavior:**
   - Backend: `util/DateFormatUtil.toDayString()` (UTC) vs.
     `UsageAnalyticsService.formatDayLocal()` (`@Deprecated`, system default timezone) — same
     job, different timezone semantics, so results can disagree near midnight.
   - Frontend: `shared/pipes/mask-key.pipe.ts` (`MaskKeyPipe`, appends 8 bullet characters) vs.
     `shared/utils/format.utils.ts` (`maskApiKeyDisplay`, appends a fixed `****`) — same job,
     visibly different output. `create-api-key-dialog`/table code should be checked for which one
     is actually in use where; the fix is consolidating to one and updating call sites.

**Good fix:** Pick one implementation per duplicate pair, delete the other, update all call sites.
Remove or properly wire the unrouted component. Remove or properly re-route the deprecated method.

---

## 2. Expected Features (mapped to Missing Features)

| Feature | Expected scope for a good submission |
|---|---|
| **Key rotation (backend)** | `ApiKeyService.rotateApiKey()` generates a new `ApiKey` row (new prefix/hash), keeps the old key `ACTIVE` for a defined grace window (e.g. store a `supersededBy`/`gracePeriodEndsAt` field, or reuse `expiresAt` on the old key), and either a scheduled job or lazy check auto-transitions the old key to `EXPIRED` after the window. Controller should return `201` with the new key's one-time full value, same shape as create. |
| **Rate limit enforcement (backend)** | `ApiKeyAuthFilter` should reject (`429 Too Many Requests`) once `recordRequestAndCheckLimit()` (or its fixed, atomic replacement — see Bug 4) reports the key is over limit, before calling `filterChain.doFilter()`. |
| **Admin cross-org analytics (backend)** | `AdminController.platformUsageSummary()` needs real service/repository support to aggregate `ApiKeyUsageLog` across all organizations — total calls, active keys, error rate platform-wide, ideally with a date range param. Should stay behind `hasRole("ADMIN")` (already configured in `SecurityConfig`). |
| **Key rotation UI (frontend)** | Replace the "coming soon" snackbar / wire up `KeyRotationPanelComponent` (or build fresh) to call the new rotate endpoint once implemented, and show the newly generated key via the existing `KeyCreatedDialogComponent` reveal flow. |
| **Audit log page (frontend + partial backend)** | Needs a new backend read endpoint (e.g. `GET /api/organizations/{organizationId}/audit-logs`, paginated, using the already-populated `AuditLog` table / `AuditLogRepository`) plus wiring up `AuditLogComponent` to actually fetch and display it in a table. |
| **Scope-checkbox FormArray fix** | See Bug 6 — this is simultaneously a bug fix and a "finish the feature properly" item. |
| **Webhook signing** | Documentation-only expectation — candidates are not expected to implement this; credit only for a thoughtful written proposal if they choose to address it in their submission notes. |

---

## 3. Possible Bonus Implementations

Award extra credit (not required) for candidates who:
- Add a proper `@EntityGraph`/`JOIN FETCH` audit across *all* list endpoints, not just the one
  flagged N+1.
- Implement rate limiting with a sliding window (Redis or in-memory token bucket) instead of the
  fixed per-minute counter.
- Add integration tests (e.g. `@SpringBootTest` + Testcontainers) covering the IDOR fix.
- Add a real chart (e.g. lightweight canvas/D3) to the analytics page instead of a table.
- Implement WebSocket/SSE for the dashboard's live counter instead of polling.
- Add optimistic concurrency (`@Version`) to `ApiKey` as an alternative/complementary fix to the
  rate-limit race condition.
- Write a Flyway/Liquibase migration instead of relying on `ddl-auto=update`.
- Add e2e tests (Playwright/Cypress) for the create-key → reveal-key → revoke-key flow.

---

## 4. Scoring Rubric (100 points)

| Category | Points | Notes |
|---|---|---|
| Functionality (bugs fixed, correctness) | 30 | Weight toward the security/authorization bugs (1, 3, 4) over cosmetic ones |
| Code Quality (structure, readability, consistency) | 15 | Did the fix match existing patterns (e.g. `OrganizationAccessService` usage) or bolt on something inconsistent? |
| UI/UX (polish, loading/empty states, consistency) | 15 | Bugs 6, 7, 8 land here |
| Innovation / Missing Features Implemented | 20 | Rotation, rate-limit enforcement, admin analytics, audit log — partial credit for partial implementations |
| Security & Performance | 10 | Bugs 1, 4, 9 specifically — did they understand *why*, not just patch symptoms |
| Documentation (README updates, code comments, PR description) | 5 | Did they explain what they changed and why |
| Deployment / Runs Cleanly | 5 | Does `mvn spring-boot:run` + `npm start` actually work after their changes; no leftover broken imports, etc. |

**Total: 100**

---

## 5. Common Mistakes to Watch For

- Fixing the IDOR (Bug 3) by adding an org check to the *controller* using request-supplied
  `organizationId` **without also verifying the key actually belongs to that org** — that's
  reintroducing the same bug in a different shape (client-supplied org id, unchecked). The check
  must derive the org from `apiKey.getProject().getOrganization()`, not trust a path/query param
  blindly.
- "Fixing" Bug 1 by just requiring a longer prefix match instead of switching to full-hash
  comparison — still fundamentally trusting a non-secret value.
- "Fixing" Bug 4 by adding `synchronized` on a Spring singleton service method — this only
  protects within a single JVM instance and gives false confidence; won't hold up under multiple
  app instances behind a load balancer. Acceptable as a stated limitation if they call it out;
  full credit expects a DB-level atomic operation.
- Fixing Bug 9 by adding a `LIMIT` to the existing query — changes behavior (drops data) rather
  than fixing the aggregation strategy.
- Spending the whole session on the enum-vs-entity `Scope` "tradeoff" noted in the code/docs — it's
  explicitly called out as a deliberate, acceptable design choice for this scope of project, not a
  bug to fix.
- Rewriting large swaths of working code (e.g. re-architecting the entire security layer) instead
  of targeted fixes — the intentional bugs are narrow and specific; a good submission looks like a
  series of focused diffs, not a rewrite.

---

## 6. Estimated Completion Time per Task

Assuming a 2.5–3 hour window and a final-year student / 0–2yr engineer skill level:

| Task | Est. time |
|---|---|
| Bug 1 (key validation trust shortcut) | 20–30 min |
| Bug 2 (N+1) | 15–20 min |
| Bug 3 (IDOR) | 20–30 min |
| Bug 4 (race condition) | 20–30 min |
| Bug 5 (validation gap) | 10 min |
| Bug 6 (create-key dialog, all 3 sub-issues) | 30–40 min |
| Bug 7 (loading state) | 10–15 min |
| Bug 8 (UI inconsistency + empty state) | 15–20 min |
| Bug 9 (slow query) | 25–35 min |
| Bug 10 (dead code, all 3 items) | 15–20 min |
| Missing: rate limit enforcement | 20–30 min |
| Missing: key rotation (backend + UI) | 40–60 min |
| Missing: admin cross-org analytics | 30–40 min |
| Missing: audit log page (backend + frontend) | 30–45 min |

**Realistic expectation:** most candidates will fix 5–8 of the 10 bugs and implement 1–2 of the
missing features well within 3 hours. Full completion of everything above would take well beyond
3 hours — use partial credit liberally, and weight *what* they chose to prioritize (security bugs
over cosmetic ones is a good signal) as much as raw completion count.

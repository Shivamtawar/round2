# DispatchHub — Judge Solution Guide

**Internal use only. Do not share with candidates.**

This document maps every intentional bug and missing feature to its exact
location in the codebase, describes what a good fix looks like, and gives a
scoring rubric. It also lists bonus work and common candidate mistakes.

---

## 1. Expected Fixes (Known Bugs)

### Bug 1 — Fare estimation / haversine distance bug

**Location**: `backend/src/main/java/com/credx/dispatchhub/util/GeoUtils.java`, `distanceKm()`.

**What's wrong**: `lat1`, `lat2`, `latDistance`, and `lngDistance` are all
still in **degrees** when passed into `Math.sin`/`Math.cos`, which expect
**radians**. There is no `Math.toRadians(...)` conversion anywhere in the
method. For very small distances the error is barely visible (both sin/cos
of a small degree value and a small radian value are numerically close to
each other near zero), which is why the seed data's short trips (a few km)
still look roughly plausible — but the formula diverges hard for anything
longer, and can even return `NaN` or wildly-scaled values for
antipodal-ish coordinate pairs.

**What a good fix looks like**: convert all four inputs with
`Math.toRadians()` before using them in the haversine formula. Ideally the
candidate also adds a unit test with a known real-world distance (e.g. SF to
Oakland ≈ 13 km) to lock in the fix.

**How to verify**: call `POST /api/trips/estimate-fare` with two points a
known ~50km+ apart (e.g. SF to San Jose) before and after the fix and sanity
check the returned `distanceKm`.

---

### Bug 2 — N+1 query problem

**Location**: `backend/src/main/java/com/credx/dispatchhub/service/TripService.java`,
`listTrips()` / `toResponse()`, backed by `TripRepository.findAll(Pageable)`
(no `JOIN FETCH`). Same pattern exists in `DriverService.listDrivers()` via
`DriverProfile.user` being `FetchType.LAZY`.

**What's wrong**: the paginated query fetches `Trip` rows only. Mapping each
row to a `TripResponse` touches `trip.getRider()` and
`trip.getDriver().getUser()`, both lazy associations, each triggering its
own `SELECT`. A page of 20 trips with drivers assigned can produce roughly
1 (page query) + up to 40 additional queries.

**What a good fix looks like**: an entity-graph or `JOIN FETCH` query (the
repository already has `findByIdWithRiderAndDriver` as a reference pattern
for the single-trip case — the fix is to add an equivalent paginated
version, e.g. a `@Query` with `LEFT JOIN FETCH t.rider, t.driver d LEFT JOIN
FETCH d.user` combined with a `countQuery`, or a `@EntityGraph`). Acceptable
alternatives: DTO projection queries that select only the needed columns
directly.

**How to verify**: set `SHOW_SQL=true` (default in `application.yml`),
call `GET /api/trips?page=0&size=20` against seed data, count `SELECT`
statements in the log before/after.

---

### Bug 3 — Race condition on driver matching

**Location**: `backend/src/main/java/com/credx/dispatchhub/service/TripService.java`,
`acceptTrip()`.

**What's wrong**: classic check-then-act. `driver.getStatus() !=
DriverStatus.AVAILABLE` is checked, then `driver.setStatus(ON_TRIP)` is set
and saved — two separate steps with no locking in between. Two concurrent
`accept` calls for two different trips against the same driver can both pass
the check before either write commits, assigning the same driver to two
trips simultaneously.

**Notably**: `DriverProfile` already has a `@Version` column (see the
entity and `docs/DATABASE-SCHEMA.sql`) specifically for this, but
`acceptTrip()` doesn't rely on it to fail the losing transaction.

**What a good fix looks like**: either (a) let Spring's optimistic locking
do its job — make sure the read-then-write happens within a single
`@Transactional` boundary such that a concurrent modification triggers
`ObjectOptimisticLockingFailureException` on save, and handle that exception
(the `GlobalExceptionHandler` already maps `OptimisticLockingFailureException`
to a 409), or (b) use a pessimistic lock (`@Lock(LockModeType.PESSIMISTIC_WRITE)`
on a repository finder) around the read+update. Bonus: retry-on-conflict
logic, or a dedicated `findByIdForUpdate` repository method.

**How to verify**: fire two concurrent `POST /api/trips/{id1}/accept` and
`POST /api/trips/{id2}/accept` for the same driver (two REQUESTED trips) and
confirm only one succeeds; the other should get a 409, not silently succeed.

---

### Bug 4 — IDOR on trip view/cancel

**Location**: `backend/src/main/java/com/credx/dispatchhub/controller/TripController.java`,
`getTrip()` and `cancelTrip()`; backing logic in `TripService.getTripById()`
and `TripService.cancelTrip()`.

**What's wrong**: `GET /api/trips/{id}` is open to any authenticated user
regardless of role or trip ownership — any rider can view any other rider's
trip by guessing/incrementing IDs. `cancelTrip()` similarly only checks trip
state, never that the calling rider is `trip.getRider()` (for the
rider-initiated cancellation path) or that the calling driver is
`trip.getDriver()` (it does check driver ownership on the accept/arrive/
start/complete flows via `getOwnedTripForDriver`, but the shared
`cancelTrip` path skips that check entirely for the rider case).

**What a good fix looks like**: in `TripService.cancelTrip` (and arguably
`getTripById`), check the caller's role/id against `trip.getRider().getId()`
for `RIDER` callers, `trip.getDriver().getUser().getId()` for `DRIVER`
callers, and allow `ADMIN` unconditionally — throwing an
`AccessDeniedException` (already mapped to 403 in `GlobalExceptionHandler`)
otherwise. The controller passes `currentUser.id()` in already; the fix is
almost entirely in the service layer, plus possibly threading the caller's
role through so ADMIN can bypass.

**How to verify**: log in as `rider2`, call `GET /api/trips/{tripId}` for a
trip belonging to `rider1` — should now 403/404 instead of 200. Same for
cancel.

---

### Bug 5 — Validation gaps

**Location A**: `backend/src/main/java/com/credx/dispatchhub/dto/request/RegisterRequest.java`,
`phoneNumber` field — `@Pattern(regexp = "^\\+[1-9]\\d{9,14}$", ...)`.

**What's wrong**: requires a leading `+` and a full E.164-style number. Any
tester typing a US-style local number (`4155552671`, `(415) 555-2671`, `415-555-2671`)
gets rejected at registration with a message that doesn't explain the
expected format clearly (the field-level message says "must be a valid
international number" but doesn't show the expected pattern).

**What a good fix looks like**: either relax the pattern to accept common
formats and normalize server-side (strip non-digits, optionally prepend a
default country code), or keep strict E.164 validation but improve the
client-side hint/mask so users don't hit the rejection in the first place
(the frontend register form already has a `mat-hint` nudging `+14155552671`
format — a stricter fix would also add matching frontend validation so the
error surfaces before submission, not just after a 400).

**Location B**: `backend/src/main/java/com/credx/dispatchhub/dto/request/CompleteTripRequest.java`,
`finalFare` field.

**What's wrong**: no `@DecimalMin`/`@Positive` constraint at all — a driver
client (or anyone with a valid driver JWT) can `POST /api/trips/{id}/complete`
with `{"finalFare": -50.00}` and it will be persisted as-is.

**What a good fix looks like**: add `@DecimalMin(value = "0.0", inclusive = true)`
(or `@Positive`) to `finalFare`. Bonus: also validate it's not
unreasonably larger than the fare estimate (e.g. flag/cap at some multiple)
to catch fat-fingered entry, though that's beyond the minimum bar.

---

### Bug 6 — Frontend: fare estimate reactivity + missing error handling

**Location**: `frontend/src/app/features/trips/request-ride/request-ride.component.ts`.

**What's wrong (two related issues)**:
1. `ngOnInit()` calls `estimateFare()` exactly once, with hardcoded
   placeholder coordinates, and never re-subscribes when
   `pickupAddress`/`dropoffAddress` change. The fare preview is frozen after
   first load.
2. `submit()`'s `requestTrip(...).subscribe(...)` has a `next` handler but no
   `error` handler. `dropoffAddress` has no `Validators.required` on the
   Angular form, but the backend's `TripRequest.dropoffAddress` is
   `@NotBlank` — submitting with a blank dropoff address 400s server-side,
   and because there's no error callback, `submitting()` never resets to
   `false` and nothing is shown to the rider. The button just stays
   disabled/spinning forever.

**What a good fix looks like**:
1. Wire `this.form.valueChanges` (debounced, e.g. `debounceTime(400)`,
   `distinctUntilChanged()`) into a `switchMap` that re-calls
   `estimateFare()`, updating the `fareEstimate` signal reactively. Needs
   proper cleanup (`takeUntilDestroyed`) to avoid a leak — bonus points if
   the candidate notices the existing `trip-detail` component's
   `takeUntilDestroyed` pattern and reuses it here.
2. Add `Validators.required` to `dropoffAddress`, and add an `error`
   callback to the `submit()` subscription that resets `submitting.set(false)`
   and sets a user-visible error message (mirroring the pattern already used
   in `login.component.ts` / `register.component.ts`).

**How to verify**: edit either address field after the fare card renders and
confirm the estimate updates; submit with an empty dropoff address and
confirm a visible error appears instead of a stuck spinner.

---

### Bug 7 — Missing loading state

**Location**: `frontend/src/app/features/drivers/driver-list/driver-list.component.ts`.

**What's wrong**: no `loading` signal at all (contrast with
`TripListComponent`, which has one). The Material table renders with zero
rows until `listDrivers(...)` resolves, so on a slow network the page looks
broken/empty rather than loading.

**What a good fix looks like**: add a `loading` signal, set `true` before
the request and `false` in both `next`/`error`, and show a `mat-spinner` /
skeleton in the template while `loading()` is true — same pattern as
`TripListComponent` and `DashboardComponent`.

---

### Bug 8 — UI inconsistency

**Location**: `frontend/src/app/features/drivers/driver-list/driver-list.component.scss`.

**What's wrong**: uses raw pixel `margin-top`/`margin-bottom` instead of the
shared `--dh-spacing-*` custom properties defined in `src/styles.scss` and
used elsewhere (e.g. `dh-page`, `dh-card-grid`). Also: the driver table has
no "no data" empty state if the filtered result set is empty (contrast with
`TripListComponent`, which has a `dh-empty-state` block).

**What a good fix looks like**: swap the raw margins for the CSS custom
properties (`var(--dh-spacing-sm)`, etc.), and add an `@if (drivers().length
=== 0)` branch rendering a `.dh-empty-state` block, matching
`trip-list.component.html`.

---

### Bug 9 — Inefficient analytics aggregation

**Location**: `backend/src/main/java/com/credx/dispatchhub/service/AnalyticsService.java`,
`getTripsPerDriver()`, backed by `TripRepository.findAllForAnalytics()`.

**What's wrong**: loads every `Trip` row in the requested date range into
memory, then groups/sums in a Java `HashMap` with a manual loop, including
an extra `findByIdWithUser` repository call per distinct driver inside the
loop.

**What a good fix looks like**: push the aggregation into the database —
either a JPQL query returning a projection (`SELECT t.driver.id,
t.driver.user.fullName, COUNT(t), SUM(t.finalFare), AVG(t.finalFare) FROM
Trip t WHERE t.status = 'COMPLETED' AND t.requestedAt BETWEEN :from AND :to
GROUP BY t.driver.id, t.driver.user.fullName`) or a native SQL aggregate
query, mapped to `DriverTripStatsResponse` via a constructor expression or
a `@Query` interface projection.

**How to verify**: with SQL logging on, before the fix this endpoint issues
one query per driver in the result plus the bulk trip fetch; after the fix
it should be a single aggregate query.

---

### Bug 10 — Dead/legacy code

**Locations**:
- `@Deprecated` method still called: `TripService.getAllTripsForRiderUnpaged(Long)` —
  annotated `@Deprecated`, and the Javadoc claims "the admin rider trip
  history export script still calls it directly" but nothing in the shipped
  code actually calls it (candidates should notice it's genuinely dead and
  either remove it or note that the claimed caller doesn't exist — either
  read is acceptable; the point is noticing the smell).
- Unrouted Angular component: `frontend/src/app/features/shared/components/legacy-trip-card.component.ts`
  (`LegacyTripCardComponent`) — not imported by any other component and not
  referenced in `app.routes.ts`.
- Duplicate date-formatting helpers: `backend/src/main/java/com/credx/dispatchhub/util/DateTimeUtils.java#formatForDisplay`
  and `frontend/src/app/core/utils/date-format.util.ts#formatTripTimestamp`
  both format a timestamp for display, independently, with slightly
  different output formats (`MMM d, yyyy h:mm a` vs. `toLocaleString` with a
  different option set). This is a soft duplicate (backend/frontend split)
  rather than a same-language duplicate — the "real" duplication to look for
  is that both exist for the same purpose with no shared source of truth;
  candidates who find and reconcile/document this (e.g. picking one format
  and making sure both layers agree, or moving formatting fully to the
  frontend) get credit.

**What a good fix looks like**: remove or genuinely wire up the deprecated
method (don't just delete the annotation), delete or route the unused
component, and consolidate the duplicate formatting logic to a single
source of truth per layer.

---

### Bonus — SecurityConfig authorization gap

**Location**: `backend/src/main/java/com/credx/dispatchhub/config/SecurityConfig.java`.

**What's there**: `/api/trips/**` is authorized at the URL level only with
`.authenticated()` — no role restriction — because fine-grained trip
ownership needs to happen per-endpoint (a rider requests, a driver
accepts/completes, either can cancel). This by itself is a reasonable
design choice, *but* it means the URL-level filter chain provides no safety
net if a service-level check is missing or buggy — which is exactly what
Bug 4 is. Strong candidates may call this out explicitly as the root design
reason Bug 4 was possible, even though fixing Bug 4 only requires
service-layer changes, not `SecurityConfig` changes.

---

## 2. Expected Features (Missing Features)

| Feature | Where the stub lives | What "done" looks like |
|---|---|---|
| Nearby available drivers | `DriverService.findNearbyAvailableDrivers` (throws `UnsupportedOperationException`), `DriverController.findNearbyDrivers` (`GET /api/drivers/nearby`) | Bounding-box pre-filter + haversine distance filter/sort over `DriverProfileRepository.findAllAvailableForNearbySearch()` (or a new repository query), returned as a list of `DriverProfileResponse`, capped/sorted by distance. Controller should return `200` with the list instead of `204`. |
| Driver rating submission | `ReviewService.submitReview` (throws `UnsupportedOperationException`), `TripController.submitReview` (`POST /api/trips/{id}/review`) | Validates trip belongs to the calling rider and is `COMPLETED`, validates no existing review (friendly 409 via `DuplicateResourceException`, not a raw constraint violation), persists `Review`, recomputes `DriverProfile.rating` (e.g. running average) and bumps trip participants' `totalTrips` bookkeeping, returns `ReviewResponse`. |
| Admin force-cancel/reassign stuck trip | `AdminController.forceCancelTrip` (throws `UnsupportedOperationException`) | A service method (ideally on `TripService`, e.g. `forceCancelTrip(tripId, adminId)`) that bypasses the normal state-machine guard and force-transitions a stuck `ACCEPTED`/`ARRIVED`/`IN_PROGRESS` trip to `CANCELLED`, frees the assigned driver back to `AVAILABLE`, and records the transition in `TripStatusHistory` with a note indicating admin intervention. Reassignment to a new driver is a stretch version of this. |
| Driver "incoming trip request" page | `IncomingRequestComponent` (static placeholder) | Poll (or later WebSocket) for `REQUESTED` trips, render actionable cards, wire up Accept via `TripService.acceptTrip`. |
| Rider trip history page | `TripHistoryComponent` (static placeholder) | Call `TripService.getMyTrips(page, size, status)` (already implemented, backed by a working endpoint) and render a paginated list/table with links into trip detail — essentially `TripListComponent`'s pattern scoped to the rider. |
| Fare estimate reactivity | Same as Bug 6 above | See Bug 6 fix description. |

Rate limiting on trip request creation is explicitly **not** expected to be
implemented — it's listed only as an enhancement opportunity in the README.

---

## 3. Possible Bonus Implementations

Credit generously but do not require these:

- WebSocket/SSE-based live trip updates replacing the polling interval
  (there's a TODO in `TripDetailComponent` marking the intended integration
  point, and the `trip()` signal is already structured so a push-based
  update is a drop-in replacement for the polled one).
- Optimistic-lock retry logic on trip accept (auto-retry once on 409 before
  surfacing an error to the driver).
- Unit/integration tests, especially around the trip state machine and the
  fare calculation fix.
- Dockerfile / docker-compose for one-command local startup.
- Refresh-token flow instead of a single long-lived JWT.
- Rate limiting (e.g. bucket4j or a simple in-memory token bucket) on trip
  creation.
- Geocoding integration replacing the hardcoded placeholder coordinates in
  `RequestRideComponent`.

---

## 4. Scoring Rubric (out of 100)

| Category | Points | What to look for |
|---|---|---|
| **Functionality** (bug fixes + feature completion) | 35 | Are the fixes correct and complete, not just superficially patched? Do implemented features actually work end-to-end (backend + frontend where applicable)? |
| **Code Quality** | 20 | Does new/changed code match existing conventions (layering, naming, DTO usage)? Is it readable? Reasonable error handling? No copy-pasted hacks? |
| **UI/UX** | 10 | Do frontend fixes/features look and feel consistent with the rest of the app (spacing, loading states, empty states, error surfacing)? |
| **Security awareness** | 10 | Did they recognize and correctly fix the IDOR (#4) and/or the race condition (#3)? These are the two "sharpest" bugs — partial credit for identifying without fully fixing. |
| **Performance awareness** | 8 | Did they recognize and fix the N+1 (#2) and/or the in-memory aggregation (#9)? |
| **Innovation / Bonus work** | 7 | Extra polish, bonus features, tests, tooling beyond the minimum ask. |
| **Documentation / Communication** | 5 | Commit messages, PR description, any notes explaining tradeoffs or what was left incomplete and why. |
| **Deployment readiness** | 5 | Does the app still build/run cleanly after their changes? No leftover broken imports, no console errors on the happy path. |
| **Total** | **100** | |

Suggested cutoffs (adjust per cohort): 80+ exceptional, 65-79 strong hire
signal, 50-64 promising but gaps, below 50 struggled significantly with the
time box.

---

## 5. Common Mistakes Candidates Make

- **Fixing the haversine bug by scaling the output** (multiplying by a
  constant "fudge factor") instead of actually converting to radians. Looks
  right for one test case, wrong in general — check they used
  `Math.toRadians`.
- **"Fixing" the race condition by adding `synchronized`** to the service
  method. Works for a single JVM instance, doesn't hold up across multiple
  app instances / doesn't leverage the `@Version` column already in the
  schema. Acceptable as a partial answer, not full credit.
- **Fixing the IDOR by adding `@PreAuthorize` role checks only** (e.g.
  `hasRole('RIDER')`) without checking *ownership* — this doesn't actually
  fix the bug, since any rider can still access any other rider's trip.
- **Solving N+1 by just removing pagination** or fetching everything eagerly
  by default on the entity (`FetchType.EAGER` on `Trip.rider`/`Trip.driver`)
  instead of a targeted fetch-join query — trades one performance problem
  for another (always joins even when unneeded) and can break other queries.
- **Not noticing the frontend fare-estimate bug requires two separate
  changes** (reactivity + validators/error handling) — many candidates fix
  one and consider it done.
- **Spending disproportionate time on the missing features** (nearby
  drivers, ratings, force-cancel) at the expense of the higher-weighted
  security/race-condition bugs. Time management is itself a signal.
- **Not running the app at all** and submitting changes that don't compile —
  always sanity check the build.

---

## 6. Estimated Completion Time per Task

Assuming a 2.5–3 hour window and a candidate working alone:

| Task | Est. time |
|---|---|
| Read README + get backend/frontend running locally | 20-30 min |
| Bug 1 — haversine fix | 10-15 min |
| Bug 2 — N+1 fix | 20-30 min |
| Bug 3 — race condition fix | 25-40 min |
| Bug 4 — IDOR fix | 20-30 min |
| Bug 5 — validation fixes (both) | 15-20 min |
| Bug 6 — fare reactivity + error handling | 25-35 min |
| Bug 7 — loading state | 10 min |
| Bug 8 — UI consistency | 10-15 min |
| Bug 9 — analytics aggregation query | 20-30 min |
| Bug 10 — dead code cleanup | 10-15 min |
| Nearby drivers feature | 30-45 min |
| Rating submission feature | 30-45 min |
| Force-cancel admin feature | 20-30 min |
| Incoming request page | 30-45 min |
| Trip history page | 20-30 min |

A realistic, well-managed run in 2.5-3 hours: get the app running, fix most
or all of the 10 bugs, and complete 1-2 of the five missing features. Full
completion of everything is not expected and would typically take 6-8+
hours.

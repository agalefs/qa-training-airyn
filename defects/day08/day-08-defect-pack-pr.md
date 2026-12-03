# Day 8 — Defect Pack (Parts 1 & 2)

## Part 1 — Severity and Priority

**Who confirms priority:** QA proposes severity and priority, while the **Product Owner / Product Manager** (alongside the Engineering Manager / Tech Lead when technical or release trade-offs apply) confirms final priority and scheduling.

**Context:** RentRight has 14 branches. About 400 rentals a week. A contractor pilot starts in two weeks. Card payments are third party.

| # | Defect | Severity | Reason (Severity) | Priority | Reason (Priority) | Confirmed By |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| 1 | The company name is misspelled ("RentRite") in the header of the invoice PDF every customer receives. | Low | Cosmetic brand typo on outgoing invoices; billing math and data integrity are unaffected. | Medium | Appears on every customer invoice across 14 branches, creating brand trust friction before the contractor pilot. | Product Owner / PM |
| 2 | A logged-in customer can cancel another customer's reservation by changing the rental ID in the request. Found by a tester, not reported by any customer. | High | Broken access control (IDOR/BOLA) allowing unauthorized modification of another user's booking, though no data corruption or payment loss is stated. | Urgent | Cross-account authorization flaw poses a serious security and privacy risk ahead of the contractor pilot in two weeks. | Product Owner / PM & Eng Manager |
| 3 | 3-day rentals are charged with no discount. The spec says 10%. Every 3-6 day rental is wrong in the first 2 days of the band. | High | Direct pricing calculation error affecting customers in the lower half of the 3–6 day rental tier. | High | Overcharges customers on ~400 weekly rentals and requires pricing verification before the contractor pilot launches. | Product Owner / PM |
| 4 | The monthly report takes 9 seconds the first time it runs on the 1st of the month and 1 second afterwards. Used by 6 people. | Low | Slow initial cold-cache report generation, but completes reliably and drops to 1s thereafter for a small internal group. | Low | Only 6 internal users are affected once a month, with no customer-facing or pilot-blocking impact. | Product Owner / PM |
| 5 | Rentals returned just after midnight UTC are charged one late day too many. Customers have complained twice by phone. | High | Incorrect late-fee billing caused by UTC vs. local/business time handling, resulting in customer overcharges. | High | Already triggered two customer phone complaints and risks ongoing billing disputes across 14 branches. | Product Owner / PM |
| 6 | On iPad Safari, the date picker defaults to last month. Only branch 9 uses iPads. Typing the date works. | Low | Minor UI default date issue on one browser/device type with a clean manual workaround. | Low | Isolated to Branch 9 iPad users and bypassable by typing the date, so it does not block release. | Product Owner / PM |
| 7 | The counter app freezes when the barcode scanner sends a trailing newline. It happens on every scan at branches 3 and 11. Clerks restart the app and type the code by hand, about 2 minutes per customer. | High | Application freeze on every barcode scan that halts counter workflow until restart and manual entry. | Urgent | Hits every scan at Branches 3 and 11 (~2 min delay per customer across ~400 weekly rentals) and disrupts counter throughput before the pilot. | Product Owner / PM & Eng Manager |
| 8 | Two customers can reserve the same excavator if they book within the same second. Seen once in 6 months. Two customers arrived for the same machine. | High | Race condition allowing double-booking of high-value equipment, causing two customers to arrive for one unit. | High | Rare in current volume (once in 6 months), but high operational impact if concurrency rises during the upcoming contractor pilot. | Product Owner / PM & Eng Manager |

### Two Defects to Raise Today (Cliq Messages)

#### 1. Defect #7 — Counter App Freeze on Scanner Trailing Newline
> **Urgent — Counter app freezes on every barcode scan (Branches 3 & 11)**
>
> **Severity:** High | **Proposed Priority:** Urgent (for PO/EM confirmation)
>
> When the barcode scanner sends a trailing newline, the counter app freezes on every scan at Branches 3 and 11. Clerks have to restart the app and key codes manually (~2 mins/customer), which will slow counter operations across our ~400 weekly rentals and hurt the contractor pilot in two weeks.
>
> Repro details and logs are attached—can we prioritize a fix today?

#### 2. Defect #2 — Cross-Customer Reservation Cancellation (IDOR)
> **Urgent — Logged-in user can cancel another user's rental via rental ID**
>
> **Severity:** High | **Proposed Priority:** Urgent (for PO/EM confirmation)
>
> Testing found that an authenticated customer can cancel another customer's reservation by changing the rental ID in the request. Even without customer reports yet, cross-account cancellation is a major security/trust risk ahead of our contractor pilot in two weeks.
>
> Full request/response evidence is logged—let's confirm Urgent priority and get this patched right away.

---

## Part 2 — Rewritten Bug Reports

### Report A — Broken Object-Level Authorization on `POST /rentals/{id}/cancel`

* **Title:** Authenticated customer `ana` (`C-1`) can cancel a `Reserved` rental owned by `ben` (`C-2`) via `POST /rentals/{id}/cancel`
* **Environment:**
  * **Build:** RentRight Equipment Rentals API `v1.4` (`GET http://localhost:4020/health` returns `{"status":"ok","version":"1.4"}`)
  * **User & Role:** `ana` (password `Ana#2026`, role `customer`, `customerId: "C-1"`) targeting a reservation owned by `ben` (password `Ben#2026`, role `customer`, `customerId: "C-2"`)
  * **Browser / Tool:** Postman (HTTP requests with `Authorization: Bearer <token>` and `Content-Type: application/json`)
  * **Time Zone:** Branch time zone `America/Chicago` / server UTC (`X-Test-Now: 2026-11-05T12:00:00Z`)
* **Steps with Exact Data:**
  1. Reset seed state via `POST http://localhost:4020/test/reset`.
  2. Authenticate as `ben` (`POST http://localhost:4020/auth/login` with body `{"username":"ben","password":"Ben#2026"}`) and create a `Reserved` rental (`POST http://localhost:4020/rentals` with body `{"customerId":"C-2","itemId":"I-2","startDate":"2026-11-10","days":2}`, header `X-Test-Now: 2026-11-05T12:00:00Z`). Note the returned rental ID (e.g., `R-1006`).
  3. Authenticate as `ana` (`POST http://localhost:4020/auth/login` with body `{"username":"ana","password":"Ana#2026"}`) and extract `ana`'s Bearer token.
  4. As `ana`, send `POST http://localhost:4020/rentals/R-1006/cancel` with header `Authorization: Bearer <ana_token>` and `X-Test-Now: 2026-11-05T12:00:00Z`.
* **Expected Result:** Per **Rule X1** (*"Only the owning customer, an admin or a clerk may cancel. Another customer gets 403"*), **Rule A3** (*"A valid token that is not allowed to do the action returns 403"*), and **Rule A4** (*"customer: only their own rentals (read, create, cancel)"*), the API returns HTTP `403 Forbidden` and `ben`'s rental (`R-1006`) remains in `Reserved` status.
* **Actual Result:** The API accepts `ana`'s request with HTTP `200 OK`, cancels `ben`'s reservation (`R-1006`), changes its status to `Cancelled`, and computes a refund for a rental `ana` does not own.
* **How Often:** 100% reproducible whenever an authenticated customer sends `POST /rentals/{id}/cancel` with another customer's `Reserved` rental ID.
* **Evidence to Attach:**
  * Postman request/response export showing `POST /auth/login` (`ana` and `ben`), `POST /rentals` (`C-2`), and `POST /rentals/R-1006/cancel` authenticated as `ana` returning `200` instead of `403`.
  * `GET /rentals/R-1006` (as `admin` or `ben`) before and after showing status transition from `Reserved` to `Cancelled`.
* **Scope:** Other endpoints accepting `{id}`—specifically `GET /rentals/{id}` and `GET /rentals/{id}/invoice` (governed by **Rule G1**) and `POST /rentals` (`customerId` check under **Rule C1**)—should be verified to ensure `rental.customerId === token.customerId` is enforced consistently across all customer-scoped routes.
* **Severity:** High

---

### Report B — Off-by-One Late-Day Billing for Returns Shortly After `00:00 UTC`

* **Title:** `POST /rentals/{id}/return` charges one extra late day when `returnedAt` falls shortly after `00:00 UTC`
* **Environment:**
  * **Build:** RentRight Equipment Rentals API `v1.4` (`GET http://localhost:4020/health` returns `{"status":"ok","version":"1.4"}`)
  * **User & Role:** `clerk1` (password `Clerk#2026`, role `clerk`) and `admin` (password `Admin#2026`, role `admin`)
  * **Browser / Tool:** Postman / HTTP client (`Authorization: Bearer <token>`, `Content-Type: application/json`)
  * **Time Zone:** Branch time zone `America/Chicago` (`UTC-6` in November) vs. UTC timestamps (`dueAt` at `23:00 UTC` and `returnedAt` just after `00:00 UTC`)
* **Steps with Exact Data:**
  1. Reset seed state via `POST http://localhost:4020/test/reset`.
  2. Log in as `admin` (`POST http://localhost:4020/auth/login` with `{"username":"admin","password":"Admin#2026"}`) and `clerk1` (`{"username":"clerk1","password":"Clerk#2026"}`).
  3. Create a 1-day rental for `C-1` (`POST http://localhost:4020/rentals` with header `X-Test-Now: 2026-11-05T12:00:00Z` and body `{"customerId":"C-1","itemId":"I-2","startDate":"2026-11-10","days":1}`). Per **Rule C5**, `dueAt` is `2026-11-11T23:00:00Z` (`17:00 America/Chicago`) and `dailyRate` for `I-2` (Concrete mixer) is `85.00`.
  4. Move the rental to `Active` (`PATCH http://localhost:4020/rentals/{id}/status` with `{"status":"Active"}`).
  5. Return the rental just after `00:00 UTC` on the next UTC calendar date—for example, `POST http://localhost:4020/rentals/{id}/return` with body `{"returnedAt":"2026-11-12T00:05:00Z"}` (which is `18:05 America/Chicago` on `2026-11-11`, 1 hour and 5 minutes after `dueAt` and still inside the 2-hour grace window ending `2026-11-12T01:00:00Z`).
  6. Also check `GET http://localhost:4020/rentals/{id}/invoice` after the return.
* **Expected Result:**
  * Per **Rule C5** (`dueAt = startDate + days` at `23:00 UTC` $\rightarrow$ `2026-11-11T23:00:00Z`), **Rule T2** (*"There is a 2-hour grace period after `dueAt`. A return is late only if it is strictly after `dueAt + 2 hours`"* $\rightarrow$ grace ends at `2026-11-12T01:00:00Z`), and **Rule T3** (*"`daysLate` = number of started 24-hour periods after the end of grace (a late return is at least 1). `lateFee = daysLate x 15% x dailyRate`, counting at most 3 days"*):
    * Returning at `2026-11-12T00:05:00Z` is within the 2-hour grace period and must return `daysLate: 0`, `lateFee: 0.00`.
    * Returning at `2026-11-12T01:05:00Z` (5 minutes after grace ends) must return `daysLate: 1`, `lateFee: 12.75` (`1 x 0.15 x 85.00`), not `daysLate: 2`.
  * *(Note for PO/Dev alignment: **Rule C3** evaluates `startDate` in `America/Chicago`, whereas **C5/T2/T3** define `dueAt` in UTC; verify date comparison does not truncate timestamps to UTC midnight `00:00Z` when computing elapsed late days.)*
* **Actual Result:** Returns processed shortly after `00:00 UTC` are charged **one extra late day** (`daysLate` incremented by +1, adding an extra `15% x dailyRate` = `$12.75` on `I-2` or `$48.00` on `I-1`), and `GET /rentals/{id}/invoice` reflects the inflated `lateFee` and `balance`.
* **How Often:** 100% reproducible whenever `returnedAt` crosses the `00:00 UTC` date boundary; two customers have already called to report overcharges.
* **Evidence to Attach:**
  * Postman request/response logs for `POST /rentals`, `PATCH /rentals/{id}/status`, `POST /rentals/{id}/return` (`returnedAt: "2026-11-12T00:05:00Z"` and `"2026-11-12T01:05:00Z"`), and `GET /rentals/{id}/invoice`.
* **Scope:** Any UTC date-boundary subtraction or ceiling calculation across `POST /rentals/{id}/return` (**T2**, **T3**), `POST /rentals/{id}/cancel` refund windows before `startDate 14:00 UTC` (**X3**), and `America/Chicago` vs. UTC date handling (**C3**, **C5**).
* **Severity:** High

---

### Report C — `GET /reports/monthly` Throughput Saturation and Latency Spike Under Concurrent Load (Ticket 441)

* **Title:** `GET /reports/monthly` saturates at ~25 req/s and degrades from ~40 ms to ~602 ms median / 660 ms p95 at 40 concurrent users (Ticket 441)
* **Environment:**
  * **Build:** RentRight Equipment Rentals API `v1.4` running on `http://localhost:4020` (`node server.js`, Node.js 18+)
  * **User & Role:** `admin` (password `Admin#2026`, role `admin`) calling `GET /reports/monthly?month=2026-10` with `Authorization: Bearer <token>`
  * **Browser / Tool:** Apache JMeter `5.6.3` (`day07-monthly-report-clean.jmx`, `HttpClient4` with Keep-Alive, `10s` ramp-up, `60s` duration, `1000 ms` Constant Timer think time) on Windows (co-located on `localhost`)
  * **Time Zone:** Local machine time zone (`America/Chicago` / UTC)
* **Steps with Exact Data:**
  1. Start the RentRight server (`node server.js` on port `4020`).
  2. Run `day07-monthly-report-clean.jmx` in non-GUI mode across five step loads (`threads` = `1`, `5`, `10`, `20`, `40`; `rampup=10`; `duration=60`; `think_ms=1000`; `MONTH=2026-10`):
     * Each step executes `POST /test/reset` once in `setUp`, logs in once per virtual user via `POST /auth/login` (`{"username":"admin","password":"Admin#2026"}`), and loops `GET http://localhost:4020/reports/monthly?month=2026-10` with `1000 ms` think time.
  3. Compare latency (`elapsed`) and steady-state throughput (`t >= 10s`) across `step1-1u.jtl`, `step2-5u.jtl`, `step3-10u.jtl`, `step4-20u.jtl`, and `step5-40u.jtl`.
* **Expected Result:** Per **Rule P1**, `GET /reports/monthly?month=YYYY-MM` must maintain `p95 < 300 ms` and `error rate < 1%` at `10` concurrent users, and scale without severe request queueing or cross-endpoint starvation as concurrency increases.
* **Actual Result:**
  * **1–20 users:** Meets **Rule P1** (`10` users: `p95 = 47.0 ms`, `0.00%` error rate, `9.68 req/s` steady-state; `20` users: `p95 = 43.0 ms`, `19.18 req/s` steady-state).
  * **32–40 users (`step5-40u.jtl`, 1,387 samples):** Latency begins climbing at `32–33` active threads (`median = 73–105.5 ms`) in quantized `~40 ms` steps (`40 ms` $\rightarrow$ `80 ms` $\rightarrow$ `120 ms` $\rightarrow$ `160 ms` $\rightarrow$ `200 ms`) and hits a hard throughput ceiling of **`~24.7–25.0 req/s`** at `40` users, pushing `GET /reports/monthly` to **`602.0 ms` median, `550.60 ms` mean, `660.0 ms` p95, and `716 ms` max** (`0.00%` HTTP errors).
  * During the `40`-user ramp-up, `POST /auth/login` also degrades from `3–4 ms` median to `40.5 ms` median / `512.4 ms` `p95` / `609 ms` max, indicating single-process / event-loop contention.
* **How Often:** 100% reproducible at `40` concurrent users (`step5-40u.jtl`); does not trigger at `1–20` users on the small post-reset dataset (`222-byte` response payload).
* **Evidence to Attach:**
  * JMeter test plan: `day07-monthly-report-clean.jmx`
  * Raw JMeter result logs: `step1-1u.jtl`, `step2-5u.jtl`, `step3-10u.jtl`, `step4-20u.jtl`, `step5-40u.jtl`
  * Load test analysis report: `performance/day07-load-report.md`
* **Scope:** Single-threaded Node.js event-loop blocking or synchronous aggregation inside `GET /reports/monthly` degrades concurrent endpoints on the same server instance (such as `POST /auth/login` and `GET /rentals`) and will saturate below `25` users once production-sized multi-month rental data replaces the small seed dataset.
* **Severity:** Medium *(meets Rule P1 at 10 users with 47 ms p95, but degrades sharply past ~25–32 concurrent users)*
# Day 8 Defect Isolation: Stale Invoice State After Late Rental Return (`GET /rentals/:id/invoice`)

* **Target Endpoint:** `GET /rentals/:id/invoice`
* **Environment:** RentRight v1.4 Sandbox (`http://localhost:4020`, `baseUrl` environment variable)
* **Defect ID / Reference:** `RR-801` (Invoice stale after `POST /rentals/:id/return`)
* **Severity / Priority:** High / P1 (Financial calculation & billing accuracy defect)
* **Reproducibility:** Deterministic — **15 / 15 runs (100%)** across 5-iteration and 10-iteration Newman/Postman runner exports (`5-run-results.json`, `10-run-results.json`)

## 1. Problem Summary

When an active rental is returned late via `POST /rentals/:id/return`, the return endpoint accurately transitions the rental to `"Returned"` and calculates the late fee (`daysLate: 1`, `lateFee: 12.75`). However, subsequent calls to `GET /rentals/:id/invoice` return stale pre-return data (`status: "Active"`, `lateFee: 0`, `balance: 68`) instead of reflecting the updated late fee and balance (`80.75`).

> **Test Script Observation:** In the Postman runner logs, `pm.test` assertions passed (`45/45` in the 5-run export; `90/90` in the 10-run export) only because the assertion script derived `expectedBal` from the response's own `inv.lateFee` (`inv.rentalTotal - inv.deposit + inv.lateFee`), masking the stale `lateFee: 0` and `status: "Active"` fields.

## 2. Four Hypotheses

1. **H1 — Asynchronous / Eventual Consistency Delay (Race Condition on Read):**
   `POST /rentals/:id/return` updates the rental record and triggers an async invoice recalculation or cache invalidation that has not completed by the time Step 7 executes (\~1–2 ms later).
2. **H2 — Unpersisted / Decoupled Invoice Projection (`POST /return` does not sync Invoice state):**
   `POST /rentals/:id/return` computes `daysLate` and `lateFee` in the return response payload (or updates only the rental status) without persisting `lateFee` and `status` into the data store/projection read by `GET /rentals/:id/invoice`.
3. **H3 — In-Memory / HTTP Read Cache Keyed on `rentalId`:**
   Calling `GET /rentals/:id/invoice` while the rental is `Active` (Step 5) caches the invoice response (`lateFee: 0`, `balance: 68`, `status: "Active"`), and `POST /rentals/:id/return` fails to invalidate that cache entry.
4. **H4 — Cross-Iteration State Contamination / Missing Sandbox Reset:**
   Leftover rental records or un-reset state across repeated runner iterations cause `GET /rentals/:id/invoice` to read stale data from an earlier execution.

## 3. Experiment Logs

All experiments were executed via Postman Collection Runner (`Day 8 - Invoice Isolation (GET /rentals/:id/invoice)`) against `http://localhost:4020` with a clean `POST /test/reset` at the start of every iteration.

### Experiment 1: Immediate vs. Repeat Read After Return (Testing H1 — Timing / Eventual Consistency)

* **Setup:** Execute `POST /rentals/R-1006/return` with `{"returnedAt":"2026-11-08T02:00:00Z"}` (Step 6), followed immediately by `GET /rentals/R-1006/invoice` (Step 7) and a second sequential `GET /rentals/R-1006/invoice` (Step 8), then `PATCH /rentals/R-1006/late-fee` (Step 9) and a third `GET /rentals/R-1006/invoice` (Step 10).
* **Observed Responses (Consistent across all 15 iterations):**
  * **Step 6 (`POST /rentals/R-1006/return` — `200 OK`):**
    ```json
    {"id":"R-1006","status":"Returned","daysLate":1,"lateFee":12.75}
    ```
  * **Step 7 (`GET /rentals/R-1006/invoice` — `200 OK`, +1–2 ms):**
    ```json
    {"rentalId":"R-1006","rentalTotal":85,"deposit":17,"lateFee":0,"balance":68,"status":"Active"}
    ```
  * **Step 8 (`GET /rentals/R-1006/invoice` repeat read — `200 OK`, +2–4 ms):**
    ```json
    {"rentalId":"R-1006","rentalTotal":85,"deposit":17,"lateFee":0,"balance":68,"status":"Active"}
    ```
  * **Step 10 (`GET /rentals/R-1006/invoice` post-waiver — `200 OK`):**
    ```json
    {"rentalId":"R-1006","rentalTotal":85,"deposit":17,"lateFee":0,"balance":68,"status":"Active"}
    ```
* **Result:** Even after multiple sequential round-trips (Steps 7, 8, 9, and 10), `status` remains `"Active"` and `lateFee` never updates to `12.75`. **H1 is ruled out.**

### Experiment 2: Multi-Iteration Determinism & Sandbox Reset Verification (Testing H4 — State Pollution)

* **Setup:** Run the full isolated flow (`Login` → `POST /test/reset` → `Create` → `Active` → `Invoice` → `Return Late` → `Invoice #1` → `Invoice #2` → `Waive` → `Invoice #3`) in two separate batch runs:
  * **Batch A (`5-run-results.json`):** 5 iterations, 50 total requests (`avg: 2.28 ms`, `min: 1 ms`, `max: 30 ms`).
  * **Batch B (`10-run-results.json`):** 10 iterations, 100 total requests (`avg: 1.63 ms`, `min: 1 ms`, `max: 34 ms`).
* **Observed Responses:**
  * Every iteration reset cleanly (`POST /test/reset` → `200 OK`) and created fresh rental `R-1006` (`POST /rentals` → `201 Created`).
  * **Batch A Failure Rate (Step 7 & Step 8 stale invoice):** `5 / 5` iterations (`100%`).
  * **Batch B Failure Rate (Step 7 & Step 8 stale invoice):** `10 / 10` iterations (`100%`).
* **Result:** The defect is 100% deterministic from Iteration 1 onward and is unaffected by sandbox resets. **H4 is ruled out.**

### Experiment 3: Comparing Active Invoice vs. Post-Return Invoice Payloads (Testing H2 & H3)

* **Setup:** Compare Step 5 (`GET /rentals/R-1006/invoice` while `Active`) against Step 7 (`GET /rentals/R-1006/invoice` after `Returned`).
* **Observed Responses:**
  * **Step 5 (Before Return):** `{"rentalId":"R-1006","rentalTotal":85,"deposit":17,"lateFee":0,"balance":68,"status":"Active"}`
  * **Step 7 (After Return):** `{"rentalId":"R-1006","rentalTotal":85,"deposit":17,"lateFee":0,"balance":68,"status":"Active"}`
* **Result:** The invoice endpoint returns the exact initial `Active` snapshot even after `POST /rentals/R-1006/return` returns `status: "Returned"` and `lateFee: 12.75`. This isolates the root cause to **H2** (the invoice handler/query fails to read updated `lateFee` and `status` persisted by the return workflow) or **H3** (uninvalidated read cache from Step 5).

## 4. Minimal Reproduction Steps

Only **6 requests** against `http://localhost:4020` are required to deterministically reproduce the defect from a clean state:

1. **Authenticate as Admin:**
   ```http
   POST http://localhost:4020/auth/login
   Content-Type: application/json

   {"username": "admin", "password": "Admin#2026"}
   ```
2. **Reset Sandbox State:**
   ```http
   POST http://localhost:4020/test/reset
   Authorization: Bearer {{adminToken}}
   ```
3. **Create 1-Day Rental (`dailyRate: 85`, `deposit: 17`, `dueAt: 2026-11-07T23:00:00.000Z`):**
   ```http
   POST http://localhost:4020/rentals
   Authorization: Bearer {{adminToken}}
   Content-Type: application/json

   {"customerId": "C-1", "itemId": "I-2", "startDate": "2026-11-06", "days": 1}
   ```
   *(Capture `id` -> `R-1006`)*
4. **Transition Rental to Active:**
   ```http
   PATCH http://localhost:4020/rentals/R-1006/status
   Authorization: Bearer {{adminToken}}
   Content-Type: application/json

   {"status": "Active"}
   ```
5. **Return Rental 1 Day Late:**
   ```http
   POST http://localhost:4020/rentals/R-1006/return
   Authorization: Bearer {{adminToken}}
   Content-Type: application/json

   {"returnedAt": "2026-11-08T02:00:00Z"}
   ```
   * **Actual Response (`200 OK`):** `{"id":"R-1006","status":"Returned","daysLate":1,"lateFee":12.75}`
6. **Fetch Rental Invoice:**
   ```http
   GET http://localhost:4020/rentals/R-1006/invoice
   Authorization: Bearer {{adminToken}}
   ```
   * **Expected Response (`200 OK`):**
     ```json
     {
       "rentalId": "R-1006",
       "rentalTotal": 85,
       "deposit": 17,
       "lateFee": 12.75,
       "balance": 80.75,
       "status": "Returned"
     }
     ```
   * **Actual Response (`200 OK`):**
     ```json
     {
       "rentalId": "R-1006",
       "rentalTotal": 85,
       "deposit": 17,
       "lateFee": 0,
       "balance": 68,
       "status": "Active"
     }
     ```

## 5. Ruled-Out Causes

* **Flaky / Intermittent Race Condition (H1):** Ruled out. Step 7 and repeat-read Step 8 fail identically across 15/15 iterations (`100%`), and later reads in Step 10 still show `status: "Active"`.
* **Cross-Test Data Contamination / Missing Reset (H4):** Ruled out. Every iteration begins with `POST /test/reset` (`200 OK`) and creates a clean `R-1006` instance (`201 Created`).
* **Late Fee Calculation Logic in `/return`:** Ruled out. `POST /rentals/:id/return` accurately computes `daysLate: 1` and `lateFee: 12.75` (`15%` of `$85` daily rate); the bug is strictly isolated to `GET /rentals/:id/invoice` not reflecting the post-return state.
* **Authorization / Token Expiry:** Ruled out. All requests authenticate cleanly with a fresh `adminToken` and return `200`/`201`.

## 6. Recommended Fix & Test Hardening

1. **Application Fix (`GET /rentals/:id/invoice` & `POST /rentals/:id/return`):**
   Ensure `POST /rentals/:id/return` persists `lateFee` and `status: "Returned"` to the backing rental record (and invalidates any invoice cache entry for `:id`), and ensure `GET /rentals/:id/invoice` computes `balance = rentalTotal - deposit + (lateFeeWaived ? 0 : lateFee)` directly from the current persisted rental state.
2. **Postman Assertion Fix:**
   Update Step 7 and Step 8 test scripts to explicitly assert `pm.expect(inv.status).to.eql('Returned')` and `pm.expect(inv.lateFee).to.eql(12.75)` (rather than trusting `inv.lateFee` from the response body to calculate `expectedBal`).
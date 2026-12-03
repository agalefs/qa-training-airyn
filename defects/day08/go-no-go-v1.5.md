# Go / No-Go Release Memo — RentRight v1.5 (`1.5.0-rc2`)

**To:** Priya (Product Manager), Engineering, QA, Support, Marketing  
**Date:** Day 8 (Pre-Friday Release / Pre-Monday Contractor Pilot)  
**Target Release:** Friday (`1.5.0-rc2`) | **Contractor Pilot (3 firms):** Monday after release  

---

## Tested vs. Not Tested

The test run covered core manual regression and new-feature workflows on staging (`America/Chicago`) using Chrome 120, including access-control checks and a SQL check on returned rentals. Taken together, the results show that basic happy-path workflows generally function under a single desktop browser, but coverage is incomplete and uneven: a meaningful share of checks failed or stalled on known defects, and several critical workflows never ran at all.

Specifically, testing left major blind spots right before a contract-signing pilot:
- **Untested pilot and billing/notification paths:** Contractor-credit behavior had no staging test customer to exercise it, promo-code stacking and 24-hour email reminders were skipped, and damage-charge verification stalled behind an open rounding bug.
- **Unverified post-upgrade & clock/load behavior:** A web framework upgrade merged two days ago landed after most regression tests had already completed, a slow monthly report was not retested, load testing has not been revisited since v1.2, and staging runs on `America/Chicago` rather than production `UTC`.
- **Unreliable data/sign-off signal:** The teammate's SQL check on returned rentals contains a flawed `late_fee >= 0` condition (which flags normal non-negative amounts rather than isolating invalid rows) and only inspects one table/status on staging, so it does not confirm invoice, waiver, or production accuracy.

---

## Ranked Risks (Who Is Affected & How Badly)

1. **Cross-Customer Reservation Cancellation (`DEF-305`, PM-deferred to 1.5.1)**
   - **Who is affected:** All customers and the 3 incoming contractor firms (whose reservations could be cancelled by another user), plus Support handling disputes.
   - **How badly:** **Severe.** This is a broken access-control flaw, not a non-visible issue; even a single unauthorized cancellation damages customer trust, disrupts bookings, and creates immediate security and contract friction.
2. **Incorrect Billing, Discounts & Post-Waiver Fees (`DEF-301`, `DEF-309`, `DEF-317`, `DEF-320` + blocked/unrun cases)**
   - **Who is affected:** Renters, the 3 contractor firms signing contracts at pilot start, and Support (already facing high late-fee call volume).
   - **How badly:** **High.** Missing 3-day discounts, wrong cent rounding on damage charges, duplicate promo-code acceptance, and a stale late fee appearing after a waiver (closed as "Cannot Reproduce" without steps) directly cause billing disputes and will compound already-elevated support call volume.
3. **Timezone Offset & Staging-vs.-Production Clock Drift (`DEF-311`, `America/Chicago` vs. `UTC`)**
   - **Who is affected:** Texas customers and users relying on time-based reminders, cutoffs, or timestamps.
   - **How badly:** **Moderate to High.** A 6-hour reminder discrepancy and running staging on a different clock than production `UTC` mean timing bugs can surface unexpectedly in live operations.
4. **Unverified Post-Framework Upgrade, Slow Reporting & Missing Load Data (Change 8, `DEF-314`, v1.2 load baseline)**
   - **Who is affected:** All users on Chrome 120 (and untested browsers/devices), plus staff running the 11-second monthly per-item report under real load.
   - **How badly:** **Moderate.** Shipping a late framework merge without fresh regression, alongside an 11-second report and outdated load data, risks sluggish performance or regressions once pilot and production traffic hit.
5. **Unexercised Contractor-Credit & Reminder Flows (4 contractor-credit + 5 reminder cases not run)**
   - **Who is affected:** Pilot contractor firms and customers expecting reminder emails.
   - **How badly:** **Moderate.** Onboarding paying contractor firms onto untested credit logic and unverified reminder timers invites avoidable day-one surprises.

---

## Recommendation & Conditions

**Recommendation: NO-GO for Friday (`1.5.0-rc2` should be held, and the Monday contractor pilot should not launch on unverified billing/access-control behavior).**

We should only move to **GO** once these conditions are met:
1. **`DEF-305` is fixed and verified** so no user can cancel another user's reservation (and deferral to 1.5.1 is withdrawn).
2. **`DEF-301` is merged and verified**, and **high-impact billing/rounding/waiver issues (`DEF-309`, `DEF-317`, and `DEF-320` with clear reproduction steps)** are resolved or explicitly accepted with documented customer/support mitigations.
3. **Targeted checks pass after Change 8**, staging test data is set up to run the contractor-credit cases, and timezone (`UTC` vs. `America/Chicago`) and `DEF-314` report performance are reviewed with clear risk ownership.

---

## Options for the Product Manager

1. **Option A — Hold Friday Release Until Exit Conditions Are Met (Recommended)**
   - *Trade-off:* Delays the Friday launch and potentially shifts the Monday pilot start or contract-signing timing with Marketing and the 3 firms, but prevents security, billing, and support escalations on day one.
2. **Option B — Ship Friday with a Scoped Patch & Explicit Risk Sign-Off**
   - *Trade-off:* Merges `DEF-301` and `DEF-305` first, re-runs targeted checks, and formally documents known remaining items with Support/Marketing playbooks; keeps momentum closer to schedule, but still carries risk from unrun contractor/reminder cases, timezone differences, and open billing/performance items.
3. **Option C — Proceed with Friday Release & Monday Pilot As-Is**
   - *Trade-off:* Preserves the Friday date and Monday pilot calendar without delay, but exposes customers and new contractor firms to cross-account cancellation and billing/late-fee errors while straining an already overloaded support team.

---

## Decision Ownership

**Priya (Product Manager)** owns the final release decision as decision owner, in coordination with Engineering/QA on technical readiness and Support/Marketing on customer and pilot impact.

---

## Plan for the Next Hour After Sending

- **0–15 min:** Confirm Priya, QA/Engineering leads, Support, and Marketing have received the memo and schedule the 45-minute release call check-in.
- **15–35 min:** Partner with QA/Engineering to pull exact reproduction steps for `DEF-320` (reopening if needed), verify the status of `DEF-301` and `DEF-305`, and fix the broken `late_fee` SQL query to check actual invalid/waiver state accurately.
- **35–60 min:** Map out the minimum re-test list for Change 8, blocked damage-charge cases (`DEF-309`), and staging test-account setup for contractor credits so we have concrete options ready for the release call.
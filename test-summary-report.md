# Test Summary Report: Sauce Demo

| | |
|---|---|
| **Application** | Sauce Demo (Swag Labs), https://www.saucedemo.com |
| **Test period** | 2026-12-14 |
| **Tester** | Oksana Martyniuk |
| **Environment** | Windows 10, Google Chrome desktop 1280×800; smoke on Pixel 7 emulation |
| **Documents** | [Test plan](test-plan.md) · [Checklist](checklist.md) · [Test cases](test-cases.md) · [Bug reports](bug-reports.md) |

## 1. Summary

The main customer journey for `standard_user` works: login, catalog, cart, checkout and correct totals (8% tax) all pass on desktop and mobile. **The release is not recommended** until the 3 Critical defects are fixed: some customer groups cannot place an order (BUG-001, BUG-002) or see wrong prices (BUG-003).

## 2. Execution results

| Module | Test cases | Passed | Failed |
|---|---|---|---|
| Login | 9 | 8 | 1 |
| Catalog | 10 | 4 | 6 |
| Cart | 5 | 3 | 2 |
| Checkout | 8 | 4 | 4 |
| **Total** | **32** | **19 (59%)** | **13 (41%)** |

Checklist: 45 checks, 33 passed, 12 failed. Blocked or skipped: 0.

Most failures come from the special user roles. For `standard_user` 3 defects were found (BUG-007 Major, BUG-013 and BUG-014 Minor); none of them blocks the main purchase flow.

## 3. Defects

| Severity | Count | Bugs |
|---|---|---|
| Critical | 3 | BUG-001, BUG-002, BUG-003 |
| Major | 4 | BUG-004, BUG-005, BUG-006, BUG-007 |
| Medium | 4 | BUG-008, BUG-009, BUG-010, BUG-011 |
| Minor | 3 | BUG-012, BUG-013, BUG-014 |
| **Total** | **14** | |

**By area:** Checkout 5 · Catalog 6 · Cart 2 · Login 1

**Riskiest area: Checkout.** It holds 2 of 3 Critical bugs and both validation gaps (an empty order can be created; required and format checks can be bypassed).

## 4. Quality assessment

| Area | Status | Comment |
|---|---|---|
| Authentication | 🟢 Good | All negative cases and access control work; only slow login for one role |
| Catalog | 🟡 Risky | Wrong prices, wrong images, broken sorting for some roles |
| Cart | 🟡 Risky | Some products cannot be added; Reset App State leaves wrong UI state |
| Checkout | 🔴 Blocking | Order cannot be completed for 2 roles; empty order possible |
| Mobile (smoke) | 🟢 Good | Main flow passes on Pixel 7 emulation |

## 5. Recommendations

1. Fix BUG-001, BUG-002, BUG-003 before release, then re-test the full checkout for every role.
2. Add server-side validation: no order with an empty cart (BUG-007), required fields cannot be bypassed (BUG-006), postal code format (BUG-014).
3. Add an automated check that catalog prices match the product database for every role (would have caught BUG-003).
4. Add a loading indicator to the Login button and investigate the login delay (BUG-011).
5. Keep the passing happy paths in the automated regression suite ([Playwright](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright)); add new autotests for the fixed Critical bugs.

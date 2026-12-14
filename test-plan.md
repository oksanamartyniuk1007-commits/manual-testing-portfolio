# Test Plan: Sauce Demo (Swag Labs) Web Application

| | |
|---|---|
| **Application** | https://www.saucedemo.com |
| **Version / build** | Production demo, tested on 2026-12-14 |
| **Author** | Oksana Martyniuk |
| **Test type** | Functional, UI, negative, basic performance (login time) |

## 1. Objective

Check that a customer can log in, browse the catalog, manage the cart and place an order, and that the application handles invalid input and unauthorized access correctly. Find and report defects before release.

## 2. Scope

**In scope**

| Area | Features |
|---|---|
| Authentication | Login, logout, error messages, locked user, access to protected pages without a session |
| Catalog | Product list, product details page, sorting (4 options), images and prices |
| Cart | Add / remove from catalog and from cart, cart badge, persistence after reload, Continue Shopping, Reset App State |
| Checkout | Step 1 (customer information + validation), Step 2 (overview, item total, tax, total), Step 3 (order complete), Cancel |
| User roles | `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user` |

**Out of scope:** real payments (the app has none), the About link (external site), load testing (covered in my [performance portfolio](https://github.com/oksanamartyniuk1007-commits/performance-testing-portfolio)), security testing beyond access control.

## 3. Approach

- **Test design techniques:** equivalence partitioning and boundary values (form fields), decision table (login), state transitions (cart buttons, checkout steps), error guessing.
- **Exploratory sessions** per user role, 30 minutes each, to find role-specific defects.
- **Regression:** the stable happy paths are automated in [Playwright](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright) and run in CI. Manual effort goes to new features and exploratory testing.
- **Evidence:** a screenshot for every failed case; DevTools Console and Network checked for errors.

## 4. Environment

| Item | Value |
|---|---|
| OS | Windows 10 |
| Browser | Google Chrome (desktop, 1280×800) |
| Mobile check | Chrome DevTools device emulation (Pixel 7), smoke only |
| Test data | Public demo accounts, password `secret_sauce` |

## 5. Entry and exit criteria

**Entry:** the application is available, test accounts work, test cases are reviewed.

**Exit:**
- 100% of planned test cases executed
- No open Critical defects in the `standard_user` flow (main customer journey)
- All found defects reported with steps to reproduce and evidence

## 6. Severity and priority

| Severity | Meaning |
|---|---|
| Critical | Main flow blocked or data is wrong (customer cannot buy, wrong price) |
| Major | Important feature broken, a workaround exists |
| Medium | Feature works partly or with noticeable inconvenience |
| Minor | Cosmetic issue or small usability problem |

Priority (High / Medium / Low) reflects how soon the fix is needed for the business.

## 7. Risks

| Risk | Mitigation |
|---|---|
| Public demo can change without notice | Record date and evidence for every result |
| Behaviour differs by user role | Run the key cases for every role, not only `standard_user` |
| No requirements document | Expected results based on common e-commerce behaviour and the app's own UI texts |

## 8. Deliverables

[Checklist](checklist.md) · [Test cases](test-cases.md) · [Bug reports](bug-reports.md) · [Test summary report](test-summary-report.md)

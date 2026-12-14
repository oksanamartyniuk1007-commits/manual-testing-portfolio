# Bug Reports: Sauce Demo

Found during test execution on 2026-12-14. Every bug was reproduced at least twice.

**Environment (for all bugs):** Windows 10 · Google Chrome, desktop 1280×800 · https://www.saucedemo.com · password `secret_sauce`

| ID | Title | Severity | Priority | User |
|---|---|---|---|---|
| [BUG-001](#bug-001) | Typing in Last Name overwrites First Name, checkout is blocked | Critical | High | problem_user |
| [BUG-002](#bug-002) | Finish button does not complete the order | Critical | High | error_user |
| [BUG-003](#bug-003) | Catalog shows wrong prices that change on every reload | Critical | High | visual_user |
| [BUG-004](#bug-004) | 3 of 6 products cannot be added to the cart | Major | High | problem_user, error_user |
| [BUG-005](#bug-005) | Product name opens the details page of a different product | Major | High | problem_user |
| [BUG-006](#bug-006) | Last Name cannot be filled, but checkout continues without it | Major | Medium | error_user |
| [BUG-007](#bug-007) | Order with an empty cart can be placed ($0.00) | Major | Medium | all users |
| [BUG-008](#bug-008) | All product images are replaced by the same placeholder | Medium | Medium | problem_user |
| [BUG-009](#bug-009) | Sorting does not change the product order | Medium | Medium | problem_user |
| [BUG-010](#bug-010) | Sorting shows the alert "Sorting is broken!" | Medium | Medium | error_user |
| [BUG-011](#bug-011) | Login takes about 5 seconds | Medium | Medium | performance_glitch_user |
| [BUG-012](#bug-012) | Misplaced cart icon, misaligned product title and wrong image | Minor | Low | visual_user |
| [BUG-013](#bug-013) | Reset App State does not reset "Remove" buttons | Minor | Low | all users |
| [BUG-014](#bug-014) | Checkout fields accept any characters without format validation | Minor | Low | all users |

---

## BUG-001

**Typing in Last Name overwrites First Name, checkout is blocked**

| | |
|---|---|
| Severity / Priority | Critical / High |
| User | problem_user |
| Test case | [TC-29](test-cases.md#tc-29) |

**Steps to reproduce**
1. Log in as `problem_user`.
2. Add any product to the cart, open the cart, click **Checkout**.
3. Type `Anna` in **First Name**.
4. Click **Last Name** and type `Smith`.
5. Type `12345` in **Postal Code**, click **Continue**.

**Expected result:** First Name = "Anna", Last Name = "Smith", the Overview page opens.

**Actual result:** Each key typed in Last Name replaces the First Name value. After step 4 First Name contains only "h" (the last letter of "Smith") and Last Name is empty. After Continue the error "Error: Last Name is required" is shown. The user cannot place an order.

**Evidence:** ![BUG-001](screenshots/BUG-001-last-name-overwrites-first-name.png)

---

## BUG-002

**Finish button does not complete the order**

| | |
|---|---|
| Severity / Priority | Critical / High |
| User | error_user |
| Test case | [TC-30](test-cases.md#tc-30) |

**Steps to reproduce**
1. Log in as `error_user`.
2. Add Sauce Labs Backpack to the cart, go to Checkout, fill in the form, click **Continue**.
3. On **Checkout: Overview** click **Finish**.

**Expected result:** The page "Thank you for your order!" opens, the cart is emptied.

**Actual result:** Nothing happens. The user stays on `/checkout-step-two.html`, no message is shown. The order cannot be completed.

**Evidence:** ![BUG-002](screenshots/BUG-002-finish-does-not-complete-order.png)

---

## BUG-003

**Catalog shows wrong prices that change on every reload**

| | |
|---|---|
| Severity / Priority | Critical / High |
| User | visual_user |
| Test case | [TC-12](test-cases.md#tc-12) |

**Steps to reproduce**
1. Log in as `visual_user`.
2. Note the price of Sauce Labs Backpack.
3. Reload the page (F5) and compare.

**Expected result:** Backpack costs $29.99, as for other users, and the price does not change.

**Actual result:** Prices are random and change on every page load. Backpack was $77.75 on the first load and $14.36 on the next; Bike Light $17.35 / $57.31 (correct: $9.99). The customer sees a price that differs from the real one, which is a business and legal risk.

**Evidence:** ![BUG-003](screenshots/BUG-003-012-visual-user-prices-and-layout.png)

---

## BUG-004

**3 of 6 products cannot be added to the cart**

| | |
|---|---|
| Severity / Priority | Major / High |
| User | problem_user (also reproduces for error_user) |
| Test case | [TC-21](test-cases.md#tc-21) |

**Steps to reproduce**
1. Log in as `problem_user`.
2. Click **Add to cart** on each of the 6 products.

**Expected result:** All 6 buttons change to **Remove**, the cart badge shows 6.

**Actual result:** Badge shows **3**. The buttons of Sauce Labs Bolt T-Shirt, Sauce Labs Fleece Jacket and Test.allTheThings() T-Shirt (Red) stay "Add to cart"; clicking them does nothing. For `error_user` the Console shows `Error: Failed to add item to the cart.`

**Evidence:** ![BUG-004](screenshots/BUG-004-add-to-cart-fails.png)

---

## BUG-005

**Product name opens the details page of a different product**

| | |
|---|---|
| Severity / Priority | Major / High |
| User | problem_user |
| Test case | [TC-18](test-cases.md#tc-18) |

**Steps to reproduce**
1. Log in as `problem_user`.
2. Click the product name **Sauce Labs Backpack**.

**Expected result:** The details page of Sauce Labs Backpack opens.

**Actual result:** The details page of **Sauce Labs Fleece Jacket** opens (`/inventory-item.html?id=5`). A customer may buy the wrong product.

**Evidence:** ![BUG-005](screenshots/BUG-005-wrong-product-details.png)

---

## BUG-006

**Last Name cannot be filled, but checkout continues without it**

| | |
|---|---|
| Severity / Priority | Major / Medium |
| User | error_user |
| Test case | [TC-30](test-cases.md#tc-30) |

**Steps to reproduce**
1. Log in as `error_user`, add a product, go to Checkout.
2. Type `Anna` in First Name, `Smith` in Last Name, `12345` in Postal Code.
3. Click **Continue**.

**Expected result:** Last Name accepts the text. A required empty field blocks Continue with "Last Name is required" (as for standard_user).

**Actual result:** Last Name stays empty: typing has no effect. Validation is skipped: Continue opens the Overview page, so the order goes on without a required field. These are two defects: the input does not work, and the required-field check is missing.

---

## BUG-007

**Order with an empty cart can be placed ($0.00)**

| | |
|---|---|
| Severity / Priority | Major / Medium |
| User | all users (checked with standard_user) |
| Test case | [TC-25](test-cases.md#tc-25) |

**Steps to reproduce**
1. Log in as `standard_user`. Make sure the cart is empty.
2. Open the cart and click **Checkout** (the button is enabled).
3. Fill in valid data, click **Continue**, then **Finish**.

**Expected result:** Checkout is disabled for an empty cart, or the message "Your cart is empty" is shown.

**Actual result:** The Overview shows "Total: $0.00" and Finish shows "Thank you for your order!". An empty order is created.

**Evidence:** ![BUG-007](screenshots/BUG-007-empty-cart-checkout.png)

---

## BUG-008

**All product images are replaced by the same placeholder**

| | |
|---|---|
| Severity / Priority | Medium / Medium |
| User | problem_user |
| Test case | [TC-11](test-cases.md#tc-11) |

**Steps to reproduce**
1. Log in as `problem_user`.
2. Look at the product images.

**Expected result:** Each product shows its own photo.

**Actual result:** All 6 products show the same dog photo. In DevTools every `<img>` has `src="/assets/sl-404-….jpg"` (a 404 placeholder) instead of the product image.

**Evidence:** ![BUG-008](screenshots/BUG-008-broken-product-images.png)

---

## BUG-009

**Sorting does not change the product order**

| | |
|---|---|
| Severity / Priority | Medium / Medium |
| User | problem_user |
| Test case | [TC-15](test-cases.md#tc-15) |

**Steps to reproduce**
1. Log in as `problem_user`.
2. Select **Name (Z to A)** in the sort menu.

**Expected result:** The first product is "Test.allTheThings() T-Shirt (Red)".

**Actual result:** The order stays A to Z (first is "Sauce Labs Backpack"). The same happens for the other sort options.

**Evidence:** ![BUG-009](screenshots/BUG-009-sorting-does-not-work.png)

---

## BUG-010

**Sorting shows the alert "Sorting is broken!"**

| | |
|---|---|
| Severity / Priority | Medium / Medium |
| User | error_user |
| Test case | [TC-16](test-cases.md#tc-16) |

**Steps to reproduce**
1. Log in as `error_user`.
2. Select **Name (Z to A)**.

**Expected result:** Products are sorted Z to A.

**Actual result:** A browser alert appears: "Sorting is broken! This error has been reported to Backtrace." After closing it, the order is unchanged.

---

## BUG-011

**Login takes about 5 seconds**

| | |
|---|---|
| Severity / Priority | Medium / Medium |
| User | performance_glitch_user |
| Test case | [TC-09](test-cases.md#tc-09) |

**Steps to reproduce**
1. Open the login page, enter `performance_glitch_user` / `secret_sauce`.
2. Click **Login** and measure the time until the catalog is shown (DevTools → Performance, or a stopwatch).

**Expected result:** Less than 2 seconds (standard_user: ~0.4 s).

**Actual result:** ~5.2 seconds, about 13 times slower than standard_user. The screen shows no loading indicator, so the user may click Login again.

---

## BUG-012

**Misplaced cart icon, misaligned product title and wrong image**

| | |
|---|---|
| Severity / Priority | Minor / Low |
| User | visual_user |
| Test case | [TC-19](test-cases.md#tc-19) |

**Steps to reproduce**
1. Log in as `visual_user` and compare the Products page with the one for standard_user.

**Expected result:** Same layout as for standard_user.

**Actual result:**
- The cart icon has moved from the top right corner (x=1220) to above the sort menu (x=1034, y=39) and overlaps the header line.
- The titles "Sauce Labs Bolt T-Shirt" and "Sauce Labs Fleece Jacket" are shifted to the right.
- Sauce Labs Backpack shows the dog placeholder image instead of the backpack.

**Evidence:** ![BUG-012](screenshots/BUG-003-012-visual-user-prices-and-layout.png)

---

## BUG-013

**Reset App State does not reset "Remove" buttons**

| | |
|---|---|
| Severity / Priority | Minor / Low |
| User | all users (checked with standard_user) |
| Test case | [TC-24](test-cases.md#tc-24) |

**Steps to reproduce**
1. Log in as `standard_user`, click **Add to cart** on Sauce Labs Backpack.
2. Open the menu (☰), click **Reset App State**, close the menu.

**Expected result:** The cart badge disappears and the Backpack button shows **Add to cart**.

**Actual result:** The badge disappears, but the button still shows **Remove**. The page shows a product as added while the cart is empty. The state is correct only after a page reload.

**Evidence:** ![BUG-013](screenshots/BUG-013-reset-app-state.png)

---

## BUG-014

**Checkout fields accept any characters without format validation**

| | |
|---|---|
| Severity / Priority | Minor / Low |
| User | all users (checked with standard_user) |
| Test case | [TC-31](test-cases.md#tc-31) |

**Steps to reproduce**
1. Log in as `standard_user`, add a product, go to Checkout.
2. Enter First Name `!!!`, Last Name `123`, Postal Code `abcde`.
3. Click **Continue**.

**Expected result:** Validation messages for an invalid name and postal code.

**Actual result:** The form is accepted and the Overview page opens. Invalid customer data would go to the order (shipping problems).

**Evidence:** ![BUG-014](screenshots/BUG-014-no-format-validation.png)

---

### Note

Sauce Demo is a training application, and some of its user accounts contain defects on purpose. These reports show how I find, isolate and describe defects: clear steps, one problem per report (or a clear note when one report covers two related symptoms), concrete data, evidence from the UI and DevTools, and a reasoned severity.

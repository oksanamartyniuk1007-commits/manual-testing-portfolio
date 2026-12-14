# Test Cases: Sauce Demo

Executed on 2026-12-14 · Chrome desktop · Author: Oksana Martyniuk

**32 test cases · 19 passed · 13 failed.** Also available as [CSV](test-cases.csv) for import into Excel, Google Sheets or a test management tool.

The column **Automated** links to the Playwright test that covers the case in my [automation portfolio](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright).

## Summary

| ID | Module | Title | Type | Priority | Status | Bug | Automated |
|---|---|---|---|---|---|---|---|
| [TC-01](#tc-01) | Login | Login with valid credentials | Positive | High | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-02](#tc-02) | Login | Login with wrong password | Negative | High | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-03](#tc-03) | Login | Login with empty Username | Negative | Medium | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-04](#tc-04) | Login | Login with empty Password | Negative | Medium | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-05](#tc-05) | Login | Username is case-sensitive and not trimmed | Negative | Low | ✅ Pass |  |  |
| [TC-06](#tc-06) | Login | Locked out user cannot log in | Negative | High | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-07](#tc-07) | Login | Protected page is not available without login | Security | High | ✅ Pass |  | [login.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/login.spec.ts) |
| [TC-08](#tc-08) | Login | Logout ends the session | Positive | High | ✅ Pass |  |  |
| [TC-09](#tc-09) | Login | Login time is acceptable for every user | Performance | Medium | ❌ Fail | [BUG-011](bug-reports.md#bug-011) |  |
| [TC-10](#tc-10) | Catalog | Catalog shows all products with full information | Positive | High | ✅ Pass |  | [inventory.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/inventory.spec.ts) |
| [TC-11](#tc-11) | Catalog | Each product has its own image | UI | Medium | ❌ Fail | [BUG-008](bug-reports.md#bug-008) |  |
| [TC-12](#tc-12) | Catalog | Prices are the same for every user | Data | High | ❌ Fail | [BUG-003](bug-reports.md#bug-003) |  |
| [TC-13](#tc-13) | Catalog | Sort by Price (low to high) and (high to low) | Positive | Medium | ✅ Pass |  | [inventory.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/inventory.spec.ts) |
| [TC-14](#tc-14) | Catalog | Sort by Name (Z to A) | Positive | Medium | ✅ Pass |  | [inventory.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/inventory.spec.ts) |
| [TC-15](#tc-15) | Catalog | Sorting works for problem_user | Positive | Medium | ❌ Fail | [BUG-009](bug-reports.md#bug-009) |  |
| [TC-16](#tc-16) | Catalog | Sorting works for error_user | Positive | Medium | ❌ Fail | [BUG-010](bug-reports.md#bug-010) |  |
| [TC-17](#tc-17) | Catalog | Product name opens the correct details page | Positive | High | ✅ Pass |  |  |
| [TC-18](#tc-18) | Catalog | Product name opens the correct details page (problem_user) | Positive | High | ❌ Fail | [BUG-005](bug-reports.md#bug-005) |  |
| [TC-19](#tc-19) | Catalog | Page layout is correct | UI | Low | ❌ Fail | [BUG-012](bug-reports.md#bug-012) |  |
| [TC-20](#tc-20) | Cart | Add and remove a product from the catalog | Positive | High | ✅ Pass |  | [inventory.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/inventory.spec.ts) |
| [TC-21](#tc-21) | Cart | Every product can be added to the cart | Positive | High | ❌ Fail | [BUG-004](bug-reports.md#bug-004) |  |
| [TC-22](#tc-22) | Cart | Remove a product on the Cart page | Positive | Medium | ✅ Pass |  |  |
| [TC-23](#tc-23) | Cart | Cart keeps items after reload; Continue Shopping | Positive | Medium | ✅ Pass |  | [inventory.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/inventory.spec.ts) |
| [TC-24](#tc-24) | Cart | Reset App State resets cart and buttons | State | Low | ❌ Fail | [BUG-013](bug-reports.md#bug-013) |  |
| [TC-25](#tc-25) | Checkout | Checkout is not possible with an empty cart | Negative | Medium | ❌ Fail | [BUG-007](bug-reports.md#bug-007) |  |
| [TC-26](#tc-26) | Checkout | Place an order end-to-end | Positive | High | ✅ Pass |  | [checkout.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/checkout.spec.ts) |
| [TC-27](#tc-27) | Checkout | Order totals are calculated correctly | Positive | High | ✅ Pass |  | [checkout.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/checkout.spec.ts) |
| [TC-28](#tc-28) | Checkout | Required fields on Checkout: Your Information | Negative | High | ✅ Pass |  | [checkout.spec.ts](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright/blob/main/tests/ui/checkout.spec.ts) |
| [TC-29](#tc-29) | Checkout | Fields accept typed text (problem_user) | Positive | High | ❌ Fail | [BUG-001](bug-reports.md#bug-001) |  |
| [TC-30](#tc-30) | Checkout | Complete an order (error_user) | Positive | High | ❌ Fail | [BUG-002](bug-reports.md#bug-002), [BUG-006](bug-reports.md#bug-006) |  |
| [TC-31](#tc-31) | Checkout | Format validation of customer fields | Negative | Low | ❌ Fail | [BUG-014](bug-reports.md#bug-014) |  |
| [TC-32](#tc-32) | Checkout | Very long input in customer fields | Boundary | Low | ✅ Pass |  |  |

## Details

### Login

#### TC-01

**Login with valid credentials**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Enter Username: standard_user<br>2. Enter Password: secret_sauce<br>3. Click Login |
| Expected result | Products page (/inventory.html) opens, 6 products are shown |
| Status | ✅ Pass |

#### TC-02

**Login with wrong password**

| | |
|---|---|
| Type / Priority | Negative / High |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Enter Username: standard_user<br>2. Enter Password: wrong<br>3. Click Login |
| Expected result | Error "Epic sadface: Username and password do not match any user in this service", user stays on login page |
| Status | ✅ Pass |

#### TC-03

**Login with empty Username**

| | |
|---|---|
| Type / Priority | Negative / Medium |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Leave Username empty<br>2. Enter Password: secret_sauce<br>3. Click Login |
| Expected result | Error "Epic sadface: Username is required" |
| Status | ✅ Pass |

#### TC-04

**Login with empty Password**

| | |
|---|---|
| Type / Priority | Negative / Medium |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Enter Username: standard_user<br>2. Leave Password empty<br>3. Click Login |
| Expected result | Error "Epic sadface: Password is required" |
| Status | ✅ Pass |

#### TC-05

**Username is case-sensitive and not trimmed**

| | |
|---|---|
| Type / Priority | Negative / Low |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Enter Username: Standard_User, Password: secret_sauce, click Login<br>2. Repeat with Username " standard_user" (leading space) |
| Expected result | Both attempts are rejected with "Username and password do not match…" |
| Status | ✅ Pass |

#### TC-06

**Locked out user cannot log in**

| | |
|---|---|
| Type / Priority | Negative / High |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Enter Username: locked_out_user<br>2. Enter Password: secret_sauce<br>3. Click Login |
| Expected result | Error "Epic sadface: Sorry, this user has been locked out." |
| Status | ✅ Pass |

#### TC-07

**Protected page is not available without login**

| | |
|---|---|
| Type / Priority | Security / High |
| Preconditions | User is not logged in |
| Steps | 1. Open https://www.saucedemo.com/inventory.html directly |
| Expected result | Login page with error "You can only access '/inventory.html' when you are logged in." |
| Status | ✅ Pass |

#### TC-08

**Logout ends the session**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user |
| Steps | 1. Open the menu (☰)<br>2. Click Logout<br>3. Click browser Back |
| Expected result | Login page opens; after Back the catalog is not shown, access error is displayed |
| Status | ✅ Pass |

#### TC-09

**Login time is acceptable for every user**

| | |
|---|---|
| Type / Priority | Performance / Medium |
| Preconditions | Login page is open: https://www.saucedemo.com |
| Steps | 1. Log in as standard_user, measure time until catalog is shown<br>2. Log out, log in as performance_glitch_user, measure time |
| Expected result | Catalog is shown in less than 2 s for both users |
| Status | ❌ Fail: [BUG-011](bug-reports.md#bug-011) |

### Catalog

#### TC-10

**Catalog shows all products with full information**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user |
| Steps | 1. Look at the Products page |
| Expected result | 6 products, each with image, name, description, price and Add to cart button |
| Status | ✅ Pass |

#### TC-11

**Each product has its own image**

| | |
|---|---|
| Type / Priority | UI / Medium |
| Preconditions | Logged in as problem_user |
| Steps | 1. Look at product images on the Products page |
| Expected result | Each product shows its own photo (backpack, bike light, t-shirt…) |
| Status | ❌ Fail: [BUG-008](bug-reports.md#bug-008) |

#### TC-12

**Prices are the same for every user**

| | |
|---|---|
| Type / Priority | Data / High |
| Preconditions | Know the reference prices from standard_user (Backpack $29.99, Bike Light $9.99, Bolt T-Shirt $15.99, Fleece Jacket $49.99, Onesie $7.99, Red T-Shirt $15.99) |
| Steps | 1. Log in as visual_user<br>2. Compare catalog prices with the reference<br>3. Reload the page and compare again |
| Expected result | Prices match the reference and do not change on reload |
| Status | ❌ Fail: [BUG-003](bug-reports.md#bug-003) |

#### TC-13

**Sort by Price (low to high) and (high to low)**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as standard_user |
| Steps | 1. Select "Price (low to high)"<br>2. Select "Price (high to low)" |
| Expected result | Products are ordered by price ascending, then descending ($49.99 … $7.99) |
| Status | ✅ Pass |

#### TC-14

**Sort by Name (Z to A)**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as standard_user |
| Steps | 1. Select "Name (Z to A)" |
| Expected result | First product is "Test.allTheThings() T-Shirt (Red)", last is "Sauce Labs Backpack" |
| Status | ✅ Pass |

#### TC-15

**Sorting works for problem_user**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as problem_user |
| Steps | 1. Select "Name (Z to A)" |
| Expected result | Products are re-ordered Z to A |
| Status | ❌ Fail: [BUG-009](bug-reports.md#bug-009) |

#### TC-16

**Sorting works for error_user**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as error_user |
| Steps | 1. Select "Name (Z to A)" |
| Expected result | Products are re-ordered Z to A, no error |
| Status | ❌ Fail: [BUG-010](bug-reports.md#bug-010) |

#### TC-17

**Product name opens the correct details page**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user |
| Steps | 1. Click "Sauce Labs Bike Light"<br>2. Click "Back to products" |
| Expected result | Details page of Sauce Labs Bike Light opens; Back returns to the catalog |
| Status | ✅ Pass |

#### TC-18

**Product name opens the correct details page (problem_user)**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as problem_user |
| Steps | 1. Click "Sauce Labs Backpack" |
| Expected result | Details page of Sauce Labs Backpack opens |
| Status | ❌ Fail: [BUG-005](bug-reports.md#bug-005) |

#### TC-19

**Page layout is correct**

| | |
|---|---|
| Type / Priority | UI / Low |
| Preconditions | Logged in as visual_user |
| Steps | 1. Compare the Products page with the same page for standard_user |
| Expected result | Cart icon, product titles, buttons and images are in the same place as for standard_user |
| Status | ❌ Fail: [BUG-012](bug-reports.md#bug-012) |

### Cart

#### TC-20

**Add and remove a product from the catalog**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user |
| Steps | 1. Click "Add to cart" on Sauce Labs Backpack<br>2. Click "Remove" on the same product |
| Expected result | After add: button "Remove", badge "1". After remove: button "Add to cart", no badge |
| Status | ✅ Pass |

#### TC-21

**Every product can be added to the cart**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as problem_user |
| Steps | 1. Click "Add to cart" on all 6 products |
| Expected result | All buttons change to "Remove", badge shows "6" |
| Status | ❌ Fail: [BUG-004](bug-reports.md#bug-004) |

#### TC-22

**Remove a product on the Cart page**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as standard_user, Backpack and Bike Light are in the cart |
| Steps | 1. Open the cart<br>2. Click "Remove" on Sauce Labs Bike Light |
| Expected result | Only Sauce Labs Backpack stays in the cart, badge shows "1" |
| Status | ✅ Pass |

#### TC-23

**Cart keeps items after reload; Continue Shopping**

| | |
|---|---|
| Type / Priority | Positive / Medium |
| Preconditions | Logged in as standard_user, 1 product in the cart |
| Steps | 1. Reload the page (F5)<br>2. Open the cart<br>3. Click "Continue Shopping" |
| Expected result | Product is still in the cart; Continue Shopping returns to the catalog |
| Status | ✅ Pass |

#### TC-24

**Reset App State resets cart and buttons**

| | |
|---|---|
| Type / Priority | State / Low |
| Preconditions | Logged in as standard_user, Backpack is in the cart |
| Steps | 1. Open the menu (☰)<br>2. Click "Reset App State"<br>3. Close the menu |
| Expected result | Badge disappears and the Backpack button shows "Add to cart" |
| Status | ❌ Fail: [BUG-013](bug-reports.md#bug-013) |

### Checkout

#### TC-25

**Checkout is not possible with an empty cart**

| | |
|---|---|
| Type / Priority | Negative / Medium |
| Preconditions | Logged in as standard_user, cart is empty |
| Steps | 1. Open the cart<br>2. Click "Checkout"<br>3. Fill in valid data, click Continue, click Finish |
| Expected result | Checkout button is disabled or a message "Your cart is empty" is shown; no order is created |
| Status | ❌ Fail: [BUG-007](bug-reports.md#bug-007) |

#### TC-26

**Place an order end-to-end**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user, Backpack is in the cart |
| Steps | 1. Open the cart, click Checkout<br>2. Enter First Name: Anna, Last Name: Test, Postal Code: 12345, click Continue<br>3. Click Finish<br>4. Click Back Home |
| Expected result | "Thank you for your order!" is shown, cart badge disappears, Back Home opens the catalog |
| Status | ✅ Pass |

#### TC-27

**Order totals are calculated correctly**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as standard_user, Backpack ($29.99) is in the cart |
| Steps | 1. Go to Checkout: Overview |
| Expected result | Item total $29.99, Tax $2.40 (8%), Total $32.39 |
| Status | ✅ Pass |

#### TC-28

**Required fields on Checkout: Your Information**

| | |
|---|---|
| Type / Priority | Negative / High |
| Preconditions | Logged in as standard_user, 1 product in the cart, Checkout step 1 is open |
| Steps | 1. Click Continue with all fields empty<br>2. Fill First Name only, click Continue<br>3. Fill First and Last Name, click Continue |
| Expected result | Errors in order: "First Name is required", "Last Name is required", "Postal Code is required" |
| Status | ✅ Pass |

#### TC-29

**Fields accept typed text (problem_user)**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as problem_user, 1 product in the cart, Checkout step 1 is open |
| Steps | 1. Type "Anna" in First Name<br>2. Type "Smith" in Last Name<br>3. Type "12345" in Postal Code<br>4. Click Continue |
| Expected result | Fields contain Anna / Smith / 12345; Overview page opens |
| Status | ❌ Fail: [BUG-001](bug-reports.md#bug-001) |

#### TC-30

**Complete an order (error_user)**

| | |
|---|---|
| Type / Priority | Positive / High |
| Preconditions | Logged in as error_user, 1 product in the cart |
| Steps | 1. Go through Checkout step 1 with valid data<br>2. Click Finish on Overview |
| Expected result | Last Name accepts input; Finish opens "Thank you for your order!" |
| Status | ❌ Fail: [BUG-002](bug-reports.md#bug-002), [BUG-006](bug-reports.md#bug-006) |

#### TC-31

**Format validation of customer fields**

| | |
|---|---|
| Type / Priority | Negative / Low |
| Preconditions | Logged in as standard_user, 1 product in the cart, Checkout step 1 is open |
| Steps | 1. Enter First Name: !!!, Last Name: 123, Postal Code: abcde<br>2. Click Continue |
| Expected result | Validation errors for invalid name and postal code formats |
| Status | ❌ Fail: [BUG-014](bug-reports.md#bug-014) |

#### TC-32

**Very long input in customer fields**

| | |
|---|---|
| Type / Priority | Boundary / Low |
| Preconditions | Logged in as standard_user, 1 product in the cart, Checkout step 1 is open |
| Steps | 1. Enter 300 characters in First Name<br>2. Fill other fields, click Continue |
| Expected result | Layout is not broken (no horizontal scroll); form is submitted or a max-length message is shown |
| Status | ✅ Pass |

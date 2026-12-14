# Checklist: Sauce Demo smoke & regression

Executed on 2026-12-14, Chrome desktop. ✅ passed · ❌ failed (see bug) · ➖ not applicable

## Login

| # | Check | Result |
|---|---|---|
| 1 | Login page opens, fields Username and Password and Login button are visible | ✅ |
| 2 | `standard_user` logs in and sees the Products page | ✅ |
| 3 | Wrong password shows "Username and password do not match…" | ✅ |
| 4 | Empty username shows "Username is required" | ✅ |
| 5 | Empty password shows "Password is required" | ✅ |
| 6 | Username is case-sensitive (`Standard_User` is rejected) | ✅ |
| 7 | Leading space in username is rejected | ✅ |
| 8 | Password field masks the input | ✅ |
| 9 | `locked_out_user` sees "Sorry, this user has been locked out." | ✅ |
| 10 | Error message can be closed with the ✕ button | ✅ |
| 11 | Opening `/inventory.html` without login shows an access error | ✅ |
| 12 | Logout returns to the login page | ✅ |
| 13 | Browser Back after logout does not show the catalog | ✅ |
| 14 | Login takes less than 2 seconds for every user | ❌ [BUG-011](bug-reports.md#bug-011) |

## Catalog

| # | Check | Result |
|---|---|---|
| 15 | 6 products are shown, each with image, name, description, price, button | ✅ |
| 16 | Each product has its own correct image | ❌ [BUG-008](bug-reports.md#bug-008) |
| 17 | Prices are the same for every user | ❌ [BUG-003](bug-reports.md#bug-003) |
| 18 | Sort Name (A to Z) | ✅ |
| 19 | Sort Name (Z to A) | ✅ standard_user · ❌ [BUG-009](bug-reports.md#bug-009), [BUG-010](bug-reports.md#bug-010) |
| 20 | Sort Price (low to high) | ✅ |
| 21 | Sort Price (high to low) | ✅ |
| 22 | Clicking a product name opens that product's page | ✅ standard_user · ❌ [BUG-005](bug-reports.md#bug-005) |
| 23 | Back to products returns to the catalog | ✅ |
| 24 | Header, cart icon and sort control are aligned | ❌ [BUG-012](bug-reports.md#bug-012) |

## Cart

| # | Check | Result |
|---|---|---|
| 25 | Add to cart changes the button to Remove and shows badge 1 | ✅ |
| 26 | Every product can be added to the cart | ❌ [BUG-004](bug-reports.md#bug-004) |
| 27 | Remove from the catalog decreases the badge | ✅ |
| 28 | Remove on the cart page removes the item | ✅ |
| 29 | Cart keeps its items after page reload | ✅ |
| 30 | Continue Shopping returns to the catalog | ✅ |
| 31 | Reset App State clears the cart and resets buttons | ❌ [BUG-013](bug-reports.md#bug-013) |
| 32 | Checkout is not possible with an empty cart | ❌ [BUG-007](bug-reports.md#bug-007) |

## Checkout

| # | Check | Result |
|---|---|---|
| 33 | First Name, Last Name, Postal Code are required | ✅ |
| 34 | All fields accept typed text correctly | ❌ [BUG-001](bug-reports.md#bug-001), [BUG-006](bug-reports.md#bug-006) |
| 35 | Fields reject invalid formats (digits in name, letters in postal code) | ❌ [BUG-014](bug-reports.md#bug-014) |
| 36 | Very long input (300 characters) does not break the layout | ✅ |
| 37 | Overview lists the items from the cart with correct prices | ✅ |
| 38 | Item total = sum of prices | ✅ |
| 39 | Tax = 8% of item total, rounded to cents | ✅ |
| 40 | Total = item total + tax | ✅ |
| 41 | Cancel on the overview returns to the catalog | ✅ |
| 42 | Finish shows "Thank you for your order!" and empties the cart | ✅ standard_user · ❌ [BUG-002](bug-reports.md#bug-002) |
| 43 | Back Home returns to the catalog | ✅ |

## General

| # | Check | Result |
|---|---|---|
| 44 | No errors in the DevTools Console during the main flow (`standard_user`) | ✅ |
| 45 | Main flow works on mobile viewport (Pixel 7 emulation) | ✅ |

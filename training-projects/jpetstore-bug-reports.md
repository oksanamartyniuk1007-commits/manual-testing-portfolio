# Bug Reports: JPetStore Demo

| | |
|---|---|
| **Application** | [JPetStore Demo](https://petstore.octoperf.com/actions/Catalog.action), a demo online pet shop |
| **Found** | March 2022 (QA course project) |
| **Reporter** | Oksana Martyniuk |
| **Environment** | Windows 10 Pro, Google Chrome |

Evidence (screenshots and screen recordings) is stored on Google Drive and linked in every report.

## Summary

| ID | Summary | Severity | Priority |
|---|---|---|---|
| [JPSD-001](#jpsd-001) | Sign In form opens with the Password field already filled | Major | Medium |
| [JPSD-002](#jpsd-002) | Registration accepts invalid Email and Phone without an error | Major | Medium |
| [JPSD-003](#jpsd-003) | New account is not created: error page after "Save Account Information" | Critical | High |
| [JPSD-004](#jpsd-004) | Search returns no results for category names ("Dogs", "Cats") | Medium | Medium |
| [JPSD-005](#jpsd-005) | Cart shows "In Stock: true" when quantity is larger than stock | Major | Medium |
| [JPSD-006](#jpsd-006) | "Known Issues" link on the Help page does not open | Minor | Low |
| [JPSD-007](#jpsd-007) | Help page: headings of the same level have different font sizes | Trivial | Low |
| [JPSD-008](#jpsd-008) | Help page: headings of the same level have different indents | Trivial | Low |

---

## JPSD-001

**Sign In form opens with the Password field already filled**

| | |
|---|---|
| Severity / Priority | Major / Medium |
| Reproducibility | 3 / 3 |

**Steps to reproduce**
1. Open https://petstore.octoperf.com/actions/Catalog.action
2. Click **Sign In** in the header.

**Expected result:** The Password field is empty.

**Actual result:** The Password field already contains a value. Anyone who opens the form on a shared computer can sign in without knowing the password.

**Evidence:** [screenshot 1](https://drive.google.com/file/d/1LFWM1C_ZoBnQ71J_AVSNNIuQkjcvxxPP/view?usp=sharing), [screenshot 2](https://drive.google.com/file/d/1Q9Sw0wYEODlJHDL3QS6YMpkMCsPtnhwU/view?usp=sharing)

---

## JPSD-002

**Registration accepts invalid Email and Phone without an error**

| | |
|---|---|
| Severity / Priority | Major / Medium |

**Steps to reproduce**
1. Open the site, click **Sign In**, then **Register Now!**
2. Enter invalid values in the **Email** and **Phone** fields.
3. Fill in the other fields with valid data and submit the form.

**Expected result:** Error messages for the invalid Email and Phone; the form is not submitted.

**Actual result:** No error message is displayed for the invalid Email and Phone.

**Evidence:** [video](https://drive.google.com/file/d/1krks6gtnNoFBTFmTO7H73Sw3OHy5trS2/view?usp=sharing)

---

## JPSD-003

**New account is not created: error page after "Save Account Information"**

| | |
|---|---|
| Severity / Priority | Critical / High |

**Steps to reproduce**
1. Open the site, click **Sign In**, then **Register Now!**
2. Fill in all fields with valid data.
3. Click **Save Account Information**.

**Expected result:** The account is created and the user is signed in.

**Actual result:** An error page is displayed and the account is not created. New customers cannot register.

**Evidence:** [screenshot](https://drive.google.com/file/d/1AnZk7NfRZiK97SfonHw3QUVzuLBIIcAT/view?usp=sharing)

---

## JPSD-004

**Search returns no results for category names ("Dogs", "Cats")**

| | |
|---|---|
| Severity / Priority | Medium / Medium |

**Steps to reproduce**
1. Open the site.
2. Type `Dogs` in the search box in the top right corner and click **Search**.
3. Repeat with `Cats`.

**Expected result:** Products from the Dogs / Cats category are shown (the categories exist in the main menu).

**Actual result:** No products are shown for either query. A customer who searches by category name finds nothing.

**Evidence:** [video: Dogs](https://drive.google.com/file/d/16P7_S4lbJ3geHSo6cW3UAE772_3bd5D8/view?usp=sharing), [video: Cats](https://drive.google.com/file/d/1932CbpfMhU7pQSDZGbhXWqiuSr0tvKcd/view?usp=sharing)

---

## JPSD-005

**Cart shows "In Stock: true" when quantity is larger than stock**

| | |
|---|---|
| Severity / Priority | Major / Medium |

**Steps to reproduce**
1. Open **Fish** and add item **EST-1** to the cart.
2. Open the **Shopping Cart** and set a quantity larger than the available stock (for example `100000`).
3. Click **Update Cart**.

**Expected result:** "In Stock" shows `false` (or a message that the quantity is not available).

**Actual result:** "In Stock" still shows `true`. The customer can order more items than the shop has.

**Evidence:** [video](https://drive.google.com/file/d/1hi6NgjCCWUZdA4X7Xc2T2FJhDvpZKzdG/view?usp=sharing)

---

## JPSD-006

**"Known Issues" link on the Help page does not open**

| | |
|---|---|
| Severity / Priority | Minor / Low |

**Steps to reproduce**
1. Open the site and click the **?** link in the header.
2. Click **Known Issues**.

**Expected result:** The Known Issues section opens.

**Actual result:** Nothing happens; the link does not work.

**Evidence:** [video](https://drive.google.com/file/d/1C1CGF-5tavbiyGev4Qxgrs_fpmicBfd1/view?usp=sharing)

---

## JPSD-007

**Help page: headings of the same level have different font sizes**

| | |
|---|---|
| Severity / Priority | Trivial / Low |

**Steps to reproduce**
1. Open the site and click the **?** link in the header.
2. Compare the section headings.

**Expected result:** Headings of the same level have the same font size.

**Actual result:** The headings have different font sizes.

**Evidence:** [screenshot](https://drive.google.com/file/d/1tVHOMXKe0eURUXkqReTQmK506qGDV1Kd/view?usp=sharing)

---

## JPSD-008

**Help page: headings of the same level have different indents**

| | |
|---|---|
| Severity / Priority | Trivial / Low |

**Steps to reproduce**
1. Open the site and click the **?** link in the header.
2. Compare the left indents of the section headings.

**Expected result:** Headings of the same level have the same indent.

**Actual result:** The indents are different.

**Evidence:** [screenshot](https://drive.google.com/file/d/1tlXvUA-QiG-aPdcGZ8cYA1a1V79K2-GD/view?usp=sharing)

# Test Design Techniques: Equivalence Partitioning & Boundary Values

QA course exercise (2022). Test scenarios designed from field specifications of a sample registration form.

**Field specifications**

| Field | Rule |
|---|---|
| State | Standard US Post Office abbreviation: 2 letters |
| Last Name | 1–15 Latin letters, no symbols |
| User ID | Exactly 8 characters, at least 2 of them non-alphabetic (digit, special or non-printing) |
| Student ID | 8 characters: 2-letter home campus code + 6 digits |
| ZIP Code | 01000 – 99000 |
| Course ID | 3 letters + 6 digits |

---

## Part I: Equivalence partitioning

### State

| Class | Test data | Expected result |
|---|---|---|
| ✅ Valid: 2 capital letters, existing state | `LA` | State is accepted |
| ✅ Valid: 2 lowercase letters, existing state | `ny` | State is accepted |
| ❌ Invalid: 2 capital letters, no such state | `OG` | Error: no such state exists |
| ❌ Invalid: 2 lowercase letters, no such state | `zx` | Error: no such state exists |
| ❌ Invalid: 1 character | `q` | Error: state abbreviation must have 2 letters |
| ❌ Invalid: more than 2 letters | `SDFGH` | Error: state abbreviation must have 2 letters |

### Last Name

| Class | Test data | Expected result |
|---|---|---|
| ✅ Valid: 8 letters | `Khomenko` | Last Name is accepted |
| ❌ Invalid: empty | *(empty)* | Error: Last Name must have 1–15 characters |
| ❌ Invalid: 26 letters | `Abcdefghijklmnopqrstuvwxyz` | Error: Last Name must have 1–15 characters |
| ❌ Invalid: contains symbols | `Kolyadenko$%` | Error: Last Name must not contain symbols |

### User ID

| Class | Test data | Expected result |
|---|---|---|
| ✅ Valid: 8 characters, 2 non-alphabetic | `SA12SAJA` | User ID is accepted |
| ❌ Invalid: 6 characters | `hklm34` | Error: User ID must have 8 characters, at least 2 non-alphabetic |
| ❌ Invalid: 10 characters | `Koshka23#%` | Error: User ID must have 8 characters, at least 2 non-alphabetic |
| ❌ Invalid: 8 characters, only 1 non-alphabetic | `SAJ1SAJA` | Error: User ID must have 8 characters, at least 2 non-alphabetic |

### Student ID

| Class | Test data | Expected result |
|---|---|---|
| ✅ Valid: campus code + 6 digits | `LC235698` | Student ID is accepted |
| ❌ Invalid: 6 characters | `hklm34` | Error: Student ID must have 8 characters (campus code + 6 digits) |
| ❌ Invalid: 10 characters | `WN90236789` | Error: Student ID must have 8 characters (campus code + 6 digits) |
| ❌ Invalid: unknown campus code | `LL235698` | Error: unknown home campus |
| ❌ Invalid: symbol in the number part | `LC23%698` | Error: the last 6 characters must be digits |

---

## Part II: Boundary value analysis

### ZIP Code (01000 – 99000)

| Value | Position | Expected result |
|---|---|---|
| `00999` | min − 1 | Error: this ZIP code does not exist |
| `01000` | min | ZIP code is accepted |
| `99000` | max | ZIP code is accepted |
| `99001` | max + 1 | Error: this ZIP code does not exist |

### Last Name (1 – 15 characters)

| Value | Length | Expected result |
|---|---|---|
| *(empty)* | 0 (min − 1) | Error: Last Name must not be empty |
| `W` | 1 (min) | Last Name is accepted |
| `Worthjkllalonak` | 15 (max) | Last Name is accepted |
| `Chudovskyvolkova` | 16 (max + 1) | Error: Last Name is too long |

### User ID (exactly 8 characters)

| Value | Length | Expected result |
|---|---|---|
| `TIKAS2#` | 7 (min − 1) | Error: User ID must have 8 characters, at least 2 non-alphabetic |
| `GRUSHA12` | 8 | User ID is accepted |
| `Glushko10` | 9 (max + 1) | Error: User ID must have 8 characters, at least 2 non-alphabetic |

### Course ID (exactly 3 letters + 6 digits)

| Value | Letters | Expected result |
|---|---|---|
| `FI120101` | 2 (− 1) | Error: Course ID must have 3 letters and 6 digits |
| `FIT120101` | 3 | Course ID is accepted |
| `FIKT120101` | 4 (+ 1) | Error: Course ID must have 3 letters and 6 digits |

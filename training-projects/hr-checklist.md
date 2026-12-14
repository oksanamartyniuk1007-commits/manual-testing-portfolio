# Checklist: HR System, "Create Employee" Form

| | |
|---|---|
| **Application** | HR web application (QA course training project, 2022) |
| **Feature** | Create a new employee: Last name, Org Unit, photo and document attachments |
| **Author** | Oksana Martyniuk |

**Field rules under test:** Last name 2–20 Latin letters; Org Unit 2–30 Latin characters; photo .png / .jpg up to 3 MB; document .docx / .rtf up to 1 MB.

| # | Result | Type | Check | Bug |
|---|---|---|---|---|
| 1 | ✅ Pass | Positive | User can create an employee with .png photo and .docx document | |
| 2 | ✅ Pass | Positive | User can create an employee with .png photo and .rtf document | |
| 3 | ⏸ Blocked | Positive | User can create an employee with .jpg photo and .docx document | |
| 4 | ❌ Fail | Positive | User can create an employee with .jpg photo and .rtf document | HR_1 |
| 5 | ✅ Pass | Negative | Cyrillic characters in Last name are rejected | |
| 6 | ✅ Pass | Negative | Digits in Last name are rejected | |
| 7 | ✅ Pass | Negative | Empty Last name is rejected | |
| 8 | ✅ Pass | Negative | Last name of 1 character (too short) is rejected | |
| 9 | ✅ Pass | Negative | Last name of 21 characters (too long) is rejected | |
| 10 | ✅ Pass | Negative | Special characters in Last name are rejected | |
| 11 | ✅ Pass | Negative | Last name of spaces only is rejected | |
| 12 | ✅ Pass | Negative | Cyrillic characters in Org Unit are rejected | |
| 13 | ✅ Pass | Negative | Empty Org Unit is rejected | |
| 14 | ✅ Pass | Negative | Org Unit of 1 character (too short) is rejected | |
| 15 | ✅ Pass | Negative | Org Unit of 31 characters (too long) is rejected | |
| 16 | ✅ Pass | Negative | Special characters in Org Unit are rejected | |
| 17 | ✅ Pass | Negative | Org Unit of spaces only is rejected | |
| 18 | ✅ Pass | Negative | Photo larger than 3 MB is rejected | |
| 19 | ✅ Pass | Negative | Document larger than 1 MB is rejected | |
| 20 | ✅ Pass | Negative | Photo in .gif format is rejected | |
| 21 | ✅ Pass | Negative | Document in .doc format is rejected | |

**Result:** 21 checks · 19 passed · 1 failed · 1 blocked.

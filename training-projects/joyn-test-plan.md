# Test Plan: Joyn.de (Streaming Web & Mobile App)

| | |
|---|---|
| **Project type** | Team training project, QA course, May 2022 |
| **Team** | 5 QA students and a mentor |
| **My role** | Test plan co-author; testing of web features |
| **Application** | [joyn.de](https://www.joyn.de), German streaming service (live TV and video on demand), web and mobile |

## Introduction

Joyn is a German streaming app for watching TV online, free of charge. It offers more than 60 live TV channels, shows after their TV broadcast, search, a personal watch list (bookmarks) and recommendations. Registered users get more features; the paid Joyn PLUS+ subscription unlocks HD, originals and series before their TV broadcast. Joyn is a hybrid application available as a web app and a mobile app.

## 1. Test strategy

### 1.1 Features to be tested

**Web**

| Module | User state | What is checked |
|---|---|---|
| Registration | Logged out | Form opens from the Login overlay. Elements: Joyn logo, headline "Registrierung", Email and Password fields, birth date, gender (weiblich / männlich / divers), Terms (AGB) and Privacy (Datenschutzbestimmungen) links opening in a new tab, "Kostenlos registrieren" button enabled only with valid data, SSO login via Facebook, Google, Apple, Amazon. Valid data: email contains "@" and "." and is ≤ 60 characters; password ≥ 6 characters. Focused field is underlined in white. After registration the user returns to Home and the account icon gets a colored circle. |
| Login | Logged out | Opens from the link in the top right of the header. Elements: Joyn logo, headline "Login", Email and Password fields, "Passwort vergessen?" link, Login button enabled when both fields are filled. Valid data: email contains "@" and "." and is ≤ 60 characters; password ≥ 6 characters. After login the account icon gets a colored circle. |
| Search | Logged out / in | Magnifier button in the header. Invalid term → "no results" message, no assets. Valid term → results in a list view. Adding or removing letters updates results immediately. The search term is kept after opening a detail page and going back. |
| Ad blocker | Logged out / in | With an active ad blocker, free content with ads (everything not marked PLUS) must not play; error "Hoppla! Da ist etwas schief gelaufen." is shown. |
| Bookmarks & bookmarks lane | Logged in | Bookmark icon on every detail page and standard card. Logged-out user → login screen → icon filled after login. The "Merkliste" lane appears on Home after the first bookmark, newest first, max 20 cards, then an "Alle >" link opens a grid view. Removing a bookmark removes the card from the lane. Bookmarks sync across devices and browsers for the same account. |
| Channel cards | Logged out / in | Shown in Search and in the channel lane on Home ("Mediathek"): channel logo, channel color on hover. Click opens a grid view titled with the channel name. Only channels with VOD content are shown (no empty grids). |
| Feature cards | Logged out / in | "Originals & Exclusives" lane on Home: art logo / headline; on hover genre, color and short description; click opens the asset detail page. |
| Standard cards | Logged out / in | In grids, lanes, Home and Search: cover image, brand logo top right, art logo / headline, color on hover, hover shows short description (not in search overlay), "Mehr" and bookmark buttons; click opens the detail page. Series cards add the number of seasons, movie cards add the genre. |
| Collection lane & collection page | Logged out / in | Lane on Home (e.g. "Themen für dich"): picture, name, bottom gradient, color on hover. Collection page: headline, description, background image, content cards in grid or lane view, collection lane; cards behave like standard cards. |
| Movie detail page | Logged out / in | Cover, art logo, short description, metadata (FSK age rating in the "Mehr" overlay, channel logos, duration), "Mehr" button, play / resume button with progress bar ("Jetzt ansehen" / "Jetzt weiterschauen"), bookmark button, recommendations lane. "Mehr" overlay closes with the close button or a click inside the overlay. |
| Series detail page | Logged in | As the movie page, plus number of seasons, season and episode selectors, progress bars on watched episodes, play / resume of the latest episode. If the content is also available with PLUS, an extra lane appears; clicking an episode there opens the upselling overlay. |
| Live lane | Logged out / in | "LIVE TV" lane on Home: near full-width image, LIVE tag, air times, play button and program title, no "All" button. Click switches to Live TV and starts the selected program. |
| Live TV player | Logged out / in | Background gradient in the channel color, close icon, progress bar, fullscreen and volume icons, "Programm" button showing the EPG (TV guide). |
| Sports competition page | Logged out / in | Headline, description, background image, lanes (highlights, one lane per event day); sports cards behave like on the Sports page. |

**Mobile:** the same modules as web, with these differences:

| Module | Mobile-specific checks |
|---|---|
| Ads | Ad UI shows the number of ads, a "Zum Werbetreibenden" link (opens the advertiser page in a new tab and pauses the ad) and a countdown. Ads cannot be skipped or fast-forwarded and pause when the app goes to the background or is minimized. Touching the screen shows the pause and ✕ buttons. |
| Cards | Channel color is always visible (no hover). Feature cards show a near full-width image and a short description. Compilation cards show the number of videos. |
| Live TV player | Also shows the remaining time of the current program. In portrait mode there is no "Programm" button; the EPG is shown below the video. |

### 1.2 Features not to be tested

- Security
- User database
- Performance

### 1.3 Test types

Smoke, sanity and regression testing.

### 1.4 Risks and mitigation

| Risk | Mitigation |
|---|---|
| Joyn content is available only from Germany | Test through a VPN with a German IP address |
| A team member is unavailable (illness, connection or power outage) | Reassign tasks to another team member; keep test cases and results in the shared TestRail project |
| Requirements are incomplete (no official specification) | Requirements are taken from the live product; open questions are agreed with the mentor |
| Test environment problems (device, browser, network) | Spare test devices and browsers; record the environment in every bug report |
| Content changes on a live product | Record the date and screenshots / video for every result |

### 1.5 Test logistics

| Area | Owner |
|---|---|
| Web features | Oksana Martyniuk and one teammate |
| Mobile features | Two teammates |
| Documentation testing | One teammate |
| Permission testing | One teammate |

**Testing starts when:** the test environment is set up, decomposition is done, the Requirements Traceability Matrix (RTM) is filled with test cases, test data and test users are ready.

## 2. Test objective

Verify that users can watch live TV, shows and movies on joyn.de without interruption, and that features are available in full to logged-in users and in part to logged-out users.

## 3. Test criteria

**Suspension:** testing is paused if more than 40% of executed test cases fail.

**Exit:** end of the current sprint; all test cases for critical functionality executed (100%) with a pass rate of at least 90%.

## 4. Resources

### 4.1 System resources

| Resource | Details |
|---|---|
| Bug tracking & test management | Jira, TestRail |
| Computer & browser | Windows 10 / macOS, Google Chrome |
| Mobile devices | Android 11, Android 8.1 |
| Network | Internet connection, at least 5 Mbit/s |
| VPN | German IP address |
| Screenshots & video | Loom, Bandicam (web); built-in screen recorder (mobile) |
| Ad blocker | AdBlock 4.46.1 |

### 4.2 Human resources

| Role | Responsibilities |
|---|---|
| Mentor | Assigns tasks, monitors the schedule, reviews results |
| Scrum master | Sets up the Jira–TestRail integration |
| QA engineers (students) | Write and run test cases, log results, report bugs in Jira, prepare the test result report |

## 5. Test environment

Testers use the public production site (web) and the Android app (mobile) through a VPN with a German IP address. No separate test server is needed.

## 6. Schedule & estimation

| Task | Owner | Effort | Dates (2022) |
|---|---|---|---|
| Test plan | QA team | 10 h | 10.05 – 11.05 |
| Decomposition (web and mobile) | QA team | 10 h | 10.05 – 11.05 |
| Jira–TestRail integration | Scrum master | 4 h | 10.05 |
| Permission testing | QA team | 6 h | 11.05 |
| Test cases | QA team | 16 h | 11.05 – 12.05 |
| Requirements Traceability Matrix | QA team | 8 h | 12.05 |
| Test execution, web (bugs in Jira) | QA team | 10 h | 12.05 – 13.05 |
| Test execution, mobile (bugs in Jira) | QA team | 10 h | 12.05 – 13.05 |
| Test result report | QA team | 4 h | 16.05 |
| Project review | Mentor | 2 h | 16.05 |
| **Total** | | **80 h** | |

## 7. Test deliverables

- **Before testing:** decomposition, test cases
- **During testing:** Requirements Traceability Matrix, test data, bug reports
- **After testing:** test result report

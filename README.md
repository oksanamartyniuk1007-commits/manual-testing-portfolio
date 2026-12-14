# Manual Testing Portfolio: Test Documentation & Bug Reports

**Oksana Martyniuk**, QA Engineer (Manual + Automation)

This repository shows how I test a web application by hand and what a client gets from me: a test plan, a checklist, detailed test cases, bug reports with evidence, and a final test summary report.

**Application under test:** [Sauce Demo (Swag Labs)](https://www.saucedemo.com), a demo e-commerce web app: login, product catalog, cart, 3-step checkout.

The same application is covered by my automated suite: [qa-portfolio-playwright](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright). The test cases below are marked to show which ones are automated (traceability from manual case to autotest).

## What is inside

| Document | Description |
|---|---|
| [Test plan](test-plan.md) | Scope, approach, environments, entry/exit criteria, risks |
| [Checklist](checklist.md) | Quick smoke & regression checklist (45 checks) |
| [Test cases](test-cases.md) | 32 test cases: positive, negative, boundary, UI; also as [CSV](test-cases.csv) for Excel / Google Sheets / test management tools |
| [Bug reports](bug-reports.md) | 14 bugs I found and reproduced, with steps, expected/actual results, severity, priority and screenshots |
| [Test summary report](test-summary-report.md) | Results, defect statistics, quality assessment, recommendations |
| [screenshots/](screenshots/) | Evidence attached to the bug reports |
| [training-projects/](training-projects/) | Earlier QA course work: test plan for a streaming web & mobile app (Joyn.de), JPetStore bug reports, HR form checklist, test design techniques |

## Results at a glance

| Metric | Value |
|---|---|
| Test cases executed | 32 |
| Passed / Failed | 19 / 13 |
| Bugs reported | 14 (3 Critical, 4 Major, 4 Medium, 3 Minor) |
| Environment | Google Chrome desktop (Windows 10), smoke on Pixel 7 emulation |

## Skills shown

- Test design techniques: equivalence partitioning, boundary values, decision tables, state transitions, error guessing
- Exploratory testing by user role (Sauce Demo has 6 users with different behaviour)
- Clear bug reports a developer can reproduce on the first try
- Severity vs priority, defect lifecycle
- DevTools: console errors, network status codes, element attributes
- Traceability: requirement → test case → bug → autotest

## Tools

Chrome DevTools · Jira-style bug format · Google Sheets / Excel · CSV · Playwright (for evidence and regression)

## Other portfolios

- [QA automation: Playwright + TypeScript](https://github.com/oksanamartyniuk1007-commits/qa-portfolio-playwright)
- [Performance testing: JMeter, Gatling, k6, Lighthouse](https://github.com/oksanamartyniuk1007-commits/performance-testing-portfolio)

## Contact

- LinkedIn: [oksana-martyniuk-qa](https://www.linkedin.com/in/oksana-martyniuk-qa/)
- Email: oksanamartyniuk1007@gmail.com

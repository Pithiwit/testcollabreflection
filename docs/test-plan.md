## 261449 Software Testing 2/2569 — Assignment 1: Test Plan for Collab Reflection

Marks: 8 · Due: Sun 27 December 2026 · Plan version: a1

| Student name | Student code |
| --- | --- |
| Pithiwit Netkhamyuang | 660610778 |

SUT: Collab Reflection (a borrowed project, tested with its owners’ permission) · Submitted by: [Pithiwit Netkhamyuang]

## 1. Context and scope

Collab Reflection is a web application for self and peer assessment in university group work. Students rate themselves and teammates on five CATME-based dimensions (1–5) and write open comments; instructors track submissions, review warning flags and publish feedback. It is built with React 19, Express 5 and PostgreSQL, with sign-in through CMU OAuth. It is developed by another team (Dararat Buayim, Buachompoo Rerksuitthirat, Patiphan Leknok and Ratchanon Chaiwong); we are independent testers. We test a copy of the Phase 1 release: project repository [https://github.com/Pithiwit/testcollabreflection], commit or tag [a1].

*Table 1: Test items and scope*

| ID | User story or feature | Scope | Reason or note |
| --- | --- | --- | --- |
| F1 | As a user, I can sign in with my CMU account and see only what my role allows | In | We test the app’s callback, session and role checks |
| F2 | As a student, I accept the required PDPA consent and choose optional consents | In | Legal requirement |
| F3 | As an instructor, I create a course, import students from CSV and form groups | In | Needed by every later step |
| F4 | As an instructor, I set up practice and scored rounds with open and close times | In | Controls when students can submit |
| F5 | As a student, I assess myself and my teammates (ratings and comments) | In | Core path |
| F6 | As an instructor, I see submission counts, averages and warning flags | In | Core calculation |
| F7 | As an instructor, I review comments, write feedback and publish results | In | Gate before students see results |
| F8 | As a student, I see my own results without knowing who rated me | In | Core privacy promise |


| ID | User story or feature | Scope | Reason or note |
| --- | --- | --- | --- |
| F9 | Group contract PDF upload | Out | Optional add-on, not part of the assessment path |
| F10 | AI tone check and AI feedback summary (Qwen) | Out | Not built yet (Phase 2) |
|   | F11 Mango Canvas integration (LTI) | Out | Phase 3; needs university administrator permission |
|   | F12 Weighted scores, cumulative skill tracking, inter- group review | Out | Not built yet (Phase 3) |
|   | F13 CMU OAuth provider itself | Out | Third-party service |

## Assumptions and constraints

- We test on local, CI and staging copies, never on a system holding real student data.

- Automated tests replace CMU OAuth with a mock OpenID Connect provider that is disabled in production.

- All test data is synthetic.

- Phase 1 is still in development, so we test a fixed commit and move to a newer one only between test runs.

- The owners give us access to the source code and allow a local copy. We report defects but do not fix their code. Load tests run with a 2 vCPU, 4 GB limit, matching the planned server.

## 2. Product risks

Level = likelihood × impact (each scored 1–3). The Phase 1 release has no AI feature; AI risks will be added when Phase 2 starts.

## Table 2: Risk register

| ID | Risk (as a failure) | Items | L | I |   | Level Mitigation: level, type, technique |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | A student learns who gave a rating or comment from the page or API response | F8 | 2 | 3 | 6 | API; security; response field checks for every role |
| R2 | A user reads or changes data outside their role or course | F1, F6, F8 | 2 | 3 | 6 | API; security; role × endpoint decision table, ID tampering |
| R3 | Peer averages are shown when fewer than 2 peers rated, exposing the rater | F8 | 2 | 3 | 6 | Unit + API; functional; BVA on 0, 1, 2, 3 raters |
| R4 | A peer average is wrong, for example it includes the self score | F6, F8 2 |   | 3 | 6 | Unit; functional; EP, BVA, branch coverage |


| ID | Risk (as a failure) | Items | L | I |   | Level Mitigation: level, type, technique |
| --- | --- | --- | --- | --- | --- | --- |
| R5 | Students see results or comments before the instructor publishes them | F7, F8 2 |   | 3 | 6 | API; functional; state transition |
| R6 | A submitted assessment is lost or saved twice on a double click or network retry | F5 | 2 | 3 | 6 | API + E2E; functional; state transition, repeated request |
| R7 | CSV import creates duplicate or wrong students, or corrupts Thai names | F3 | 3 | 2 | 6 | Unit + API; functional; EP with invalid, duplicate and UTF-8 files |
| R8 | A submission is accepted outside the round window or changed after submitting | F4, F5 2 |   | 2 | 4 | API; functional; BVA on open and close times, state transition |
| R9 | Pages or submissions are slow or fail when about 90 users act at once | F5, F6 2 |   | 2 | 4 | System; performance; k6 load test |
| R10 | A student cannot complete the form or read results on a phone or with a keyboard | F5, F8 2 |   | 2 | 4 | System; usability and accessibility; axe scan, keyboard and mobile checks |
| R11 | A team that needs help gets no warning flag, or a normal team is flagged | F6 | 2 | 2 | 4 | Unit; functional; decision table, BVA on thresholds |
| R12 | A student uses the system without required consent, or an optional consent is recorded wrongly | F2 | 1 | 3 | 3 | API + E2E; compliance; decision table |

## 3. Test strategy

Testing follows risk level. R1–R7 (level 6) are designed and automated first, mostly at unit and API level where the rules are enforced. The pyramid is about 60% unit, 30% API/integration and 10% UI tests. Regression runs on every push.

*Table 3: Approach by test level*

| Level | What is tested | Techniques | Mode | Tools | Risks |
| --- | --- | --- | --- | --- | --- |
| Unit | Averages, rater threshold, flag rules, CSV validation, round window | EP, BVA, decision table, | Automated in CI | Vitest, v8 coverage | R3, R4, R7, R8, R11 |


| Level | What is tested | Techniques | Mode | Tools | Risks |
| --- | --- | --- | --- | --- | --- |
|   |   | branch coverage |   |   |   |
| API / integration | Permissions, anonymity, publishing, submission, consent, database | Decision table, state transition, negative tests | Automated in CI | Vitest, Supertest, PostgreSQL container | R1, R2, R3, R5, R6, R7, R8, R12 |
| System / UI (E2E) | Student submits; instructor reviews and publishes; student views result | Use-case scenarios | Automated on main flows | Cypress | R5, R6, R12 |
| Non- functional | Load, access control scan, accessibility | Load test, security scan, accessibility scan | Automated runs, results reviewed by hand | k6, OWASP ZAP, axe-core | R2, R9, R10 |
| Exploratory | Anonymity leaks, mobile use, Thai text, unusual group sizes | Charter-based sessions of 60 minutes | Manual | Browser developer tools, phone | R1, R6, R10 |

Use of AI tools: We use AI (Claude) to draft test ideas, synthetic data and test code. A team member checks each output against the requirements, reads the code, runs it, and confirms the test fails when the rule is deliberately broken. No secrets or real student data are given to AI tools.

## 4. Entry and exit criteria

*Table 4: Criteria*

| Type | Criterion | How it is measured Checked in |   |
| --- | --- | --- | --- |
| Entry | Build deploys to staging and the smoke suite passes CI run is green |   | A3, A4 |
| Entry | Seed script loads synthetic data without errors | Seed job log | A3, A4 |
| Exit | Branch coverage ≥ 80% on the modules chosen in A2 | Coverage report in CI | A2, A4 |
| Exit | 100% of planned tests run; 100% pass for level-6 risks and ≥ 95% pass overall | Vitest and Cypress reports | A4 |
| Exit | No open Critical or High defects, or each one is reported to the owners and the completion report advises against release; every open Medium has a workaround | GitHub Issues filtered by label | A4 |
| Exit | Every unauthorised-access test is refused and leaks no data | API test report | A4 |


| Type | Criterion | How it is measured Checked in |   |
| --- | --- | --- | --- |
| Exit | At 90 concurrent users, 95th percentile response ≤ 3 s and errors < 1% | k6 summary | A4 |
| Exit | No critical or serious accessibility violations on student pages | axe report | A4 |
|   | Suspend Build does not deploy, smoke suite fails, or a Critical defect blocks sign-in or submission | CI status, issue label | A3, A4 |
| Resume | The blocking issue is fixed and the smoke suite passes again | CI run is green | A3, A4 |

## 5. Test environment and test data

*Table 5: Environments*

| Environment | Purpose | Who sets it up | Test data and reset |
| --- | --- | --- | --- |
| Local (Docker Compose) | Unit and API tests while coding | Each member | Fixtures in tests/; database rebuilt each run |
| CI (GitHub Actions) | Unit, API and E2E tests on every push | Automation lead | New PostgreSQL container and seed per run |
| Staging (separate containers) | Smoke, E2E, load, security and exploratory tests | Non-functional lead | Seed script; database dropped and reseeded before each full run |

Test data: a seed script creates 2 instructors, 90 students, 2 courses, groups of 2 to 5 members, and practice and scored rounds in not-open, open, closed and published states. A group of 2 gives only one peer rater, which tests the hidden-result rule. CSV files cover valid, duplicate, missing-column and Thai- name cases.

PDPA and secrets: names, student codes and accounts are invented; no real data is used. Secrets are kept in GitHub Actions secrets and in local .env files listed in .gitignore, never in the plan, repository or an AI tool.

## 6. Schedule, roles and defect management

Estimates are person-hours: E = (optimistic + 4 × most likely + pessimistic) / 6. Everyone writes tests.

*Table 6: Schedule*

| Milestone and due date | Estimate (O, M, P) | Main testing work | Lead |
| --- | --- | --- | --- |
| A2 Test design — [January 2027] | 17 h (10, 16, 28) | Black-box and white-box design, unit tests, RTM | Pithiwit Netkhamyuang |
| A3 Automation and CI — [February 2027] | 25 h (14, 24, 40) | API and UI automation, CI pipeline | Pithiwit Netkhamyuang |


| Milestone and due date | Estimate (O, M, P) | Main testing work | Lead |
| --- | --- | --- | --- |
| A4 Execution and report — [March 2027] | 13 h (8, 12, 22) | Full run, non-functional tests, completion report | Pithiwit Netkhamyuang |

The non-functional lead also covers usability and accessibility testing across A3 and A4.

## Defect management

- Defects are logged in GitHub Issues in our test repository and a summary is sent to the project owners.

- Severity labels: Critical (data leak or loss, system unusable), High (core function wrong, no workaround), Medium (workaround exists), Low (cosmetic).

- Type labels: functional, security, performance, usability, accessibility.

- Each report has steps to reproduce, expected and actual result, environment and commit, and evidence (screenshot or log).

- The owners decide on and make any fix; a tester retests it on the new commit, adds a regression test and closes the issue.

## 7. Traceability seed

Committed as docs/rtm.csv.

*Table 7: Traceability seed*

| Item Risks |   | Planned technique | Test case IDs (A2) | Status (A4) |
| --- | --- | --- | --- | --- |
| F1 | R2 | Decision table, negative API tests |   |   |
| F2 | R12 | Decision table |   |   |
| F3 | R7 | EP, BVA |   |   |
| F4 | R8 | BVA, state transition |   |   |
| F5 |   | R6, R8, R9, R10 State transition, BVA, load test, accessibility checks |   |   |
| F6 |   | R2, R4, R9, R11 EP, BVA, decision table, load test |   |   |
| F7 | R5 | State transition |   |   |
| F8 | R1, R2, R3, R4, R5, R10 | Security tests, BVA, state transition, accessibility checks |   |   |

## 8. Peer review

Table 8: Peer review record


| # | Reviewer comment | Section | Accepted or rejected | Change made or reason |
| --- | --- | --- | --- | --- |
| 1 | the defect exit rule could be met by only reporting defects | 4 | Accepted | Release is recommended only with no open Critical or High defect |
| 2 | testing a borrowed project needs the source code and a fixed version before it starts | 4 | Accepted | Entry criterion now requires a fixed commit of the owners’ source code |
| 3 | exploratory testing covers anonymity leaks but does not list R3 | 3 | Accepted | Added R3 to the exploratory row |

Reviewing group: [TO FILL: group name or number]

## Appendix A: Links and change log

- Repository: https://github.com/Pithiwit/testcollabreflection ,tag a1

- SUT under test: [TO FILL: staging URL or local setup], version [TO FILL]

- Files: docs/test-plan.md, docs/risks.md, docs/rtm.csv

*Table A.1: Change log*

| Date | Tag | Section | What changed and why |
| --- | --- | --- | --- |
| 27 Dec 2026 | a1 | All | First version |

## Appendix B: AI use statement

*Table B.1: [TO FILL: student name]*

| Which tools used | What for | What was checked or changed |
| --- | --- | --- |
| Claude | Drafted Sections 1–7 from the owners’ project report, including risks, scores, criteria, estimates and roles | Corrected the draft to show the project is borrowed; tried a narrower F1–F2 scope, then kept F1–F8 and 12 risks |

## Appendix C: Contribution

Table C.1: Tester’s role(s): [TO FILL]


| Section(s) | What I did | Evidence (commits, issues, review comments) |
| --- | --- | --- |
| 1–7, Appendix B | Chose the borrowed project as the SUT and provided its report; reviewed the AI draft; corrected it to independen t testing; decided the final scope; set the A2– A4 months | https://github.com/Pithiwit/testcollabreflection |

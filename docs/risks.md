# Product risk register

| ID | Risk (as a failure) | Items | L | I | Level | Mitigation |
|---|---|---|---|---|---|---|
| R1 | A student learns who gave a rating or comment from the page or API response | F8 | 2 | 3 | 6 | API; security; response field checks for every role |
| R2 | A user reads or changes data outside their role or course | F1, F6, F8 | 2 | 3 | 6 | API; security; role × endpoint decision table, ID tampering |
| R3 | Peer averages are shown when fewer than 2 peers rated, exposing the rater | F8 | 2 | 3 | 6 | Unit + API; functional; BVA on 0, 1, 2, 3 raters |
| R4 | A peer average is wrong, for example it includes the self score | F6, F8 | 2 | 3 | 6 | Unit; functional; EP, BVA, branch coverage |
| R5 | Students see results or comments before the instructor publishes them | F7, F8 | 2 | 3 | 6 | API; functional; state transition |
| R6 | A submitted assessment is lost or saved twice on a double click or network retry | F5 | 2 | 3 | 6 | API + E2E; functional; state transition, repeated request |
| R7 | CSV import creates duplicate or wrong students, or corrupts Thai names | F3 | 3 | 2 | 6 | Unit + API; functional; EP with invalid, duplicate and UTF-8 files |
| R8 | A submission is accepted outside the round window or changed after submitting | F4, F5 | 2 | 2 | 4 | API; functional; BVA on open and close times, state transition |
| R9 | Pages or submissions are slow or fail when about 90 users act at once | F5, F6 | 2 | 2 | 4 | System; performance; k6 load test |
| R10 | A student cannot complete the form or read results on a phone or with a keyboard | F5, F8 | 2 | 2 | 4 | System; usability and accessibility; axe scan, keyboard and mobile checks |
| R11 | A team that needs help gets no warning flag, or a normal team is flagged | F6 | 2 | 2 | 4 | Unit; functional; decision table, BVA on thresholds |
| R12 | A student uses the system without required consent, or an optional consent is recorded wrongly | F2 | 1 | 3 | 3 | API + E2E; compliance; decision table |

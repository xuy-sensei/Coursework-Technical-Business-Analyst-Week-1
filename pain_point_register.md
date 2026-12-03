2# Pain point register

This is the full list behind the as-is map, [as-is-process-map.bpmn](./camunda_instructions/as-is-process/as-is-process-map.bpmn). There are **18 pain points (PP-01 to PP-18)**. The map shows the top six so it stays legible. The other twelve live here, and every one has an opportunity route so the ranking can reference all 18.

How to read it:

- **Evidence** cites interview notes (SN-xxx), finance assumptions (FA-xx) and counts from the tracker (`recovery_activity_tracker.csv`) and export (`delinquent_accounts_export.csv`).
- **Opportunity** is a route into the ranking. It is not a To-Be design. SS-xx are self-service candidates from the map, and PF-xx are process and data opportunities defined below.
- **On map** is Yes for the six pain points shown on the map and Parked for the rest.

**Data caveat:** the tracker's outcomes, source systems and reps are spread almost evenly, so its counts are indicative. Treat them as signals to validate (discovery questions 3 and 4), not as measured rates.

## Register

| ID | Type | Description | Evidence | Process location | On map | Opportunity |
|---|---|---|---|---|---|---|
| PP-01 | Pain point | The delinquency export is unreliable: duplicate accounts, blank statuses and mixed status spellings. | SN-010, SN-085, SN-122. Export: 32 duplicate account IDs, 69 blank statuses, 652 blank last contact channels, "awaiting follow up" spelled 3 ways. | Legacy collections system • Export delinquent accounts list (T2) | Parked | PF-02 |
| PP-02 | Pain point | No priority logic. Simple and complex cases queue together, and contact order is arbitrary. | SN-029, SN-057, SN-077, SN-119, SN-003. | Collections representative • Pick next account (T3) | Parked | SS-04, PF-05 |
| PP-03 | Pain point | Account history sits in three places (legacy system, spreadsheet, inbox) and is checked by hand. | SN-063, SN-094, SN-087. Tracker: 2,579 of 3,214 accounts (80%) touched by 2+ reps; 2,020 activities (20%) flagged `duplicate_check_flag` = Y. | Collections representative • Check history (T4) | Parked | SS-01, PF-02 |
| PP-04 | Rework | Re-contact is not prevented. The collections database does not sync with the email tracker, so customers are contacted again. | SN-011, SN-028, SN-047. Tracker: 441 accounts with 2+ activities on the same day. Discovery Q3. | Collections representative • "Already contacted or promise open?" gateway (G1) | **Yes** | SS-01, SS-02 |
| PP-05 | Hand-off | Hardship, vulnerability, legal and complaint cases leave the flow. Vulnerable cases are not flagged differently, and hardship cannot be told apart from avoidance. | SN-069, SN-006, SN-041, SN-054. Export: `risk_flag` = Y on 519 accounts (16%); 642 accounts (20%) in legal_watch or specialist_review status. Discovery Q7. | Collections representative • Risk, vulnerable, legal or complaint gateway (G2) | Parked | PF-04 |
| PP-06 | Hand-off | Customers repeat their story on every transfer, and nobody tracks how often cases come back. | SN-036, SN-026. Discovery Q7 and Q19. | Collections representative • Hand-off to neighbouring teams (H1) | Parked | PF-04 |
| PP-07 | Pain point | Contact is reactive and untimed. The first reminder goes out with no view of the best time or of the customer's history. | SN-045, SN-033, SN-037, SN-077. Export: last contact channel spread evenly across letter (656), SMS (652), phone (649), email (637), blank (652). | Collections representative • Send reminder (T5) | Parked | PF-05 (reminder content can point to SS-05) |
| PP-08 | Wait / deadline | The follow-up date is often missing or not honoured. | SN-040, SN-007, SN-053. Tracker: 1,465 of 9,890 activities (15%) have no follow-up date. FA-06: about 14% of follow-ups missed or late (indicative). | Spreadsheet tracker • Follow-up date passes (C3) | Parked | PF-01 |
| PP-09 | Pain point | Calls are the costliest step, and the log cannot separate real contact from failed attempts. | SN-073, SN-002. Tracker: 1,397 `call_attempt` activities at 11 minutes on average. | Collections representative • Call customer (T7) | Parked | SS-02, PF-03 |
| PP-10 | Pain point | Failed contact attempts are logged by hand in the spreadsheet, with inconsistent dates and outcomes. | SN-073, SN-025. Tracker: `left_message` + `no_reply` = 2,451 outcomes (25%); 544 accounts with 2+ of them; 2,094 dates in dd/mm/yyyy vs 7,796 in ISO format. | Spreadsheet tracker • Log failed attempt (T6) | Parked | PF-03 |
| PP-11 | Rework | Customers go round the contact cycle again and again. | SN-028, SN-002. Export: 324 accounts in "no response cycle" status. | Spreadsheet tracker • "3+ attempts, still no reply?" loop (G3) | Parked | SS-02 |
| PP-12 | Pain point | The promise date is not always recorded, so cases sit in "pending callback" for months. | SN-007, SN-053, SN-118. Tracker: 192 of 1,195 promises to pay (16%) have no follow-up date. JTBD 2 and 3. | Collections representative • Promise date passes (W3) | **Yes** | SS-03, PF-01 |
| PP-13 | Pain point | Every promise and status is typed twice, in the system and the spreadsheet, and the two disagree. | SN-111, SN-015, SN-123. Tracker: 1,458 `spreadsheet_reconcile` activities = 219 hours (19% of all logged time). Discovery Q6. | Legacy system and Spreadsheet tracker • Record promise (T11) and re-key it (T12) | **Yes** | SS-03, PF-02 |
| PP-14 | Pain point | A promise is treated like a payment, and a small payment reclassifies the case and loses its history. "Resolved" in one system can be "in progress" in another. | SN-112, SN-126, SN-044, SN-104, SN-015. Problem statement: inconsistent status. | Legacy collections system • Check for payment (T13) | **Yes** | SS-05, SS-02, PF-02 |
| PP-15 | Rework | Broken promises restart the whole chase. | Tracker: 716 accounts (22%) show further activity after a `promise_to_pay`. Export: 319 accounts in "promise due" status. | Legacy system "Payment received?" gateway (G6), looping back to Check history (T4) | Parked | SS-03, PF-01 |
| PP-16 | Pain point | Escalations pile up for review, and there is no way to separate straightforward from specialist cases. | SN-039, SN-079. Tracker: 1,423 escalation activities, only 189 of them ending `sent_to_specialist`; 1,233 activities overall end `awaiting_review`. JTBD 4. | Team leader / manager • Review escalated case (T16) | **Yes** | SS-04, PF-05 |
| PP-17 | Rework | Cases return to the rep with no context and no owner for the follow-up. 20% of follow-ups are lost between shifts. | SN-040, SN-105. JTBD 1. FA-06 gives about 14% missed or late, so the true rate needs checking. | Team leader / manager • "Needs specialist?" gateway, "No: back to rep" loop (G8) | **Yes** | PF-01 |
| PP-18 | Pain point | Month-end reconciliation never matches. Management reports were stopped, and finance does not trust the activity data. | SN-123, SN-012, SN-070, SN-048. | Team leader / manager • Reconcile spreadsheet with legacy system (T17) | Parked | PF-02 |

## Opportunities the register points to

### Self-service candidates (on the map)

| ID | Opportunity | Addresses |
|---|---|---|
| SS-01 | Contact and promise status check | PP-03, PP-04 |
| SS-02 | Balance and status lookup | PP-04, PP-09, PP-11, PP-14 |
| SS-03 | Promise-to-pay capture with date | PP-12, PP-13, PP-15 |
| SS-04 | Plan selection for straightforward cases | PP-02, PP-16 |
| SS-05 | Online payment with instant confirmation | PP-14 |

### Process and data opportunities (not self-service)

These are the routes for the pain points a portal does not fix. They are candidates for the ranking, defined at a high level only.

| ID | Opportunity | Addresses | Why it matters |
|---|---|---|---|
| **PF-01** | **Enforced follow-up ownership.** Every open case carries a mandatory next action, due date and named owner. These are recorded before a rep can close a screen or hand over a shift, and the team leader sees overdue follow-ups. | PP-17, PP-08, PP-12, PP-15 | This is the opportunity for PP-17. It targets the missed-follow-up problem (14 to 20% of follow-ups) behind JTBD 1, 2 and 3. It is also the prerequisite for SS-03, because promised dates must be recorded and honoured before portal promise capture can work. |
| PF-02 | **One status vocabulary and clean account data.** One agreed list of status codes with definitions, de-duplicated accounts, and one system of record for status and promises, which ends the re-keying. | PP-01, PP-03, PP-13, PP-14, PP-18 | It is the root cause behind several pain points. It is a prerequisite for SS-01, SS-02 and SS-05, because a customer-facing status is only useful if staff trust it. |
| PF-03 | **Contact outcome logging.** Real contact is recorded separately from failed attempts, using fixed outcome codes. | PP-09, PP-10 | It gives the reliable contact data that the self-service sizing (discovery Q6) and the re-contact rules depend on. |
| PF-04 | **Hand-off protocol for neighbouring teams.** A standard context pack and a visible vulnerability flag go with each hand-off, and returns are tracked. The specialist teams' internals stay out of scope. | PP-05, PP-06 | It keeps vulnerable and disputed cases out of any self-service flow (top-three JTBD probing question 5). It also answers discovery Q7 and Q19. |
| PF-05 | **Case triage and contact prioritisation rules.** A rule-based flag for straightforward vs specialist cases, plus a contact order and timing rule. | PP-02, PP-07, PP-16 | It is the prerequisite for SS-04, because self-service only works if straightforward cases can be identified (JTBD 4). |

## Coverage check

Every pain point has at least one route, so none is a dead end in the ranking.

| Route | Pain points covered |
|---|---|
| SS-01 to SS-05 | PP-02, 03, 04, 09, 11, 12, 13, 14, 15, 16 |
| PF-01 to PF-05 | PP-01, 02, 03, 05, 06, 07, 08, 09, 10, 12, 13, 14, 15, 16, 17, 18 |
| Not covered | None |

Ranking inputs still needed for the PF opportunities: cost (FA-10 to FA-12, with high complexity left blank on purpose), the recovery uplift (FA-07 and FA-08 are low-confidence guesses) and a validated missed-follow-up rate (FA-06 gives 14%, SN-040 says 20%).

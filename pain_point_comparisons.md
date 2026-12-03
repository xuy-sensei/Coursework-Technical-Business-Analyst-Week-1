# Pain point comparisons: how the current process feels

This compares the pain points (PP-xx) behind each self-service candidate (SS-xx) on the as-is map, [as-is-process-map.bpmn](./as-is-process-map.bpmn), from three points of view.

The customer column is inferred from staff notes and the activity tracker. No interviewee is a customer, so validate it with a customer-facing stakeholder.

| SS candidate (pain points) | Customer | Representative | Team leader / manager |
|---|---|---|---|
| **SS-01** Contact and promise status check (PP-03, PP-04) | Gets contacted again about something already discussed. Can't track what they were told (SN-028, SN-047). | Checks three places by hand (SN-063, SN-094, SN-087) and can still re-contact someone already promised a callback (SN-011). | Sees the effort duplicated: 2,579 of 3,214 accounts (80%) were touched by 2+ reps. Can't tell progress from a stall (SN-049). |
| **SS-02** Balance and status lookup (PP-09, PP-11) | Has to call back, up to three times, because they can't remember what was said (SN-002). Can't see what they owe (SN-001, SN-065). | Calls are the costliest step, at 1,397 attempts of about 11 minutes each. The log can't tell real contact from failed attempts (SN-073). | Capacity goes on repeat calls. Customers loop through the contact cycle again and again (SN-028). |
| **SS-03** Promise-to-pay capture (PP-12, PP-13, PP-15) | A promised callback may never happen, so they have to chase it. | Types each promise twice, into the system and the spreadsheet (SN-111). The date is sometimes blank, and a broken promise restarts the chase. | Cases sit in "pending callback" for months (SN-118). The two records disagree, and about 219 hours go on reconciling. |
| **SS-04** Plan selection for straightforward cases (PP-02, PP-16) | A simple case can take days because it sits in the wrong queue (SN-003). | Contact order is arbitrary and simple and complex cases are mixed (SN-029, SN-057). Escalating means marking a case "awaiting review". | Reviews a large escalation backlog (1,233 "awaiting review" outcomes). Can't tell straightforward from specialist cases (SN-039, SN-079). |
| **SS-05** Online payment with instant confirmation (PP-14) | Most don't know they can pay online (SN-017). Promises and payments are treated the same, which is confusing (SN-112). | A small payment reclassifies the case and loses its history (SN-044). | "Resolved" in one system can be "in progress" in another (SN-015). Finance doesn't trust the activity data (SN-070). |
| **SS-06** Reminder that points to self-service (PP-07) | Contacted at arbitrary moments, with no pointer to a way to handle it themselves. | Works through accounts in no strategic order, with no timing logic (SN-077, SN-033). | The contact strategy is reactive. People are contacted mainly when collections escalates them (SN-045). |

## What stands out

- **Customers:** they lack information (what they owe, what was agreed, how to pay), and the process makes them chase.
- **Representatives:** they absorb the manual work: checking, re-keying and repeat calls.
- **Team leaders and managers:** they feel it as missing visibility. They can't see progress, trust statuses or get reliable reports.

Most of these pain points trace back to one root cause: there is no single shared record of what was said, promised or paid.

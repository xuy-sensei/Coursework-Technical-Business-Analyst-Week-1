# Self-service candidates

The five self-service candidates (SS-01 to SS-05) from the as-is map, [as-is-process-map.bpmn](./as-is-process/as-is-process-map.bpmn). Pain points are from [pain_point_register.md](./pain_point_register.md) and JTBD statements from [jobs_to_be_done.md](./jobs_to_be_done.md). **Bold** pain points are shown on the map. Effort is a rough estimate, not costed.

| Candidate | Pain point it fixes | JTBD it serves | Why it suits self-service | Effort | Blocker |
|---|---|---|---|---|---|
| **SS-01** Contact and promise status check | **PP-04** re-contact not prevented; PP-03 history in three places | JTBD 5 (not contacted again about the same thing); JTBD 6 (see who was already contacted) | Same lookup every time. Read-only, so low risk. | Medium | Needs a single record of contacts. The database and email tracker don't sync (PF-02). |
| **SS-02** Balance and status lookup | **PP-04** re-contact; **PP-14** conflicting status; PP-09, PP-11 repeat calls | JTBD 5 (deal with it once); JTBD 7 (status consistent everywhere) | High-volume, repeatable question. Answer is the same for every customer. Removes repeat calls. | Medium | Customers would see statuses staff don't trust yet. Needs one status vocabulary (PF-02). |
| **SS-03** Promise-to-pay capture with date | **PP-12** promise date not recorded; **PP-13** typed twice; PP-15 broken promises | JTBD 2 (callback happens when promised); JTBD 3 (every callback made by its date) | Rule-based: a promise can't be saved without a date. Same data needed every time. | Medium | Dates must be recorded and honoured internally first (PF-01). Writes to two systems until PF-02 is done. |
| **SS-04** Plan selection for straightforward cases | **PP-16** escalations pile up; PP-02 no priority logic | JTBD 4 (know which cases are straightforward) | Standard plan options for simple cases, about 38% of cases (FA-03, medium confidence). Low judgement needed. | Large | Needs a rule to identify straightforward cases (PF-05). Vulnerable and disputed cases must be screened out first. |
| **SS-05** Online payment with instant confirmation | **PP-14** a promise is treated like a payment; small payment loses case history | JTBD 5 (deal with it once); JTBD 7 (recorded once) | Rule-based and repeatable. Instant confirmation replaces a call. | Medium to large | Payment must update the case without reclassifying it (PF-02). Payment provider integration. |

## Keep representative-led

Self-service should not handle these steps, because they involve risk or judgement:

- **Risk, vulnerable, legal or complaint cases (G2):** hardship can't be told apart from avoidance, and a wrong call is a compliance risk (SN-069, SN-006).
- **Hand-offs to neighbouring teams (H1):** these need context and a visible vulnerability flag (PF-04).
- **Escalated case review and "needs specialist?" (T16, G8):** deciding straightforward versus specialist is a judgement call until triage rules exist.
- **Non-standard plans and disputed balances:** these need negotiation, so they stay in the call step (T7).
- **Broken promises:** a rep decides whether to re-chase, reset the plan or escalate.

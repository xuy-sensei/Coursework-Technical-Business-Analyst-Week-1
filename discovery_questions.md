### Discovery questions for the project.

1. Duplicate contacts (Q3)
"Check the sample CSVs first: what share of accounts were contacted more than once within 7 days, and by which teams or channels? Then ask stakeholders only what the data can't show: why it happens (no shared log, handoff, or campaign overlap) and whether the CSVs reflect all contact channels."

(Serves Ops Leadership, Customers, Product. It gives a measurable baseline for the main success metric and for the problem statement's repeated-calls symptom, and saves stakeholder time for the causes.)
Ask / validate with: Gareth Evans (Team Leader) to validate causes and channel coverage; Priya Nair (Product Manager) for traceability to requirements. Baseline comes from the CSVs; Amina Rahman (Head of Debt Recovery Operations) reviews the result.

2. Missed follow-ups and the breakdown point (Q4)
"Check the sample CSVs first: what share of promised follow-ups have no recorded outcome, and at which step (promise-to-pay, callback, document request, handoff) are they most often dropped? Then ask reps and team leaders what the records miss, such as follow-ups done off-system in emails or spreadsheets."

(Serves Ops Leadership, Reps, Product. It locates where the process breaks, which feeds the As-Is map and the traceability from pain point to requirement, and separates truly missed follow-ups from unrecorded ones.)
Ask / validate with: Gareth Evans (Team Leader) to confirm what the records miss; Priya Nair (Product Manager) for the pain-point trace into the As-Is map. The missed-follow-up rate comes from the CSVs; Amina Rahman (Head of Debt Recovery Operations) reviews the result.

3. Self-service fit by contact type (Q6)
"Check the sample CSVs first: what share of inbound and outbound contacts are balance enquiries, payment confirmations, payment-plan set-up, address or contact updates, disputes, or hardship cases? Then ask reps which of these follow a predictable pattern with no judgement needed, and which the contact codes misclassify."

(Serves everyone. It sizes the automatable volume and sets the evidence base for the ranking of at least five opportunities, with stakeholders validating the data rather than supplying it.)
Ask / validate with: Gareth Evans (Team Leader) to validate the predictable-pattern calls and contact-code accuracy; Amina Rahman (Head of Debt Recovery Operations) for the self-service feasibility view; Priya Nair (Product Manager) for the opportunity ranking.

4a. How a rep recognises a case that must leave the flow (Q7)
"How does a rep recognise that a case must leave the standard flow (signals in the conversation, account flags, customer statements), what do they do at that point, and how often are cases handed over late or sent back? Also ask what balance errors reps see. Treat legal, hardship and vulnerability teams as hand-offs: confirm only how a case reaches them and what comes back, not how they work internally or how the legacy data is stored."

(Serves Reps, Ops Leadership, Finance on compliance. It defines the automation-to-rep boundary from the rep's point of view and addresses fears of over-automation, unclear ownership and cases bouncing back, while keeping the specialist teams' internals out of scope this week.)
Ask / validate with: Gareth Evans (Team Leader) to confirm the boundary and hand-offs match real practice; Amina Rahman (Head of Debt Recovery Operations) to confirm the hand-off boundary; Priya Nair (Product Manager) for the hand-off requirements.

4b. The customer's route from a stuck case to a person (Q19)
"Check the sample CSVs first for signs of customers getting stuck, such as repeat contacts, long time to resolve, or a handoff with no recorded outcome. Then ask how a customer reaches a person today, how long that takes, and what they see when they need a human and can't get one."

(Serves Customers, Reps, Ops Leadership. It tests the adoption blocker of customers having no route to a human, and keeps the focus on the current experience rather than a future design.)
Ask / validate with: Gareth Evans (Team Leader) to confirm the current escalation route; Amina Rahman (Head of Debt Recovery Operations) to confirm the current escalation route is accurate; Priya Nair (Product Manager) for the pain-point trace.

5. The 15% revenue loss (Q11)
"Check finance_assumptions_sample.csv first: what balance base, period and breakdown does it give for the estimated 15% loss? Then ask Daniel to validate it rather than supply it: how much is delay, inconsistent handling, or uncollectable debt, and which part can a process change realistically recover?"

(Serves Finance, Ops Leadership, Product. It tests the headline number before it goes into the ROI model, and separates collections uplift from hard savings.)
Ask / validate with: Daniel Okoye (Finance) to validate the assumptions and the uplift versus hard-savings split; Amina Rahman (Head of Debt Recovery Operations) for the recoverable share; Priya Nair (Product Manager) for the ROI model inputs.

6. Cost and time baseline (Q12 and Q8 combined)
"Check finance_assumptions_sample.csv first: what does it already give for average handle time, contacts per case, days to resolution and cost per case for straightforward cases? Then ask Daniel to validate those figures and fill only the gaps, and ask Gareth what share of rep time goes on data entry and reconciliation rather than customer conversations."

(Serves Finance, Ops Leadership, Reps. It gives the hard-savings and hours-freed baseline that the 12-month payback depends on.)
Ask / validate with: Daniel Okoye (Finance) to validate the cost and handle-time figures; Gareth Evans (Team Leader) for the rep-time split; Amina Rahman (Head of Debt Recovery Operations) for the hours-freed estimate.

### Parked for later consideration

- **Data readiness (from old Q16):** how accurate and accessible the account and balance data in the legacy database is for a portal. Out of scope this week because it needs the legacy database internals. Revisit once discovery moves to feasibility, with Priya Nair (Product Manager) as the first contact. Only rep-visible balance accuracy is kept, in question 4a.
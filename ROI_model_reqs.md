### Finance stakeholder information (Daniel)

At a minimum, I need four things:

An assumptions tab, with every input traced to a source (the finance assumptions file, the activity tracker, or flagged as your own estimate).
Hard savings (agent time, duplicated effort) kept separate from hoped-for recovery uplift, so I can see what's defensible if the uplift gets challenged.
A simple low/base/high sensitivity on the two or three drivers that move the answer most, with the 12-month payback shown under each.
At least five opportunities ranked by 12-month ROI, effort and P&L impact.
Please don't just take the 15% revenue loss figure as given. Show how you'd test it against the sample data, and if something has compliance implications, flag it in a notes column rather than modelling it in depth.

---

Questions to Daniel:

1. Counting "Hard Savings": When we save agent hours (e.g., cutting duplicate contacts or manual reconciliation), do you let us count redeployed capacity as a hard saving (since Amina wants to shift hours to complex cases rather than cut headcount), or do you only count cash/headcount reductions as hard savings?

2. Costs & Effort: For the 12-month payback and effort ranking, do you have rough ballpark build/run cost bands we should use (or an hourly/day rate for dev effort), or should I model effort as relative sizing (e.g., T-shirt sizes / person-days) until delivery quotes it?

3. Discounting & Timing: For the 12-month ROI/payback, are we assuming a straight 12 months of full run-rate benefit (ignoring ramp-up time and discount rates), or do you want a phased ramp-up (e.g., 3 months build + 9 months live)?

4. Testing the 15% Loss: When testing the 15% revenue loss against the sample data, is there a specific metric in the activity tracker you'd consider the strongest proxy (e.g., ageing balances past X days, or broken promises-to-pay)?

5. P&L Impact Definition: In item 4, when you say rank by "12-month ROI, effort and P&L impact," do you mean net £ impact in Year 1 (savings + uplift minus build/run cost), or gross savings before build cost?


Answers from Daniel:

1. Hard savings: Redeployed capacity is not a hard saving on its own. I'd count it as hard only where cash actually leaves the cost base (overtime, agency, avoided hires, unfilled vacancies). Otherwise show it as a separate "capacity released" line, and only credit it as uplift if it's tied to a measurable recovery outcome on complex cases.

2. Costs: I don't have build/run bands or dev day rates to give you. Use whatever is in finance_assumptions_sample.csv, and if there's nothing there, use relative sizing (T-shirt sizes or person-days) clearly labelled as your estimate.

3. Timing: Use a phased ramp, not 12 months of full run-rate. Make build months and ramp-up % explicit inputs and include them in the sensitivity. Skip discounting at a 12-month horizon, but state that you've skipped it.

4. Testing the 15%: I can't name a single metric from the data. Look for proxies that link operational behaviour to outcome, such as follow-up delay or gaps between actions against what happened to the account, or broken promises-to-pay. Ageing balances alone show the outcome but not the cause, so treat the 15% as a hypothesis and show what the sample does and doesn't support.

5. P&L impact: Net Year 1 (savings plus uplift, minus build and run cost). Show the gross figure next to it and keep hard savings and uplift as separate lines.

---

### What makes a good model
Whatever approach you use to build your model, check it against these habits.

Every number has a source and a confidence level, and observed facts sit apart from assumptions.
Every result shows its formula, so a sceptical reader can trace it.
Benefits are split by type, and staff time freed is not treated as cash.
Nothing is counted twice.
Scenarios change only the assumptions the model is least sure about.
The ranking looks at value, effort, confidence and risk, and the recommendation follows from it.

Make the table relatively simple

Leave out: 
- multi-year forecasts
- discouting
- every possible scenario

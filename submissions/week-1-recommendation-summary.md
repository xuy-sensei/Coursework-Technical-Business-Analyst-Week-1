# Week 1 recommendation summary

Based on [opportunities_model.md](./opportunities_model.md) and [opportunities_scenarios.md](./opportunities_scenarios.md). Inputs are in [ROI_baseline_and_assumptions.md](./ROI_baseline_and_assumptions.md).

## Ranking

Ranked by 12-month ROI, then effort, confidence and risk. ROI and payback are the base case.

| Rank | Opportunity | Year 1 cost | 12-month ROI | Payback (months) | Effort | Confidence | Risk |
|---|---|---|---|---|---|---|---|
| 1 | SS-03 Promise-to-pay capture with date | £102,000 | 1,387% | 0.5 | Medium | Low (uplift is a finance guess) | Medium: dates must be honoured internally first (PF-01); writes to two systems until PF-02 |
| 2 | SS-04 Plan selection for straightforward cases | £204,000 | 1,082% | 0.6 | Large | Low (uplift applied in full to a subset) | High: vulnerable and disputed cases must be screened out; needs a rule for straightforward cases (PF-05) |
| 3 | SS-01 Contact and promise status check | £102,000 | -95% | n/a | Medium | Medium (tracker data) | Low: read-only, but needs one contact record (PF-02) |
| 4 | SS-02 Balance and status lookup | £102,000 | -100% | n/a | Medium | Low (benefit not priced) | Medium: customers would see statuses staff don't yet trust |
| 5 | SS-05 Online payment with instant confirmation | £204,000 | -99% | n/a | Medium to large | Low (rough upper bound) | High: payment provider integration; payment must not reclassify the case |

The ranking holds in the conservative, base and optimistic scenarios. SS-03 and SS-04 are the only ones that pay back, and only through the finance uplift. SS-01, SS-02 and SS-05 have no cash benefit. SS-05 ranks last because it has the highest cost for the weakest benefit. SS-01 ranks above SS-02 because it has a priced time benefit and is the better enabler.

## Top Phase 1 opportunity

**SS-03 Promise-to-pay capture with date**, because it has the best 12-month ROI (1,387%, still 551% at half the uplift) for a medium-effort build and a rules-based change (a promise cannot be saved without a date).

## What comes next and when

- **Second opportunity:** SS-04 Plan selection for straightforward cases.
- **Timing:** start about 3 months after SS-03 goes live. That is around month 7, once SS-03 has been through its 50% ramp (months 4 to 6) and is running at full benefit. This timing is my own estimate.
- **Trigger for starting it:**
  1. The SS-03 pilot shows a recovery uplift against the control group that is clearly above break-even (see below).
  2. The rule for identifying straightforward cases (PF-05) is agreed.
  3. Compliance has signed off the screening that keeps vulnerable, disputed and risk-flagged accounts (16%) with representatives.

## Deferred to later phases

- **SS-01 and SS-02 (status lookups):** neither has a priced return, and both need one contact record and one status vocabulary (PF-02). Revisit them once that data fix exists, when they should be cheaper and customers can trust the statuses they would see.
- **SS-05 (online payment):** it has the highest cost for the weakest evidence, needs a payment provider integration, and needs the promise-versus-payment confusion (PP-14) fixed first.
- **Representative-led cases:** risk, vulnerable, legal, complaint and hand-off cases stay with representatives and are not modelled.
- **Left out of the model:** multi-year forecasts and discounting.

## Biggest uncertainty and how to test it

**The recovery uplift.** The 2.5% (FA-08) and 4% (FA-07) are finance's best guess, rated Low confidence, and they make up nearly all of the benefit for SS-03 and SS-04. Without them, nothing pays back.

How to test it:
1. **Before launch, check the tracker:** the 15% revenue loss is a hypothesis. In the sample, 14.8% of activities have no follow-up date and 49% of follow-ups happened after the due date (FA-06 says 14%). Neither proxy is linked to recovered £ yet.
2. **Pilot with a control group:** release SS-03 to a subset of accounts and compare recoveries per account with similar accounts that don't have it, over 2 to 3 months.
3. **Decision threshold:** SS-03 breaks even at an uplift of about 0.14% of monthly recoveries (about £11,400 a month), which is under 6% of finance's 2.5% estimate. Go if the pilot clears that with margin; if it does not, stop before building SS-04.

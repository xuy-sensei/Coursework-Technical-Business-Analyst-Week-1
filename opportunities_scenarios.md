# Opportunity scenarios

Conservative, base and optimistic cases for the five opportunities in [opportunities_model.md](./opportunities_model.md). The base case is the model as it stands. Only the three least certain drivers change; everything else (costs, hourly rate, hours, 2.17-month sample period) is held at its base value.

## Scenarios

| Assumption | Conservative | Base | Optimistic |
|---|---|---|---|
| A-04 Recovery uplift from promise capture (SS-03) | 1.25% | 2.5% | 3.75% |
| FA-07 Recovery uplift from plan selection (SS-04) | 2% | 4% | 6% |
| Build months before go-live (3 months at 50% benefit after go-live) | 4 | 3 | 2 |
| Full-benefit months in year 1 (result of the row above) | 6.5 | 7.5 | 8.5 |

| Opportunity | Conservative ROI | Base ROI | Optimistic ROI |
|---|---|---|---|
| SS-01 Contact and promise status check | -95% | -95% | -94% |
| SS-02 Balance and status lookup | -100% | -100% | -100% |
| SS-03 Promise-to-pay capture with date | 551% | 1,387% | 2,419% |
| SS-04 Plan selection for straightforward cases | 414% | 1,082% | 1,906% |
| SS-05 Online payment with instant confirmation | -99% | -99% | -99% |

| Opportunity | Conservative payback (months) | Base payback (months) | Optimistic payback (months) |
|---|---|---|---|
| SS-01 Contact and promise status check | n/a (137) | n/a (137) | n/a (137) |
| SS-02 Balance and status lookup | n/a | n/a | n/a |
| SS-03 Promise-to-pay capture with date | 1.0 | 0.5 | 0.3 |
| SS-04 Plan selection for straightforward cases | 1.3 | 0.6 | 0.4 |
| SS-05 Online payment with instant confirmation | n/a (651) | n/a (651) | n/a (651) |

## How the scenarios are worked out

- **Method:** each scenario reruns the base model with the changed assumptions. Benefit = monthly benefit x full-benefit months. Net benefit = total benefit - year 1 cost. ROI = net benefit / year 1 cost. Payback = year 1 cost / (total benefit / full-benefit months).
- **Uplift ranges:** the conservative and optimistic uplifts are half and 1.5 times finance's best guess (FA-08 for promise capture, FA-07 for plan selection). The range is my own estimate, not a finance figure, because the uplifts are Low confidence.
- **Build months:** full-benefit months = 3 months at 50% (1.5) + the remaining months at 100%. With 4 build months that is 1.5 + 5 = 6.5; with 3, 1.5 + 6 = 7.5; with 2, 1.5 + 7 = 8.5.
- **Worked example, SS-03 conservative:** time £2,222 per month + cash £8,000,000 x 1.25% = £100,000 per month = £102,222 per month x 6.5 = £664,443. Net benefit £664,443 - £102,000 = £562,443. ROI £562,443 / £102,000 = 551%. Payback £102,000 / £102,222 = 1.0 month.

## Reading the results

- **The ranking does not change.** SS-03 and SS-04 pay back in every scenario, SS-03 stays ahead on ROI, and SS-04 gives the larger net benefit (£845,014 conservative, £2,206,401 base, £3,887,788 optimistic).
- **SS-01, SS-02 and SS-05 never pay back.** They have no cash benefit, so their ROI barely moves, because the only thing that changes for them is a small time benefit. Their value is not priced here (SS-01, SS-02) or is a rough upper bound (SS-05).
- **The result still depends on the finance uplift.** Even at half the uplift the ROI stays above 400%. The uplift would have to fall to almost nothing for SS-03 or SS-04 to stop paying back. That is the number to challenge first.
- **Not flexed:** the high-complexity build cost (A-07, £170,000) is also Low confidence and would lower SS-04's ROI if it rose. It is held at its base value to keep to three drivers.

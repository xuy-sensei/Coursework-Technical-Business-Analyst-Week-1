# Opportunities model

Five self-service opportunities (SS-01 to SS-05, see [ss_candidate_table.md](./ss_candidate_table.md)) on the same terms. Inputs are in [ROI_baseline_and_assumptions.md](./ROI_baseline_and_assumptions.md) (B-, A- IDs) and [data/finance_assumptions.csv](../data/finance_assumptions.csv) (FA- IDs). Requirements are in [ROI_model_reqs.md](./ROI_model_reqs.md).

Basis: year 1 = 3 build months, then 50% of benefit in months 4 to 6 and 100% after, so **7.5 months of full benefit** (Daniel's phased-ramp answer; own estimate, not in the assumptions table). No discounting. Time figures come from the tracker, which covers 3,214 of the 3,246 accounts in the export, converted to months at 2.17 months for the sample period.

## Opportunities

| Opportunity | Build (£) | Running (£) | Year 1 cost (£) |
|---|---|---|---|
| SS-01 Contact and promise status check | 85,000 | 17,000 | 102,000 |
| SS-02 Balance and status lookup | 85,000 | 17,000 | 102,000 |
| SS-03 Promise-to-pay capture with date | 85,000 | 17,000 | 102,000 |
| SS-04 Plan selection for straightforward cases | 170,000 | 34,000 | 204,000 |
| SS-05 Online payment with instant confirmation | 170,000 | 34,000 | 204,000 |

Build: A-05 (85,000) for medium effort; SS-04 and SS-05 use the high-complexity estimate A-07 (170,000), because FA-12 is blank. Running = A-08, 20% of build per year (median maintenance cost in years 1 to 3): £85,000 x 20% = £17,000 and £170,000 x 20% = £34,000.

| Opportunity | How the benefit is worked out | Time freed (£) | Cash benefit (£) |
|---|---|---|---|
| SS-01 Contact and promise status check | Duplicate-flagged status checks outside reconciliation (the full pool): 73.25 h in sample ÷ 2.17 = 33.75 h per month x 7.5 months x £22 (A-01) | 5,570 | 0 |
| SS-02 Balance and status lookup | Higher customer satisfaction, less frustration. Customer-facing, so not priced as money saved for the business | 0 | 0 |
| SS-03 Promise-to-pay capture with date | Time: B-02 101 h per month x 7.5 months x £22. Cash: £8,000,000 (B-01) x 2.5% (FA-08) = £200,000 per month x 7.5 months | 16,665 | 1,500,000 |
| SS-04 Plan selection for straightforward cases | Time: 3,214 accounts ÷ 2.17 = 1,481 cases per month x 38% (A-02) x 84% (excludes the 16% with `risk_flag` = Y) = 473 cases x 8 min (A-03) / 60 = 63.0 h x 7.5 months x £22. Cash: £8,000,000 x 4% (FA-07) = £320,000 per month x 7.5 months | 10,401 | 2,400,000 |
| SS-05 Online payment with instant confirmation | Calls that end in a promise to pay: 30.9 h in sample ÷ 2.17 = 14.25 h per month x 7.5 months x £22. No cash line: finance gives no uplift for online payment | 2,351 | 0 |

Each time figure assumes the activity is removed entirely. That is an upper bound, because no take-up rate is available (FA-13 is blank), so real time freed would be lower.

| Opportunity | Total benefit (£) | Net benefit (£) | ROI | Payback (months) | Net benefit, cash only (£) |
|---|---|---|---|---|---|
| SS-01 Contact and promise status check | 5,570 | -96,430 | -95% | n/a (over 120) | -102,000 |
| SS-02 Balance and status lookup | 0 | -102,000 | -100% | n/a | -102,000 |
| SS-03 Promise-to-pay capture with date | 1,516,665 | 1,414,665 | 1,387% | 0.5 | 1,398,000 |
| SS-04 Plan selection for straightforward cases | 2,410,401 | 2,206,401 | 1,082% | 0.6 | 2,196,000 |
| SS-05 Online payment with instant confirmation | 2,351 | -201,649 | -99% | n/a (over 120) | -204,000 |

Net benefit = total benefit - year 1 cost. ROI = net benefit / year 1 cost. For SS-03, £1,414,665 / £102,000 = 1,387%. Payback = year 1 cost / (total benefit / 7.5). For SS-03, £102,000 / (£1,516,665 / 7.5) = £102,000 / £202,222 per month = 0.5 months. The 7.5 is the full-benefit months from the ramp, so payback counts months of live benefit at full run-rate; the 3 build months and the half-speed months come before it.

## Without the uplift (hard savings only)

Time freed is capacity released, not cash (Daniel's answer 1): no overtime, agency or hiring cost leaves the bank, so hard cash savings are £0 for every opportunity. The only cash line is the finance uplift estimate (Low confidence).

| Opportunity | Hard cash savings (£) | Uplift (£) | Year 1 cost (£) | Net, hard savings only (£) | Net, with uplift (£) |
|---|---|---|---|---|---|
| SS-01 | 0 | 0 | 102,000 | -102,000 | -96,430 |
| SS-02 | 0 | 0 | 102,000 | -102,000 | -102,000 |
| SS-03 | 0 | 1,500,000 | 102,000 | -102,000 | 1,414,665 |
| SS-04 | 0 | 2,400,000 | 204,000 | -204,000 | 2,206,401 |
| SS-05 | 0 | 0 | 204,000 | -204,000 | -201,649 |

## How to read this

- **The uplift drives the whole ranking.** Without it, no opportunity pays back. With it, SS-03 and SS-04 return far more than they cost. That uplift is a finance guess (FA-07, FA-08, Low confidence), taken here at full value and assumed to add together. The low, base and high sensitivity should test it.
- **Time freed is small.** Even with every activity removed, the largest time benefit is about £16,700 over the year (SS-03). It is a capacity line, not cash.
- **No double-counting.** All reconciliation time (including duplicate-flagged reconciliation, 1,054 of 1,458 activities) sits in SS-03. SS-01 takes all the duplicate-flagged status checks that are not reconciliation; SS-02 has no priced time benefit, so the pool is not shared. SS-04 and SS-05 draw on separate time (case handling and payment calls), though some overlap with status checks may remain.
- **Benefits not priced, only described.**
  - SS-01: one visible contact history, fewer repeat contacts, and the groundwork the others depend on (PF-02).
  - SS-02: higher customer satisfaction and less frustration, plus one status vocabulary (JTBD 5 to 7).
  - SS-03: fewer follow-ups with no date (B-03, 675 per month) and fewer late callbacks.
  - SS-05: instant confirmation and less confusion between a promise and a payment.
  - SS-01 and SS-02 are better judged as enablers for SS-03 and SS-04 than on their own return.
- **Compliance.** SS-04 excludes the 16% of accounts with `risk_flag` = Y. Vulnerable, disputed and non-standard cases stay with representatives.
- **Weakest inputs.** The high-complexity build cost (A-07), the assumption that each activity is removed entirely, and the finance uplifts are all Low confidence.

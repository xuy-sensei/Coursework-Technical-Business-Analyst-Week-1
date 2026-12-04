# ROI baseline and assumptions

Inputs for the ROI model in [ROI_model_reqs.md](./ROI_model_reqs.md). Observed facts (baseline) are kept apart from assumptions. Tracker figures come from `recovery_activity_tracker.csv`, which covers 3,214 accounts from 1 Jan to 7 Mar 2026 (about 9.5 weeks). It is a sample, so treat counts as indicative and don't scale them to the full book yet.

## What would change, and can we measure it?

| Fact that would change | Opportunity | Measured now | Re-measure after launch |
|---|---|---|---|
| Spreadsheet reconciliation time | SS-03, PF-02 | Yes: `spreadsheet_reconcile` activities and minutes | Same tracker query, since the activity should disappear |
| Follow-ups with no date, or late | SS-03, PF-01 | Yes: blank `next_follow_up_date`; next activity after the due date | Same two checks. Needs consistent date formats. |
| Re-contact on the same day or by 2+ reps | SS-01, SS-02 | Yes: same-day activities per account; `duplicate_check_flag` | Same checks, once contacts sit in one record |
| Time spent on activities flagged as duplicates | SS-01, SS-02, PF-02 | Yes: `duplicate_check_flag` = Y and `minutes_spent` | Same query once contacts sit in one record |
| Minutes per straightforward case | SS-04 | Partly: tracker has minutes per activity, not per case (FA-04 is an estimate) | Needs a case-level time measure to be added |
| Monthly recoveries (uplift) | SS-03, SS-04 | No: only the finance baseline (FA-09) exists | Finance monthly figure, compared with a control group |
| Inconsistent statuses | PF-02 | Yes: spellings and blanks in `current_status` | Count of distinct status codes should fall to the agreed list |

## Baseline inputs (observed)

| ID | input | value | unit | source | confidence |
|---|---|---|---|---|---|
| B-01 | Monthly recovery baseline | 8,000,000 | GBP per month | FA-09 (finance workbook) | Medium |
| B-02 | Time spent on spreadsheet reconciliation | 101 (218.7 hours over the sample period; 1,458 activities, 19% of 1,153.8 logged hours) | hours per month | Tracker: `activity_type` = `spreadsheet_reconcile`, sum of `minutes_spent`, divided by 2.17 months (66 days, 1 Jan to 7 Mar 2026) | Medium |
| B-03 | Activities with no follow-up date | 675 (1,465 of 9,890 activities over the sample period, 14.8%; 192 of 1,195 promises to pay, 16%) | activities per month | Tracker: blank `next_follow_up_date`, divided by 2.17 months. By calendar month: Jan 688, Feb 729, Mar (1 to 7) 48. Compare FA-06 (14%). | Medium |
| B-04 | Accounts with 2+ activities on the same day | 284 (617 of 3,214 accounts over the sample period, 19.2%; 664 account-days) | accounts per month | Tracker: count by `account_id` and `activity_date` after parsing the mixed ISO and dd/mm/yyyy dates, divided by 2.17 months. Account-days per month is about 306. By calendar month (account-days): Jan 308, Feb 320, Mar (1 to 7) 36. | Medium |
| B-05 | Time spent on activities flagged as duplicates | 106 (230.1 hours over the sample period; 2,020 activities, 20% of logged hours, across 1,531 accounts) | hours per month | Tracker: `duplicate_check_flag` = Y, sum of `minutes_spent`, divided by 2.17 months. Overlaps B-02 (1,054 activities, 156.9 hours in the sample, about 72 hours per month) and may overlap B-04, so don't add them together. | Medium |

## Assumptions

| ID | assumption | value | unit | source | confidence |
|---|---|---|---|---|---|
| A-01 | Representative hourly cost | 22 | GBP per hour | FA-01 (finance workbook) | High |
| A-02 | Share of cases that are straightforward | 38 (38% in FA-03) | % of cases | FA-03. The export flags 2,516 of 3,246 accounts (78%) as `self_service_candidate`, so test this one. | Medium |
| A-03 | Time saved per straightforward case | 8 (18 minutes today, 10 target) | minutes | FA-04 and FA-05. The 10-minute figure is a target, not a measured result. | Medium |
| A-04 | Recovery uplift from promise capture (SS-03) | 2.5 (4% for plan selection in FA-07) | % of monthly recoveries | FA-08 (finance estimate). Keep separate from hard savings and test low, base and high. | Low |
| A-05 | Build cost, medium complexity | 85,000 (FA-12 high complexity is blank, so size it relatively) | GBP | FA-11 (product delivery estimate) | Medium |
| A-06 | Build time and ramp-up | 3 build months, then 50% of benefit in months 4 to 6 and 100% after (7.5 full-benefit months in year 1) | months, % of benefit | Own estimate, using Daniel's phased-ramp answer. Discounting skipped at 12 months. | Low |
| A-07 | Running cost | 15 | % of build cost per year | Own estimate. No run-cost source from finance. Charged for the full year as a conservative simplification. | Low |
| A-08 | Build cost, large and medium-to-large (FA-12 is blank) | 150,000 (SS-04); 115,000 (SS-05) | GBP | Own estimate: SS-04 at about 1.75x FA-11; SS-05 midway between FA-11 and the SS-04 figure | Low |
| A-09 | Split of duplicate-flagged status-check time between SS-01 and SS-02 | 50 / 50 | % each | Own estimate. Both fix the same re-contact problem, so the pool is shared to avoid double-counting. | Low |

## Notes

- **Testing the 15% revenue loss:** the tracker supports two proxies, missing follow-up dates (B-03) and follow-ups where the next activity came after the due date. In the sample, that second check holds for 2,761 of 5,684 follow-ups (49%), far above FA-06's 14%. Neither proxy links to recovered £, so the 15% stays a hypothesis.
- **B-02 and B-05 double-count:** the two are not mutually exclusive. 1,054 of the 1,458 `spreadsheet_reconcile` activities (72%) are also flagged `duplicate_check_flag` = Y. Only `spreadsheet_reconcile` and `status_check` activities carry the flag. Combined unique time is about 292 hours in the sample (about 135 per month): 218.7 + 230.1 − 156.9. Value either B-02 or B-05 per benefit, or the union, never the sum.
- **Hard savings vs capacity:** B-02 and A-03 free staff time, not cash. Per Daniel, show them as "capacity released" unless overtime, agency or avoided hires leave the cost base.
- **Compliance:** 519 accounts (16%) carry `risk_flag` = Y. Flag them in a notes column and keep them out of self-service volumes rather than modelling them.

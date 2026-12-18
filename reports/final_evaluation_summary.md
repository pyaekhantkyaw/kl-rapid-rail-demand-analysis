# Rapid Rail demand forecast · Final evaluation

**Recommendation** — Use Ridge B as a monitored aid for next-day network demand planning. Keep the previous week's count visible alongside it.

From 9 November through 6 December 2026, we evaluated 28 consecutive one-day forecasts.
Each forecast assumes the previous day's total was already available. Ridge B was fitted through 8 November.
These dates were held out of model fitting and selection. Earlier exploratory analysis covered the full series.
The 28 forecasts cover 18,132,434 of the 206,840,877 recorded journeys across 340 days.

| Test measure | Ridge B | Last week |
|---|---:|---:|
| Mean absolute error, journeys per day | 29,349 | 53,257 |
| Root mean squared error, journeys per day | 55,047 | 80,324 |
| WAPE | 4.53% | 8.22% |
| R² | 0.747 | 0.461 |
| Mean signed error, forecast minus observed | -5,924 | +13,640 |
| Days with underestimates | 22 | 13 |

**Results** — Ridge B reduced MAE by **23,908 journeys per day** (44.9%) relative to the weekly forecast. Ridge was closer on 19 dates and had lower MAE in 3 of 4 weeks.
The validation reduction in MAE was 21.3%. Both methods had larger test errors.
The weekly method deteriorated more.

**How stable was the advantage?** The first two weeks accounted for 99.5% of the net reduction
in absolute error. The last two weeks were close, with a daily difference of 245 journeys in favour of Ridge.
The weekly rule won the last week. This four-week sample cannot establish a typical annual gain.

**Main risk** — Ridge came in low on 22 test days after 23 low forecasts in validation.
On days when Ridge was low, the average shortfall was 22,447 journeys.
The largest shortfall was 59,766 on 10 November.
Its largest absolute error went in the other direction. On 9 November it forecast 731,089 against 470,696
observed journeys. The [MREC calendar](https://nmrr.gov.my/storage/LQodSROTZmT2pMgs9cV1QwO5kV0rHjUA9EmCn9ge.pdf#page=1)
lists 9 November as a Deepavali holiday. This provides context only. Both forecasts missed that date.

## Planning safeguards

- Confirm that the prior day's count is complete before using Ridge. If it is late, flag the forecast as unavailable and show the weekly reference only when its source count is verified.
- Flag holidays, unusual prior weeks and known service changes for human review. Record the original forecast and any manual adjustment separately.
- Track both methods on every new date. Review weekly MAE, mean signed error, the share of low forecasts and the largest underestimates. Avoid switching methods based on one week's result.
- Use this evidence for daily network totals only. Station demand, hourly crowding, train frequency and long-range forecasts require additional evidence.

## Next evaluation

Keep this result fixed. Test calendar features or a correction for frequent low forecasts using earlier development folds.
Agree on the relative costs of forecasting too low and too high with planners. Assess any revised method on a fresh,
later period covering both regular and exceptional dates. Avoid tuning on these 28 test outcomes.

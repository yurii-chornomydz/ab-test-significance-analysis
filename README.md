# A/B Test Analysis: Statistical Significance in Python and Tableau

Analysis of four A/B tests with a two-proportion z-test in Python and an interactive Tableau Public dashboard showing conversion metrics and statistical significance.

## Dashboard

[A/B Test Dashboard on Tableau Public](https://public.tableau.com/app/profile/yurii.chornomydz/viz/PortfolioProject2_17962127047420/Significance)

The dashboard has two pages: **AB Test** (group composition and event comparison) and **Significance** (results of the z-tests).

## Goal

Check whether four A/B tests changed the purchase funnel metrics, using statistical methods in Python, and prepare the results for visualization in Tableau.

## Data

- Source: Google BigQuery (project `data-analytics-mate`)
- 800,996 aggregated rows, no missing values or duplicates
- Period: 2020-11-01 to 2021-01-27
- 4 tests, each with two groups: group 1 (control) and group 2 (test), with nearly equal group sizes

## Metrics

All metrics are calculated per session:

- add_payment_info / session
- add_shipping_info / session
- begin_checkout / session
- new_accounts / session

## Method

- Two-proportion z-test, significance level 0.05
- Segments: total, and by continent, country, device and traffic channel

## Output

- CSV with 1,968 rows of results for Tableau: [download](https://drive.google.com/file/d/1bw-tiXCzt1R0nD3qVc6WxidE32udx5tj/view?usp=sharing)
- Tableau Public dashboard with significance

## Tools

- SQL (Google BigQuery)
- Python: pandas, scipy, statsmodels
- Tableau Public

## Key findings

**Total results: 6 of 16 checks are significant.**

- **Test 1:** significant growth in three funnel metrics: add_payment_info +12.54% (4.38% → 4.93%, p = 0.0001), add_shipping_info +6.56% (p = 0.009), begin_checkout +6.66% (p = 0.003). new_accounts changed by -3.35%, not significant.
- **Test 2:** no significant changes (p-values from 0.215 to 0.556).
- **Test 3:** begin_checkout decreased by 3.35% (13.61% → 13.15%, p = 0.012); other metrics not significant.
- **Test 4:** begin_checkout decreased by 2.35% (p = 0.046) and new_accounts by 3.36% (p = 0.018).

**Segment results:** 370 of 1,794 comparisons are significant (20.6%).

- **Organic Search:** begin_checkout dropped significantly in all four tests (from -8.0% to -9.5%).
- **Tablet:** begin_checkout dropped significantly in tests 1, 3 and 4 (small group, about 1,000-2,400 sessions).
- **Undefined channel:** begin_checkout grew significantly in tests 1, 2 and 3.

## Recommendations

- The change from test 1 looks like a candidate for rollout, but Organic Search and tablet should be checked separately first: metrics dropped there in the same test.
- The changes from tests 3 and 4 worsen begin_checkout and should not be rolled out without additional analysis.
- Test 2 had no effect.
- Always check test results by channel and device, not only in total.

## Limitations

- 16 checks in total: at the 0.05 level about one result may be significant by chance. Results close to the threshold (test 4, begin_checkout, p = 0.046) are especially sensitive.
- In segments, about 90 of 1,794 comparisons would be significant by chance, and no multiple-comparison correction was applied. Segments overlap, so the comparisons are not independent.
- Funnel events are counted as events, not unique sessions, so the independence assumption holds only approximately.
- Small segments and countries give unstable results. Statistical significance does not guarantee practical importance.

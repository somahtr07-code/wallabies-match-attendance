# What Draws Crowds to Wallabies Home Tests?

> **Work in progress (December 2026).** All numbers and figures come from the notebook output in `notebooks/b01-match-attendance.ipynb`.

## 1. Introduction

<!-- SOMA: one or two sentences in your own words on why this question matters to you. -->

Project A mapped where residents born in the Rugby World Cup 2027 countries live across Greater Melbourne, as a proxy for potential ticket demand. It did not test whether these communities actually attend matches. This project takes the next step by asking which match characteristics are associated with a higher share of stadium seats filled at Wallabies home test matches in Australia between 2022 and 2026.

## 2. Data

- **Matches.** All 23 men's home test matches played in Sydney, Melbourne, Brisbane and Perth from 2022 to 2026. Dates, venues, kickoff times and attendance come from Austadiums, an independent stadium information site.
- **Venue capacity.** Official pages of each stadium or state government venue authority.
- **Opponent strength.** World Rugby men's ranking points from the most recent weekly ranking before each match.
- **Residents born in the opponent's country.** ABS 2021 Census (TableBuilder, country of birth by Significant Urban Area). Ireland includes Northern Ireland, and the British & Irish Lions combine England, Scotland, Wales, Ireland and Northern Ireland.
- **Fill rate.** Attendance divided by venue capacity, calculated in the notebook.

All data files are in the `data` folder, the notebook is in `notebooks`, and the charts are in `figures`.

## 3. Method

The outcome is the fill rate. Five match characteristics are examined: residents born in the opponent's country, opponent ranking points, a Lions indicator, night kickoff (local time of 17:00 or later) and a Melbourne indicator. The notebook fits an ordinary least squares (OLS) regression, checks its assumptions, and then fits a fractional logit model, which suits an outcome that is a proportion between 0 and 1. OLS p-values use HC3 standard errors, which are designed for small samples. Findings that hold under both models are treated as the main results.

## 4. Results

**Table 1. Summary of the fill rate (23 matches)**

| Mean | Median | Minimum | Maximum | Skewness | Matches at 98%+ of capacity |
|---|---|---|---|---|---|
| 0.885 | 0.903 | 0.551 | 1.002 | -1.43 | 7 |

**Table 2. Regression results**

| Characteristic | OLS coefficient | OLS p (HC3) | Logit coefficient | Logit p (robust) |
|---|---|---|---|---|
| Residents born in opponent's country (thousands) | -0.0004 | 0.346 | -0.0067 | 0.016 |
| Opponent ranking points (centred) | 0.0151 | 0.003 | 0.1565 | <0.001 |
| Lions match | 0.1145 | 0.045 | 1.5092 | 0.002 |
| Night kickoff | 0.0430 | 0.496 | 0.4054 | 0.340 |
| Melbourne venue | -0.0227 | 0.731 | -0.2956 | 0.521 |

OLS R-squared = 0.509 (adjusted 0.364), overall F-test p = 0.023. Logit coefficients are on the log-odds scale, so only their direction and p-values are compared with OLS.

**Table 3. Model checks (OLS)**

| Check | Result | Meaning |
|---|---|---|
| Breusch-Pagan | p = 0.72 | Error spread is roughly constant |
| Durbin-Watson | 1.599 | Little correlation between neighbouring matches |
| VIF | 1.09 to 1.90 | No multicollinearity |
| Fitted values | Two above 1.0 | A straight line ignores the capacity limit, so a fractional logit model is also used |

**Table 4. Expectations compared with results**

| Expectation | Result (OLS with HC3 / fractional logit) | Supported? |
|---|---|---|
| More residents born in the opponent's country, larger crowds | No positive association. Negative and significant only in the logit model (OLS p = 0.346, logit p = 0.016) | No |
| Lions matches attract larger crowds | Higher fill rate in both models (OLS p = 0.045, logit p = 0.002) | Yes |
| Night matches attract higher demand | Positive but not significant (OLS p = 0.496, logit p = 0.340) | No |
| Stronger opponents sell more tickets | Higher fill rate in both models (OLS p = 0.003, logit p < 0.001) | Yes |
| Sydney and Brisbane sell more than Melbourne and Perth | Melbourne coefficient negative but not significant (OLS p = 0.731, logit p = 0.521). Only Melbourne was tested | No (partly tested) |

![Fill rate for each match, coloured by host city](figures/fig1_fill_rate_by_match.png)

![Residuals against fitted values](figures/fig2_residuals.png)

![Fill rate against residents born in the opponent's country](figures/fig3_community_vs_fill_rate.png)

## 5. Discussion

<!-- SOMA: write each paragraph in your own words. The notes inside these comments are hidden on GitHub. -->

**Why community size showed no positive link.**
<!--
- The variable mainly separates England and the Lions from other opponents, because England-born residents are numerous in every city (Step 9).
- The 2022 England matches sat lower than several matches against opponents with far smaller communities.
- The 2021 Census gives one snapshot, so repeat matches against the same opponent in the same city share one value but had different fill rates (New Zealand in Melbourne, 0.998 in 2022 and 0.839 in 2023).
- Country of birth misses Australian-born children and grandchildren of migrants, who may still support the parents' home nation.
-->

**Why opponent strength and the Lions matter.**
<!-- SOMA -->

**Why night kickoffs and host city showed no link.**
<!-- SOMA: for example, 18 of 23 matches were at night, leaving few day matches to compare, and only four matches were in Melbourne. -->

**What this means for Project C.**
<!-- SOMA: stadium data cannot show where fans watch. Project C tests the community idea at local pubs and sports bars. -->

## 6. Limitations

- Only 23 matches, which limits statistical power. Long and Ervin (2000) report that HC3 works well for samples as small as 25, and this sample is slightly smaller.
- Seven matches reached at least 98% of capacity, so true demand for sold-out matches cannot be observed (ceiling effect).
- Attendance comes from Austadiums and has not yet been checked against Rugby Australia's official reports.
- Country of birth excludes second and later generations.
- The ABS randomly adjusts small counts for privacy, so small counts such as Georgia carry uncertainty.
- Women's matches are not included.
- Important factors such as ticket prices, team form and promotion are not available.

## 7. Future work

- Repeat the analysis with Super Rugby, which has many more matches per season.
- Use the Census ancestry question to capture second-generation supporters (to be checked on the ABS website).

## 8. Use of AI

Claude (Anthropic) assisted with drafting code and wording. All data choices, interpretations and final edits were made by the author, and every number in the text comes from the notebook output.

## 9. References

<!-- To be completed from references.md. Check every link opens before publishing. -->

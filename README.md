# What Draws Crowds to Wallabies Home Tests?

> **Work in progress (December 2026).** Every number in this README comes from the notebook output in `notebook/b01-match-attendance.ipynb`.

## 1. Why this project

This project continues [Project A](https://github.com/somahtr07-code), which mapped where residents born in the Rugby World Cup 2027 countries live across Greater Melbourne. Project A showed where these communities are, but it could not show whether they actually come to matches. Project B tests that missing link with real attendance data.

<!-- SOMA: add one or two sentences in your own words on why this matters to you. Replace the Project A link with the exact repository URL. -->

**Research question.** Which match characteristics are associated with a higher share of stadium seats filled at Wallabies men's home test matches in Australia between 2022 and 2026?

This study describes associations. It does not claim that any characteristic causes higher attendance.

## 2. What I expected

1. More residents born in the opponent's country would mean fuller stadiums.
2. Matches against the British & Irish Lions would draw larger crowds.
3. Night matches would attract higher demand.
4. Stronger opponents would sell more tickets.
5. Sydney and Brisbane would sell better than Melbourne and Perth.

## 3. How I tested it

The outcome is the **fill rate**, which is attendance divided by stadium capacity. The study covers all 23 men's home tests played in Sydney, Melbourne, Brisbane and Perth from 2022 to 2026.

| Characteristic | Source |
|---|---|
| Attendance, date, venue, kickoff time | Austadiums |
| Stadium capacity | Official venue and state venue authority pages |
| Opponent strength | World Rugby men's ranking points before each match |
| Residents born in the opponent's country | ABS 2021 Census (TableBuilder) |
| Lions match, night kickoff, Melbourne venue | Coded from the match list |

Two regression models were fitted. The first is ordinary least squares (OLS) with HC3 standard errors, which are designed for small samples. The second is a fractional logit model, which respects the fact that a fill rate cannot go above 1. A finding is treated as reliable only when both models agree.

## 4. What I found

**Finding 1. Stronger opponents fill more seats.** Higher opponent ranking points were linked to a higher fill rate in both models.

**Finding 2. Lions matches fill more seats.** The three Lions matches had higher fill rates than other matches after accounting for the other characteristics, in both models.

**Finding 3. A large local community does not mean a full stadium.** Opponents with more residents born in their country did not produce fuller stadiums. The link was slightly negative, and it was significant in only one of the two models, so it is not treated as a reliable finding.

**Finding 4. Night kickoffs and Melbourne show no clear link.** Neither characteristic was significant in either model. This does not prove that they have no effect, as Section 5 explains.

![Fill rate for each match, coloured by host city](figures/fig1_fill_rate_by_match.png)

![Fill rate against residents born in the opponent's country](figures/fig3_community_vs_fill_rate.png)

<details>
<summary><b>Detailed results (tables and model checks)</b></summary>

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

![Residuals against fitted values](figures/fig2_residuals.png)

**Table 4. Expectations compared with results**

| Expectation | Supported? |
|---|---|
| More residents born in the opponent's country, fuller stadiums | No |
| Lions matches draw larger crowds | Yes |
| Night matches attract higher demand | No clear link |
| Stronger opponents sell more tickets | Yes |
| Sydney and Brisbane sell better than Melbourne and Perth | No clear link (only Melbourne was tested) |

</details>

## 5. What the results cannot tell us, and why

- **Sold-out matches hide true demand.** Seven matches reached at least 98% of capacity. For these matches the data show the stadium limit, not how many people wanted to attend.
- **Some groups are too small to compare.** Only four matches were played in Melbourne, and only five of the 23 matches were day matches. With so few cases, a real difference could exist and still not appear in the results.
- **Match day could not be tested.** Borland and Macdonald (2003, p. 488) report higher attendance on weekends. In this data, 21 matches were on a Saturday, one on a Thursday and one on a Sunday, so there is almost no variation in match day to test.
- **The Census is one snapshot.** All matches use 2021 Census counts. New Zealand in Melbourne had a fill rate of 0.998 in 2022 and 0.839 in 2023 with the same community count, so the count alone cannot explain the change.
- **Country of birth misses later generations.** Australian-born children of migrants may still support their parents' home nation, but the Census country of birth does not count them.
- **Twenty-three matches is a small sample.** Long and Ervin (2000) report that HC3 works well for samples as small as 25, and this sample is slightly smaller.
- **Key factors are missing.** Ticket prices, team form and promotion are not in the data.
- **Attendance is not yet checked against official records.** The figures come from Austadiums and have not been cross-checked with Rugby Australia.
- **Women's matches are not considered.**

## 6. Discussion

**Why stronger opponents and the Lions fill more seats.** Borland and Macdonald (2003, p. 489) review studies showing that matches between higher-ranked teams draw larger crowds. The positive link between opponent ranking points and fill rate in this project is consistent with that evidence.

<!-- SOMA: add your own explanation here (rarity of the Lions, the chance to see world-class players in person). -->

**Why community size did not fill more seats.** Demand theory expects a larger potential audience to raise attendance (Borland and Macdonald, 2003, p. 481). This project did not find that pattern, which makes the result worth explaining rather than ignoring. None of the studies in that review examine migrant communities, so there is little existing evidence to compare with. One possible reason is that community fans watch on television or at pubs instead. Borland and Macdonald (2003, p. 487) report that most studies find live television broadcasts reduce match attendance, especially for week-night matches. This explanation is not tested here and is the starting point for Project C.

<!-- SOMA: add your own view here. -->

**What this means for Rugby Australia and venues.**

<!-- SOMA: to be written later. -->

## 7. Next steps

- **Project C.** Stadium data cannot show where community fans watch. Project C looks at local pubs and sports bars instead.
- **Super Rugby.** A larger set of matches would give the models more power.
- **Census ancestry.** The ancestry question may capture second-generation supporters (to be checked on the ABS website).

## 8. Repository contents

| Folder | Contents |
|---|---|
| `data/` | Match list, Census counts, venue capacity, ranking points, and the original ABS TableBuilder export |
| `notebook/` | Kaggle notebook with every step, result and model check |
| `figures/` | Charts used in this README |

## 9. Use of AI

Claude (Anthropic) assisted with drafting code and wording. All data choices, interpretations and final edits were made by the author, and every number in the text comes from the notebook output.

## 10. References

**Data**

- Austadiums. Rugby Internationals fixtures and results, 2022 to 2026. https://www.austadiums.com/sport/comp/rugby-internationals/fixture?season=2022 (change the season value for each year) and https://www.austadiums.com/sport/comp/rugby-internationals/results
- Australian Bureau of Statistics (2022). 2021 Census of Population and Housing, TableBuilder (cultural diversity dataset). https://www.abs.gov.au/statistics/microdata-tablebuilder/tablebuilder
- World Rugby. Men's World Rankings. https://www.world.rugby/rankings
- World Rugby. Rankings explanation. https://www.world.rugby/rankings/explanation
- British & Irish Lions. History. https://www.lionsrugby.com/en/history

**Stadium capacity**

- Accor Stadium. Venues NSW. https://www.venuesnsw.com/accor_stadium
- Allianz Stadium. Infrastructure NSW. https://www.infrastructure.nsw.gov.au/projects-nsw/completed/sydney-football-stadium-redevelopment/about/
- CommBank Stadium. Infrastructure NSW. https://www.infrastructure.nsw.gov.au/projects-nsw/western-sydney-stadium/
- SCG. AFL. https://www.afl.com.au/venues/9
- MCG. https://www.mcg.org.au/plan-a-visit/seating-and-ticket-information/ticket-information
- Marvel Stadium. AFL. https://www.afl.com.au/venues/3
- AAMI Park. https://aamipark.com.au/our-space/aami-park/
- Suncorp Stadium. Stadiums Queensland. https://stadiums.qld.gov.au/venues/suncorp-stadium
- Optus Stadium. Fact sheet. https://cms.optusstadium.com.au/the-stadium/fact-sheets/a-multi-purpose-venue
- HBF Park. VenuesWest. https://www.venueswest.wa.gov.au/venues/hbf-park

**Study period**

- Minister for Home Affairs (2022). Reopening to tourists and other international travellers to secure our economic recovery. https://minister.homeaffairs.gov.au/KarenAndrews/Pages/reopening-to-tourists-and-other-international-travellers-to-secure-our-economic-recovery.aspx

**Methods and literature**

- Borland, J. and Macdonald, R. (2003). Demand for sport. *Oxford Review of Economic Policy*, 19(4), 478-502. https://econpapers.repec.org/RePEc:oup:oxford:v:19:y:2003:i:4:p:478-502
- Long, J. S. and Ervin, L. H. (2000). Using heteroscedasticity consistent standard errors in the linear regression model. *The American Statistician*, 54(3), 217-224. https://doi.org/10.1080/00031305.2000.10474549
- Papke, L. E. and Wooldridge, J. M. (1996). Econometric methods for fractional response variables with an application to 401(k) plan participation rates. *Journal of Applied Econometrics*, 11(6), 619-632. https://econpapers.repec.org/RePEc:jae:japmet:v:11:y:1996:i:6:p:619-32
- Okabe, M. and Ito, K. Color Universal Design (CUD). How to make figures and presentations that are friendly to colorblind people. https://jfly.uni-koeln.de/color

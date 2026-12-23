# What Draws Crowds to Wallabies Home Tests?

> **Work in progress (December 2026).** Every number in this README comes from the notebook output in `notebook/b01-match-attendance.ipynb`.

## 1. Why this project

This project continues [Project A](https://github.com/somahtr07-code), which mapped where residents born in the Rugby World Cup 2027 countries live across Greater Melbourne. Project A showed where these communities are, but it could not show whether they actually buy tickets and come to matches. Project B picks up that missing step. The underlying question is what helps a person get over the hurdle of buying a ticket, and what could help rugby draw bigger crowds.

The research question is which match characteristics are associated with a higher share of stadium seats filled at Wallabies men's home test matches in Australia between 2022 and 2026. The study describes associations and does not claim that any characteristic causes higher attendance.

## 2. What I expected

Five expectations were set before the analysis. A larger number of residents born in the opponent's country was expected to fill more seats, on the idea that local communities come out to support their home nation. Matches against the British & Irish Lions were expected to draw larger crowds because Lions tours are rare. Night matches were expected to attract higher demand, and stronger opponents were expected to sell more tickets. Sydney and Brisbane were also expected to sell better than Melbourne and Perth.

## 3. How I tested it

The outcome is the **fill rate**, which is attendance divided by stadium capacity. The study covers all 23 men's home tests played in Sydney, Melbourne, Brisbane and Perth from 2022 to 2026. Attendance, dates, venues and kickoff times come from Austadiums, and stadium capacities come from the official pages of each venue or state venue authority. Opponent strength is measured with World Rugby men's ranking points from the week before each match. The number of residents born in the opponent's country comes from the ABS 2021 Census, and the Lions, night kickoff and Melbourne indicators are coded from the match list.

Two regression models were fitted. The first is ordinary least squares (OLS) with HC3 standard errors, which are designed for small samples. The second is a fractional logit model, which respects the fact that a fill rate cannot go above 1. A finding is treated as reliable only when both models agree.

## 4. What I found

**Finding 1. Stronger opponents fill more seats.** Higher opponent ranking points were linked to a higher fill rate in both models.

**Finding 2. Lions matches fill more seats.** The three Lions matches had higher fill rates than other matches after accounting for the other characteristics, in both models.

**Finding 3. A large local community does not mean a full stadium.** Opponents with more residents born in their country did not produce fuller stadiums. The link was slightly negative, and it was significant in only one of the two models, so it is not treated as a reliable finding.

**Finding 4. Night kickoffs and Melbourne show no clear link.** Neither characteristic was significant in either model. This does not prove that they have no effect, as Section 5 explains.

![Fill rate for each match, coloured by host city](data/fig1_fill_rate_by_match.png)

![Fill rate against residents born in the opponent's country](data/fig3_community_vs_fill_rate.png)

![Predicted fill rate by opponent strength, fractional logit S-curve compared with OLS](data/fig4_s_curve.png)

The chart above shows why the fractional logit model was used. Its S-curve flattens before a full stadium, while the OLS straight line passes 1. Inside the range of real opponents the two lines stay close, so both models reach the same conclusion. The curve also suggests that each extra ranking point adds less to the fill rate as the opponent gets stronger.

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

![Residuals against fitted values](data/fig2_residuals.png)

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

**The data stop at the stadium wall.** Seven of the 23 matches reached at least 98% of capacity. For those matches the recorded attendance shows how many seats the venue had, not how many people wanted to come. Borland and Macdonald (2003, p. 483) describe this as rationing, where attendance equals capacity once desired attendance is higher. This matters most for the strongest results. Several matches against the Lions and top-ranked opponents sat near capacity, such as the Lions in Brisbane (0.996) and South Africa in Brisbane (0.991), so the true pull of these opponents is probably larger than the models can show. It also means the S-curve flattening near 1 is partly a feature of the stadium limit itself. Ticket sales data or waiting-list figures would be needed to see demand above capacity.

**Several comparisons rest on very few matches.** Only four matches were played in Melbourne, and only five of the 23 were day matches. With groups this small, a real difference in crowds could exist and still fail to show up as significant. The same problem rules out testing match day altogether. Borland and Macdonald (2003, p. 488) report higher attendance on weekends, yet 21 of the matches in this study were on a Saturday, with one on a Thursday and one on a Sunday. Night kickoffs, Melbourne and match day therefore remain open questions rather than settled ones. The sample as a whole is also small. Long and Ervin (2000) report that HC3 standard errors work well for samples as small as 25, and this study has 23.

**The community measure is blunt.** Every match uses the same 2021 Census count, which cannot follow changes over time. New Zealand drew a fill rate of 0.998 in Melbourne in 2022 and 0.839 in 2023 with exactly the same community count. Argentina in Sydney moved from 0.864 in 2023 to 0.986 in 2025, again with no change in the count. Country of birth also leaves out Australian-born children and grandchildren of migrants, who may still support their family's home nation. The Census ancestry question could capture some of these supporters. Small counts are also randomly adjusted by the ABS for privacy, which adds uncertainty for opponents such as Georgia.

**Important drivers of attendance are missing.** Borland and Macdonald (2003, p. 489) find strong evidence that ticket prices reduce attendance, and team form and promotion are likely to matter as well. None of these are in the data, so part of what the models attribute to opponent strength may come from pricing or promotion around big matches. Attendance figures come from Austadiums and have not yet been checked against Rugby Australia's official reports. Women's matches are not considered.

## 6. Discussion

**Why stronger opponents and the Lions fill more seats.** The Lions squad is formed only once every four years and tours Australia once every 12 years ([British & Irish Lions](https://www.lionsrugby.com/en/history)). Each Lions match is a rare event, and many fans may treat it as a once-in-a-decade chance. Strong opponents offer something similar on a smaller scale. They bring world-class players whom most fans only see on television, and the chance to watch them in person gives people a reason to buy a ticket. This fits the wider evidence. Borland and Macdonald (2003, p. 489) review studies showing that matches between higher-ranked teams draw larger crowds. The S-curve adds one more point. Gains from opponent strength appear to shrink near the top, partly because those matches are already close to full.

**Why community size did not fill more seats.** Demand theory expects a larger potential audience to raise attendance (Borland and Macdonald, 2003, p. 481), and Project A was built on that idea. This project did not find the pattern. England's community in Perth was the largest of any non-Lions opponent in the data (168,274 residents), yet that match in 2022 filled 0.794 of the stadium. France in Brisbane in 2026 filled 0.993 with only 3,474 residents born in France. None of the studies in the Borland and Macdonald review examine migrant communities, so there is little existing evidence to compare against, and the reasons can only be suggested here. One possibility is that community fans follow the match on television or at pubs rather than at the stadium. Borland and Macdonald (2003, p. 487) report that most studies find live broadcasts reduce match attendance, especially for week-night matches. Another possibility is that the 2022 matches came soon after Australia reopened its borders, when crowd behaviour may not yet have returned to normal. The data cannot separate this from other changes, and New Zealand in Melbourne in 2022 nearly filled the stadium, so it is at most a partial explanation. Neither idea is tested here. What the result does show is that knowing where a community lives is not enough to predict who will buy a ticket.

<!-- SOMA: What this means for Rugby Australia and venues. To be written later. -->

## 7. Next steps

Project C follows directly from the community result. Stadium data cannot show where community fans watch, so Project C looks at local pubs and sports bars instead. Extending the analysis to Super Rugby would add many more matches and give the models more power, and the Census ancestry question may capture second-generation supporters (to be checked on the ABS website). Checking attendance against Rugby Australia's official figures is also planned.

## 8. Repository contents

The `data` folder holds the match list, Census counts, venue capacities, ranking points, the original ABS TableBuilder export and the charts used in this README. The `notebook` folder holds the Kaggle notebook with every step, result and model check.

## 9. Use of AI

Claude (Anthropic) assisted with drafting code and wording. All data choices, interpretations and final edits were made by the author, and every number in the text comes from the notebook output.

## 10. References

**Data**

Austadiums. Rugby Internationals fixtures and results, 2022 to 2026. https://www.austadiums.com/sport/comp/rugby-internationals/fixture?season=2022 (change the season value for each year) and https://www.austadiums.com/sport/comp/rugby-internationals/results

Australian Bureau of Statistics (2022). 2021 Census of Population and Housing, TableBuilder (cultural diversity dataset). https://www.abs.gov.au/statistics/microdata-tablebuilder/tablebuilder

World Rugby. Men's World Rankings. https://www.world.rugby/rankings

World Rugby. Rankings explanation. https://www.world.rugby/rankings/explanation

British & Irish Lions. History. https://www.lionsrugby.com/en/history

**Stadium capacity**

Accor Stadium. Venues NSW. https://www.venuesnsw.com/accor_stadium

Allianz Stadium. Infrastructure NSW. https://www.infrastructure.nsw.gov.au/projects-nsw/completed/sydney-football-stadium-redevelopment/about/

CommBank Stadium. Infrastructure NSW. https://www.infrastructure.nsw.gov.au/projects-nsw/western-sydney-stadium/

SCG. AFL. https://www.afl.com.au/venues/9

MCG. https://www.mcg.org.au/plan-a-visit/seating-and-ticket-information/ticket-information

Marvel Stadium. AFL. https://www.afl.com.au/venues/3

AAMI Park. https://aamipark.com.au/our-space/aami-park/

Suncorp Stadium. Stadiums Queensland. https://stadiums.qld.gov.au/venues/suncorp-stadium

Optus Stadium. Fact sheet. https://cms.optusstadium.com.au/the-stadium/fact-sheets/a-multi-purpose-venue

HBF Park. VenuesWest. https://www.venueswest.wa.gov.au/venues/hbf-park

**Study period**

Minister for Home Affairs (2022). Reopening to tourists and other international travellers to secure our economic recovery. https://minister.homeaffairs.gov.au/KarenAndrews/Pages/reopening-to-tourists-and-other-international-travellers-to-secure-our-economic-recovery.aspx

**Methods and literature**

Borland, J. and Macdonald, R. (2003). Demand for sport. *Oxford Review of Economic Policy*, 19(4), 478-502. https://econpapers.repec.org/RePEc:oup:oxford:v:19:y:2003:i:4:p:478-502

Long, J. S. and Ervin, L. H. (2000). Using heteroscedasticity consistent standard errors in the linear regression model. *The American Statistician*, 54(3), 217-224. https://doi.org/10.1080/00031305.2000.10474549

Papke, L. E. and Wooldridge, J. M. (1996). Econometric methods for fractional response variables with an application to 401(k) plan participation rates. *Journal of Applied Econometrics*, 11(6), 619-632. https://econpapers.repec.org/RePEc:jae:japmet:v:11:y:1996:i:6:p:619-32

Okabe, M. and Ito, K. Color Universal Design (CUD). How to make figures and presentations that are friendly to colorblind people. https://jfly.uni-koeln.de/color


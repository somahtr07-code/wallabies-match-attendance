# What Draws Crowds to Wallabies Home Tests?

## Executive summary

This project continues [Project A](https://github.com/somahtr07-code/victoria-rugby-fans), which mapped where residents born in the Rugby World Cup 2027 countries live across Greater Melbourne. Project A showed where these communities are, but it could not show whether they actually buy tickets and come to matches. Project B picks up that missing step by asking which match characteristics are associated with a higher share of stadium seats filled at Wallabies men's home test matches between 2022 and 2026. The underlying question is what helps a person get over the hurdle of buying a ticket, and what could help rugby draw bigger crowds. The study describes associations and does not claim that any characteristic causes higher attendance.

The analysis runs in four stages. The share of seats filled, called the fill rate, was calculated for all 23 men's home tests in Sydney, Melbourne, Brisbane and Perth. Each match was then linked to the strength of the opponent, measured by World Rugby ranking points, and to the number of residents born in the opponent's country in the host city, taken from the 2021 Census. Ranking points are the official score World Rugby gives each national team, and a higher number means a stronger team. Two statistical models then measured how each characteristic relates to the fill rate while the others are held fixed. Ordinary least squares regression draws the straight line that best fits the matches, and a fractional logit model bends that line into an S-shaped curve so that it never predicts more than a full stadium. Finally, each model was tested on how accurately it predicts matches it has not seen.

Stronger opponents and matches against the British & Irish Lions were clearly linked to fuller stadiums. The size of the opponent's local community was not, which challenges the main assumption behind Project A. Night kickoffs and Melbourne venues showed no clear link, although too few matches fell into those groups to rule out an effect. The fractional logit model predicted unseen matches more accurately than simply guessing the average, which makes it a rough guide to which upcoming matches are likely to sell well, though not a forecast of exact crowds. Seven matches were close to sold out, so the true demand for the biggest matches is likely larger than the data can show. The next step, Project C, looks at where community fans watch matches if they do not come to the stadium.

## 1. Analysis

### 1.1 What I expected

Five expectations were set before the analysis. A larger number of residents born in the opponent's country was expected to fill more seats, on the idea that local communities come out to support their home nation. Matches against the British & Irish Lions were expected to draw larger crowds because Lions tours are rare. The Lions are an all-star team that picks the best players from England, Ireland, Scotland and Wales. The team tours only once every four years and has rotated its tours between Australia, New Zealand and South Africa since 1989, so Australia hosts the Lions only once every 12 years (Farrell, 2025).Night matches were expected to attract higher demand, and stronger opponents were expected to sell more tickets. Sydney and Brisbane were also expected to sell better than Melbourne and Perth, based on the author's impression that rugby union has a stronger following in New South Wales and Queensland, where AFL is less dominant.

### 1.2 Data and method

The key performance indicator (KPI) is the **fill rate**, which is attendance divided by stadium capacity. It was chosen because it allows stadiums of very different sizes to be compared on the same scale. Raw attendance would favour the largest venues, revenue could not be calculated because ticket prices are not available, and a simple sold-out or not label would reduce 23 matches to two groups and lose most of the information. The main weakness of the fill rate is that it cannot rise above a full stadium, which Section 2.2 discusses.

Attendance, dates, venues and kickoff times come from Austadiums, and stadium capacities come from the official pages of each venue or state venue authority. Opponent strength is measured with World Rugby men's ranking points from the week before each match. These points usually range between 0 and 100 and rise or fall after every test depending on the result and the strength of the opponent. In the models each opponent is measured as its difference from the average non-Lions opponent. The Lions have no ranking, so they are placed at that average and identified by their own indicator instead. The number of residents born in the opponent's country comes from the ABS 2021 Census.

A regression estimates how much the fill rate changes with one characteristic when the other four are held fixed. The first model is ordinary least squares (OLS), which fits the straight line that keeps the gaps between predicted and actual fill rates as small as possible. Its uncertainty is measured with HC3 standard errors, an adjustment that makes the results more cautious in small samples. The second is a fractional logit model, which is designed for outcomes that are shares between 0 and 1. Its predictions flatten as they approach a full stadium and never go above 1. Each model gives a p-value for every characteristic, and a p-value below 0.05 is read as a clear link. A finding is treated as reliable only when both models agree.

Prediction accuracy is measured with the **mean absolute error (MAE)**, the average gap between the actual and the predicted fill rate, so an MAE of 0.05 means the predictions miss by 5 percentage points on average. Each match is predicted by a model fitted on the other 22 matches, a method called leave-one-out, so every prediction is made for a match the model has not seen. The result is compared with a baseline that predicts every match with the average fill rate of the other 22 matches. A model is useful for prediction only if it misses by less than this baseline.

### 1.3 Results

**Finding 1. Stronger opponents fill more seats.** Higher opponent ranking points were linked to a higher fill rate in both models. In OLS, each extra ranking point was associated with about 1.5 percentage points more seats filled.

**Finding 2. Lions matches fill more seats.** The three Lions matches had higher fill rates than other matches after accounting for the other characteristics, in both models.

**Finding 3. A large local community does not mean a full stadium.** Opponents with more residents born in their country did not produce fuller stadiums. The link was slightly negative, and it was significant in only one of the two models, so it is not treated as a reliable finding.

**Finding 4. Night kickoffs and Melbourne show no clear link.** Neither characteristic was significant in either model. This does not prove that they have no effect, as Section 2.2 explains.

**Finding 5. The fractional logit model can roughly predict how full a stadium will be, while OLS is little better than a guess.** Without any model, the simplest guess for a new match is the usual fill rate of past matches. The logit model's predictions were clearly closer to the real result than this guess, missing by about 7 percentage points on average against about 9 for the guess, while OLS was barely better than the guess. A few matches were still missed badly, such as Italy in Perth in 2026, which sold far fewer seats than both models expected. These misses show that something outside the data also drives crowds. The exact figures are in Table 5.

**Figure 1. Fill rate for each match, coloured by host city**

![Fill rate for each match, coloured by host city](data/fig1_fill_rate_by_match.png)

Figure 1 lists all 23 matches from the lowest to the highest fill rate, with the dashed line marking a full stadium. Most matches filled more than 80% of the seats and several sit right at the line, so the typical Wallabies home test is close to full and the real question is what separates the few weak matches from the rest. No single city dominates the top or the bottom of the list, which is consistent with the weak Melbourne result.

**Figure 2. Fill rate against residents born in the opponent's country**

![Fill rate against residents born in the opponent's country](data/fig3_community_vs_fill_rate.png)

Figure 2 places each match by the size of the opponent's community in the host city (horizontal axis) and its fill rate (vertical axis). If larger communities filled more seats, the points would rise from left to right. No such pattern appears, and matches with very small communities, such as France in Brisbane, still reached near-full stadiums. This chart is the visual version of Finding 3.

**Figure 3. Predicted fill rate by opponent strength**

![Predicted fill rate by opponent strength, fractional logit S-curve compared with OLS](data/fig4_s_curve.png)

Figure 3 shows how the predicted fill rate changes with opponent ranking points while every other characteristic is held fixed. The blue S-curve is the fractional logit model and the orange dashed line is OLS, and the grey band marks the range of real opponents. Inside the band the two lines stay close, so both models tell the same story about opponent strength. Outside the band the OLS line passes a full stadium, reaching 1.1, while the S-curve flattens at 0.989. This is why the logit model is the safer one to use for prediction. The curve also suggests that each extra ranking point adds less as the opponent gets stronger.

**Table 1. What near-sellout matches have in common**

| | Below 98% of capacity | 98% or more |
|---|---|---|
| Matches | 16 | 7 |
| Median ranking points (non-Lions opponents) | 84.82 | 87.9 |
| Median residents born in the opponent's country | 58,810.5 | 26,611 |
| Lions matches | 2 | 1 |
| Night matches | 13 | 5 |
| Melbourne matches | 3 | 1 |

Table 1 asks what a near-sellout match looks like without fitting another model. Near-sellout matches tended to involve slightly stronger opponents and smaller, not larger, local communities, which agrees with the regression. The ranking gap is small, however, and Argentina came close to a full stadium (0.986) with 82.84 points, so no ranking threshold guarantees a sellout. With only 23 matches, this descriptive comparison is the most practical picture the data can give.

<details>
<summary><b>Detailed results (tables and model checks)</b></summary>

**Table 2. Summary of the fill rate (23 matches)**

| Mean | Median | Minimum | Maximum | Skewness | Matches at 98%+ of capacity |
|---|---|---|---|---|---|
| 0.885 | 0.903 | 0.551 | 1.002 | -1.43 | 7 |

Table 2 describes the outcome before any modelling. The negative skewness means that most matches cluster near a full stadium while a few low matches pull the average down.

**Table 3. Regression results**

| Characteristic | OLS coefficient | OLS p (HC3) | Logit coefficient | Logit p (robust) |
|---|---|---|---|---|
| Residents born in opponent's country (thousands) | -0.0004 | 0.346 | -0.0067 | 0.016 |
| Opponent ranking points (centred) | 0.0151 | 0.003 | 0.1565 | <0.001 |
| Lions match | 0.1145 | 0.045 | 1.5092 | 0.002 |
| Night kickoff | 0.0430 | 0.496 | 0.4054 | 0.340 |
| Melbourne venue | -0.0227 | 0.731 | -0.2956 | 0.521 |

Table 3 is the source of Findings 1 to 4. Each row is one match characteristic, and each pair of columns shows its coefficient and p-value in one of the two models. Logit coefficients are on the log-odds scale, so only their direction and p-values are compared with OLS. OLS R-squared = 0.509 (adjusted 0.364), which means the five characteristics account for about half of the variation in fill rate between matches. Overall F-test p = 0.023.

**Table 4. Model checks (OLS)**

| Check | Result | Meaning |
|---|---|---|
| Breusch-Pagan | p = 0.72 | Error spread is roughly constant |
| Durbin-Watson | 1.599 | Little correlation between neighbouring matches |
| VIF | 1.09 to 1.90 | No multicollinearity |
| Fitted values | Two above 1.0 | A straight line ignores the capacity limit, so a fractional logit model is also used |

Table 4 checks whether the OLS model can be trusted. The first three checks pass, so the OLS p-values can be read with reasonable confidence. The fourth check fails because OLS predicts more than a full stadium for two matches, which is the reason the fractional logit model was added.

**Figure 4. Residuals against fitted values (OLS)**

![Residuals against fitted values](data/fig2_residuals.png)

Figure 4 plots the error of each OLS prediction against the prediction itself. The points scatter around zero without a funnel or curve, which supports the Breusch-Pagan result in Table 4. The two predictions above 1.0 are the ones that break the capacity limit.

**Table 5. Prediction error (mean absolute error)**

| Model | Fitted on all 23 matches | Leave-one-out |
|---|---|---|
| OLS | 0.065 | 0.087 |
| Fractional logit | 0.054 | 0.072 |
| Baseline (average of the other 22 matches) | | 0.093 |

Table 5 is the source of Finding 5. The first column measures how closely each model fits the matches it was built on, and the second measures how well it predicts a match it has not seen. The second column is always larger, because a model fitted on only 23 matches partly learns the quirks of those matches. Only the leave-one-out column should be compared with the baseline.

**Table 6. Expectations compared with results**

| Expectation | Supported? |
|---|---|
| More residents born in the opponent's country, fuller stadiums | No |
| Lions matches draw larger crowds | Yes |
| Night matches attract higher demand | No clear link |
| Stronger opponents sell more tickets | Yes |
| Sydney and Brisbane sell better than Melbourne and Perth | No clear link (only Melbourne was tested) |

Table 6 returns to the five expectations in Section 1.1. Two are supported, one is not supported, and two remain unclear because the data have too few matches in the relevant groups.

</details>

## 2. Conclusion

### 2.1 Discussion

**Why stronger opponents and the Lions fill more seats.** The Lions squad is formed only once every four years and tours Australia once every 12 years ([British & Irish Lions](https://www.lionsrugby.com/en/history)). Each Lions match is a rare event, and many fans may treat it as a once-in-a-decade chance. Strong opponents offer something similar on a smaller scale. They bring world-class players whom most fans only see on television, and the chance to watch them in person gives people a reason to buy a ticket. This fits the wider evidence. Borland and Macdonald (2003, p. 489) review studies showing that matches between higher-ranked teams draw larger crowds.

**Why community size did not fill more seats.** Demand theory expects a larger potential audience to raise attendance (Borland and Macdonald, 2003, p. 481), and Project A was built on that idea. This project did not find the pattern. England's community in Perth was the largest of any non-Lions opponent in the data (168,274 residents), yet that match in 2022 filled 0.794 of the stadium, while France in Brisbane in 2026 filled 0.993 with only 3,474 residents born in France. None of the studies in the Borland and Macdonald review examine migrant communities, so the reasons can only be suggested here. One possibility is that community fans follow the match on television or at pubs rather than at the stadium, since Borland and Macdonald (2003, p. 487) report that live broadcasts tend to reduce match attendance. Another is that the 2022 matches came soon after Australia reopened its borders, although New Zealand in Melbourne in 2022 nearly filled the stadium, so this is at most a partial explanation. Neither idea is tested here. What the result does show is that knowing where a community lives is not enough to predict who will buy a ticket.

**What this means for Rugby Australia and venues.** The matches that need help are those against lower-ranked opponents, and the most practical response is better promotion. Community size did not predict attendance, but it may still show where promotion should go. Project A found suburbs where residents born in one country are heavily concentrated, and advertising a match in those suburbs is a low-cost way to reach the opponent's supporters. Whether this works was not tested here and would need to be measured. Community size may be even more useful for deciding where to hold pub screenings or fan events, since many community fans may follow the match away from the stadium, which Project C examines.

### 2.2 Limitations

**The data stop at the stadium wall.** Seven of the 23 matches reached at least 98% of capacity. For those matches the recorded attendance shows how many seats the venue had, not how many people wanted to come. Several matches against the Lions and top-ranked opponents sat near capacity, such as the Lions in Brisbane (0.996) and South Africa in Brisbane (0.991), so the true pull of these opponents is probably larger than the models can show. Ticket sales data or waiting-list figures would be needed to see demand above capacity.

**Several comparisons rest on very few matches.** Only four matches were played in Melbourne, and only five of the 23 were day matches. With groups this small, a real difference in crowds could exist and still fail to show up as significant. Match day could not be tested at all, because 21 of the matches were on a Saturday, even though Borland and Macdonald (2003, p. 488) report higher attendance on weekends. The sample as a whole is also small. Long and Ervin (2000) report that HC3 standard errors work well for samples as small as 25, and this study has 23.

**The community measure is blunt.** Every match uses the same 2021 Census count, which cannot follow changes over time. New Zealand drew a fill rate of 0.998 in Melbourne in 2022 and 0.839 in 2023 with exactly the same community count. Country of birth also leaves out Australian-born children and grandchildren of migrants, who may still support their family's home nation. The ABS TableBuilder export in the `data` folder also states that its cells have been randomly adjusted to protect confidentiality and that small cells should not be relied on, which adds uncertainty for opponents with very small communities such as Georgia.

**Important drivers of attendance are missing.** Borland and Macdonald (2003, p. 489) find strong evidence that ticket prices reduce attendance, and team form and promotion are likely to matter as well. None of these are in the data, which is the most likely reason for the large prediction misses in Finding 5, and part of what the models attribute to opponent strength may come from pricing or promotion around big matches. Attendance figures come from Austadiums and have not yet been checked against Rugby Australia's official reports. Women's matches are not considered.

### 2.3 What Project B adds to Project A

Project A treated the communities it mapped as potential ticket demand but never tested that assumption against real crowds. Project B tested it with actual attendance at 23 matches across four cities. The answer is that opponent strength and Lions matches are clearly linked to fuller stadiums, while the size of the local community is not. A map of where people live does not translate directly into ticket sales. Project B also produces a model whose prediction accuracy is known, which Project A did not have.

Several questions remain open. Where community fans watch matches if they do not come to the stadium is still unknown, and second-generation supporters are still missing from the community measure. Demand above stadium capacity cannot be observed, and the effects of host city, kickoff time and match day cannot be judged with so few matches.

### 2.4 Next steps

Project C follows directly from the community result. Stadium data cannot show where community fans watch, so Project C looks at local pubs and sports bars instead. Extending the analysis to Super Rugby would add many more matches, give the models more power and allow a stronger test of prediction accuracy. The Census ancestry question may capture second-generation supporters (to be checked on the ABS website). Checking attendance against Rugby Australia's official figures is also planned.



## Repository contents

The `data` folder holds the match list, Census counts, venue capacities, ranking points, the original ABS TableBuilder export and the charts used in this README. The `notebook` folder holds the notebook with every step, result and model check, which can also be run on [Kaggle](https://www.kaggle.com/code/somahattori/b01-match-attendance).

## Use of AI

Claude (Anthropic) assisted with drafting code and wording. All data choices, interpretations and final edits were made by the author, and every number in the text comes from the notebook output.

## References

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




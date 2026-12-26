# Where would you look first for climate risk in a supply chain?

Wood pulp and paper accounted for **34 of the 182 entries** in this supply chain exercise. They made up **eight of the ten highest-scoring entries** under both climate scenarios for 2050.

![Two scatter plots comparing expenditure and modelled risk. The correlation was 0.13 for SSP1-2.6 and 0.12 for SSP5-8.5. Wood pulp and paper feature heavily near the top of both plots.](docs/figure.png)

[Chart data (CSV)](docs/figure.csv) · [Risk calculations in Python](climate%20risk%20analysis.ipynb) · [Country maps in R](MapCode.Rmd)

## What a purchasing team could miss

Take two wood pulp and paper suppliers near the right-hand edge of each chart. Spending came to about €72 million for each. Under the lower-emissions scenario, one scored 5.1 out of 100 for climate risk. The other scored 59.9.

I could score 182 of the 200 supplier and material pairs in the [exercise workbook](Data/Data%20for%20exercise.xlsx), covering 65 countries and territories. For each pair, I multiplied exposure to heatwaves, drought and flash flooding by the material’s vulnerability to each hazard. I scaled each hazard to a range of 0–100 within its scenario, then averaged the three scores.

## Where is the factory?

Every supplier in the same country gets the same exposure figures. To investigate any one of the high scores, I’d start by locating the actual production site. Its flood exposure could be very different from the national median.

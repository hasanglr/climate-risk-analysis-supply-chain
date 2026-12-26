# Does spending more on a supplier mean more climate risk?

Take two wood pulp and paper suppliers in this exercise. The buyer spent about **€72 million** with each. Under the lower-emissions scenario for 2050, one scored **5.1** out of 100 for climate risk. The other scored **59.9**.

![Two scatter plots comparing expenditure and modelled risk. The correlation was 0.13 for SSP1-2.6 and 0.12 for SSP5-8.5. Wood pulp and paper feature heavily near the top of both plots.](docs/figure.png)

[Chart data (CSV)](docs/figure.csv) · [Risk calculations in Python](climate%20risk%20analysis.ipynb) · [Country maps in R](MapCode.Rmd)

## Which suppliers would you check first?

I wanted to see what a purchasing team might miss if it started with the biggest bills. Wood pulp and paper accounted for 34 of the 182 entries I could score, but eight of the ten highest scores in both scenarios.

In Python I matched suppliers in the [exercise workbook](Data/Data%20for%20exercise.xlsx) to national estimates of heatwaves, drought and flash flooding. For each hazard I multiplied exposure by the material’s vulnerability, rescaled the results from 0 to 100 within each scenario and averaged the three scores. The calculation covered 65 countries and territories. Eighteen of the 200 entries lacked a complete match.

I used **Pearson’s correlation** to measure the link between spending and risk. It was weak in both scenarios. I then mapped the country averages in R with **sf** and **tmap**.

## Where is the factory?

Every supplier in a given country gets the same exposure figures. Before acting on a high score, I’d want to locate the factory. A site on a floodplain could face very different risks from one a few miles uphill.

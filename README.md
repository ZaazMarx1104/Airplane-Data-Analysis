# Has flying become safer?

This project compares the safety records of 56 airlines across two periods, 1985–1999 and 2000–2014.

## What I found

**Flying got safer.** Every measure fell between the two periods.

| All 56 airlines | 1985–1999 | 2000–2014 | Change |
|---|---|---|---|
| Incidents | 402 | 231 | −43% |
| Fatal accidents | 122 | 37 | −70% |
| Deaths | 6,295 | 3,109 | −51% |
| Airlines with no fatal accidents | 17 | 32 | +15 |

- **Bigger airlines had more incidents.** From 2000 to 2014, the larger half averaged 5.8 incidents and the smaller half 2.5 (p = 0.006). They also fly much more, so this doesn't make them riskier.
- **Flying more went with more incidents, but less so with fatal ones.** Between the two periods, the correlation between how much an airline flies and its incidents rose from 0.28 to 0.73. For fatal accidents it fell from 0.47 to 0.38.
- **That link was stronger at airlines with regional subsidiaries.** From 2000 to 2014, the correlation with incidents was 0.78 for them and 0.37 for the rest (p = 0.04).
- **No airline got significantly worse** from one period to the next.

## How it works

1. Check the data for gaps and explore it with box plots and scatter plots.
2. Compare larger and smaller airlines with a t-test.
3. Compare the two correlations with Fisher's z-test.
4. Use PCA to see which measures explain most of the variation.
5. Test each airline's two periods against each other with paired t-tests.

## Files

- [Analysis](Project%20Final%20Submission.Rmd): the full study in R Markdown
- [`airline-safety.csv`](airline-safety.csv): the data
- [Rice classification notebook](ml/cc/exercises/binary_classification_rice.ipynb): an exercise from Google's Machine Learning Crash Course. Google wrote it, and it isn't part of this study.

## Data

[FiveThirtyEight's airline safety data](https://github.com/fivethirtyeight/data/tree/master/airline-safety), originally from the Aviation Safety Network. It measures how much an airline flies in seat-kilometers: seats available, multiplied by the distance flown.

## Run it

Open the `.Rmd` file in RStudio with the CSV beside it, install `tidyverse`, `magrittr` and `sjmisc`, and choose **Knit to HTML**. Knitting to PDF also needs LaTeX.

## About

Made in March 2024 for ISE 201. ChatGPT wrote the code for one chart, which is marked in the file.

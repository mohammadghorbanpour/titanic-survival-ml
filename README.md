# Titanic Survival Prediction

Logistic-regression analysis of Titanic passenger survival, written as an R Markdown report.

Coursework from Mechanical Engineering at the University of Tehran.

## What was done
Exploratory analysis and feature engineering (titles, family size, fare/age handling) followed by binomial logistic regression (`glm(Survived ~ ., family = binomial)`), with multicollinearity checks (alias/VIF), ROC/AUC evaluation and accuracy reporting, then predictions for the test set.

## Files
- `Titanic_Phase2.Rmd` — full analysis source
- `train.csv`, `test.csv` — datasets used by the report
- `Titanic_Predictions.csv` — saved predictions

## Running
Open the `.Rmd` in RStudio and knit, or run chunks interactively. Packages used include tidyverse, caret, pROC, car, MASS and writexl. Note the script reads Excel copies in places; point those paths at the CSVs included here if needed.

## Notes
The generated HTML/Word/PDF renders and Excel prediction files are excluded.

# Retail Sales Analysis and Prediction

**Soham Rajendra Karle — WeIntern Pvt. Ltd. | Data Science | Week 2**

An end-to-end analysis of the UCI Online Retail dataset, covering data cleaning, exploratory analysis and one-day-ahead merchandise sales forecasting.

## Results
- 541,909 raw records reduced to 522,573 cleaned records (96.43% retained).
- £10,247,968.18 positive merchandise sales; UK share 85.14%.
- 816 products account for at least 80% of sales.
- Tuned Random Forest: MAE £10,958.13, RMSE £15,337.88, R² 0.614 on 69 test days.
- Historical next-day forecast for 9 December 2011: £62,429.26 (not an additional accuracy test).

## Run locally
1. Download the [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail). Place `Online Retail.xlsx` in `Data/messy/`.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Start Jupyter from the `Notebooks` directory: `cd Notebooks` then `jupyter notebook`.
4. Run notebooks 01, 02 and 03 in order. Task 1 creates cleaned CSVs; Task 3 creates Models and Results directories.
5. See Reports for summaries and PDF_Exports for saved notebook code and outputs.

## Methodology
Cleaning uses duplicate removal, missing-value handling, type normalization, merchandise filtering, IQR flags and country encoding. EDA examines distributions, correlations, geography, products, time and revenue concentration. Forecasting uses 21 calendar, lag and shifted rolling features, chronological splitting, naive baselines, linear regression and random forest. GridSearchCV uses five expanding-window folds and 108 configurations.

## Limitations
Positive merchandise sales are not net revenue. Missing dates are assumed to have zero recorded sales. The last partial day is excluded from evaluation. Evaluation is one-day-ahead, with prior actual sales available. Limited history and underprediction of peak demand restrict production use. The refitted model has no separate future holdout evaluation.

## Source
UCI Machine Learning Repository, Online Retail (Chen, 2015), https://doi.org/10.24432/C5BW33.

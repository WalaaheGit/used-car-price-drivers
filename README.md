# What Drives the Price of a Used Car?

Regression analysis of about 426K used-car listings (Kaggle) to identify what consumers value, with inventory recommendations for a used-car dealership. The work follows the CRISP-DM framework.

**Notebook:** [used_car_price_analysis.ipynb](used_car_price_analysis.ipynb)

## Data

`vehicles.csv` (426,880 listings; price, year, mileage, manufacturer, type, fuel, condition, title status, drivetrain, color, state) is not stored in this repository because of its size. To rerun the notebook, place the file at `data/vehicles.csv` (it comes from the course starter files and the [Kaggle used-cars dataset](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)). Outputs are saved in the notebook, so it can be read without rerunning.

Requirements: Python 3, pandas, numpy, scikit-learn, matplotlib, seaborn.

## Approach

- **Preparation:** removed duplicates and implausible values (prices under $500 or over $150K, odometer outside 100-400K miles, years before 1990), leaving about 321K listings. Engineered vehicle age and miles per year, converted cylinders to a number, treated missing categories as "unknown", and modeled `log(price)`.
- **Modeling:** baseline, linear regression, Ridge and Lasso (alpha tuned with 5-fold cross-validation), and gradient boosting (grid search, 3-fold CV), evaluated on a held-out 20% test set.
- **Evaluation metric:** RMSE is the primary metric (used to tune and rank models) because it is in the target's units and penalizes costly large pricing misses. MAE (typical miss, robust to outliers) and R² (share of price variation explained) are reported alongside it. Models are fit to `log(price)`, so tuning-time errors are roughly percentage errors, and final errors are reported in dollars.
- **Interpretation:** permutation importance for the boosting model and Ridge coefficients for effect direction and size.

## Model Results (test set)

| Model | RMSE | MAE | R² (log price) |
|---|---|---|---|
| Baseline (mean) | $15.5K | $11.4K | 0.00 |
| Linear / Ridge / Lasso | $8.5K | $5.0K | 0.69 |
| **Gradient boosting** | **$5.9K** | **$3.3K** | **0.82** |

## Summary of Findings

1. **Age is the biggest driver** (about half of the model's explanatory power). Median asking price is about $26K at 5 years old, $12.5K at 10, $7K at 15 and $4.7K at 20.
2. **Mileage matters on top of age.** Median price is about $31K under 25K miles, $17K at 50-100K, $9.8K at 100-150K and $5.5K above 200K.
3. **Vehicle type and brand set the price level.** Pickups (median about $28.6K) and trucks ($25.9K) sit far above sedans ($12K) and mini-vans ($7.4K). Porsche, Tesla and Lexus carry premiums of about +35% to +80%, while Mercury, Fiat, Saturn, Mitsubishi, Pontiac, Chrysler and Kia sit about 20-37% below average, other features held equal.
4. **Condition and title status:** salvage or "fair" condition and missing titles cut price by about 37-44%. "Excellent" and "like new" add about 25-27%.
5. **State, drivetrain and paint color** matter less, and transmission matters least.

## Recommendations for Dealers

- Buy newer, lower-mileage vehicles. Price falls fastest in the first 10 years and between 50K and 150K miles.
- Favor trucks, pickups and SUVs, and premium brands, for margin. Buy discounted brands only at a correspondingly low cost.
- Avoid salvage, missing-title and "fair" vehicles unless the purchase discount covers the 37-44% resale gap.
- Record condition, cylinders and drivetrain on every listing. They are missing in 30-40% of the data.
- Use the model's predicted price as a guide to flag undervalued purchases and overpriced stock.

## Limitations and Next Steps

- Prices are asking prices, not sale prices. Results show association, not causation.
- Classic, exotic and very high-mileage vehicles were excluded. Some effects overlap (for example, diesel and trucks).
- Next steps: add model- and trim-level detail, regional and seasonal effects, and validate against actual sale prices.

## Repository Structure

```
├── README.md
├── used_car_price_analysis.ipynb   # full CRISP-DM analysis
├── images/                         # figures used in the notebook
└── data/                           # place vehicles.csv here (not tracked)
```

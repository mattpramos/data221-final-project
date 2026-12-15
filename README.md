# Clearing the Air: Predicting and Clustering Global PM2.5 Exposure

**Matt Ramos & Alex Rodgers** · DATA 22100 (Machine Learning), University of Chicago · Fall 2026

📄 **[Read the full report (PDF)](Clearing_the_Air_Report.pdf)**

How do a country's economy, energy use, urbanization and social conditions relate to the air its people breathe? We built a country–year panel from World Bank data, predicted fine-particulate air pollution (PM2.5), and grouped countries by their sustainability profiles.

## Data
- **Source:** World Bank World Development Indicators (outcome + 10 predictors)
- **Predictors (4 dimensions):** GDP per capita, industry share of GDP · renewable energy share, CO₂ per capita, forest area · urban share, population density · life expectancy, electricity access, clean-cooking access
- **Final panel:** 178 countries × 10 years (2012–2021) = 1,780 rows. Regional aggregates removed; countries merged on ISO3 code + year; small within-country gaps interpolated; 39 countries with incomplete data dropped.

## Approach
- **Modeling:** Lasso, Ridge, random forest and gradient boosting vs. a training-mean baseline. Train/test split and 5-fold CV are **grouped by country** so no country appears in both, and all preprocessing is fit inside each fold.
- **Dimensionality reduction:** PCA on standardized predictors; Lasso refit on the first *k* components.
- **Clustering:** k-means (k = 5) on the first four principal components, using predictors only. PM2.5 is compared across clusters afterward.

## Key results
| Model | CV RMSE | Test RMSE | Test R² |
|---|---|---|---|
| Lasso (final) | 11.88 ± 0.62 | 12.92 | 0.46 |
| Ridge | 11.88 ± 0.64 | 12.84 | 0.47 |
| Random forest | 11.96 ± 1.01 | 12.71 | 0.48 |
| Gradient boosting | 12.42 ± 1.19 | 13.81 | 0.39 |
| Baseline (mean) | 15.00 ± 0.92 | 18.02 | −0.04 |

- The final Lasso model, chosen by cross-validation rather than test score, cuts test error by ~28% vs. the baseline.
- **Industry share** (more pollution) and **forest area** (less pollution) are the strongest predictors.
- Four principal components match the full model's accuracy, but the full model was kept because it is easier to interpret.
- **Oil and gas economies** have the dirtiest air (median 40 µg/m³), and wealthy, forested countries the cleanest (15 µg/m³). Nearly every country is above the WHO guideline of 5 µg/m³.
- **Limitations:** the predictors miss desert dust and pollution carried across borders, so places like Qatar are badly underpredicted. Results are associations, not causes.

![Average PM2.5 by cluster](figures/E3_pm25_by_cluster.png)

## Repository
```
Clearing_the_Air_Report.pdf   # final report
DATA221_Final_Project.ipynb   # full analysis, Parts A–F
data/pm25_country_year.csv    # final cleaned panel
data/raw/                     # cached World Bank downloads
figures/                      # all figures and tables
```

## Run it
```bash
pip install numpy pandas matplotlib scikit-learn requests
jupyter notebook DATA221_Final_Project.ipynb
```
Run all cells top to bottom. Raw downloads are cached in `data/raw/` (delete that folder to re-download), and the random seed is fixed (`RANDOM_STATE = 221`).

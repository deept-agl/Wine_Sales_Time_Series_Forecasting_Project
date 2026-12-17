# Time Series Forecasting in Python: wine sales with Exponential Smoothing, ARIMA and SARIMA

**Forecast monthly Rose and Sparkling wine sales (1980 to 1995) for a wine estate. The project covers decomposition, moving averages, simple, double and triple exponential smoothing (Holt-Winters), ADF stationarity tests, and auto and manual ARIMA/SARIMA. Every model is compared on test RMSE, and a 12-month forecast with confidence intervals is made from the best one.**

---

## What this project does

Two series, each in its own notebook:

| Series | Notebook | Data | Best model | Test RMSE |
|---|---|---|---|---|
| Rose | `TSF_Project(RoseWine)_DeeptiAgrawal.ipynb` | `Rose.csv` (has missing months, which get imputed) | 2-point trailing moving average | 11.53 |
| Sparkling | `TSF_Project(SparklingWine)_DeeptiAgrawal.ipynb` | `Sparkling.csv` | Triple exponential smoothing (α 0.03, β 0.02, γ 0.06) | 370.58 |

Steps for each: EDA with yearly and monthly box plots, additive and multiplicative decomposition, a train (1980 to 1990) / test (1991 to 1995) split, and these models:
- simple average, naive, moving averages
- SES, Holt, Holt-Winters
- ADF test and differencing
- auto ARIMA/SARIMA on AIC (seasonality 12)
- manual ARIMA/SARIMA from ACF/PACF

The best model is refit on all data to forecast 12 months ahead with a 95% interval.

## Workflow

```mermaid
flowchart TB
    D["Rose.csv / Sparkling.csv<br/>monthly 1980–1995"] --> E["EDA + decomposition"] --> SP["Train 1980–90<br/>Test 1991–95"]
    SP --> SM["Naive · averages<br/>SES · Holt · Holt-Winters"]
    SP --> ST["ADF test →<br/>differencing"] --> AR["ARIMA / SARIMA<br/>auto (AIC) + manual (ACF/PACF)"]
    SM & AR --> RM["Compare test RMSE"] --> F["Refit best →<br/>12-month forecast ± 95% CI"]
```

## Prerequisites

- Python 3.9+ and Jupyter
- `pandas`, `numpy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`

## Setup and run

```bash
git clone https://github.com/deept-agl/Wine_Sales_Time_Series_Forecasting_Project.git
cd Wine_Sales_Time_Series_Forecasting_Project
pip install pandas numpy statsmodels scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

Open either notebook and run all cells. The data files sit next to them. Each series has a full PDF report.

## Results

- Both wines peak strongly from October to December.
- Rose sales decline over the years, with the lowest month in April.
- Sparkling is stable year to year (except 1995), with the lowest month in February.
- Advice: push promotions in the slow months (February to April), and plan stock and staffing for the year-end peak.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ImportError` for `statsmodels.tsa.arima_model.ARIMA` | Newer statsmodels removed it. Use `from statsmodels.tsa.arima.model import ARIMA`. |
| Auto-ARIMA grid search is slow | That's expected: it loops over many (p, d, q)(P, D, Q) combinations. Narrow the ranges to speed it up. |
| Dates parse wrongly | Parse the `YearMonth` column with `pd.to_datetime` and set it as the index with monthly frequency. |

## What you'll learn

- Decomposing a series into trend, seasonality and noise
- Exponential smoothing family vs ARIMA/SARIMA
- Stationarity, differencing, ACF and PACF
- Choosing models on out-of-sample RMSE, not in-sample fit
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.

# Ola Bike Ride Request Demand Forecast

Predicting how many bike ride requests Ola receives each hour, so bikes and riders can be in place before demand arrives.

**Best model: gradient boosting, R² 0.92 on unseen data, average error of 38 rides per hour** (vs 82 for a linear baseline).

![Actual vs predicted ride requests](08_actual_vs_predicted.png)

## Business problem

Ride-hailing demand swings sharply through the day and with the weather. Too few bikes means lost rides and long waits; too many means idle riders. An hourly demand forecast lets operations teams plan supply ahead of time.

## Dataset

`ola.csv`: 10,886 hourly records (2011–2012, days 1–19 of each month) with:

| Column | Meaning |
|---|---|
| `datetime` | Date and hour |
| `season` | 1 Spring, 2 Summer, 3 Fall, 4 Winter |
| `holiday`, `workingday` | Day type flags |
| `weather` | 1 Clear, 2 Mist/cloudy, 3 Light rain/snow, 4 Heavy rain/snow |
| `temp`, `atemp` | Temperature and "feels like" temperature (°C) |
| `humidity`, `windspeed` | Weather conditions |
| `casual`, `registered` | Requests by user type (add up to `count`) |
| `count` | **Target:** total ride requests in that hour |

## Approach

The notebook [`Ola_Bike_Ride_Demand_Forecast.ipynb`](Ola_Bike_Ride_Demand_Forecast.ipynb) runs in four phases:

1. **Data cleaning, analysis and visualisation:** quality checks (no missing values or duplicates), features from the timestamp, outlier review, and demand patterns by hour, day type, season, weather and month.
2. **Clustering:** K-Means groups hours into four demand situations using time of day, working day and weather (the data has no location columns, so clusters describe conditions, not city areas).
3. **Forecasting:** linear regression baseline vs random forest vs gradient boosting, predicting `log(1 + count)` with a **time-based split** (train on the first 80% of hours, test on the latest 20%). `casual` and `registered` are dropped because they leak the target.
4. **Evaluation:** error metrics, actual vs predicted plots, error by hour and permutation feature importance.

## Key findings

![Average ride requests by hour](02_demand_by_hour.png)

- **Two commuter peaks on working days:** about 480 requests at 8:00 and 529 at 17:00. Weekends have one broad peak around 12:00–14:00.
- **Weather matters:** rain or snow lowers demand by about 42% (119 vs 205 requests per hour in clear weather).
- **Seasons:** spring is quietest (116 per hour), fall the busiest (234).
- **Growth:** average demand rose about 65% from 2011 to 2012.
- **Demand situations:** warm, dry daytime hours on working days average about 309 requests, roughly twice any other cluster.

![Clusters](06_clusters.png)

## Model results (test period: Aug–Dec 2012)

| Model | MAE (rides) | RMSE (rides) | RMSLE | R² |
|---|---:|---:|---:|---:|
| Linear regression (baseline) | 82.1 | 118.8 | 0.572 | 0.702 |
| Random forest | 54.0 | 85.3 | 0.369 | 0.846 |
| **Gradient boosting** | **38.1** | **61.4** | **0.310** | **0.920** |

Simply predicting the usual demand for each hour gives an MAE of 110 rides, so the best model cuts that error by about two thirds.

![Feature importance](10_feature_importance.png)

Hour of day is by far the strongest driver, followed by day of the week, working day, temperature and humidity.

## Recommendations

1. **Position bikes before the 8:00 and 17:00–18:00 working-day peaks**, and shift weekend supply to late morning and afternoon.
2. **Use the weather forecast** to scale riders down in wet hours and up in warm, dry hours.
3. **Plan for growth:** review fleet size every season.
4. **Staff by demand situation**, using the four clusters as simple planning rules.

## Limitations and next steps

- No location data, so this forecasts city-wide demand, not demand per area.
- Only two years and days 1–19 of each month.
- Next: add holiday calendars and live weather forecasts, tune with time-series cross-validation, and deploy as a web app.

## Files

- `Ola_Bike_Ride_Demand_Forecast.ipynb`: full analysis and models, with outputs
- `ola.csv`: dataset
- `predictions.csv`: test-period actual vs predicted demand
- `01_…png` to `10_…png`: charts used in this README (the notebook saves them to an `images/` folder when run)

## Run it

Open the notebook in Google Colab or Jupyter, put `ola.csv` in the same folder and run all cells. Requires `pandas`, `numpy`, `matplotlib`, `seaborn` and `scikit-learn`.

---

**Lucy Onyango**, Data Analyst · [Portfolio](https://lucy-onyango-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/lucy-onyango-b9b7342ab)

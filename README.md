# BART Ridership Analysis — Busiest Stations, Seats and Commute Modelling

Analysis of 13.3 million hourly origin–destination records of Bay Area Rapid Transit (BART), January 2016 – May 2017: five data analytics questions, a station distance matrix and a model that predicts weekday morning commuters between any two stations.

Kaggle notebook: [BART Ridership — Busiest Stations & Commute Model](https://www.kaggle.com/code/ranazyurt/bart-ridership-busiest-stations-commute-model)  
Dataset: [Bay Area Rapid Transit Ridership (Kaggle)](https://www.kaggle.com/datasets/saulfuh/bart-ridership)

## Answers

| Question | Answer |
|---|---|
| Busiest station | **Embarcadero**, 34.1 million entries + exits (≈ 69,700 a day) |
| Least popular route | **West Dublin/Pleasanton ↔ North Concord/Martinez**, 0.73 trips a day |
| Best time Berkeley → SF to find a seat | Avoid 7–10 a.m. on weekdays; travel **1–4 p.m. or after 8 p.m.** |
| Busiest day of the week | **Wednesday** (≈ 438,000 riders); Sunday is the quietest (≈ 137,000) |
| Late-night riders (00:00–03:59) | **≈ 3,800 per night** (1.1% of riders); peaks on New Year's Eve (37,144) |
| A: Straight-line distances | 46 × 46 haversine matrix: 0.52 km (Embarcadero–Montgomery) to 60.6 km (Millbrae–Pittsburg/Bay Point) |
| B: Commuter model | XGBoost gravity-style model, **R² = 0.95**, average error ≈ 12 riders per pair and weekday morning |

## Approach

1. **Data preparation:** append the 2016 and 2017 ridership files, add date features, parse station coordinates and merge the station data (Warm Springs is `WSPR` in the ridership file and `WARM` in the station file).
2. **Analytics:** entries + exits per station; average daily trips per route while both stations were open; hourly load on the Richmond–Berkeley line to San Francisco; average ridership by day of the week; late-night trips per night.
3. **Question A:** haversine distance between all station pairs.
4. **Question B:** weekday morning peak (6:00–9:59) trips per station pair as the commuting target; features based on the gravity model (distance, origin and destination size without the pair itself, downtown destination, coordinates); nine regression models compared with an `algo_test` function.

## Repository Structure

```
├── BART_Ridership_Analysis.ipynb   # Full analysis with explanations and insights
├── station_distances_km.csv        # 46 x 46 straight-line distance matrix (Question A)
└── README.md
```

The ridership files (430 MB) are not included; download them from the Kaggle link above and put them next to the notebook.

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
jupyter notebook BART_Ridership_Analysis.ipynb
```

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · XGBoost

---

Author: Rana Özyurt Kaptanoğlu

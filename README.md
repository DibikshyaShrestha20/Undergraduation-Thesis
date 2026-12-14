# Air Quality Modelling of Kathmandu Valley (PM2.5 and PM10) using Xtreme Gradient Boosting

This repository contains the code from our undergraduate thesis:

**Spatio-Temporal Assessment of the Effect of Air Pollution on Urban Heat Island and Human Health using Machine Learning: A Case Study of Kathmandu Valley through the Pre-, During and Post-COVID Era**

Institute of Engineering, Pashchimanchal Campus, Tribhuvan University (2025)

Full thesis: [ResearchGate](https://www.researchgate.net/publication/404554649_Spatio-Temporal_Assessment_of_the_Effect_of_Air_Pollution_on_Urban_Heat_Island_and_Human_Health_using_Machine_Learning_A_Case_Study_of_Kathmandu_Valley_through_the_Pre-_During_and_Post-COVID_Era)

This repository covers the air quality modelling part of the thesis:

1. Collecting training data from satellite products and ground monitoring stations
2. Training XGBoost models to estimate PM2.5 and PM10
3. Visualizing the data and the model results

The Urban Heat Island and health impact analysis are described in the full thesis.

## Overview

Kathmandu Valley has only a few ground stations that measure air quality. To estimate PM2.5 and PM10 across the whole valley, we combined satellite data with readings from 7 government monitoring stations and trained an XGBoost regression model.

The trained models were then used to make 1 km concentration maps for three periods:

| Period | Dates |
|--------|-------|
| Pre-COVID | 24 March 2019 to 24 March 2020 |
| During COVID (lockdown) | 24 March 2020 to 24 July 2020 |
| Post-COVID | 24 March 2023 to 24 March 2024 |

## Study Area
- Kathmandu Valley, Bagmati Province, Nepal (Kathmandu, Lalitpur and Bhaktapur districts)
- About 600 sq. km
- Elevation from about 1,300 m to 2,000 m

## Data Collection

The input variables were extracted with Google Earth Engine for each monitoring station and date. Ground PM2.5 and PM10 values come from the 7 monitoring stations operated by the Government of Nepal.

| Variable | Source (GEE dataset) | Resolution |
|----------|----------------------|------------|
| Aerosol Optical Depth (AOD) | MODIS MCD19A2.061, band `Optical_Depth_047` | 1 km, daily |
| Land Surface Temperature (LST) | MODIS MOD11A1.061, band `LST_Day_1km` | 1 km, daily |
| NDVI | MODIS MOD13A3.061, band `NDVI` | 1 km, monthly |
| Soil Moisture | NASA SMAP `SPL4SMGP/007` | 9 km (resampled to 1 km), 3-hourly |
| Ozone (O3) | Sentinel-5P `COPERNICUS/S5P/NRTI/L3_O3`, band `O3_column_number_density` | ~1.1 km, daily |
| Surface Pressure | ERA5-Land Hourly, band `surface_pressure` | ~11 km, hourly |
| Elevation | NASA SRTM `SRTMGL1_003` | 30 m |
| PM2.5 and PM10 (target) | Government of Nepal ground stations | 7 stations, daily |

How the different time steps were matched:
- Monthly NDVI values were used for 15 days before and after each recorded date, so they could be joined to daily data.
- Soil moisture and surface pressure were taken at 5:00 AM each day to line up with the AOD readings.
- Elevation is fixed, so the same value was used for each station on every date.

## Data Cleaning

Done with Python (pandas):

- Removed missing values and duplicate rows
- Removed outliers more than 3 standard deviations from the mean
- Scaled and normalized the input variables
- Final dataset: 968 clean rows

## Model

- Algorithm: XGBoost regression (one model for PM2.5, one for PM10)
- Inputs: AOD, LST, NDVI, Soil Moisture, O3, Surface Pressure, Elevation
- Train/test split: 80% / 20% (random sampling)
- Validation: 30-fold cross-validation
- Metrics: R², Adjusted R², MAE, MSE, RMSE

## Results

| Target | R² | MAE | RMSE |
|--------|----|-----|------|
| PM2.5 | 0.887 | 7.06 | 11.88 |
| PM10 | 0.910 | 5.88 | 9.86 |

Main points:

- AOD had the strongest correlation with PM10 (0.53) and PM2.5 (0.49).
- PM2.5 and PM10 were strongly correlated with each other (0.77).
- Soil moisture was the most important variable for PM2.5. Elevation was the most important for PM10.
- Cross-validation scores stayed stable across all folds, so the models are not overfitting.

Mean predicted concentration across the valley (µg/m³):

| Period | Season | PM2.5 | PM10 |
|--------|--------|-------|------|
| Pre-COVID | Pre-Monsoon | 115.37 | 74.80 |
| Pre-COVID | Summer Monsoon | 93.27 | 47.70 |
| Pre-COVID | Winter | 121.06 | 53.60 |
| During COVID | Pre-Monsoon | 102.46 | 64.37 |
| Post-COVID | Pre-Monsoon | 92.88 | 67.42 |
| Post-COVID | Summer Monsoon | 91.44 | 42.22 |
| Post-COVID | Winter | 116.74 | 51.70 |

PM2.5 was highest in winter, PM10 was highest in the pre-monsoon season, and both were lowest during the summer monsoon. Pollution dropped during the COVID lockdown.

## How to Run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

Then open the notebooks in order.

Main libraries: pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn.

You need a Google Earth Engine account to run the data extraction scripts.

## Limitations

- Some inputs are coarse (soil moisture 9 km, surface pressure about 11 km). Resampling them to 1 km does not add real detail.
- All 7 monitoring stations are in dense urban areas, so less-built-up parts of the valley are not well represented in the training data.
- The output maps are 1 km resolution and may miss street-level differences.

## Authors

- Dibikshya Shrestha
- Bibek Ojha
- Prejika Thapa
- BHuwan Bhatta

Supervisor: Asst. Prof. Saurav Gautam

Department of Geomatics Engineering, Pashchimanchal Campus, Institute of Engineering, Tribhuvan University

## Citation

If you use this work, please cite the thesis:

Bhatta, B., Ojha, B., Shrestha, D., & Thapa, P. (2025). *Spatio-Temporal Assessment of the Effect of Air Pollution on Urban Heat Island and Human Health using Machine Learning: A Case Study of Kathmandu Valley through the Pre-, During and Post-COVID Era*. Undergraduate thesis, Pashchimanchal Campus, Institute of Engineering, Tribhuvan University.

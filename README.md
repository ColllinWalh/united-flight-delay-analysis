# United Airlines Flight Delay Analysis

## Project Overview

This project analyzes United Airlines flight delays using historical
flight performance data and weather observations. The objective is to
identify factors associated with flight delays and develop machine
learning models to predict whether a flight will arrive at least
15 minutes late.

This project was developed for the IS 4487 final project.

## Data Sources

- Bureau of Transportation Statistics (BTS): On-Time Performance Data
  - https://www.transtats.bts.gov/
- National Oceanic and Atmospheric Administration (NOAA):
  Global Historical Climatology Network Daily (GHCND)
  - https://www.ncei.noaa.gov/cdo-web/

The flight dataset covers January through December 2025 and is
filtered to United Airlines (UA).

## Dataset Summary

| Metric | Value |
|---|---:|
| Original flight records | 795,271 |
| Modeling flight records | 786,377 |
| Records removed from modeling dataset | 8,894 |
| Percentage retained | 98.88% |
| Airports matched to weather stations | 127 |
| Airport matching coverage | 100% |
| Maximum weather station distance | 5.76 km |
| NOAA weather records collected | 212,984 |
| Cancelled flights | 6,527 |
| Diverted flights | 2,367 |
| Duplicate merged records | 0 |

## Repository Files

| File | Description |
|---|---|
| United_Flight_Data_Preparation.ipynb | Data collection, cleaning, merging, and preprocessing notebook |
| united_flights_eda.csv.gz | Dataset for exploratory data analysis |
| united_flights_modeling.csv.gz | Dataset for machine learning |
| airport_station_map.csv | Airport-to-NOAA-weather-station mapping |
| eda_column_list.csv | Final EDA column names and data types |
| modeling_column_list.csv | Final modeling column names and data types |
| README.md | Project documentation |

## Exploratory Data Analysis Dataset

- File: `united_flights_eda.csv.gz`
- Rows: 795,271
- Columns: 31

This dataset retains cancelled and diverted flights, actual flight
performance measurements, delay causes, and weather observations.

Use this dataset for descriptive statistics, visualizations, airport
comparisons, delay analysis, and cancellation analysis.

## Machine Learning Dataset

- File: `united_flights_modeling.csv.gz`
- Rows: 786,377
- Columns: 20

Cancelled and diverted flights were excluded from the modeling
dataset. The dataset includes scheduled flight information,
airport identifiers, weather observations, missing weather
indicators, and the binary target variable.

Actual flight outcomes and reported delay causes were excluded
from the modeling features to reduce target leakage.

### Target Variable

The target variable is `Delayed`.

- 0 = Arrival delay less than 15 minutes
- 1 = Arrival delay of 15 minutes or more

| Classification | Records | Percentage |
|---|---:|---:|
| Not delayed | 617,562 | 78.53% |
| Delayed | 168,815 | 21.47% |

The target distribution is imbalanced and should be considered
when selecting model evaluation metrics.

## Weather Variables

| Variable | Description | Unit |
|---|---|---|
| TMAX | Daily maximum temperature | Celsius |
| TMIN | Daily minimum temperature | Celsius |
| PRCP | Daily precipitation | Millimeters |
| SNOW | Daily snowfall | Millimeters |
| AWND | Average daily wind speed | Meters per second |

## Data Cleaning and Preprocessing

The data preparation process included:

1. Combining all 12 monthly BTS flight datasets.
2. Filtering records to United Airlines.
3. Identifying unique airports and geographic coordinates.
4. Matching airports to nearby NOAA weather stations.
5. Collecting historical daily weather observations.
6. Reshaping weather records into a structured dataset.
7. Merging flight and weather information.
8. Checking for duplicate records and invalid values.
9. Excluding cancelled and diverted flights from modeling.
10. Creating the binary arrival delay target variable.
11. Creating missing weather indicators.
12. Inspecting numerical variables for potential outliers.
13. Exporting separate EDA and modeling datasets.

## Missing Weather Values

The following missing weather percentages were observed after
merging the flight and weather datasets:

| Variable | Missing Percentage |
|---|---:|
| TMAX | 0.25% |
| TMIN | 0.26% |
| PRCP | 0.42% |
| SNOW | 18.10% |
| AWND | 2.24% |

Missing weather observations were preserved rather than
automatically replaced with zero.

The modeling dataset includes missing-value indicator columns.
Any required imputation should be performed during model
preprocessing using training data only.

## Loading the Datasets

The datasets are compressed using gzip to reduce file sizes.
Pandas can read these files directly without manual extraction.

### Exploratory Data Analysis

```python
import pandas as pd

eda_data = pd.read_csv("united_flights_eda.csv.gz")

print(eda_data.shape)
eda_data.head()
```

### Machine Learning

```python
import pandas as pd

model_data = pd.read_csv("united_flights_modeling.csv.gz")

print(model_data.shape)
model_data.head()
```

## Modeling Guidelines

- Use the modeling dataset for predictive analysis.
- Use `Delayed` as the target variable.
- Separate the target variable from the predictor variables.
- Prefer a chronological training and testing split.
- Fit preprocessing transformations using training data only.
- Handle missing weather observations appropriately.
- Encode categorical airport variables.
- Convert scheduled flight times into meaningful time features.
- Consider class imbalance when training and evaluating models.
- Evaluate models using accuracy, precision, recall, F1-score,
  ROC-AUC, and confusion matrices.

## Limitations

- The dataset covers only United Airlines flights during 2025.
- Weather observations represent daily conditions rather than
  exact conditions at the time of each flight.
- Weather station observations may differ from actual airport
  conditions.
- Some weather stations do not report every weather variable.
- Cancelled and diverted flights are excluded from the
  arrival delay prediction task.
- Historical observed weather may include information that was
  unavailable before departure. A real-world prediction system
  would require weather forecasts or observations available
  at the intended prediction time.

## Reproducibility

The data preparation notebook was developed using Google Colab
and Google Drive.

To reproduce the full data preparation process, users will need
the original BTS monthly CSV files, a NOAA API token, and
appropriate Google Drive folder paths.

The processed datasets are provided directly in this repository
so that exploratory analysis and machine learning can proceed
without repeating the original data collection process.

## Project Status

- [x] Data collection
- [x] Airport and weather station matching
- [x] Weather data collection
- [x] Data integration
- [x] Data cleaning and preprocessing
- [x] Final dataset creation
- [x] GitHub dataset upload
- [ ] Exploratory data analysis
- [ ] Machine learning model development
- [ ] Model evaluation and comparison
- [ ] Final report and presentation

# Weather and Temperature Analysis in Oman

A data science mini-project completed as part of the Computer Engineering program at the University of Technology and Applied Sciences (UTAS), Muscat. The project explores historical weather patterns in six Omani cities and predicts next-day mean temperature using simple linear regression.

**Technical implementation:** Fatma Ahmed Al-Moosawi (group coursework; responsible for the technical workflow).

## Dataset

- Source: Open-Meteo Historical Weather API, ERA5 reanalysis
- Coverage: 1 January 2020 – 31 December 2025
- Cities: Muscat, Sohar, Nizwa, Salalah, Sur and Haima
- 13,152 daily city-date observations (2,192 per city)
- 11 raw columns and 19 columns after preprocessing and feature engineering

Variables include daily mean, maximum and minimum temperature (°C), relative humidity (%), rainfall (mm), wind speed (km/h), surface pressure (hPa), sunshine duration and weather code. Sunshine duration is converted from seconds to hours during preprocessing.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| [1_Data_Collection.ipynb](1_Data_Collection.ipynb) | Fetch daily ERA5 weather data from Open-Meteo and check date completeness |
| [2_EDA_Preprocessing.ipynb](2_EDA_Preprocessing.ipynb) | Inspect data quality, check missing values and duplicates, assess outliers using boxplots, Z-score and IQR, and engineer features |
| [3_Data_Visualization.ipynb](3_Data_Visualization.ipynb) | Compare seasonal and geographical weather trends, including Khareef in Salalah |
| [4_Prediction_Model.ipynb](4_Prediction_Model.ipynb) | Create next-day targets, split chronologically, fit and evaluate simple linear regression |

## Selected visualizations

**Monthly temperature by city**

![Monthly temperature by city](previews/03_Monthly_Temperature_by_City.png)

**Salalah and the Khareef season**

![Salalah seasonal weather patterns](previews/22_Salalah_Khareef_Patterns.png)

## Prediction results

The model uses today's mean temperature as the only input and predicts tomorrow's mean temperature. A single linear regression is trained across all six cities using NumPy least squares. Targets are created separately within each city; the final observation of each city is excluded because the next day's target is unavailable.

| Measure | Result |
| --- | ---: |
| Usable input-target pairs | 13,146 |
| Training pairs | 10,512 |
| Test pairs | 2,634 |
| Test mean squared error (MSE) | 0.9209 °C² |

Fitted equation (rounded): `predicted temperature = 0.9792 × today's mean temperature + 0.6107`.

The split is chronological by target date (approximately 80% training and 20% testing). This is a simple baseline regression, not a full operational weather forecast; it does not use city, seasonal or other weather variables as predictors, so equal input temperatures produce equal predictions regardless of city. The score is an error metric, not classification accuracy.

## Getting started

Install Python (3.11–3.13 recommended), then open a terminal in the repository root and run:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open the notebooks from the root and select the Python 3 kernel. The raw and cleaned CSV files are provided in `Dataset/`, so you may skip notebook 1 and run notebooks 2, 3 and 4 in order without API access. Notebook 1 makes live requests and is subject to provider availability and rate limits. Notebook 3 generates plots in `Figures/` and exports the summary CSV. The notebooks include saved original results for viewing on GitHub without running code.

## Repository files

- `Dataset/oman_weather_raw.csv`: collected daily weather records
- `Dataset/oman_weather_cleaned.csv`: preprocessed data and engineered features
- `Dataset/weather_summary_by_city.csv`: descriptive summary by city
- `requirements.txt`: Python dependencies
- `.gitignore`: generated files and local environment exclusions

## Data attribution

Weather data from [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api), using ERA5 reanalysis from the European Centre for Medium-Range Weather Forecasts (ECMWF) / Copernicus Climate Change Service. Open-Meteo API data is provided under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data was collected into CSV files, renamed, reorganized, converted to consistent units and augmented with calendar and weather features; summary statistics and model outputs are derived from those data.

The data attribution and license apply to the weather data, not automatically to the project code.

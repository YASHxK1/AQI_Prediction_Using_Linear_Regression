# AQI Prediction Using Linear Regression

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** and builds a **Linear Regression model** to predict Air Quality Index (AQI) based on PM2.5 (Fine Particulate Matter) measurements from New York City air quality data.

## Dataset

- **Source**: `Air_Quality.csv` / `Air_Quality_dataset_v2.csv`
- **Records**: 17,743 entries
- **Features**: 12 columns including air quality indicators, geographic information, and temporal data
- **Key Indicators**:
  - Fine particles (PM 2.5)
  - Nitrogen dioxide (NO2)
  - Ozone (O3)
  - Various emissions and health metrics

## Project Structure

```
AQI_Prediction_Using_Linear_Regression/
├── EDA-Air_Quality_Index.ipynb    # Main analysis notebook
├── Air_Quality.csv                 # Primary dataset
├── Air_Quality_dataset_v2.csv      # Processed dataset
└── README.md                       # This file
```

## Key Features

### 1. Data Exploration
- **17,743 records** across 12 columns
- **Top Indicators**:
  - Nitrogen dioxide (NO2): 5,781 records
  - Fine particles (PM 2.5): 5,781 records
  - Ozone (O3): 2,115 records
- **Geographic Coverage**: 42 UHF (United Hospital Fund) neighborhoods in NYC
- **Time Period**: 2009-2022

### 2. Data Analysis Highlights

#### Top 5 Most Monitored Locations
1. Southeast Queens (265 records)
2. Canarsie - Flatlands (265 records)
3. Bensonhurst - Bay Ridge (265 records)
4. Downtown - Heights - Slope (265 records)
5. Borough Park (265 records)

#### Highest Average Air Quality Values
1. High Bridge - Morrisania: 39.27
2. Hunts Point - Mott Haven: 37.83
3. Crotona - Tremont: 37.26
4. East Harlem: 34.86
5. Central Harlem - Morningside Heights: 33.65

### 3. Data Preprocessing
- **Date Conversion**: Converted `Start_Date` to datetime format
- **Outlier Detection**: Used IQR (Interquartile Range) method
  - Q1 = 8.9, Q3 = 26.9
  - IQR-based bounds applied to remove extreme outliers
- **Missing Data**: Handled missing values in `Geo Join ID` and `Geo Place Name` columns

### 4. Visualizations
The notebook includes:
- **Histogram**: Distribution of air quality data values
- **Time Series Plot**: Data value trends over time for top locations
- **Statistical Analysis**: Mean, percentiles, and value counts

## Machine Learning Model

### Linear Regression for PM2.5 Prediction

#### Model Pipeline
1. **Data Filtering**: Extract only PM2.5 measurements
2. **Feature Engineering**: Extract year from time period
3. **Train-Test Split**: 70% training, 30% testing
4. **Model Training**: Scikit-learn LinearRegression

#### Features
- **Input (X)**: Year
- **Output (y)**: PM2.5 concentration

#### Model Performance
The model predicts PM2.5 levels based on temporal trends, which can then be converted to AQI values using standard EPA conversion formulas.

## Installation & Usage

### Requirements
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Running the Analysis
```python
# Load the notebook
jupyter notebook EDA-Air_Quality_Index.ipynb

# Or run directly with Python
python -c "import pandas as pd; df = pd.read_csv('Air_Quality.csv'); print(df.info())"
```

## Key Insights

1. **Temporal Trends**: PM2.5 levels show a general declining trend from 2009 to 2022
2. **Geographic Disparities**: Certain neighborhoods (particularly in the Bronx and Harlem) consistently show higher pollution levels
3. **Seasonal Patterns**: Ozone levels vary significantly by season (Summer 2014 data shows elevated readings)
4. **Data Quality**: 99.95% complete data with minimal missing values

## Statistical Summary

- **Average Data Value**: 21.55
- **Median (50th percentile)**: 15.2
- **25th percentile**: 8.9
- **75th percentile**: 26.9

## Future Enhancements

- [ ] Incorporate multiple pollutants for comprehensive AQI prediction
- [ ] Add weather data (temperature, humidity, wind speed)
- [ ] Implement advanced models (Random Forest, XGBoost)
- [ ] Create interactive dashboards for real-time predictions
- [ ] Include seasonal decomposition analysis

## Data Sources

The dataset includes measurements from:
- **Boiler Emissions** (NOx, SO2, PM2.5)
- **Vehicle Miles Traveled**
- **Health Impact Metrics** (asthma hospitalizations, cardiovascular events)
- **Outdoor Air Toxics** (Formaldehyde, Benzene)

## License

This project is for educational and research purposes.

## Author

Data Science Project - Air Quality Analysis

## Acknowledgments

- NYC Department of Health and Mental Hygiene for air quality data
- Scikit-learn for machine learning tools
- Pandas and NumPy for data manipulation

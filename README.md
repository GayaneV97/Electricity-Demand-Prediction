# Electricity Demand Forecasting Using Weather Data

[Open Interactive Prediction Website](https://gayanev97.github.io/Electricity-Demand-Prediction/) | [Open in Google Colab](https://colab.research.google.com/github/GayaneV97/Electricity-Demand-Prediction/blob/main/Electricity_Demand_Forecasting_%282%29.ipynb)

## 1. Project Overview

This project investigates electricity demand forecasting in France using historical electricity consumption and weather data collected during 2025.

The main objective is to evaluate whether historical weather observations can improve the accuracy of day-ahead electricity demand forecasting using machine learning regression models.

## 2. Research Question

**Can historical weather observations improve day-ahead electricity demand forecasting in France?**

## 3. Data Collection

Data was collected from two independent websites using web scraping techniques.

| Data Source | Information | Technology |
|-------------|-------------|------------|
| ODRÉ (RTE éCO₂mix) | Electricity demand in France | Selenium |
| Météociel | Historical weather observations | BeautifulSoup |

The weather dataset includes:

- Maximum temperature (°C)
- Minimum temperature (°C)
- Precipitation (mm)
- Sunshine duration (hours)

After cleaning and merging, the dataset contained 17,518 half-hourly observations.

After feature engineering, 17,082 observations remained for model development and evaluation.

## 4. Project Workflow

The project follows the main stages of a machine learning pipeline.

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Dataset Splitting
6. Model Training
7. Hyperparameter Optimization
8. Model Evaluation
9. Interactive Electricity Demand Prediction

## 5. Machine Learning Models

Five regression algorithms were implemented and evaluated.

- Linear Regression
- Decision Tree Regression
- K-Nearest Neighbors Regression
- Random Forest Regression
- Gradient Boosting Regression

Each algorithm was evaluated using two different feature sets.

### Feature Set A — Without Weather Data

- Hour
- Minute
- Day of the week
- Month
- Weekend indicator
- Electricity demand 2 days earlier
- Electricity demand 7 days earlier

### Feature Set B — With Weather Data

All features from Feature Set A, together with:

- Maximum temperature 2 days earlier
- Minimum temperature 2 days earlier
- Precipitation 2 days earlier
- Sunshine duration 2 days earlier

The dataset was split chronologically to preserve the temporal structure of the observations.

## 6. Model Evaluation and Results

The models were evaluated using the following regression metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

### Best Performing Machine Learning Model

Gradient Boosting with historical weather data achieved the best test performance among the developed machine learning models.

| Metric | Result |
|--------|--------|
| Model | Gradient Boosting B |
| MAE | 3,258.42 MW |
| R² | 0.7450 |
| MAE Improvement with Weather | 35.21% |

### Key Findings

- All five algorithms achieved lower test MAE when historical weather data was included.
- Historical maximum temperature was the most important feature for Gradient Boosting B, accounting for 52.65% of total feature importance.
- Historical weather information was particularly useful during colder periods.
- The official RTE forecast outperformed all developed machine learning models.

## 7. Interactive Prediction Application

The project includes an interactive web application that allows users to generate electricity demand predictions using the trained Gradient Boosting model.

### [Launch Electricity Demand Prediction Website](https://gayanev97.github.io/Electricity-Demand-Prediction/)

The application supports three prediction modes.

### Automatic Prediction

1. Select the prediction date and time.
2. Click "Fetch data and predict".
3. Receive the predicted electricity demand in megawatts (MW).

The application automatically retrieves historical electricity demand and weather observations through public APIs.

- RTE (ODRÉ) — Historical electricity demand
- Open-Meteo — Historical weather data

### Manual Prediction

Users can manually enter historical electricity demand and weather observations to generate predictions.

### Demonstration Mode

The "Run 2025 demo" button allows users to test the application using saved historical data without requiring external API requests.

The application runs directly in the browser without requiring Google Colab or local software installation.

## 8. Repository Structure

| File | Description |
|------|-------------|
| `Electricity_Demand_Forecasting_(2).ipynb` | Complete Google Colab notebook containing the machine learning project |
| `index.html` | Interactive electricity demand prediction website |
| `README.md` | Project documentation and execution instructions |

## 9. How to Run the Project

### Google Colab

[Open the complete project in Google Colab](https://colab.research.google.com/github/GayaneV97/Electricity-Demand-Prediction/blob/main/Electricity_Demand_Forecasting_%282%29.ipynb)

1. Open the notebook.
2. Connect to the Google Colab runtime.
3. Keep `RUN_SCRAPING = False`.
4. Select **Runtime → Run all**.

The original collected datasets are embedded in the notebook.

No Google Drive mounting or manual dataset uploading is required.

### Optional Web Scraping

The original web scraping implementation is preserved in the notebook to demonstrate the data collection methodology.

Web scraping is optional because the datasets have already been collected and embedded in the notebook. This ensures reproducibility and avoids unnecessary dependencies on external websites.

To repeat the data collection process, change the configuration to `RUN_SCRAPING = True`.

## 10. Technologies and Libraries

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Selenium
- BeautifulSoup
- Joblib
- HTML
- CSS
- JavaScript
- GitHub Pages

Joblib is used to save and reload trained machine learning models, allowing predictions to be generated without retraining the models.

## 11. Limitations

- The dataset covers only one year.
- Weather observations were collected from a single weather station.
- Historical weather observations were used instead of future weather forecasts.
- Automatic predictions depend on the availability of external APIs.
- Model performance may vary across different years and seasonal periods.

## 12. Conclusion

The results suggest that historical weather observations can improve day-ahead electricity demand forecasting in France.

The inclusion of weather-related features reduced prediction errors across all five implemented regression algorithms.

Gradient Boosting with weather data achieved the best test performance among the developed models, demonstrating the predictive importance of historical weather information.

Future improvements could include multiple years of historical data, additional weather stations and more advanced forecasting techniques.

---

## Author

**Gayane Vardanyan**

French University in Armenia (UFAR)

Faculty of Informatics and Applied Mathematics

Machine Learning Project

## Supervisors

- Varazdat Avetisyan
- Varuzhan Baghdasaryan

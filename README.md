# Kaggle Bike Sharing

[Kaggle Link](https://www.kaggle.com/c/bike-sharing-demand)

Bike sharing systems are a means of renting bicycles where the process of obtaining membership, rental, and bike return is automated via a network of kiosk locations throughout a city.  
In this competition, participants are asked to combine historical usage patterns with weather data in order to forecast bike rental demand in the Capital Bikeshare program in Washington, D.C.
# 🚲 Kaggle Bike Sharing Demand – Analysis & Prediction

🔗 [Kaggle Competition Link](https://www.kaggle.com/c/bike-sharing-demand)

## 📌 Objective
Bike sharing systems let people rent and return bicycles through a network of kiosks across a city. This project combines **historical usage patterns with weather data** to **forecast bike rental demand** for the Capital Bikeshare program in Washington, D.C.

**Goal:** build a model that predicts the number of bikes rented, using only contextual features (time, season and weather).

## 📂 Dataset
- **Source:** Kaggle – Bike Sharing Demand
- **Features:** date/time, season, holiday, working day, weather, temperature, "feels like" temperature, humidity, wind speed
- **Target:** `count` – total number of bike rentals

## 🛠 Tools Used
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn

## ⚙️ Project Workflow

### Part 1 – Data Understanding & Processing
- Cleaned and processed the dataset
- **Feature engineering:** extracted hour, day, month and year from the datetime column
- Created plots to turn the data into meaningful insights

### Part 2 – Modeling & Prediction
Tested several machine learning models:
- Linear Regression
- Gradient Boosting
- Support Vector Regression (SVR)
- **Random Forest ✅ (final model)**

## 📊 Key Insights
- The **most important features** were **hour of day, month, temperature and weather**
- Rentals **peak during commute hours** (morning and evening) on working days
- **Warmer weather** increases rentals, while **rain and bad weather** reduce them sharply
- Demand is higher in **summer and fall** than in winter

## 🏆 Result
**Random Forest** gave the best performance and was chosen as the final model.

## 📁 Files
| File | Purpose |
|------|---------|
| `Kaggle_BikeSharing.py` | Data processing, analysis and model training |

## 🚀 Next Steps
- Tune hyperparameters with GridSearchCV
- Try XGBoost / LightGBM
- Predict casual and registered users separately
The goal of this challenge is to build a model that predicts the count of bike shared, exclusively based on contextual features. The first part of this challenge was aimed to understand, to analyse and to process those dataset. I wanted to produce meaningful information with plots. The second part was to build a model and use a Machine Learning library in order to predict the count.  

The more importants parameters were the time, the month, the temperature and the weather.  
Multiple models were tested during this challenge (Linear Regression, Gradient Boosting, SVR and Random Forest). Finally, the chosen model was Random Forest. 



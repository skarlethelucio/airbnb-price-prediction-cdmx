# Airbnb Price Prediction - Mexico City

## 📊 Project Overview

This project focuses on analyzing Airbnb listings in Mexico City to identify the main factors that influence rental prices. A regression model was developed to estimate the optimal price for renting a room or an entire apartment.
_____
## Objective

To support decision-making by predicting rental prices based on property characteristics such as location, size, amenities, and type of listing.
_____
## Methodology

* Data cleaning and preprocessing
* Handling missing values (mean and mode imputation)
* Outlier filtering
* Feature engineering (dummy variables)
* Exploratory Data Analysis (EDA)
* Multiple Linear Regression modeling
* Model evaluation using R², RMSE, and MAPE
____

## 📂 Dataset

Data obtained from Inside Airbnb:
http://insideairbnb.com/get-the-data.html

_____
## Key Features Used

* Location (latitude, longitude)
* Number of bedrooms, beds, bathrooms
* Accommodation capacity
* Review scores
* Amenities (WiFi, kitchen, AC, gym, pool, parking)
* Room type (entire home, private room, shared room)
___

## 📈 Results

* R² Score: ~0.59
* The model identifies location, capacity, and amenities as key drivers of price.
* Entire apartments generate higher annual income compared to renting individual rooms.
___

## 💡 Key Insights

* Larger properties with more amenities tend to have higher prices.
* Location significantly impacts rental value.
* Renting the entire apartment is more profitable than renting individual rooms.
__

## ⚠️ Limitations

* High variability in prices (non-normal distribution)
* Presence of outliers
* Moderate prediction error (~46%)
___
## Future Improvements

* Apply advanced models (Random Forest, XGBoost)
* Reduce multicollinearity
* Use log transformation for price
___
## Authors

* Ammy Skarlethe Lucio Reyes
* Team members
___
Developed in 2025


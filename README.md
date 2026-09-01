I worked on a House Price Prediction project using Linear Regression. First, I loaded and explored the Housing dataset, which contains 545 records and 13 columns. I separated the target variable, price, from the independent features. Since the dataset contained categorical variables such as mainroad, basement, and furnishing status, I converted them into numerical values using one-hot encoding. Then I split the data into 80% training and 20% testing data. I trained a Linear Regression model using Scikit-learn and evaluated it using MAE, MSE, and R². The model achieved an R² score of approximately 65.3% and an MAE of approximately ₹9.7 lakh. Finally, I analyzed the model coefficients to understand how features such as bathrooms, air conditioning, area, and parking affect the predicted house price.
Project Flow Digram
             Housing.csv
                  ↓
          Data Understanding
                  ↓
          Data Preprocessing
                  ↓
       Categorical Encoding
                  ↓
           X and y Split
                  ↓
        Train-Test Split (80/20)
                  ↓
        Linear Regression Model
                  ↓
              Training
                  ↓
             Prediction
                  ↓
        ┌─────────┼─────────┐
        ↓         ↓         ↓
       MAE       MSE       R²
        ↓         ↓         ↓
        └─────────┼─────────┘
                  ↓
       Coefficient Interpretation
                  ↓
          Final House Price Model
  House Price Prediction Using Linear Regression
Project Overview

This project focuses on predicting house prices using Machine Learning, specifically Linear Regression.
The project uses a housing dataset containing information about different properties, such as area, number of bedrooms, bathrooms, stories, parking spaces, air conditioning, and furnishing status.
The main goal is to understand how different house features affect the price and build a model that can predict the price of a house based on these features.         
Project Objective

The main objectives of this project are:
Import and understand the housing dataset.
Perform basic data preprocessing.
Handle categorical variables.
Separate input features and target variable.
Split the dataset into training and testing data.
Build a Linear Regression model.
Predict house prices.
Evaluate the model using:
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
Analyze the model coefficients.

Visualize actual and predicted house prices.
Dataset
The dataset used in this project is Housing.csv.
The dataset contains:
545 records
13 columns
Target Variable
price
The target variable represents the price of the house.
Project Workflow

The project follows these steps:
1. Data Collection
The Housing.csv dataset is imported using Pandas.
2. Data Understanding
The dataset is explored to understand:
Number of rows and columns
Column names
Data types
Missing values
Basic structure of the dataset
3. Data Preprocessing
The dataset contains categorical variables such as:
Yes/No
Furnished
Semi-furnished
Unfurnished
These categorical variables are converted into numerical values using One-Hot Encoding.
4. Feature and Target Selection
The target variable is:
price
All other relevant columns are used as input features.
Input Features → X
House Price → y
5. Train-Test Split
The dataset is divided into:
80% Training Data
20% Testing Data
The training data is used to teach the model, while the testing data is used to evaluate how well the model performs on unseen data.
6. Model Building
A Linear Regression model from Scikit-learn is used.
The model learns the relationship between house features and house prices.
7. Prediction
After training, the model predicts house prices for the test dataset.
8. Model Evaluation
The model is evaluated using:
MAE
MSE
R² Score
 Model Performance:
Using an 80/20 train-test split with random_state=42, the model achieved approximately:
Metric	Result
MAE	₹970,043
MSE	1.754 × 10¹²
R² Score	0.653
R² Percentage	65.3%
Interpretation
The model achieved an R² score of approximately 65.3%.
This means that the Linear Regression model can explain approximately 65% of the variation in house prices based on the features provided in the dataset.
The MAE of approximately ₹9.7 lakh means that the model's predictions differ from the actual house prices by approximately ₹9.7 lakh on average.
 Feature Interpretation:
The model coefficients help understand how different features influence predicted house prices.
Some important features include:
Bathrooms have a positive effect on predicted price.
Air conditioning is associated with a higher predicted price.
Parking spaces have a positive relationship with house price.
Area has a positive relationship with house price.
Preferred area is associated with higher predicted prices.
The coefficients should be interpreted while keeping the other variables constant.
   Visualizations:
The project includes visualizations such as:
Actual vs Predicted House Prices
Area vs House Price
Model coefficient analysis
These visualizations help understand the model's predictions and the relationship between house features and prices.
          

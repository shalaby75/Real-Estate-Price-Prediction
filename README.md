# Real Estate Price Prediction Project
## Project Overview

This project aims to predict apartment prices using Machine Learning techniques based on several apartment features such as:

- Area in square meters
- Number of rooms
- Floor level
- Building age
- Proximity to services

The project includes:
- Data cleaning
- Exploratory Data Analysis (EDA)
- Outlier detection and removal
- Model training and evaluation
- Saving the trained model for future use

## Dataset Information

The dataset contains apartment-related information used to train a regression model for predicting apartment prices.

### Features

- `Area_sqm` → Apartment area in square meters
- `Rooms_Count` → Number of rooms
- `Floor_Level` → Apartment floor number
- `Building_Age_Years` → Building age in years
- `Proximity_to_Services` → Score representing proximity to services
- `Actual_Price` → Actual apartment price (Target Variable)

### Dataset Size

- Original dataset: 2000 rows
- Final cleaned dataset: 1884 rows

## Data Cleaning

Several data cleaning steps were performed to improve data quality and model performance:

- Removed missing values from the `Area_sqm` column
- Removed invalid negative area values
- Detected and removed extreme outliers using the IQR method
- Verified data consistency after cleaning

### Key Insight

Before cleaning, the correlation between apartment area and price was heavily distorted due to extreme outliers.

After cleaning:
- The relationship between `Area_sqm` and `Actual_Price` became significantly stronger
- Correlation improved from `0.22` to `0.97`

## Exploratory Data Analysis (EDA)

Several visualizations and analytical techniques were used to better understand the dataset and feature relationships.

### Visualizations Performed

- Feature distribution histograms
- Scatter plots
- Correlation heatmap
- Boxplots for outlier detection
- Actual vs Predicted prices plot

### Main Findings

- Apartment area is the most influential feature affecting apartment prices
- A strong linear relationship exists between apartment area and price after cleaning
- Extreme outliers significantly affected the original dataset analysis

## Model Training and Evaluation

A Linear Regression model was used to predict apartment prices.

### Train-Test Split

- Training data: 80%
- Testing data: 20%

### Evaluation Metrics

| Metric | Value |
|---|---|
| R² Score | 0.97 |
| MAE | 80,042 |
| MSE | 10,209,510,856 |

### Conclusion

The Linear Regression model achieved excellent performance and demonstrated a very strong ability to predict apartment prices accurately.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```text
Real-Estate-Price-Prediction/
│
├── data/
├── model/
├── notebooks/
├── report/
├── src/
├── visuals/
├── README.md
└── requirements.txt

## How to Run

1. Install the required libraries:

```bash
pip install -r requirements.txt
```

2. Open the notebook file:

```bash
jupyter notebook
```

3. Run all notebook cells
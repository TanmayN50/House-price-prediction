# House Price Prediction

Machine learning project to predict house sale prices using Python.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

## Dataset
1,460 houses with 80 features (train.csv)

## What I did
- Cleaned data: handled missing values (median, mode and "None" for absent features)
- Explored data with histograms, boxplots, scatter plots and correlation heatmaps
- Applied one-hot encoding on categorical columns (245 features after encoding)
- Split data 80/20 and trained Linear Regression and Decision Tree models
- Compared models using MAE, RMSE and R² score

## Key Insights
- Overall quality (0.79) and living area (0.71) have the strongest correlation with price
- Linear Regression: R² 0.68, MAE ~20,513
- Decision Tree (max depth 5): R² 0.80, MAE ~27,263

## Files
- `House_Price_Prediction.ipynb` – full analysis and models
- `train.csv` – dataset

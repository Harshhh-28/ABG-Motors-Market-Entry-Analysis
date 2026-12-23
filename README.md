# Market Entry Analysis for ABG Motors in India

## Business Problem
ABG Motors, a Japanese car manufacturer, wants to evaluate whether entering the Indian market will be profitable by analyzing sample customer data from Japan (40,000 records) and India (70,000 records)[cite: 2, 6, 10].

## Tools Used
- Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)[cite: 6, 10]
- Tableau (`ABG_Motors_Capstone.twbx`)[cite: 1, 10]
- MS Excel (`JPN Data.xlsx`, `IN_Data.xlsx`)[cite: 1, 10]

## Key Fix Applied
- Added `StandardScaler()` for numeric features (`CURR_AGE`, `ANN_INCOME`) inside the `ColumnTransformer` pipeline alongside `OneHotEncoder(drop="first")` so Logistic Regression does not collapse toward constant predictions[cite: 6, 10, 11].

## Model Performance (Test Set: 8,000 Japanese Customers)
- Accuracy: **68.34%**[cite: 10]
- Precision: **74.05%**[cite: 10]
- Recall: **69.28%**[cite: 10]
- F1-Score: **71.59%**[cite: 10]
- ROC-AUC: **0.7570**[cite: 10]
- Confusion Matrix: `[[2276, 1118], [1415, 3191]]`[cite: 10]

## India Market Prediction (70,000 Records)
- Predicted Buyers (`1`): **67,361** (96.23%)[cite: 6, 10]
- Predicted Non-Buyers (`0`): **2,639**[cite: 10]
- Recommendation: **Enter the Indian market** (exceeds minimum sales forecast)[cite: 2, 10].

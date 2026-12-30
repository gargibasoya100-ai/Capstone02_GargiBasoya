# Capstone02_GargiBasoya
# Part A : Clean the Data and Build the weekly Table
# A1. Clean -> clean_data.py
# A2. Weekly table in SQL -> sql/01_weekly_demand.sql
# A3. Data Quality log ->
| Rule | What it does | Rows affected | Verification check |
| --- | --- | --- | --- |
| Duplicate | drops exact duplicate rows | 50 exact duplicate rows got removed. | len(raw_daily_sales.drop_duplicates()) |
| Normalizing sku_id | strip spaces and uppercases IDs | 96 distinct raw IDs turns into 33 after cleaning. | len(raw_daily_sales['sku_id'].unique()) ;len(clean_daily_sales['sku_id'].unique()) |
| Removing alphabets from price_inr | strips currency symbol into interger price_inr | all rows with any symbol is formatted | Column dtype is integer with no non-numeric text lef |
| Cap entry (unit_sold) | Sets units_sold > 1,000 to blank (NaN) | 12 outlier values blanked | clean_daily_sales['units_sold'].isnull().sum() - raw_daily_sales['units_sold'].isnull().sum() |
| keep remaining blanks | Leaves other missing units_sold as blank (NaN), not 0 | 242 pre- existing blanks + 12 rule 4 blanks = 254 blanks total | clean_daily_sales['units_sold'].isnull().sum() |
# Part B : Festive - Uplift Forecast 
# B1. Forecast function ->forecast.py
# B2. the

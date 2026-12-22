# Pandas & NumPy: Used-Car Sales Analysis

Exploratory data analysis of a used-car sales dataset with **Pandas**, **NumPy** and **Matplotlib**.

## What it covers

- **Cleaning:** dropping null rows, removing invalid prices (< ₹10,000), checking duplicates
- **Derived features:** car age from the manufacturing year
- **Aggregations:** average price by brand, fuel type, transmission, car type and owner count
- **Questions answered:**
  - Most common fuel type and model
  - Accidental vs non-accidental price gap
  - Diesel cars above ₹5 lakh
  - Automatic cars from 2020 onward
  - Top 10 most expensive cars in Delhi
- **Plots** (commented out in the script, ready to enable): cars by fuel type, price vs year, price scatter for 2020–2023
- **Notebook:** `project1_pd+np.ipynb` covers the Pandas/NumPy basics behind the analysis

## Dataset

The CSV is not included in the repo. The script expects these columns:

`Brand, Model Name, Model Variant, Car Type, Fuel Type, Transmission, Year, Kilometers, Owner, State, Accidental, Price`

## Run

```bash
pip install pandas numpy matplotlib
python Car_sales_project.py path/to/car_sales.csv
# or place the file at data/car_sales.csv and run without arguments
```

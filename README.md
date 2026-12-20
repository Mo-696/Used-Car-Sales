# Used Car Sales & Price Prediction

[Power BI dashboard](Car_PowerBi.pbix) · [Full report](Project_Documentation.pdf) · [Project brief](Project_Brief.pdf) · [GitHub repository](https://github.com/Mo-696/Used-Car-Sales)

How do used-car prices vary by model year, fuel type and transmission? This project combines an interactive Power BI dashboard with a Python analysis of how accurately vehicle and seller details can predict a listed price.

## Dashboard

### Market overview

Explore **2,059 listings across 33 brands**. Use the location, model year, transmission, fuel and ownership filters to compare segments. The trend charts show how the mix of listings changes across model years.

[![Power BI overview showing listing counts, brand rankings and transmission and fuel trends](Dashboard%20BI.png)](Dashboard%20BI.png)

### Pricing analysis

The average asking price of **1,702,992** is more than twice the median of **825,000**. For a typical listing, the median is a useful starting point because unusually expensive cars pull the average upward. Both figures use the source dataset’s price units.

[![Power BI pricing page showing quartiles, average prices by fuel and model year, and transmission comparisons](Dashboard%20Pricing.png)](Dashboard%20Pricing.png)

Open [Car_PowerBi.pbix](Car_PowerBi.pbix) in Power BI Desktop to interact with both pages. Select either screenshot above for a full-size view.

## Price prediction

The dashboard and notebooks use different tables from the [CarDekho vehicle dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho). The dashboard summarizes the Cars table. The notebooks start with [4,340 raw listings](data/raw/car.csv) and retain [3,575 records](data/processed/car_clean.csv) after removing duplicates and excluding readings above 500,000 km.

The models estimate selling price from brand, vehicle age, kilometers driven, fuel type, seller type, transmission and ownership history. Each model uses the same 80% training and 20% test split.

| Model | R² ↑ | MAE ↓ | RMSE ↓ | MAPE ↓ |
| --- | ---: | ---: | ---: | ---: |
| Ridge regression | **0.759** | 136,457 | **217,728** | 32.20% |
| Linear regression | 0.754 | 136,282 | 219,731 | 32.14% |
| Random forest | 0.753 | **135,489** | 220,291 | **31.20%** |
| Gradient boosting | 0.732 | 136,917 | 229,375 | 31.45% |

**Ridge regression** had the lowest root mean squared error (RMSE), which gives more weight to large misses. **Random forest** had the lowest mean absolute error (MAE) and mean absolute percentage error (MAPE). Its 31.20% MAPE suggests that individual estimates still warrant comparison with similar listings.

## Run the analysis

Clone the repository and run these commands in a Python environment. The input data is included.

~~~bash
git clone https://github.com/Mo-696/Used-Car-Sales.git
cd Used-Car-Sales
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn jinja2
python -m jupyter lab
~~~

Open each notebook from the repository root and select **Run All** in order.

1. [Exploration and cleaning](01_EDA_and_Cleaning.ipynb) inspects the raw data, derives brand and vehicle age, and writes the cleaned CSV.
2. [Machine learning](02_Machine_Learning.ipynb) trains four regressors and exports model scores, predictions and feature importance.
3. [Intelligence analysis](04_Intelligence_Part.ipynb) compares performance across validation folds and examines which features contribute most to predictions.

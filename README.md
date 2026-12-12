# Electronics Store Sales Dashboard | Power BI

![Electronics Store Sales Dashboard](dashboard.jpg)

A one-page interactive dashboard tracking sales and profit performance from 2022 to 2024.

## Key figures

- Total sales: 10.67M
- Total profit: 1.84M, a 17.29% profit margin
- Sales by year: 3.26M in 2022, 3.79M in 2023 (about 16% growth), and 3.63M in 2024 (about 4% decline)
- Electronics makes up about 50% of sales, Accessories 40%, and Office 10%
- West is the top region by sales
- Camera is the most profitable product, followed by Monitor

## What the dashboard offers

- Quarterly sales comparison across 2022, 2023, and 2024
- Performance comparison by product, category, and region
- Interactive filters for region, category, and year

Tools: Power BI, DAX, and a data model with a date table

A practice project built on public data from Kaggle.

## Open the project

Open `sales performance.pbip` in Power BI Desktop with the Power BI Project (PBIP) preview feature turned on.

The semantic model imports `ecommerce_sales_data` from a local CSV path. To refresh the data, point that Power Query step at your own copy of the dataset.
The dataset is included in this repo at `data/ecommerce_sales_data.csv`; to refresh, point the model's `File.Contents("E:\ecommerce_sales_data.csv")` source at the absolute path of your local copy of that file.

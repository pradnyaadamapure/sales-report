# Sales Report Dashboard using Power BI

A one-page interactive Power BI dashboard that analyses 2018 sales by product, customer, payment mode and month.

## Key figures

| Metric | Value |
|---|---|
| Sales amount | 437,771 |
| Profit | 36,963 |
| Quantity sold | 5,615 |
| Orders | 500 |
| Order lines | 1,500 |
| Period | 1 January to 31 December 2018 |

## Dashboard contents

- Cards for total amount, profit and quantity
- Quarter slicer
- Profit by sub-category (two bar charts, each filtered to the top 6)
- Profit by month (line chart)
- Quantity by payment mode (donut chart)
- Quantity and amount by category (donut chart)
- Amount by customer (column chart, 6 customers)

## Insights

- **Profit is seasonal.** November (10,253) and January (9,684) are the strongest months. May, July, September and December made losses.
- **Printers lead on profit** (8,606), followed by Bookcases (6,516) and Sarees (4,057).
- **Electronics has the highest sales amount** (166,267), while Clothing has the highest quantity (3,516).
- **Cash on delivery is the most used payment mode** by quantity (2,456 of 5,615).
- **Maharashtra and Madhya Pradesh are the largest states** by sales amount (from the data; not shown on the dashboard).

## Project structure

```
Sales_report_using_PowerBi-main/
├── Datasets/
│   ├── Details.csv          # Order lines
│   └── Orders.csv           # Order date and customer details
├── screenshots/             # Charts used in this README
│   ├── monthly_profit.png
│   ├── profit_by_subcategory.png
│   └── quantity_by_payment.png
├── Background Image.png     # Dashboard artwork
├── First Report.pbix        # Power BI report
└── README.md
```

## Data dictionary

The two files are related by `Order ID`.

| File | Columns |
|---|---|
| `Orders.csv` | Order ID, Order Date (DD-MM-YYYY), CustomerName, State, City |
| `Details.csv` | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

## Screenshots

### Dashboard

![Sales dashboard](https://github.com/yashdoshi12/Sales_report_using_PowerBi/assets/39629707/23e117f3-fd1d-4c0b-a0a7-391795d3ca79)

### Data charts

These are drawn from the CSV files with Python. They are not captures of Power BI.

![Profit by month](screenshots/monthly_profit.png)

![Profit by sub-category](screenshots/profit_by_subcategory.png)

![Quantity by payment mode](screenshots/quantity_by_payment.png)

## How to run

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone or download this repository.
3. Open `First Report.pbix`.
4. If a refresh fails, go to **Transform data > Data source settings** and point to the files in `Datasets/`.

## Tools

Power BI Desktop and CSV data.

# Olist E-Commerce Analysis

**Project date:** 28 October 2026

An end-to-end e-commerce analytics project using the Olist Brazilian e-commerce dataset. The project explores order, sales, payment, review, and delivery patterns, and includes a notebook focused on predicting late deliveries using information available when an order is placed.

## Project Structure

```text
olist-ecommerce-analysis/
├── dashboard/
│   └── olist_dashboard.pbix
├── notebooks/
│   ├── 01-explore.ipynb
│   └── 02-predict-late-delivery.ipynb
├── reports/
│   ├── black_friday_daily.png
│   ├── dashboard_overview.png
│   ├── delivery_by_state.png
│   ├── delivery_vs_reviews.png
│   ├── late_delivery_gains.png
│   ├── late_vs_reviews_by_state.png
│   ├── monthly_revenue.png
│   ├── payment_methods.png
│   └── top_categories.png
├── .gitignore
└── requirements.txt
```

## Analysis

The repository includes two Jupyter notebooks:

1. **Exploratory analysis** — explores the Olist e-commerce data and produces visual summaries of sales, payments, product categories, customer reviews, and delivery performance.
2. **Late-delivery prediction** — investigates whether an order can be flagged as likely to arrive after its estimated delivery date using information available at purchase time.

The `reports/` directory contains exported visualizations, and the `dashboard/` directory contains a Power BI dashboard file.

## Technology Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- DuckDB
- Matplotlib
- Scikit-learn
- Power BI

## Setup

Clone the repository:

```bash
git clone https://github.com/maserblack/olist-ecommerce-analysis.git
cd olist-ecommerce-analysis
```

Create and activate a virtual environment (optional but recommended):

```bash
python -m venv .venv
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Open the notebooks in the `notebooks/` directory and run the cells in order.

## Data

The raw and processed data directories are excluded through `.gitignore`. Add the required Olist dataset files to the expected data locations before running the notebooks. The dataset itself is not included in this repository.

## Notes

- The Power BI dashboard can be opened with Power BI Desktop.
- Notebook outputs and visualizations may depend on the dataset files being available locally.
- The dependencies are listed in `requirements.txt`.

## Author

Anshuman Singh Raghuvanshi

# Brazilian E-Commerce (Olist) — Exploratory Data Analysis

Exploratory data analysis of the [Olist Brazilian E-Commerce public dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce),
a real dataset of ~100k orders made on Brazilian marketplaces between 2016 and 2018.

The notebook ([`ecomm.ipynb`](ecomm.ipynb)) joins the order, customer, item, payment
and review tables and explores questions such as:

- **How good is the delivery system?** — actual vs. estimated delivery times.
- **What prices are popular?** — distribution of item prices and order values.

## Tools

- Python · pandas · matplotlib
- Jupyter Notebook

## Running it yourself

1. Download the dataset from Kaggle:
   <https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce>
2. Extract the CSV files into an `input/brazilian-ecommerce/` folder next to the notebook
   (the notebook reads from `../input/brazilian-ecommerce/` — adjust `raw_path` if needed).
3. Install dependencies and launch:
   ```bash
   pip install -r requirements.txt
   jupyter notebook ecomm.ipynb
   ```

The raw CSV data is **not** included in this repo (it is large and publicly available at the link above).

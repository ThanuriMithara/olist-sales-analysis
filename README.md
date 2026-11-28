# Olist Sales Analysis

This Week 2 project uses Python, Pandas, and Matplotlib to analyze sales trends in the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

## What the notebook covers

- Monthly item sales for delivered orders, grouped by purchase month.
- The ten products with the most units sold, ranked by product ID.
- The ten customer cities with the highest item sales, grouped by city and state.

Sales are measured in Brazilian reais (BRL) using item prices, excluding freight. Orders and customer locations are joined to order items. Items without a known customer location are excluded from the city ranking.

## Run in Google Colab

1. Download the Olist dataset from Kaggle and extract the ZIP.
2. Upload `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, and `olist_customers_dataset.csv` to a folder in Google Drive.
3. Open `week2_sales_analysis.ipynb` in Colab and run the Drive mount cell.
4. Set `folder` in the data-loading cell to your Drive folder path, then run the notebook from top to bottom.

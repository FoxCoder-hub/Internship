📊 CSV Cleaning & Monthly Inventory Forecasting

This repository contains a Google Colab Notebook to upload, clean, and forecast monthly inventory data from CSV files. It handles irregular CSV formats, European numeric formats, and multi-month forecasting.

⚠️ The code itself is confidential and is not included here.

How It Works

CSV Upload & Parsing:
The notebook allows you to upload raw CSV files, even if they have irregular headers or European numeric formats (e.g., 1.234,56).

Data Cleaning:

Converts numeric values to a standard format

Handles missing or inconsistent entries

Filters unnecessary columns or duplicates

Data Transformation:

Standardizes column names for further analysis

Computes derived metrics like total consumption, monthly averages, or stock variations

Inventory Forecasting:

Calculates monthly stock projections based on historical consumption

Computes Reorder Points (ROP) and Safety Stock

Estimates monthly inventory costs

Exporting Results:

Provides a clean, processed DataFrame ready for export

Results can be used for reporting or further analytics

Data Requirements

CSV files containing stock, consumption, and cost data

European numeric formats are supported (1.234,56)

Consistent column headers improve processing efficiency

Features

Robust CSV loading and cleaning

Automatic conversion of European numeric formats

Sequential monthly forecasting: stock, consumption, ROP, safety stock, and costs

Ready-to-export clean DataFrame

Technologies

Python 3

Pandas

Google Colab

# Bond Prices & Yields Correlation Analysis

Python script to load bond price and yield datasets from GitHub and visualize their correlation matrices using heatmaps.

## Overview

- **Data Loading (`load_data_from_github`):** Fetches CSV files (`prices.csv` and `yields.csv`) via raw GitHub URLs into `pandas` DataFrames and removes any index artifact column (`Unnamed: 0`) if present.
- **Correlation & Visualization (`plot_correlation_matrix`):** Computes the pairwise correlation matrix (`df.corr()`) and renders a heatmap via `seaborn` and `matplotlib`.

## Requirements

- `pandas`
- `seaborn`
- `matplotlib`

## Usage

Run the script directly to load both datasets and display the correlation heatmaps:

```bash
python correlation_analysis.py

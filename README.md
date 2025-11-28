# Trading Behavior vs. Market Sentiment Analysis

This project analyzes the relationship between trading behavior and market sentiment, using the Fear & Greed Index as a measure of sentiment.

## Project Goal

The goal of this analysis is to understand how trading behavior—specifically profitability, risk, volume, and leverage—aligns or diverges with overall market sentiment. By identifying patterns and correlations, we aim to uncover potential signals that could inform smarter trading strategies.

## Datasets

- `needed/csv_files/fear_greed_index.csv`: Contains the daily Fear & Greed Index values and their classification (e.g., 'Extreme Fear', 'Greed').
- `needed/csv_files/hyperliquid_sample_data.csv`: A sample of real-world trading data, including execution price, size, side, PnL, and leverage.

## Analysis

The analysis is performed in the `notebook_1.ipynb` Jupyter Notebook and is divided into two parts:

1.  **Analysis with Simulated Data:** We first simulate trading data based on a set of assumptions about how trading metrics might correlate with market sentiment. This provides a baseline for comparison.

2.  **Analysis with Real Data:** We then use the `hyperliquid_sample_data.csv` dataset to perform the same analysis on real-world trading data. This involves aggregating the trading data by day and merging it with the Fear & Greed Index data.

The analysis includes:
- Exploratory Data Analysis (EDA) with visualizations (boxplots) to compare trading metrics across different sentiment classifications.
- Correlation analysis to quantify the linear relationship between the Fear & Greed Index and the trading metrics.

## Key Findings

- **Simulated vs. Real Data:** The analysis reveals a significant difference between the simulated data and the real-world data. The strong correlations we assumed in the simulation were not present in the real data, where the correlations were much weaker.
- **Complexity of Real Markets:** This highlights that while sentiment is a factor, it is not the sole driver of trading behavior. Real markets are complex and influenced by numerous factors.
- **Actionable Insights from Real Data:**
    - The correlations in the real data are too weak to suggest that trading strategies should be based solely on the Fear & Greed Index.
    - A slight increase in trading volume during periods of fear could be a useful signal for contrarian traders when used with other indicators.
    - The tendency for leverage to increase with greed is a behavioral bias that traders should manage carefully.

## How to Run the Analysis

1.  Ensure you have Python and Jupyter Notebook installed.
2.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  Open and run the `notebook_1.ipynb` file in Jupyter Notebook.

## Disclaimer

This analysis is for educational purposes and is based on a sample dataset. It should not be considered financial advice.

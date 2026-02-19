# Trader Sentiment Analysis

**Does Bitcoin Sentiment Drive Hyperliquid Trader Performance?**

A quantitative analysis of Fear/Greed Index regimes and on-chain trader behavior on Hyperliquid DEX.

---

## Project Structure

```
trader-sentiment-analysis/
│
├── notebook.ipynb              # Main analysis notebook
├── data/
│   ├── fear_greed_index.csv    # Bitcoin Fear & Greed Index (daily)
│   └── historical_data.csv     # Hyperliquid trade execution data
│
├── outputs/                    # Generated charts (PNG)
│   ├── fear_vs_greed_pnl.png
│   ├── leverage_distribution.png
│   ├── sentiment_timeline.png
│   ├── trading_activity_dashboard.png
│   ├── correlation_matrix.png
│   ├── segment_pnl_comparison.png
│   ├── segment_winrate_comparison.png
│   ├── predictive_model_results.png
│   ├── kmeans_elbow.png
│   ├── trader_archetypes.png
│   └── cluster_sentiment_performance.png
│
└── README.md                   # This file
```

## Datasets

| File | Rows | Description |
|------|------|-------------|
| `fear_greed_index.csv` | ~2,644 | Daily Bitcoin Fear & Greed Index (2018–2025) |
| `historical_data.csv` | ~211K | Hyperliquid DEX trade-level executions (Dec 2024 – Apr 2025) |

## Analysis Sections

1. **Data Preparation** — Load, clean, merge, engineer 7+ daily metrics
2. **Exploratory Analysis** — Sentiment timeline, activity dashboard, correlation matrix
3. **Sentiment Comparison** — Fear vs Greed statistical tests (Welch's t-test, Mann-Whitney U, Cohen's d)
4. **Segmentation** — 3 trader segments × sentiment cross-analysis
5. **Strategy Recommendations** — 3 data-backed, rule-based trading strategies
6. **Predictive Model** — Logistic Regression + Random Forest (next-day profitability)
7. **Clustering** — KMeans trader archetypes (K=4)
8. **Executive Summary** — Quantified 1-page summary

## How to Run

```bash
# Ensure dependencies are installed
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter

# Run the notebook
jupyter notebook notebook.ipynb
```

## Key Assumptions

1. **Leverage proxy** = `Size_USD / abs(Start_Position)` (no native leverage column)
2. Sentiment mapped: `{Extreme Fear, Fear} → Fear`, `{Extreme Greed, Greed} → Greed`
3. Neutral days excluded from primary Fear vs Greed comparison
4. Time-based train/test split (70/30) for predictive models

## Dependencies

- Python 3.10+
- pandas, numpy, matplotlib, seaborn, scipy, scikit-learn

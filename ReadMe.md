# 📊 Trader Performance vs Market Sentiment Analysis

---

## 1. Objective

The goal of this analysis is to evaluate how **Bitcoin market sentiment (Fear & Greed Index)** impacts **trader behavior and performance**, and to derive insights that can guide smarter trading strategies.

---

## 2. Data Overview

* **Fear & Greed Index (FGI)**

  * Range: 0 → 100
  * Categories: Extreme Fear → Extreme Greed

* **Hyperliquid Trader Data**

  * Includes: trades, positions, leverage, and closed PnL

---

## 3. Market Sentiment Distribution

![FGI Overview](outputs/graphs/fgi_overview.png)

* Market spends more time in **Fear and Greed phases**
* Extreme states occur less frequently but are **high-impact regimes**
* Sentiment cycles clearly over time, indicating behavioral patterns in markets

---

## 4. Correlation: Sentiment vs Profitability

![FGI vs PnL Scatter](outputs/graphs/fgi_pnl_scatter.png)

* Correlation coefficient: **~0.016 (very weak)**
* No strong linear relationship between sentiment and PnL
* Wide dispersion across all sentiment levels

**Interpretation:**
Sentiment is **not predictive**, but it strongly influences **trader behavior and volatility**

---

## 5. Trader Activity Overview

![Trader Overview](outputs/graphs/trader_overview.png)

* Majority of trades cluster near **small PnL values**
* A few traders dominate activity (high-frequency participants)
* Long vs short trades are relatively balanced

---

## 6. Profitability by Sentiment

![PnL by Sentiment](outputs/graphs/pnl_by_sentiment.png)

* **Highest mean PnL:** Extreme Greed (~$130)
* **Strong performance:** Fear (~$112)
* **Lowest stability:** Neutral phase

**Insight:**

* Profit opportunities exist in extremes, but **risk also increases significantly**

---

## 7. Win Rate Analysis

![Win Rate](outputs/graphs/win_rate.png)

* Win rates remain **consistently high (75–89%)**
* Best performance during:

  * Neutral (~82%)
  * Extreme Greed (~89%)

**Key Observation:**

* Higher win rate ≠ higher profitability
* Indicates presence of **small wins + large losses behavior**

---

## 8. Trader Behavior (Top vs Bottom Performers)

![Top vs Bottom Performers](outputs/graphs/top_vs_bottom.png)

* Top traders:

  * Maintain consistently high win rates
  * Better risk management

* Bottom traders:

  * Overperform in certain phases (e.g., Fear)
  * But show inconsistency overall

**Conclusion:**
Performance difference is driven more by **risk control than direction**

---

## 9. Trade Activity vs Sentiment

![Volume by Sentiment](outputs/graphs/volume_by_sentiment.png)

* **Highest activity:** Fear phase
* **Largest trade sizes:** Fear and Greed
* **Reduced size in Extreme Greed**

**Interpretation:**

* Traders become more aggressive in **non-extreme phases**
* Extreme Greed shows **reduced conviction per trade**

---

## 10. Long Bias Analysis

![Long Bias](outputs/graphs/long_bias.png)

* Long bias increases steadily:

  * Extreme Fear → ~3.8%
  * Extreme Greed → ~12.8%

**Insight:**

* Traders become increasingly **bullish as sentiment improves**
* Indicates **herd behavior**

---

## 11. Asset-Level Insights

![Heatmap Coin Sentiment](outputs/graphs/heatmap_coin_sentiment.png)

* Some assets perform better in specific sentiment regimes:

  * **SOL** performs strongly in Greed
  * **ETH** performs better in Fear
* Indicates **strategy should be asset-specific**

---

## 12. Risk Distribution

![PnL Boxplot](outputs/graphs/boxplot_pnl.png)

* All sentiment classes show:

  * Heavy tails (large wins/losses)
  * Similar median values

**Conclusion:**

* Risk is always present, regardless of sentiment
* Extreme values drive overall performance

---

## 13. Key Insights

* Sentiment has **minimal predictive power (low correlation)**

* It significantly affects:

  * Trade size
  * Direction (long bias)
  * Risk-taking behavior

* **Extreme phases = high volatility + opportunity**

* **Fear phases offer better risk-adjusted setups**

* **Greed phases increase overconfidence and inconsistency**

---

## 14. Strategy Recommendations

* Use sentiment as a **risk management layer**, not a signal

* Prefer:

  * **Buying in Fear zones**
  * **Reducing exposure in Extreme Greed**

* Avoid:

  * Over-leveraging during high sentiment
  * Herd-driven directional bias

* Focus on:

  * Consistent position sizing
  * Controlling downside risk

---

## 15. Final Conclusion

Market sentiment is a **behavioral indicator, not a predictive one**.
While it does not directly determine profitability, it strongly shapes how traders behave, take risks, and allocate capital.

A robust trading strategy should **incorporate sentiment context for risk control**, rather than relying on it for directional decisions.

---

## 16. Future Scope

* Introduce time-lagged sentiment features

* Build predictive ML models combining:

  * Sentiment
  * Volatility
  * Technical indicators

* Analyze leverage impact in extreme regimes

* Cluster traders by strategy type

---

## 17. Output Graphs

Below are the generated graphs from outputs/graphs:

![FGI Overview](outputs/graphs/fgi_overview.png)
![FGI vs PnL Scatter](outputs/graphs/fgi_pnl_scatter.png)
![PnL by Sentiment](outputs/graphs/pnl_by_sentiment.png)
![Win Rate](outputs/graphs/win_rate.png)
![Trader Overview](outputs/graphs/trader_overview.png)
![Top vs Bottom Performers](outputs/graphs/top_vs_bottom.png)
![Volume by Sentiment](outputs/graphs/volume_by_sentiment.png)
![Long Bias](outputs/graphs/long_bias.png)
![Heatmap Coin Sentiment](outputs/graphs/heatmap_coin_sentiment.png)
![PnL Boxplot](outputs/graphs/boxplot_pnl.png)


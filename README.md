##  Project Summary
Analyzes how Bitcoin market sentiment impacts trader profitability and behavior, revealing that overtrading reduces performance while sentiment-aligned trading improves outcomes.

#  Bitcoin Market Sentiment vs Trader Performance

## Overview

This project analyzes how **Bitcoin market sentiment** (Fear & Greed Index) impacts **trader behavior, profitability, and risk-taking** using Hyperliquid trading data.

The goal is simple:
 Find whether market psychology creates a **trading edge**

---

##  Problem Statement

Do traders perform better under certain market sentiment conditions, or does emotional behavior reduce profitability?

---

##  Dataset

* **Fear & Greed Index** — market sentiment classification
* **Hyperliquid Trading Data** — trade-level PnL, direction, accounts

---

##  Key Findings

* **Extreme Greed delivers the highest profitability**

  * ~205 PnL per trade (best efficiency)
* **Fear drives overtrading but reduces performance**

  * High activity, but poor PnL per trade
* **Extreme Fear leads to unstable outcomes**

  * Low consistency and weak trader performance
* **Trading profits are highly concentrated**

  * A small group of traders generates most profits
* **Behavior shifts with sentiment**

  * Greed → more long positions
  * Fear → reduced confidence and inconsistent trading

---
##  Sample Visualizations

### Average PnL by Sentiment
![Average PnL](images/avg_pnl.png)

### Median PnL by Sentiment
![Median PnL](images/median_pnl.png)

### Win Rate by Sentiment
![Win Rate](images/win_rate.png)

### Trader Behavior (Long vs Short)
![Trader Behavior](images/trader_behaviour.png)

## Core Insight (Most Important)

 **More trading does NOT mean more profit**

* Fear → more trades, worse results
* Greed → fewer, higher-quality trades

**Edge comes from:**

* Trading selectively, not frequently
* Aligning with strong market trends
* Avoiding emotional decisions during volatility

---

## Analysis Performed

### Part A — Data Analysis

* Average & Median PnL by sentiment
* Win rate comparison
* Volatility analysis
* Correlation heatmap

### Part B — Trader Behavior

* Long vs Short positioning across sentiment
* Trade frequency analysis
* Identification of overtrading patterns

### Part C — Strategy Insights

* Sentiment-based trading adjustments
* Risk management strategies
* Trader segmentation (high vs low activity)

---

##  Strategy Recommendations

* **During Extreme Greed**

  * Increase position size
  * Trade with trend momentum

* **During Fear / Extreme Fear**

  * Reduce trade frequency
  * Avoid high leverage
  * Focus on capital preservation

* **General Rule**

  * Prioritize **trade quality over quantity**

---

##  Project Structure

```
primetrade/
│-- notebook/
│-- data/
│-- images/
│-- README.md
```

---

##  Tools Used

* Python
* Pandas
* Matplotlib / Seaborn

---

##  Limitations

* Analysis based on historical data only
* External macroeconomic factors not included
* Does not guarantee future trading performance

---

##  Conclusion

Market sentiment has a **direct and measurable impact** on trader performance.

Traders who:##  Project Summary
Analyzes how Bitcoin market sentiment impacts trader profitability and behavior, revealing that overtrading reduces performance while sentiment-aligned trading improves outcomes.

#  Bitcoin Market Sentiment vs Trader Performance

## Overview

This project analyzes how **Bitcoin market sentiment** (Fear & Greed Index) impacts **trader behavior, profitability, and risk-taking** using Hyperliquid trading data.

The goal is simple:
 Find whether market psychology creates a **trading edge**

---

##  Problem Statement

Do traders perform better under certain market sentiment conditions, or does emotional behavior reduce profitability?

---

##  Dataset

* **Fear & Greed Index** — market sentiment classification
* **Hyperliquid Trading Data** — trade-level PnL, direction, accounts

---

##  Key Findings

* **Extreme Greed delivers the highest profitability**

  * ~205 PnL per trade (best efficiency)
* **Fear drives overtrading but reduces performance**

  * High activity, but poor PnL per trade
* **Extreme Fear leads to unstable outcomes**

  * Low consistency and weak trader performance
* **Trading profits are highly concentrated**

  * A small group of traders generates most profits
* **Behavior shifts with sentiment**

  * Greed → more long positions
  * Fear → reduced confidence and inconsistent trading

---
##  Sample Visualizations

### Average PnL by Sentiment
![Average PnL](images/avg_pnl.png)

### Median PnL by Sentiment
![Median PnL](images/median_pnl.png)

### Win Rate by Sentiment
![Win Rate](images/win_rate.png)

### Trader Behavior (Long vs Short)
![Trader Behavior](images/trader_behaviour.png)

## Core Insight (Most Important)

 **More trading does NOT mean more profit**

* Fear → more trades, worse results
* Greed → fewer, higher-quality trades

**Edge comes from:**

* Trading selectively, not frequently
* Aligning with strong market trends
* Avoiding emotional decisions during volatility

---

## Analysis Performed

### Part A — Data Analysis

* Average & Median PnL by sentiment
* Win rate comparison
* Volatility analysis
* Correlation heatmap

### Part B — Trader Behavior

* Long vs Short positioning across sentiment
* Trade frequency analysis
* Identification of overtrading patterns

### Part C — Strategy Insights

* Sentiment-based trading adjustments
* Risk management strategies
* Trader segmentation (high vs low activity)

---

##  Strategy Recommendations

* **During Extreme Greed**

  * Increase position size
  * Trade with trend momentum

* **During Fear / Extreme Fear**

  * Reduce trade frequency
  * Avoid high leverage
  * Focus on capital preservation

* **General Rule**

  * Prioritize **trade quality over quantity**

---

##  Project Structure

```
primetrade/
│-- notebook/
│-- data/
│-- images/
│-- README.md
```

---

##  Tools Used

* Python
* Pandas
* Matplotlib / Seaborn

---

##  Limitations

* Analysis based on historical data only
* External macroeconomic factors not included
* Does not guarantee future trading performance

---

##  Conclusion

Market sentiment has a **direct and measurable impact** on trader performance.

Traders who:

* Avoid overtrading
* Align with strong sentiment trends

>> outperform those driven by emotion.

---

##  Final Takeaway

> The edge is not in trading more —
> it’s in trading smarter.

--

* Avoid overtrading
* Align with strong sentiment trends

>> outperform those driven by emotion.

---
##  Data Source

Datasets are not included in this repository due to size limitations.

You can access them here:

- Fear & Greed Index: https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing
- Trading Data: https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing
--

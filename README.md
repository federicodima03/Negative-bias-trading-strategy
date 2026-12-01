# Negative Bias Trading Strategy

An empirical study of whether short-term price overextension can help identify opportunities for short positions in growth and technology equities. The project evaluates a rules-based strategy built around overbought signals and a Random Forest classifier that predicts whether a stock's return over the next five trading days will be negative.

## Dataset

The study uses daily prices from January 2020 to May 2026 for nine U.S.-listed equities: `ZM`, `NFLX`, `META`, `SNAP`, `PYPL`, `SHOP`, `UBER`, `ABNB`, and `PINS`. The paper reports 1,585 aligned trading sessions after removing incomplete observations. The passive benchmark is an equal-weight buy-and-hold portfolio of the same stocks.

## Methodology

- **Rules-based strategy.** Uses RSI, rolling price z-scores, and Bollinger Bands to look for potential reversals after upward price moves. The static backtest applies signals with a one-session lag.
- **Random Forest strategy.** Predicts the sign of the five-session forward log return using momentum, realized volatility, lagged returns, and measures of price distance from moving averages and Bollinger Bands. The classifier uses 200 trees, a maximum depth of 4, a minimum of 20 observations per leaf, and balanced class weights.
- **Evaluation.** The classifier was trained on the first 70% of observations and evaluated on the last 30% in chronological order. The paper reports accuracy, precision, and recall by ticker, alongside annualized return, Sharpe ratio, and maximum drawdown for the strategy backtests.

## Backtest results

| Strategy | Evaluation window | Annualized return | Sharpe ratio | Maximum drawdown |
| --- | --- | ---: | ---: | ---: |
| Rules-based short bias | Full sample | −4.23% | −0.39 | −36.77% |
| Random Forest | Held-out test period | +0.68% | 0.12 | −16.21% |

The Random Forest produced a small positive annualized return in its held-out period. Classification accuracy varied from 46% to 58% by ticker, and 20-day realized volatility had the highest average feature importance in the fitted model. The two rows cover different periods. A direct comparison would require running both strategies on the same held-out dates. Trading and stock-borrowing costs would also matter when evaluating a short strategy with a small reported return.

*Sources for reported metrics: paper, Tables 4.1, 4.2, and 4.4. Feature importance: Figure 4.3.*

## Authors

Cristian D’Amico, Alessandro Gianfelice, Federico Di Marcantonio, and Alessio Perfetti.

# TSLA-Momentum-Trading-Algorithm

This project implements a simple algorithmic trading strategy for Tesla (TSLA) stock using a momentum-based signal in Python. The strategy enters a **long** position when the 10-day simple moving average (SMA) is above the 25-day SMA, and enters a **short** position when the 10-day SMA falls below the 25-day SMA. The algorithm is backtested on historical TSLA price data (2024/01/01 to 2025/08/29) and visualizes strategy performance relative to a buy & hold benchmark and the S&P 500.

### Python Dependencies:
- yfinance
- pandas
- numpy
- matplotlib

### Trading Rules:
- **Long Entry**: When 10-day SMA > 25-day SMA
- **Short Entry**: When 10-day SMA < 25-day SMA
- **Exit**: Switch direction when crossover occurs

The strategy assumes full allocation into either long or short with no leverage or transaction costs applied.

### Results:
The strategy is evaluated using cumulative returns and compared against a passive buy-and-hold investment in TSLA. The notebook visualizes:
- Rolling 10-day and 25-day SMAs
- Position signals over time
- Cumulative strategy vs buy-and-hold returns S&P 500 returns
<img width="1393" height="547" alt="image" src="https://github.com/user-attachments/assets/af5511ad-b21e-456d-9e59-59a5554f0512" />
<img width="1395" height="547" alt="image" src="https://github.com/user-attachments/assets/c57212f7-626b-4f92-b754-8d98bf429ff8" />
TSLA's original start price was $187.58, the strategy made 25 trades and saw an overall return of 140.30% ($265.96) compared to a return of 83.56% ($158.40) if you held TSLA. The S&P 500 went up 32.03% ($1506.80) during this time.

### Future Improvements:
- Incorporate transaction costs and slippage
- Add performance metrics (Sharpe ratio, Treynor ratio)
- Run on multiple tickers or ETFs

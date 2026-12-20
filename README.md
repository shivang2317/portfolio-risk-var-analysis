# Portfolio Risk Assessment & VaR Analysis

A Python-based market-risk analysis for an equal-weight portfolio of **AAPL, MSFT, GOOGL, and AMZN**. Historical daily prices are retrieved dynamically from Yahoo Finance, transformed into log returns, and analyzed using several risk and statistical techniques.

## About the Project

In this project, I worked on a simple stock portfolio containing
AAPL, MSFT, GOOGL and AMZN. The main purpose of this project was
to understand how much risk is present in a portfolio and how
Value at Risk (VaR) can be used to measure that risk.

I used historical stock price data and converted it into daily
log returns. After that, I performed different statistical
analyses and calculated VaR using different methods.

## Stocks Used

- Apple (AAPL)
- Microsoft (MSFT)
- Google (GOOGL)
- Amazon (AMZN)

I used an equal weight of 25% for each stock.

## Data

The stock data was collected from Yahoo Finance using yfinance.
The analysis starts from January 2020 and uses the available
historical data up to the current date.

I also added Stooq as a fallback source in case the Yahoo Finance
request fails.

## What I Did in This Project

### 1. Data Collection

First, I downloaded the historical closing prices of the four
stocks and combined them into one DataFrame.

### 2. Log Returns

I calculated daily log returns using:

log return = ln(today's price / yesterday's price)

I used log returns instead of directly working with stock prices
because returns are more useful for statistical and risk analysis.

### 3. Portfolio Returns

I created an equal-weight portfolio where each stock has a 25%
weight.

The portfolio return was calculated using the weighted returns
of all four stocks.

### 4. Statistical Analysis

I calculated different statistics such as:

- Mean
- Variance
- Standard deviation
- Skewness
- Kurtosis

These helped me understand the distribution and volatility of
the returns.

### 5. Distribution Analysis

I compared the returns with:

- Normal distribution
- Student's t-distribution

The Student's t-distribution was also useful because financial
returns can have heavier tails than a normal distribution.

### 6. Value at Risk (VaR)

VaR is the main part of this project.

I calculated 1-day 95% VaR using:

- Parametric VaR using Normal distribution
- Parametric VaR using Student's t-distribution
- Historical VaR

The 95% VaR basically tells us the loss level that is expected
to be exceeded only about 5% of the time under the assumptions
of the selected method.

### 7. Expected Shortfall

I also calculated Expected Shortfall (ES).

While VaR gives a loss threshold, Expected Shortfall looks at
the average loss beyond that threshold.

### 8. Confidence Intervals

I calculated confidence intervals for the mean return and
volatility to get an idea about the uncertainty in the estimates.

### 9. Hypothesis Testing

I performed hypothesis testing to check whether the average
return is significantly different from zero.

### 10. Correlation Analysis

I checked the correlation between the four stocks.

This helped me understand how the stocks move in relation to
each other and how diversification can affect portfolio risk.

### 11. Maximum Drawdown

I calculated maximum drawdown to understand the largest decline
from a previous peak in the portfolio value.

### 12. VaR Backtesting

I also checked the VaR model using historical returns and counted
how many times the actual portfolio loss crossed the estimated
VaR level.

This helped me see how well the VaR estimate worked on the
historical data.

### 13. Rolling VaR

Finally, I calculated rolling VaR to see how the estimated risk
changes over time instead of using only one VaR value for the
whole period.

## Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- yFinance
- pandas-datareader

## Project Charts

## Project Charts

### AAPL Daily Log-Return Distribution

![AAPL Daily Log-Return Distribution](images/AAPL_Daily_Log-Return_Distribution.png)

### Asset Return Correlations

![Asset Return Correlations](images/Asset_Return_Correlations.png)

### Portfolio Cumulative Returns & Drawdown

![Portfolio Cumulative Returns & Drawdown](images/Portfolio_Cumulative_Returns_&_Drawdown.png)

### Rolling 60-Days Historical VaR (95%)

![Rolling 60-Days Historical VaR (95%)](images/Rolling_60_Days_Historical_VaR_95.png)

## What I Learned

Through this project, I learned how statistical concepts can be
applied to real financial data.

Some of the main things I practiced were:

- Working with real stock market data
- Calculating log returns
- Understanding volatility
- Working with probability distributions
- Calculating VaR and Expected Shortfall
- Using confidence intervals
- Performing hypothesis testing
- Understanding correlation and diversification
- Measuring maximum drawdown
- Backtesting a risk model

## Conclusion

This project helped me understand that measuring portfolio risk
is not only about looking at stock prices. Returns, volatility,
correlation and the distribution of returns are also important.

I also learned that different VaR methods can give different
results, so it is useful to compare multiple approaches instead
of depending on only one method.

## Author

**Shivang chaudhary**

B.Tech CSE — Quantum University

<h1 align="center">Shayan Ponnanna Malchira</h1>

<p align="center">
  <b>B.Tech Computer Science student specialising in Data Analytics · Bangalore, India</b><br/>
  I build machine learning and quantitative finance projects in Python, test them on data they have not seen,<br/>
  and report what the results really show.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shayan-ponnanna-m"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2" alt="LinkedIn"/></a>
  <a href="mailto:shayanponnanna.m@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-D14836" alt="Email"/></a>
</p>

## Featured projects

### [Market regime detection on NIFTY 50](https://github.com/shayanponnannamalchira/regime-detection-nifty_pattern_recognition)

Finds calm, transitional and turbulent periods in 19 years of Indian stock market data, comparing a hidden Markov model, a Gaussian mixture, K-means and an LSTM autoencoder.

- **Testing:** walk-forward evaluation with Indian trading costs, and unit tests that check for look-ahead bias.
- **Result:** the hidden Markov model labelled 77% of COVID-2020 days as turbulent and 0% of calm 2017. No strategy reliably beat buy-and-hold.
- **Lesson:** the best backtest (Sharpe 0.61) turned out to be seed luck. Across five random seeds it averaged 0.45.
- **Follow-up:** sizing positions from regime probabilities cut the maximum drawdown from 38% to 28%, close to plain trailing volatility (30%). Trailing volatility also forecast next-month risk better than the regimes did.

`Python` `scikit-learn` `PyTorch` `hmmlearn` `Streamlit`

**[Live dashboard](https://nifty-regimes.streamlit.app/)**

### [Pairs-trading statistical arbitrage](https://github.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage)

Finds cointegrated stock pairs, backtests a mean-reversion strategy after costs, and shows current signals in an interactive dashboard.

- **Testing:** pairs are chosen on 2019-2022 data and tested from 2023 onwards. Each pair must pass Engle-Granger in both directions and a Johansen test.
- **Result:** 0.4% return on US banks (Sharpe 0.05) and 5.6% on energy stocks (Sharpe 0.35). Every confidence interval includes zero, so I do not claim an edge.
- **Lesson:** an earlier 5.1% bank return depended on the order of the stock list. Testing pairs both ways removed it.

`Python` `pandas` `statsmodels` `scikit-learn` `Streamlit`

**[Live dashboard](https://pairs-stat-arb.streamlit.app/)**

<a href="https://pairs-stat-arb.streamlit.app/"><img src="https://raw.githubusercontent.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage/main/docs/dashboard.png" alt="Pairs-trading dashboard" width="100%"/></a>

### [DocReverse](https://github.com/shayanponnannamalchira/docreverse_project)

Reads company documents and rebuilds how the organisation works as a searchable knowledge graph: who does what, in which system, and where the documents contradict each other.

- **Design:** the core uses only the Python standard library and runs locally, with a web interface and a command line.
- **Evidence:** every finding keeps the sentence it came from, so it can be checked.
- **Accuracy:** on held-out documents labelled by hand, 92% of the relations it finds are correct, and it finds 63% of them.
- **Testing:** 58 tests, run automatically on Linux and Windows.

`Python` `SQLite` `JavaScript` `GitHub Actions`

### [E-commerce analytics in SQL](https://github.com/shayanponnannamalchira/olist-sql-analytics)

Answers business questions about 99,000 orders from the Olist marketplace in Brazil, with one tested SQL query per question.

- **Result:** orders 8+ days late average 1.7 stars, against 4.3 for orders a week or more early. The gap barely changes when comparing late and on-time orders from the same seller.
- **Also:** only 3% of customers ever ordered twice, and the top 5% of sellers make 53% of revenue.
- **Testing:** every query runs on a six-order dataset with hand-worked answers.

`SQL` `DuckDB` `Python` `pytest`

## Toolbox

| Area | Tools |
|---|---|
| Languages | Python, SQL, C, C++ |
| Data and machine learning | pandas, NumPy, scikit-learn, PyTorch, statsmodels, DuckDB |
| Dashboards and charts | Streamlit, Plotly, Matplotlib |
| Engineering | Git, GitHub Actions, pytest |

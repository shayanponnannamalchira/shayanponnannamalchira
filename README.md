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

`Python` `scikit-learn` `PyTorch` `hmmlearn` `Streamlit`

### [Pairs-trading statistical arbitrage](https://github.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage)

Finds cointegrated stock pairs, backtests a mean-reversion strategy after costs, and shows current signals in an interactive dashboard.

- **Testing:** pairs are chosen on 2019-2022 data and tested from 2023 onwards.
- **Result:** 5.1% return on US banks with a Sharpe ratio of 0.28. The confidence interval includes zero, so I do not claim an edge.
- **Lesson:** running on real data exposed two bugs that the first unit tests missed. Both now have regression tests.

`Python` `pandas` `statsmodels` `scikit-learn` `Streamlit`

<a href="https://github.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage"><img src="https://raw.githubusercontent.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage/main/docs/dashboard.png" alt="Pairs-trading dashboard" width="100%"/></a>

### [DocReverse](https://github.com/shayanponnannamalchira/docreverse_project)

Reads company documents and rebuilds how the organisation works as a searchable knowledge graph: who does what, in which system, and where the documents contradict each other.

- **Design:** the core uses only the Python standard library and runs locally, with a web interface and a command line.
- **Evidence:** every finding keeps the sentence it came from, so it can be checked.
- **Testing:** 54 tests, run automatically on Linux and Windows.

`Python` `SQLite` `JavaScript` `GitHub Actions`

## Smaller projects

| Project | What it does |
|---|---|
| [Financial data pipeline](https://github.com/shayanponnannamalchira/Python_Data_Viz) | Charts five years of US bank stock prices and uploads the result to AWS S3. |
| [Bank transaction classifier](https://github.com/shayanponnannamalchira/Bank_Transaction_Classifier) | Sorts noisy transaction text into budget categories with TF-IDF and logistic regression. |
| [Fake news detector](https://github.com/shayanponnannamalchira/Fake-News-Detector) | Guided project: classifies news articles as real or fake. |
| [NVDA price modelling](https://github.com/shayanponnannamalchira/Stock-Price-Prediction) | Learning exercise: compares three support vector regression kernels and shows why they fail here. |

## Toolbox

| Area | Tools |
|---|---|
| Languages | Python, C, C++ |
| Data and machine learning | pandas, NumPy, scikit-learn, PyTorch, statsmodels |
| Dashboards and charts | Streamlit, Plotly, Matplotlib |
| Engineering | Git, GitHub Actions, pytest, AWS (EC2, S3) |

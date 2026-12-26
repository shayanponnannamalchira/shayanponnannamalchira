<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Shayan Ponnanna Malchira: data analytics, machine learning and Python. The banner line is the NIFTY 50 index from 2012 to 2026, coloured by calm, transitional and turbulent periods.">
</p>

<p align="center">
  <b>B.Tech Computer Science student (2028), specialising in Data Analytics · Bangalore, India</b><br>
  I turn messy data into answers people can check, and put them online as working apps.<br>
  <b>Open to internships in data analytics, data science and Python development.</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shayan-ponnanna-m"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:shayanponnanna.m@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-0F766E?style=for-the-badge" alt="Email"></a>
</p>

## Short on time? Start here

| Project | What it shows | Try it |
|---|---|---|
| [**Olist SQL analytics**](https://github.com/shayanponnannamalchira/olist-sql-analytics) | Found why late orders get bad reviews, across 99,000 orders | [Live dashboard](https://olist-sql-analyticss.streamlit.app/) |
| [**DocReverse**](https://github.com/shayanponnannamalchira/docreverse_project) | Turns company documents into a searchable knowledge graph | [Live demo](https://docreverseproject.streamlit.app/) |
| [**NIFTY 50 regimes**](https://github.com/shayanponnannamalchira/regime-detection-nifty_pattern_recognition) | Tested four machine learning models on 19 years of market data | [Live dashboard](https://nifty-regimes.streamlit.app/) |
| [**Pairs trading**](https://github.com/shayanponnannamalchira/pairs_trading_statistical_arbitrage) | Tested a well-known trading strategy over 24 years of US stocks | [Live dashboard](https://pairs-stat-arb.streamlit.app/) |
| [**MuscleHead**](https://github.com/shayanponnannamalchira/MuscleHead) | An offline Android gym log, built and released | [Download APK](https://github.com/shayanponnannamalchira/MuscleHead/releases/latest) |

<sub>The live apps sleep when unused. If one is asleep, press the wake button and give it a moment.</sub>

## Featured projects

### Olist: why do customers leave bad reviews?

**Many late orders were surveyed before the parcel had even arrived.** Those orders are 5% of deliveries but 29% of all 1 and 2 star reviews.

- **Recommendation:** hold the survey until delivery is confirmed, and A/B test the change. The test plan is included.
- **Evidence:** orders surveyed early score 1.2 stars lower than equally late orders surveyed after arrival (95% CI 1.0 to 1.4).
- **Quality:** 20 SQL queries, each tested on small data with answers worked out by hand.

`SQL` `DuckDB` `Python` `Streamlit` `pytest`

<a href="https://olist-sql-analyticss.streamlit.app/"><img src="https://raw.githubusercontent.com/shayanponnannamalchira/olist-sql-analytics/main/results/figures/survey_timing.png" width="100%" alt="Chart of review scores for late orders, split by whether the survey was sent before or after delivery"></a>

### DocReverse: how does this company actually work?

**Reads policies, spreadsheets and emails, then maps who does what, in which system, and where the documents contradict each other.**

- **Accuracy:** 94% precision and 76% recall on eight held-out synthetic documents, up from 73% and 15% in the first version.
- **Engineering:** the core uses only the Python standard library, including its own Word, Excel and PowerPoint parsers.
- **Quality:** 118 tests, run automatically on Linux and Windows. Every finding quotes the sentence it came from.

`Python` `SQLite` `NLP` `Knowledge graphs` `GitHub Actions`

<a href="https://docreverseproject.streamlit.app/"><img src="https://raw.githubusercontent.com/shayanponnannamalchira/docreverse_project/main/docs/images/overview.png" width="100%" alt="DocReverse overview page listing document conflicts with the evidence for each"></a>

### NIFTY 50: can machine learning spot turbulent markets?

**Yes, but it does not beat buy-and-hold.** The hidden Markov model labelled 77% of COVID crash days as turbulent and 0% of calm 2017. That is the line in the banner above.

- **What did help:** adding India VIX cut volatility forecast loss by 15% against a standard model (p = 0.003).
- **Checked twice:** the best backtest, a Sharpe ratio of 0.61, averaged only 0.45 over five random seeds, so I report it as luck.
- **Repeated:** the volatility test was also run on five other countries, with the design committed first.

`Python` `PyTorch` `scikit-learn` `hmmlearn` `Streamlit`

### Pairs trading: does the classic strategy still work?

**Not reliably, after costs.** Over 1,086 trades from 2015 to 2026 it earned a Sharpe ratio of 0.13, and random pairs did at least as well 17% of the time.

- **Fair test:** I improved the strategy, committed the pass mark, then ran it once on unseen data. It failed, and I published that.
- **Engineering:** a walk-forward engine covering 20,926 pair tests, with tests that catch any use of future prices.

`Python` `pandas` `statsmodels` `scikit-learn` `Plotly`

### MuscleHead: a gym log that stays on your phone

**An Android app with no account and no cloud.** It detects personal records, plans workouts and keeps a photo and video calendar, with single-file backup and restore.

`TypeScript` `React Native` `Expo`

## Toolbox

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, TypeScript, C, C++ |
| **Data and machine learning** | pandas, NumPy, scikit-learn, PyTorch, statsmodels, DuckDB |
| **Dashboards and charts** | Streamlit, Plotly, Matplotlib |
| **Engineering** | Git, GitHub Actions, pytest |

## Let's talk

Hiring, or curious about a project? [Email me](mailto:shayanponnanna.m@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/shayan-ponnanna-m).

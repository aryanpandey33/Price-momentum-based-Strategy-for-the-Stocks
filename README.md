# Price Momentum-Based Strategy for Stocks

A course project focused on applying **Python and quantitative finance concepts** to develop and backtest a price momentum-based stock selection strategy. The project explores how historical price performance can be used to rank stocks and construct a long-only portfolio.

## Project Overview

The strategy uses **50 stocks selected from the NIFTY-200 universe** and historical adjusted-close price data. Stocks are ranked using **12-month returns with a 1-month skip period**, after which the selected stocks are used to construct and backtest a momentum portfolio.

The backtest achieved approximately **23% annualized CAGR** over the evaluated period.

## Key Work

* Collected and processed historical stock price data for the selected NIFTY-200 stocks.
* Calculated **12-month momentum returns with a 1-month skip period**.
* Ranked stocks based on their momentum scores and selected the stronger-performing stocks.
* Built a **long-only portfolio** with periodic rebalancing.
* Backtested the strategy and analyzed **portfolio returns, CAGR, and risk-adjusted performance**.
* Used Python to automate the data processing, strategy implementation, and performance analysis.

## Technologies & Skills

**Programming:** Python
**Libraries:** Pandas, NumPy, Matplotlib
**Data & Finance:** Yahoo Finance, Historical Market Data, Quantitative Finance, Momentum Investing
**Concepts:** Data Analysis, Data Preprocessing, Stock Ranking, Portfolio Construction, Backtesting, Risk-Adjusted Returns

## Strategy Workflow

NIFTY-200 Universe
       ↓
Historical Stock Data
       ↓
Data Preprocessing
       ↓
12M Momentum + 1M Skip
       ↓
Stock Ranking
       ↓
Portfolio Construction
       ↓
Backtesting
       ↓
Performance Analysis

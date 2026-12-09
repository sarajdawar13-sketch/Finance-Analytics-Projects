# Stock Analysis and Portfolio Simulation

A Python project that analyses the stock prices of 10 large US companies, visualises price trends, builds a portfolio, and uses **Monte Carlo simulation (10,000 runs)** to find the portfolio weights with the best risk-adjusted return (Sharpe ratio).

> **Credits:** This project was completed with the help of the **Practical Skills Module (PSM) of the CFA Level 1 programme**. I used **Claude (Anthropic)** as an assistant to help find and fix bugs in my code. The analysis, code structure and understanding are my own learning work.

---

## Key results

After running **10,000 Monte Carlo simulations** with randomly generated portfolio weights, the best portfolio (highest Sharpe ratio) had:

| Metric | Result |
|---|---|
| Sharpe ratio | **0.82** |
| Expected annual return | **17.81%** |
| Expected annual volatility (standard deviation) | **17.99%** |
| Initial investment | $1,000,000 |
| Final portfolio value | **$3,743,438.75** |
| Return on investment | **274.34%** |

Risk-free rate used: 3%. Returns and volatility are annualised using 252 trading days.

### Simulated portfolios
Each dot is one random portfolio. Colour shows the Sharpe ratio, and the large red circle marks the optimal portfolio.

![Monte Carlo simulation](images/monte_carlo_simulation.png)

### Scaled stock prices
All 10 stocks scaled to start at 1, so their growth can be compared fairly.

![Scaled stock prices](images/stock_prices_scaled.png)

### JPMorgan candlestick chart with moving averages
![JPM candlestick chart](images/jpm_candlestick.png)

### JPMorgan price chart
![JPM prices](images/jpm_prices.png)

---

## Stocks analysed
AMZN, CAT, DE, EXC, GOOGL, JNJ, JPM, META, PFE, PG: a mix of technology, industrials, financials, healthcare, consumer staples and utilities. The data covers daily prices from 2014 to late 2022.

## What this project covers

### 1. Data loading and preparation
- Loaded historical stock price data (Date, Open, High, Low, Close, Adj Close, Volume) from CSV files using **pandas**
- Cleaned the data and handled missing values
- Set the date as the index for time-series analysis

### 2. Return analysis
- Calculated **daily percentage returns** with `pct_change()`
- Classified each day into a market trend with a custom function, with categories such as **Bull Run**, **Bear Sell Off** and **Large Negative Change**
- Summarised the trend counts and plotted them as a **pie chart**

### 3. Data visualisation
- Interactive **line charts** of stock prices with Plotly (a reusable plotting function)
- Separate charts for **trading volume** and **daily returns**
- **Candlestick chart** of JPMorgan with **30-day and 100-day simple moving averages (SMA)** using cufflinks
- Static charts with matplotlib and seaborn

### 4. Portfolio construction
- **Price scaling** so stocks of different prices can be compared fairly
- **Asset allocation** function that splits an initial investment across stocks using portfolio weights
- Calculated daily portfolio value and daily portfolio return

### 5. Monte Carlo simulation
- Generated **10,000 random portfolio weight combinations** (weights always sum to 1)
- Built a **simulation engine** that, for every set of weights, calculates:
  - Expected annual portfolio return
  - Expected annual volatility (standard deviation)
  - **Sharpe ratio**
  - Return on investment (%)
  - Final portfolio value in dollars
- Stored the results of every run in a table
- Plotted all simulated portfolios (volatility vs return, coloured by Sharpe ratio) and highlighted the **optimal maximum Sharpe ratio portfolio**

---

## Key concepts used

| Concept | How it is used |
|---|---|
| Daily returns | Percentage change in price from one day to the next |
| Annualisation | Daily statistics multiplied by 252 trading days |
| Covariance matrix | Measures how the stocks move together |
| Portfolio volatility | `sqrt(wᵀ · Σ · w)` |
| Sharpe ratio | `(Portfolio return - Risk-free rate) / Volatility` |
| Monte Carlo simulation | Repeated random sampling of portfolio weights |
| Moving averages | 30-day and 100-day SMA to show price trends |

## Tools and libraries
- **Python**
- **pandas**, **NumPy** for data and calculations
- **matplotlib**, **seaborn**, **Plotly**, **cufflinks** for visualisation
- **Jupyter Notebook** in VS Code

---

## Repository structure
```
01-Stock-Analysis-and-Portfolio-Simulation/
├── Stock_Analysis_and_Portfolio_Simulation.ipynb
├── data/              # CSV files used in the project
├── images/            # chart screenshots used in this README
├── requirements.txt
└── README.md
```

## How to run
1. Clone the repository and open this project folder.
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook in VS Code or Jupyter and click **Run All**.

**Note on cufflinks:** cufflinks is an older library. It works with `plotly<6` (included in `requirements.txt`) and needs a small colour patch with newer NumPy versions. The patch is in the notebook, so run its cell before the candlestick cell.

## Limitations
- The best portfolio was chosen using the **same historical data** it was tested on, so its results are not a prediction of future performance.
- Past performance does not guarantee future results.
- The simulation assumes historical returns and volatility continue.
- Transaction costs and taxes are not included.
- Random weights mean results differ slightly each time the simulation is run.

## Disclaimer
This project is for **educational purposes only** and is not financial advice.

## About me
I'm Saraj, learning finance and data analytics by building projects.

- LinkedIn: [Saraj Dawar](https://www.linkedin.com/in/saraj-dawar-161517275/)
- Email: [sarajdawar13@gmail.com](mailto:sarajdawar13@gmail.com)

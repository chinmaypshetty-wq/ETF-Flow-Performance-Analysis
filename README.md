# Quantitative Analysis of U.S. ETF Market Flows

## Project Overview
This project applies the IRESS Fund Trend Indicator (FTI) framework to the U.S. Exchange-Traded Fund (ETF) market. Using historical data, the analysis evaluates how ETF flows react to past returns, market volatility, and seasonality. The project aims to predict short-term inflows and optimize liquidity planning through econometric modeling and behavioral analysis.

* **Domain:** Quantitative Finance / Asset Management
* **Techniques:** OLS Regression, Logistic Classification, K-Means Clustering, Time-Series Analysis
* **Libraries:** Statsmodels, Scikit-Learn, Pandas, Matplotlib

## Key Analytical Findings

### 1. Flow-Performance Sensitivity
Using OLS regression with robust standard errors, the analysis quantified the relationship between past returns (`lag_ret`) and net fund flows.
* **Finding:** Commodity and Real Estate ETFs demonstrated high positive Beta (momentum investing behavior), while Equity and Bond ETFs showed smaller or negative Beta, indicating strategic rebalancing by institutional investors.

### 2. Seasonality Effects
A comparative analysis was conducted between baseline models and models incorporating month-dummy variables.
* **Impact:** Introducing seasonality controls increased the explanatory power ($R^2$) of the flow models by an average of **5-9 percentage points**. This confirms that calendar effects are statistically significant drivers of capital allocation.

### 3. Market Sensitivity (Beta) Evolution
Rolling-window regression analysis was performed to track the average ETF Beta relative to the S&P 500 over two decades.
* **Trend:** The average ETF market beta dropped from **1.3 (2000s)** to **0.7 (2020s)**. This structural shift reflects the market's diversification towards defensive and thematic ETFs that hold lower correlation with the broad S&P 500 index.

## Methodology

### Data Preprocessing
* **Winsorization:** Outliers were capped between the 1st and 99th percentiles to prevent skewing.
* **Feature Engineering:** Calculated Net Flow (`AUM - Lagged_Value * (1+Ret)`), Log-Volatity, and 3-Year Rolling Betas.
* **Filtering:** Removed tickers with insufficient historical data (<30 observations) to ensure statistical validity.

### Modeling Approach
1.  **OLS Regression:** Estimated flow sensitivity using stepwise variable selection (Lagged Returns, Volatility, AUM).
2.  **Logistic Regression:** Developed a binary classifier to predict positive vs. negative flow months.
3.  **K-Means Clustering:** Segmented ETFs into 4 distinct clusters based on Flow Sensitivity ($\beta$) and Average AUM/Volume. The "Elbow Method" was used to determine the optimal $k$.

## Visualizations
The analysis includes the following generated plots:
* **Violin Plots:** Distribution of flow sensitivity across different fund types (Equity, Bond, Sector).
* **Area Charts:** 3-Year rolling average of Market Beta showing the decline in systemic risk sensitivity.
* **Scatter Plots:** Cluster visualization mapping Flow Beta against AUM size.
* **Bar Charts:** Comparative $R^2$ improvement after seasonality adjustments.

## Dependencies
To run this analysis, install the required packages:
```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn scipy

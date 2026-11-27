# Out-of-Sample Risk in U.S. Industry Portfolios

*Yixuan Jia · November 2026*

## Executive summary

This study tests whether Ledoit–Wolf covariance shrinkage improves the realized risk of a long-only minimum-variance portfolio across 12 U.S. industries. In the July 2000–December 2025 baseline, sample covariance optimization reduced annualized volatility from 18.51% for equal weighting to 15.03%. Ledoit–Wolf lowered it further to 14.99% and reduced average monthly turnover from 10.17% to 9.74%, while maximum drawdown increased from 38.39% to 38.69%. Over a common 2001–2025 evaluation period, shrinkage lowered annualized volatility by 0.6–3.2 basis points across three estimation windows. Most of the observed risk reduction came from moving from equal weighting to minimum-variance allocation.

## Data

The analysis uses 6,539 daily observations of value-weighted returns for 12 U.S. industry research portfolios from January 2000 through December 2025. Returns were converted from percentages to decimals, with source missing-value codes treated as missing. The baseline evaluation begins on July 3, 2000, after the first 126 observations are available for estimation. The source is the [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/Ken.French/data_library.html), under **12 Industry Portfolios [Daily]**.

## Method

At the start of each holding month, the optimization uses only daily returns through the preceding month’s final trading day. The baseline estimates the covariance matrix using the preceding 126 trading days. Equal weighting assigns one-twelfth to each industry. Both optimized portfolios solve the same problem:

$$
\min_{w}\ w^\top\widehat{\Sigma}w
\qquad\text{subject to}\qquad
\mathbf{1}^\top w=1,\quad 0\leq w_i\leq 0.30.
$$

The sample covariance portfolio uses the historical covariance directly. The Ledoit–Wolf portfolio shrinks the empirical covariance toward a scaled identity matrix. Both use SciPy’s SLSQP solver. Holdings drift with industry returns within the month and reset to target weights at the next rebalance.

Annualized volatility is the daily standard deviation multiplied by the square root of 252. Maximum drawdown measures the largest peak-to-trough decline in cumulative portfolio value. One-way monthly turnover is half the sum of absolute differences between the new target weights and the previous month’s drifted weights. The initial allocation is excluded from average turnover.

## Baseline results

| Portfolio | Annualized volatility | Maximum drawdown | Average monthly turnover |
| --- | ---: | ---: | ---: |
| Equal weight | 18.51% | 54.31% | 1.24% |
| Minimum variance, sample covariance | 15.03% | 38.39% | 10.17% |
| Minimum variance, Ledoit–Wolf | 14.99% | 38.69% | 9.74% |

Sample covariance optimization lowered volatility by 3.48 percentage points and maximum drawdown by 15.92 percentage points relative to equal weighting, with 8.93 percentage points more average monthly turnover. Relative to sample covariance, shrinkage lowered volatility by approximately 4 basis points and turnover by 0.43 percentage points. Drawdown was 0.30 percentage points higher.

The notebook’s 63-trading-day rolling volatility chart shows lower peaks for both optimized portfolios around 2008 and 2020. The two optimized series track each other closely across much of the sample. The 63-day window in this chart measures realized volatility. The baseline portfolio weights still use a 126-day covariance estimation window.

## Sensitivity to the estimation window

All three estimates use the same holding period, January 2, 2001 through December 31, 2025, so the comparisons use the same realized market conditions.

| Estimation window | Sample covariance volatility | Ledoit–Wolf volatility | Change with shrinkage |
| ---: | ---: | ---: | ---: |
| 63 trading days | 15.09% | 15.05% | −3.2 bps |
| 126 trading days | 15.08% | 15.05% | −3.0 bps |
| 252 trading days | 15.09% | 15.08% | −0.6 bps |

Changes are calculated before rounding the displayed volatility figures. The narrower evaluation period also explains why the 126-day result differs from the baseline comparison. The volatility reduction was consistent in direction across all three windows and smallest with the 252-day estimate.

## Interpretation and limitations

For these 12 industry portfolios, the choice to optimize weights mattered more for realized volatility than the choice between the two covariance estimators. Shrinkage produced a small additional reduction in volatility and lower turnover in the baseline, alongside a slightly larger maximum drawdown. The observed differences are descriptive. The study does not estimate confidence intervals around the volatility differences.

Results are gross of transaction costs and assume rebalancing at the boundary between monthly holding periods. The industry series are academic research portfolios, so the results describe a historical allocation experiment using those return series. A live implementation would depend on the available instruments, execution timing, and trading costs.

## Reproduce the analysis

Open [us_industry_portfolio_optimization.ipynb](us_industry_portfolio_optimization.ipynb) for the code, full result tables, and rolling volatility chart. Download the CSV ZIP for **12 Industry Portfolios [Daily]** from the source above and place it beside the notebook as `12_Industry_Portfolios_daily_CSV.zip`. Install the dependencies and run the notebook in Jupyter.

```bash
python -m pip install numpy pandas scipy scikit-learn matplotlib
```

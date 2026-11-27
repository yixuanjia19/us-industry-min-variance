# U.S. Industry Portfolio Optimization

Does Ledoit–Wolf covariance shrinkage reduce out-of-sample volatility
for a long-only minimum-variance portfolio?

## Method

I used daily value-weighted returns for 12 U.S. industry portfolios.
I compared equal weighting with two minimum-variance portfolios,
one using sample covariance and one using Ledoit–Wolf shrinkage.
The portfolios rebalance monthly, with a 30% cap per industry
for the two optimized portfolios.

## Results

The baseline uses a 126-trading-day estimation window and covers
July 2000 through December 2025. Results are before transaction costs.

| Portfolio | Annualized volatility | Max drawdown | Avg. monthly turnover |
| --- | ---: | ---: | ---: |
| Equal weight | 18.51% | 54.31% | 1.24% |
| Sample covariance | 15.03% | 38.39% | 10.17% |
| Ledoit–Wolf | 14.99% | 38.69% | 9.74% |

Over the common 2001–2025 evaluation period, shrinkage reduced
annualized volatility by 3.2, 3.0, and 0.6 basis points with
63-, 126-, and 252-day estimation windows, respectively.

## Reproduce

1. Download the CSV ZIP for **12 Industry Portfolios [Daily]** from
   the [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/Ken.French/data_library.html).
2. Save it as `12_Industry_Portfolios_daily_CSV.zip` in the same
   folder as the notebook.
3. Install `numpy`, `pandas`, `scipy`, `scikit-learn`, and `matplotlib`.
4. Open `us_industry_portfolio_optimization.ipynb` in Jupyter
   and run all cells.

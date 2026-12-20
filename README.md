# Seasonal Price Forecasting and Inventory Timing

Rolling seasonal backtests and a simulated buy/store/resell strategy with uncertainty.

## Approach
- Handled missing months and optimized a weighted seasonal forecast.
- Forecast prices from historical observations.
- Enumerated buy/sell month pairs under hypothetical budget/storage constraints.

## Recorded results
- Recorded rolling-validation RMSE $0.336; previous-year weight 0.39.
- The simulated optimum used July–December 2026 timing, 257,557 pints and expected profit $148,874.04; one-standard-deviation revenue change $37,031.10.

## Limitations
Transformed course data and hypothetical constraints; expected profit is not realized revenue.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [requirements.txt](requirements.txt)
- [seasonal_forecast.ipynb](seasonal_forecast.ipynb)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Supply strawberry-prices.tsv from DX704 project 2.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-02
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples

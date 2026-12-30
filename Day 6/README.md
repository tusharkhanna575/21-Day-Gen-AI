# Retail sales forecasting that knows its own error

Forecasts US retail sales a year ahead, and measures how far off the forecast is likely to be.

![Forecast error by months ahead and by start date](assets/result.png)

## Results

- SARIMA wins with a 3.11% average error over 29 backtest start dates. The no-training baseline gets 4.36%
- Gradient boosting did worse than repeating last year
- Averaging the models did not help (3.27%)
- The 80% range held 99% of later actuals, so it is too cautious

## What is inside

- Rolling-origin backtest, in place of one lucky split
- Four forecasters behind one interface
- Prediction ranges built from real backtest errors

## Run it

```bash
git clone https://github.com/tusharkhanna575/Predicting-Future-Store-Sales-with-AI.git
cd Predicting-Future-Store-Sales-with-AI
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `retail_sales.csv` | Data |
| `forecast_next_12_months.csv` | The forecast |

## Data

Monthly US retail sales, 1992-2016 (US Census Bureau figures, via the Prophet examples), included.

## Limits

National totals only, with no prices, promotions or economic indicators.

---

Day 6 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

# Deep learning for time series, with a fair fight

Forecasts 24 hours of electricity load, and asks whether an LSTM, a CNN or a Transformer beats a one-layer linear model.

![Error by hours ahead, and one test day](assets/result.png)

## Results

- A dilated CNN wins, 8.4% better than the best simple baseline
- A linear model with 4,056 parameters ties with the Transformer
- The LSTM loses to "same hour yesterday" by 8.3%
- The 10-90% range holds 78% of hours, against a promise of 80%

## What is inside

- Splits by time, scaled on training data only
- Four networks, one training loop, three seeds each
- Test of window normalisation
- Quantile loss for ranges

## Run it

```bash
git clone https://github.com/tusharkhanna575/Next-Gen-Forecasting-Applying-Deep-Learning-to-Time-Series-Data.git
cd Next-Gen-Forecasting-Applying-Deep-Learning-to-Time-Series-Data
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

ETTh1, hourly transformer readings, 2016-2018 (Zhou et al., AAAI 2021).

## Limits

One transformer, one variable, one split. The model knows nothing about weather.

---

Day 13 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

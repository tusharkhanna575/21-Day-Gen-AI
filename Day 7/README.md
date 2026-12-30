# Customer churn, from features to a money decision

Finds telecom customers about to leave, then decides who is worth calling based on profit.

![Calibration, and campaign profit by threshold](assets/result.png)

## Results

- ROC-AUC of 0.856 on a locked test set
- My engineered features barely helped: the largest gain was 0.0037, well inside the noise
- Calling everyone loses about $40,000. The model's list makes about $13,000, under stated cost assumptions
- If the offer works less than about 15% of the time, the right number of calls is zero

## What is inside

- Fixes blank charges that are new customers, not missing data
- Paired cross-validation for every feature claim
- Threshold chosen by profit
- Sensitivity test on the shakiest assumption

## Run it

```bash
git clone https://github.com/tusharkhanna575/Preventing-Customer-Churn-with-Feature-Transformation.git
cd Preventing-Customer-Churn-with-Feature-Transformation
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Data |

## Data

IBM Telco customer churn sample, 7,043 customers (included).

## Limits

The campaign costs are my assumptions. The model ranks risk of leaving, not chance of being persuaded.

---

Day 7 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

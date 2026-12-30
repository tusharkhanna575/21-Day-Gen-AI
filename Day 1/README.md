# Titanic: who survived, with evidence

"Women and children first" is the famous answer. This analysis tests it, finds who it did not apply to, and marks the patterns that rest on too few people to trust.

![Survival rate by class for women, children and men, with 95% intervals](assets/result.png)

## Results

- The rule depended on your ticket: 98% of first-class women survived, but only 50% in third class
- Just 2 of the 26 children in families of five or more survived, against 90% in families of 2-4
- In 97% of ticket groups of women and children, everyone shared one fate. Luck alone would give about 72%
- Three plain rules classify 82.4% of passengers correctly, with no machine learning (scored on the same passengers used to find them)

## What is inside

- Checks *why* values are missing before touching them
- 95% Wilson intervals on every rate
- Permutation test with 5,000 shuffles

## Run it

```bash
git clone https://github.com/tusharkhanna575/Data-Storytelling-Analysing-Survival-on-the-Titanic.git
cd Data-Storytelling-Analysing-Survival-on-the-Titanic
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `Titanic-Dataset.csv` | Data |

## Data

Titanic training file, 891 passengers (included).

## Limits

891 of about 1,300 passengers, with nothing on where people were when the ship struck.

---

Day 1 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

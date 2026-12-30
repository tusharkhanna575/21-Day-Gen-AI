# Netflix's catalogue, and the traps inside it

How Netflix built its library, from 7,787 titles, and which popular conclusions are only artefacts of how the data was collected.

![Audience mix by lead country](assets/result.png)

## Results

- The data lists titles *still available* in January 2021, so early years look emptier than they were
- Movies over five years old became the largest group of additions by 2019 (35%)
- 80% of Spanish-led titles are for adults, against 25% of Indian-led ones
- Only 16% of titles with a known country involve more than one

## What is inside

- Finds hidden spaces in dates and titles "added" before release
- Country partnerships measured relative to size
- Distinctive words per genre with log-odds, in place of a word cloud

## Run it

```bash
git clone https://github.com/tusharkhanna575/Cracking_the_Code_An_Inside_Look_at_Netflix-s_Content_Strategy.git
cd Cracking_the_Code_An_Inside_Look_at_Netflix-s_Content_Strategy
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `netflix_titles.csv` | Data |

## Data

Netflix titles snapshot, January 2021 (included).

## Limits

Shows what was offered, not what people watched. One snapshot cannot show removed titles.

---

Day 2 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).

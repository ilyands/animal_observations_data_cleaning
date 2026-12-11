# Animal Observations: Data Cleaning and Analysis

Diagnosing and cleaning a deliberately messy dataset of animal observations from Central and Eastern Europe, then analyzing it with Pandas and NumPy.

**Dataset:** [Animal Data – Dirty Data to Clean (Kaggle)](https://www.kaggle.com/datasets/joannanplkrk/dirty-data-to-clean-whats-wrong-with-this-dataset), file `animal_data_dirty1.csv` (the *dirty* version, semicolon-separated).

## What's inside

1. **Diagnosis:** shape, data types, missing values, duplicates, inconsistent categories, mixed date formats and implausible values.
2. **Cleaning:** every decision is justified and checked with `assert` statements at the end.
3. **NumPy:** a new `Size_category` variable with `np.where()` and per-species statistics with `np.nanmean()` / `np.nanstd()`.
4. **Analysis with `groupby()`:** observations, weight and length by species, country and gender, with charts.
5. **Findings, limitations and decisions to keep in mind.**

## Results at a glance

| | Raw | Clean |
|---|---|---|
| Rows | 1,011 | 833 |
| Animal type spellings | 12 | 4 |
| Country values | 14 | 6 |
| Dates | text, 3 mixed formats | `datetime` (2024-03-01 to 2024-06-30) |

Notable fixes beyond the obvious ones:
- **Dates:** one person writes `MM.DD.YYYY` while the rest write `DD.MM.YYYY`, and some values are text (`5 May 2024`). Reading everything as day-first would stretch the dates out to November; the format is chosen per person.
- **Impossible values:** negative weights and lengths, coordinates outside Europe and two clear outliers (a 171 kg lynx and a 151 cm hedgehog) were turned into missing values and imputed with the species median.
- **Mislabeled countries:** `Australia` and `CC` are identified as Austria and the Czech Republic from their coordinates.
- **Missing species:** 8 rows without species are identified as red squirrels from their weight and length (validated on the labeled rows).

Main findings: sampling is concentrated in red squirrels and hedgehogs (about 84 % of records), country averages of weight mostly reflect which species were recorded, and the number of observations drops sharply from March to June.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook animal_data_cleaning.ipynb
```

Or open the notebook in VS Code and select a Python kernel. The raw file must stay in `data/animal_data_dirty1.csv`.

> The notebook is already executed, so GitHub shows all outputs and charts without running anything.

**Tools:** Python, pandas, NumPy, matplotlib, seaborn.

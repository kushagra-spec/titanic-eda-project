# Project 01 — Titanic EDA: written summary

**Dataset:** `sns.load_dataset("titanic")` — 891 passengers. Survival rate is the mean of `survived`; overall rate 38.4%.

## Three findings

1. **Sex:** Women survived at **74.2%** compared with **18.9%** of men — about four times the rate.
2. **Ticket class:** Survival was **63.0%** in first class, **47.3%** in second, and **24.2%** in third. Within each sex the same gradient appears (first-class women 96.8% vs third-class women 50.0%; first-class men 36.9% vs third-class men 13.5%).
3. **Age:** Children aged 12 and under survived at **58.0%**, versus **36.0%** of adults aged 18–40 and **22.7%** of passengers aged 60 and over. The pattern is not a straight-line decline.

## Cleaning decisions

- Filled 177 missing `age` values with the median age within the same ticket class and sex.
- Dropped `deck` (688 of 891 values missing — 77.2%).
- Filled the two missing `embarked`/`embark_town` values with the mode (`S`, Southampton).
- Counted 107 exact duplicate rows in the raw data and **kept** them: there is no passenger ID, and identical recorded fields can describe different passengers; dropping them would inflate the survival rate.

These are associations in an observational dataset, not evidence of cause. Age-band rates are estimates because age was imputed.

## Files

- `titanic_eda.ipynb` — executed notebook with headings, notes, tables, and chart (runs top to bottom with no errors).
- `titanic_eda.html` — exported HTML copy for easy viewing/sharing.

To submit: upload these files to Google Drive or GitHub, enable "anyone with the link can view," and paste the link on the My Tasks page of the dashboard.

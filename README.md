# Titanic EDA — InternCircle Project 01

Exploratory data analysis on the Titanic dataset (`sns.load_dataset("titanic")`, 891 passengers) using Pandas.

## Files

- [titanic_eda.ipynb](titanic_eda.ipynb) — executed notebook with questions, cleaning rationale, grouped comparisons, and chart.
- [titanic_eda.html](titanic_eda.html) — exported HTML report (opens directly in a browser).
- [Live demo](https://raw.githack.com/kushagra-spec/titanic-eda-project/main/titanic_eda.html) — rendered HTML preview, no download needed.
- [summary.md](summary.md) — short written summary of the three findings.
- [suggestion_note.md](suggestion_note.md) — ready-to-paste submission text and improvement suggestions.

## Three findings

1. Women survived at **74.2%** vs **18.9%** of men.
2. Survival by ticket class: **63.0%** (1st), **47.3%** (2nd), **24.2%** (3rd).
3. Children ≤12 survived at **58.0%**, adults 18–40 at **36.0%**, and passengers 60+ at **22.7%**.

Cleaning: age filled with class/sex medians, `deck` dropped (77% missing), embarkation filled with the mode, and 107 exact-match rows retained with an explanation (no passenger ID; they can be different people).

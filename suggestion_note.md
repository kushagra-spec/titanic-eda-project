# Suggestion note

## Ready-to-paste submission text

> I loaded the Titanic dataset with seaborn and answered three questions: whether women survived more than men, whether ticket class mattered, and whether age was related to survival. I filled missing ages with the median age within each ticket class and sex, dropped the mostly-empty `deck` column, filled the two missing embarkation values with the mode, and kept the 107 exact-match rows because there is no passenger ID and they can be different people. The analysis shows women survived at 74.2% vs 18.9% for men, survival fell from 63.0% in first class to 24.2% in third, and children aged 12 and under survived at 58.0% vs 22.7% of passengers aged 60 and over. The notebook runs top to bottom without errors and is linked here.

## What is already strong

- Three questions are stated before the analysis and answered with exact numbers at the end.
- Every cleaning decision has a written reason, including the non-obvious choice to keep duplicates.
- Grouping covers three factors (sex, class, age band) plus a sex-by-class cross-tab.
- The notebook has headings, notes, and a chart, and it was restarted and run in full.

## Suggestions to strengthen it further

1. **Add counts next to rates.** The tables already include passenger counts; keep them in the written answers too, so a rate based on 22 seniors is not read the same way as one based on 602 adults.
2. **Show a robustness check on duplicates.** Add one line comparing survival rates with and without the 107 exact-match rows to prove the decision to keep them does not change the conclusion.
3. **Add one more factor if you have time.** Family size (`sibsp + parch + 1`) or embarkation port makes a useful fourth comparison and shows you can extend the method.
4. **Word the age finding carefully.** Because age was imputed from class/sex medians, describe the age-band numbers as estimates and avoid implying a straight-line relationship.
5. **Keep the causation caveat.** The final sentence about association vs cause is important; leave it in the summary.

## Demo

Rendered HTML report: https://raw.githack.com/kushagra-spec/titanic-eda-project/main/titanic_eda.html

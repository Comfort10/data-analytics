# Learning Log: Week 1

## Day 1
- Set up the GitHub repo `roadmap-2026` with this log.
- Chose the HHS Health Insurance dataset from Kaggle (`states.csv`).
- Practised loading a CSV (`read_csv`) and counting missing values (`isnull().sum()`).
- **Confused by:** when to use `groupby()`, `query()` and `eval()`.
- **Cleared up:** `groupby` = SQL GROUP BY (summarise by category), `query` = WHERE (filter rows), `eval` = calculate from columns.
- **Next:** inspect missing values.

## Day 2
- Loaded `states.csv`: 52 rows, 3 columns with gaps (Medicaid Enrollment 2013, Medicaid Enrollment Change 2013–2016, State Medicaid Expansion).
- Calculated missing values as percentages (max 3.8%).
- **Confused by:** the three types of missingness (MCAR, MAR, MNAR).
- **Learned:** ask "can other columns explain why this is missing?" to tell MAR from MNAR.
- **Next:** look at which rows have the gaps.

## Day 3
- Printed the rows with gaps: Connecticut, Maine and the United States.
- Excluded the United States row: it is a national total, not a state, and the missing expansion value is not applicable to it.
- Noticed the "Change" column is calculated from the 2013 column, so one gap causes the other.
- Could not rule out MAR or MNAR from the data alone. The next step is the dataset documentation.
- **Decision:** flag the missing values instead of filling them.
- **Learned:** structural missingness (data that cannot exist) is a separate case from MCAR, MAR and MNAR.
- **Next:** create the flag column, convert text columns such as `9.1%` and `$357` to numbers, and run a first real `groupby`.

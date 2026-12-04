# Week 7: Remote Work Intelligence, Employee Productivity and Workplace Experience Analysis (2020–2021)

**Programme:** AnalystLab Africa, Experience Lab Internship Programme
**Track:** A, Data Analytics
**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook

---

## 1. Project purpose
This project analyses two remote-working survey samples (2020: 1,507 respondents; 2021: 1,512 respondents) to understand remote-working participation and preferences, self-reported productivity, employee experience, barriers to remote working, time allocation, and employer policies and hybrid working. The aim is to turn survey responses into evidence that HR professionals and workplace decision-makers can use.

## 2. Files in this submission
| File | Description |
|---|---|
| `Remote_Work_Intelligence.ipynb` | Main analysis notebook (sections 4 to 12, described below) |
| `validation_and_insights.py` | Standalone script that independently recalculates the headline figures used in the findings |
| `Executive_Summary.docx` | Executive summary with 5 findings, 3 recommendations and limitations |
| `README.md` / this file | Project documentation |
| `remote_work_dashboard.html` | Interactive dashboard of the cleaned data (supporting file; open in a web browser with internet access) |

## 3. Data
| Dataset | File | Records | Columns |
|---|---|---|---|
| Remote Working Survey 2020 | `2020_rws.csv` | 1,507 | 73 |
| Remote Working Survey 2021 | `2021_rws.csv` | 1,512 | 109 |

The two files are **separate survey samples**. The `Response ID` field identifies a response within one file only; it is not an employee identifier across years, so the analysis makes no claim that the same people changed their views.

## 4. What was done in the notebook
**Section 4: Data importation and inspection.** Imported both CSV files with Pandas, checked shape, first rows, data types (`info()`) and the full column lists of each survey.

**Section 5: Data quality assessment.** Counted missing values and percentages per column in each dataset, checked duplicate records, reviewed data types and numeric summaries, and investigated an implausible value (two 2020 respondents reporting a birth year of 1900), which was inspected and documented.

**Section 6: Data cleaning and preparation.** Created working copies (`clean_2020`, `clean_2021`) so the raw data stays unchanged, standardised column names, and prepared the survey answers for analysis. Missing values were deliberately retained to avoid losing useful responses; each analysis uses only respondents who answered the question.

**Section 7: Remote-working participation and preferences.** Analysed reported and preferred remote-working time, how preferences differed between the two samples, and how they varied across respondent groups (industry, Metro/Regional, organisation size). Percentage-of-time answers were converted to numbers ("Less than 10%" was treated as 5%, which is an estimate used only to allow numerical comparison).

**Section 8: Productivity and employee experience.** Examined self-reported productivity when working remotely, perceptions of remote working, organisational support and collaboration.

**Section 9: Remote-working barriers.** Analysed the barriers respondents reported, noting where the response options differ between years.

**Section 10: Time allocation.** Compared time spent on preparing for work and commuting, working, personal and family time, and caring and domestic responsibilities, for remote and workplace days.

**Section 11: Employer policies and hybrid work (2021).** Analysed policy changes, part-remote/part-workplace working, attendance requirements, satisfaction with policy and views on whether remote working benefits the employer.

**Section 12: Business insights and recommendations.** Five findings and three recommendations, summarised in section 7 below.

## 5. Validation
`validation_and_insights.py` loads the raw survey files and recalculates the headline figures independently of the notebook's charts. It was run in the notebook and the printed output matched the figures reported.

| Check | 2020 | 2021 |
|---|---|---|
| Records | 1,507 | 1,512 |
| Duplicate Response IDs | 0 | 0 |
| Prefer ≥50% remote after COVID (identical question wording) | 61.9% of 1,371 answered | 60.4% of 1,512 |
| Productivity same or higher when remote (self-reported) | 82.5% of 1,507 | 85.7% of 1,512 |
| Reported ≥50% of time remote (different reference periods) | 71.1% of 1,507 | 52.5% of 1,512 |
| Employer changed remote policy | not asked | 72.9% of 1,512 |
| Employer requires workplace attendance | not asked | Yes 762, No 552, Unsure 198 |
| "Feeling left out/isolated" barrier worsened | not asked | 56.9% of the 642 whose barrier changed |

**Denominators:** every percentage uses only respondents who answered that question. Blank answers are excluded and are never counted as negative responses.

## 6. Key assumptions and decisions
- The two surveys are treated as separate samples, with no matching of individuals.
- Only questions with identical or clearly comparable wording are compared directly across years. The post-COVID preference question is identical in both surveys.
- Reference periods differ (2020 asks about the last 3 months; 2021 about the year so far), so reported remote time is not treated as like-for-like.
- Productivity is **self-reported perception**, not measured output.
- Sleep time exists only in the 2021 survey and is excluded from year comparisons.
- Implausible time-use values (for example negative or more than 24 hours) were treated as invalid for the time-allocation analysis.
- Gender and birth year are not used in the findings, to limit unnecessary disclosure of demographic information.

## 7. Summary of findings and recommendations
**Findings**
1. Preference for remote working stayed high: 61.9% (2020) and 60.4% (2021) want at least half their time remote.
2. Self-reported productivity is mostly positive: 82.5% and 85.7% report being as productive or more productive remotely.
3. Reported remote time differs between surveys (71.1% vs 52.5%), but the reference periods differ, so this is not evidence of changed behaviour.
4. In 2021, 72.9% said their employer changed its remote policy, and 762 respondents said workplace attendance is required.
5. Isolation is the barrier most likely to have worsened (56.9% of those whose barrier changed).

**Recommendations**
1. Define a clear hybrid policy that balances employee preference with attendance requirements.
2. Invest in connection for remote staff (team days, check-ins, mentoring).
3. Measure productivity objectively before changing policy.

See `Executive_Summary.docx` for the full wording.

## 8. Limitations
- The two samples are separate and unmatched.
- Reference periods and question wording differ for some remote-working questions, so only comparable questions are compared.
- The data are self-reported perceptions; associations do not show that remote working caused changes in productivity or wellbeing.
- Several questions have substantial missing responses, because some were asked only of relevant groups (for example, people who manage staff).
- 2020 barrier questions use different option sets, so any ranking is indicative only.
- The samples are not shown to be nationally representative.

## 9. How to run
1. Put `2020_rws.csv` and `2021_rws.csv` in the same folder as the notebook.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn`.
3. Open `Remote_Work_Intelligence.ipynb` in Jupyter and choose **Kernel → Restart & Run All**.
4. To reproduce the validation, run `validation_and_insights.py` (or paste it into a notebook cell). Keep `RAW = "."` if the data files are in the same folder.

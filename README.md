# Diabetes, High Cholesterol and Mortality in US Adults

A survival analysis asking whether diabetes and high cholesterol are associated with a higher risk of death, and whether having both is worse than their separate effects combined. It uses the 2005–2006 National Health and Nutrition Examination Survey (NHANES), linked to death records through 2019.

## Key findings

- **Diabetes was associated with about 50% higher mortality risk** (hazard ratio 1.50, 95% CI 1.28–1.77), after adjusting for age, sex, high cholesterol, smoking, BMI and systolic blood pressure.
- **High cholesterol was not associated with higher risk.** Its hazard ratio was slightly but significantly below 1 (0.86, 95% CI 0.74–0.99, p = 0.033). This is probably not a protective effect, since the definition includes people on cholesterol medication, which lowers risk.
- **There was no clear evidence that having both conditions adds extra risk** beyond their separate effects (interaction hazard ratio 1.12, 95% CI 0.81–1.55, p = 0.50).

![Adjusted hazard ratios with 95% confidence intervals](hazard_ratios.png)

### Main model

Cox proportional hazards model, 4,231 adults and 795 deaths:

| Variable | Hazard ratio | 95% CI | p |
|---|---|---|---|
| Diabetes | 1.50 | 1.28–1.77 | <0.001 |
| High cholesterol | 0.86 | 0.74–0.99 | 0.033 |
| Current smoker (vs. never) | 2.20 | 1.80–2.68 | <0.001 |
| Former smoker (vs. never) | 1.20 | 1.02–1.41 | 0.029 |
| Male | 1.20 | 1.04–1.39 | 0.014 |
| Age (per year) | 1.11 | 1.10–1.11 | <0.001 |
| Systolic blood pressure (per mmHg) | 1.00 | 1.00–1.01 | 0.051 |
| BMI (per unit) | 1.00 | 0.99–1.01 | 0.76 |

A hazard ratio above 1 means a higher risk of death at any given time during follow-up.

## Data

All data are public and come from the CDC's National Center for Health Statistics:

- [NHANES 2005–2006](https://wwwn.cdc.gov/nchs/nhanes/): demographics, questionnaires, examinations and lab results
- [Public-use linked mortality file](https://www.cdc.gov/nchs/data-linkage/mortality-public.htm): vital status and months of follow-up through 2019

| File | Used for |
|---|---|
| `DEMO_D.xpt` | Age and sex |
| `DIQ_D.xpt` | Self-reported diabetes |
| `GHB_D.xpt` | HbA1c |
| `TCHOL_D.xpt` | Total cholesterol |
| `BPQ_D.xpt` | Cholesterol medication |
| `SMQ_D.xpt` | Smoking |
| `BMX_D.xpt` | BMI |
| `BPX_D.xpt` | Blood pressure |
| `HDL_D.xpt`, `GLU_D.xpt` | Loaded, but not used in the models |
| `NHANES_2005_2006_MORT_2019_PUBLIC.dat` | Deaths and follow-up time |

## Methods

**Participants.** Of 10,348 NHANES participants, 5,561 were aged 18 or older and eligible for mortality follow-up; 1,027 of them died. People missing any model variable were excluded, leaving 4,231. The smoking questions used here were asked only of people aged 20 or older, so the main model covers ages 20 and up.

**Definitions**

| Variable | Definition |
|---|---|
| Diabetes | Told by a doctor they have diabetes, or HbA1c ≥ 6.5%. "Borderline" answers count as no unless HbA1c is ≥ 6.5%. A "no" requires both a negative answer and a normal lab result. |
| High cholesterol | Total cholesterol ≥ 240 mg/dL, or taking cholesterol medication |
| Smoking | Never (fewer than 100 cigarettes in lifetime), former or current |
| Systolic blood pressure | Average of the available readings (up to four) |

"Refused" and "don't know" answers for diabetes and smoking were treated as missing.

**Models.** Follow-up time is months from the examination to death or the end of 2019. Three Cox models were fitted:

1. Diabetes and high cholesterol, adjusted for age and sex (4,987 adults, 884 deaths)
2. Model 1 plus smoking, BMI and systolic blood pressure (the main model)
3. Model 2 plus a diabetes × high cholesterol interaction

**Assumption check.** No variable in the main model showed a proportional hazards violation at p < 0.05, although BMI (p = 0.054) and diabetes (p = 0.057) were close.

**Extra checks.** The diabetes hazard ratio was 1.73 in the first 7 years and 1.34 after, so 1.50 is an average over follow-up. Excluding the first 2 years barely changed the high cholesterol result (0.84), so illness close to death is unlikely to explain it.

## Limitations

- **Observational data.** These are associations and do not show cause and effect.
- **No survey weights.** NHANES uses a complex sampling design that this analysis does not account for, so the estimates may not represent the US population, and the confidence intervals may be too narrow.
- **Missing data.** Only people with complete data were analyzed, which could bias the results if they differ from those excluded.
- **Single measurement.** Health conditions, medication and smoking were recorded once and may have changed during follow-up.
- **Limited adjustment.** The models do not include race and ethnicity, income, education, existing heart disease or other illnesses.
- **All causes of death combined.** The analysis does not look at specific causes, such as heart disease.

## Running the analysis

The analysis was run with Python 3.13.

1. Install the packages:

   ```
   pip install pandas numpy matplotlib seaborn scikit-learn lifelines xgboost shap statsmodels ipykernel jinja2
   ```

2. Download the files listed under [Data](#data) into `data/raw/`, keeping the file names shown.
3. Open `notebooks/01_eda.ipynb` and run all cells from top to bottom. The chart is saved as `hazard_ratios.png` in the project folder.

## Project structure

```
mortality-analysis/
├── README.md
├── hazard_ratios.png       # chart of the main model results
├── data/
│   ├── raw/                # original NHANES and mortality files
│   └── processed/          # currently empty
└── notebooks/
    └── 01_eda.ipynb        # full analysis
```

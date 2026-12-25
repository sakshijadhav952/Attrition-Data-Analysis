# Employee Attrition Analysis

Exploratory data analysis of 1,470 employee records (35 columns) to find which factors are associated with employees leaving. Overall attrition: **16.1%**.

<img width="1700" height="952" alt="Highest risk groups image" src="https://github.com/user-attachments/assets/36d61332-fadd-4a8c-9770-52cd0553188b" />


## Key findings
- Overtime: 30.5% attrition vs 10.4% without (52.6% for Job Level 1 employees on overtime)
- Sales Representatives have the highest attrition of any role (39.8%)
- Leavers are younger (33.6 vs 37.6 years) and earn less (mean monthly income 4,787 vs 6,833)
- Frequent travellers: 24.9% vs 8.0% for non-travellers

These are associations, not proof of cause. The data matches the public IBM HR Analytics sample dataset, which is fictional.

## Questions this project answers
1. Who is leaving?
2. What work conditions go with leaving?
3. Where should HR act first?

## Method
Data inspection, percentage bar charts for 18 categorical features, density and box plots for 12 numerical features, then chi-square and Mann-Whitney U tests.

## Recommendations
- Review overtime, starting with entry-level staff
- Build a retention plan for Sales Representatives
- Strengthen onboarding, mentoring and manager check-ins in the first years
- Benchmark entry-level pay and review stock option eligibility

## Repository contents
| File | Description |
|---|---|
| `Attrition_Analysis_Project.ipynb` | Analysis and charts |
| `Employee_attrition_data.csv` | Dataset |
| `significance_tests.py` | Attrition rates and statistical tests |
| `Employee_Attrition_Report.pdf` / `.docx` | Full report |
| `requirements.txt` | Python libraries |

## How to run
```bash
pip install -r requirements.txt
python significance_tests.py
jupyter notebook Attrition_Analysis_Project.ipynb
```

## Tools
Python, pandas, Matplotlib, seaborn, SciPy, scikit-learn, Google Colab


## Author
Sakshi Jadhav
IIM Tiruchirappalli

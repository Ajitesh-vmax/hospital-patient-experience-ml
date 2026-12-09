# hospital-patient-experience-ml
Hospital Patient Experience ML Dataset + Excel Dashboard | 100 simulated ward interactions for classification, analysis &amp; AI/ML class projects
# 🏥 Hospital Patient Experience ML

**100 simulated ward interactions** for patient experience classification, operational analysis, and AI/ML learning.

Predict negative patient experience signals, explore root causes, and practice real hospital analytics — all in one clean repo.

---

## 📊 What's Inside

| File | Description |
|------|-------------|
| `Hospital_100_Patients_ML_Dataset.csv` | Main dataset (100 rows × 29 columns) |
| `Hospital_Patient_Interactions_Dashboard.xlsx` | Full Excel dashboard with charts & KPIs |
| `ML_Analysis_Prompt.md` | Ready-to-use LLM / class prompt |
| `few_shot_classification_examples.docx` | Few-shot learning examples for feedback classification |

---

## 🎯 Project Goal

Build and evaluate models that predict **`Target_Is_Negative`**  
(1 = Negative patient experience, 0 = Neutral / operational)

Also useful for:
- Root-cause analysis of patient complaints
- Hospital operations improvement
- AI/ML classroom exercises
- Few-shot & prompt engineering practice

---

## 📈 Key Dataset Insights

- **100** total interactions
- **55%** negative experience rate
- **55%** high priority cases
- **11 scenarios** are always Negative (100%)
- **9 scenarios** are always Neutral (0%)
- Morning shift = **50%** of all volume
- Top departments: Nursing Operations (20), Clinical Governance & HIM (15), Patient Relations & Admin (15)

> ⚠️ **Important**: `Scenario` and `Priority_Level` perfectly separate the classes in this synthetic data → treat them carefully to avoid data leakage.

---

## 🖥️ Excel Dashboard Sheets

1. **Dashboard** – KPIs + domain chart + shift chart + department pie
2. **Scenario Analysis** – Ranked negative rates
3. **Time Analysis** – Monthly & quarterly trends
4. **Comm Styles** – Nurse & Doctor opening styles
5. **Raw Data** – Full original dataset
6. **ML Class Notes** – Guidance + exercises for students

---

## 🧠 Suggested AI/ML Exercises

1. Train a classifier **without** using `Scenario` or `Priority_Level`
2. Compare feature importance (Random Forest / SHAP)
3. Build a few-shot classifier using the text fields (`Issue_Summary_Text`)
4. Cluster negative vs neutral feedback
5. Create a simple early-warning rule set for hospital managers

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/your-username/hospital-patient-experience-ml.git
cd hospital-patient-experience-ml

# Open the Excel dashboard
# (works in Excel, Google Sheets, LibreOffice)

# Or load the data in Python
import pandas as pd
df = pd.read_csv("Hospital_100_Patients_ML_Dataset.csv")
print(df["Target_Is_Negative"].value_counts())

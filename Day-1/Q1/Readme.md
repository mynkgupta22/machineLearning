# Titanic Pandas Assignment

## 📌 Overview
This project explores the Titanic dataset (`train.csv` and `test.csv` from Kaggle) using **pandas**.  
The focus is not on machine learning but on **real-world data wrangling tasks**:  
data inspection, cleaning, transformation, feature engineering, and exploratory analysis.

---

## 📂 Dataset
The dataset comes from the Kaggle competition:  
[Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)  

**Columns include:**
- `PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`,  
  `Ticket`, `Fare`, `Cabin`, `Embarked`

---

## 🛠️ Tasks Completed
The notebook (`titanic_pandas_assignment.ipynb`) covers:

### Part A — Basic
- Loaded dataset and inspected shape, datatypes, and sample rows.
- Generated column summary (missing values, unique values).
- Explored categorical distributions (`Pclass`, `Sex`, `Embarked`).
- Applied filtering (`female, 1st class, Age > 30`).
- Performed basic aggregations (mean, median, mode, survival rates).

### Part B — Intermediate
- Imputed missing `Age` values using `Pclass + Sex` median rule.
- Extracted passenger titles (Mr, Mrs, Miss, etc.) from `Name`.
- Created new features: `FamilySize`, `IsAlone`.
- Used pivot tables and groupby for survival analysis.
- Cleaned `Cabin` and extracted `CabinDeck`.

### Part C — Advanced
- Added `TicketCount` via merge from frequency lookup.
- Detected and handled outlier `Fare` values (top 1% capped).
- Categorized ages into groups (Child, Teen, Adult, etc.).
- Built a preprocessing pipeline for cleaned dataset (`df_clean`).
- Challenge analysis: identified **Sex, Pclass, AgeGroup** as most associated with survival.

---

## 📊 Key Findings
- **Gender**: Females had much higher survival rates than males.  
- **Pclass**: 1st class passengers survived more than 3rd class.  
- **Age**: Children had better survival chances than adults.  
- The combination of **Sex + Pclass + AgeGroup** was the strongest predictor of survival patterns.  

---

## 📁 Deliverables
- `titanic_pandas_assignment.ipynb` → Jupyter Notebook with code + explanations.
- `train_cleaned.csv` → cleaned dataset after preprocessing.
- `README.md` → this document.

---

## ⚙️ Setup
1. Install requirements:
   ```bash
   pip install pandas matplotlib seaborn


jupyter notebook titanic_pandas_assignment.ipynb

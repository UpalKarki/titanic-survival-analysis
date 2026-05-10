# 🚢 Titanic Survival Analysis

## 📌 Project Overview
This project analyzes the Titanic passenger dataset to identify factors that influenced passenger survival during the Titanic disaster.

The project focuses on:
- Data cleaning
- Exploratory Data Analysis (EDA)
- Data visualization
- Feature engineering
- Insight generation

The analysis was performed using Python and popular data science libraries such as pandas, matplotlib, and seaborn.

---

# 🎯 Project Objectives
The main objectives of this project are:

- Understand the structure of real-world datasets
- Handle missing and inconsistent data
- Analyze passenger survival patterns
- Create meaningful visualizations
- Apply basic feature engineering techniques
- Generate insights from data

---

# 🛠️ Technologies Used

- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

---

# 📂 Dataset Information

Dataset Used:
- Titanic Dataset from Kaggle

Main file:
- `train.csv`

Dataset contains information such as:
- Passenger age
- Gender
- Passenger class
- Ticket fare
- Family information
- Survival status

---

# 🧹 Data Cleaning Performed

The following preprocessing steps were applied:

- Filled missing `Age` values using the mean
- Filled missing `Embarked` values using the mode
- Removed the `Cabin` column due to excessive missing values
- Removed duplicate rows
- Reset dataset indexing after cleaning

---

# 📊 Exploratory Data Analysis (EDA)

The project includes analysis of:

- Passenger survival count
- Survival by gender
- Survival by passenger class
- Age distribution
- Survival by age groups
- Survival based on family structure

---

# ⚙️ Feature Engineering

New features created during the project:

### 1. FamilySize
Combined:
- `SibSp`
- `Parch`

to understand family relationships onboard.

### 2. IsAlone
Identifies whether a passenger traveled alone.

### 3. AgeGroup
Passengers categorized into:
- Child
- Adult
- Senior

---

# 📈 Key Insights

- Female passengers had significantly higher survival rates.
- First-class passengers survived more frequently.
- Children showed relatively better survival outcomes.
- Most passengers were adults between ages 20–40.
- Family structure influenced passenger survival patterns.

---

# 📁 Project Structure

```text
titanic-survival-analysis/
│
├── Titanic_Survival_Analysis.ipynb
├── train.csv
├── requirements.txt
└── README.md
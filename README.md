# Task 1 — Titanic Dataset: EDA & Data Preparation

## Objective

Titanic dataset-er upor complete Exploratory Data Analysis (EDA) korা, data clean করা, feature engineering করা, এবং dataset-টিকে predictive modeling-এর জন্য তৈরি করা।

---

## Dataset Overview

| Property | Value |
|---|---|
| Source | `Titanic-Dataset.csv` |
| Rows | 891 |
| Columns | 12 |
| Target variable | `Survived` (0 = মারা গেছে, 1 = বেঁচেছে) |
| Overall survival rate | **38.4%** (342 জন বেঁচেছে, 549 জন মারা গেছে) |

---

## Key Findings (EDA)

- **Sex সবচেয়ে শক্তিশালী predictor**: মহিলারা 74.2% হারে বেঁচেছে, পুরুষরা মাত্র 18.9% হারে।
- **Pclass survival-এর সাথে strongly correlated**: Class 1 → 63%, Class 2 → 47%, Class 3 → 24%।
- **Age**: ১২ বছরের নিচের শিশুদের survival rate উল্লেখযোগ্যভাবে বেশি।
- **Fare অত্যন্ত right-skewed** (range 0–512); log transformation প্রয়োগ করা হয়েছে।
- **Fare ও Pclass নেগেটিভভাবে correlated** (−0.55) — প্রত্যাশিত।
- **Cherbourg থেকে যাত্রীরা বেশি বেঁচেছে** (55%), Southampton (34%) ও Queenstown (39%) থেকে বেশি — Cherbourg থেকে 1st class যাত্রীর অনুপাত বেশি।
- **Family size 2–4**: সর্বোচ্চ survival rate; একা এবং খুব বড় পরিবার সবচেয়ে কম বেঁচেছে।

---

## Missing Values

| Column | Missing Count | Missing % | Treatment |
|---|---|---|---|
| `Cabin` | 687 | 77.1% | বাদ দেওয়া হয়েছে; `HasCabin` binary flag তৈরি |
| `Age` | 177 | 19.9% | `Pclass × Sex` group-median দিয়ে imputation |
| `Embarked` | 2 | 0.2% | Mode (`'S'`) দিয়ে imputation |

---

## Data Cleaning Decisions

| Issue | সমাধান | কারণ |
|---|---|---|
| Age (177 missing) | `Pclass × Sex` group-median imputation | Demographic structure সংরক্ষণ করে |
| Cabin (687 missing) | Binary `HasCabin` flag তৈরি, raw column বাদ | Deck location জানা/অজানা — class-এর proxy |
| Embarked (2 missing) | Mode `'S'` দিয়ে fill | Southampton-ই সবচেয়ে সাধারণ port (72%) |
| Fare = 0 (15 rows) | Per-Pclass median দিয়ে replace | শূন্য fare বাস্তবসম্মত নয় |
| Fare outliers | রাখা হয়েছে (log transform প্রয়োগ) | Extreme 1st-class fare বাস্তব, error নয় |
| Duplicate rows | কোনো duplicate ছিল না | — |

---

## Engineered Features

| Feature | কীভাবে তৈরি | কেন উপকারী |
|---|---|---|
| `FamilySize` | `SibSp + Parch + 1` | Travel group size; মাঝারি পরিবার সবচেয়ে বেশি বেঁচেছে |
| `IsAlone` | `FamilySize == 1` | একা যাত্রীদের survival pattern আলাদা |
| `Title` | `Name` থেকে extract + rare consolidation | Sex + age-group + সামাজিক মর্যাদা একসাথে encode করে |
| `AgeBin` | 5 টি age group-এ `pd.cut` | Non-linear age threshold ধরে (children-first) |
| `FarePerPerson` | `Fare / FamilySize` | Group ticket normalize করে; ভালো socioeconomic proxy |
| `Fare_log` | `log(1 + Fare)` | Right-skewed distribution compress করে |

---

## Final Dataset

- **File**: `titanic_cleaned.csv`
- **Rows**: 891
- **Columns**: 15
- **Missing values**: 0

### Final Columns

`Survived`, `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`, `HasCabin`, `FamilySize`, `IsAlone`, `Title`, `AgeBin`, `FarePerPerson`, `Fare_log`

### Encoding

| Column | Encoding |
|---|---|
| `Sex` | male=0, female=1 |
| `Embarked` | S=0, C=1, Q=2 |
| `Title` | Label encoded |
| `AgeBin` | Child=0, Teen=1, YoungAdult=2, Adult=3, Senior=4 |
| `Name`, `Ticket`, `PassengerId` | বাদ দেওয়া হয়েছে (modeling-এ অপ্রয়োজনীয়) |

---

## Visualizations

| Figure | বিষয় |
|---|---|
| [fig1_missing_heatmap.png](fig1_missing_heatmap.png) | Missing values heatmap |
| [fig2_survival_distributions.png](fig2_survival_distributions.png) | Overall, Pclass ও Sex অনুযায়ী survival |
| [fig3_age_fare_distributions.png](fig3_age_fare_distributions.png) | Age ও Fare distribution |
| [fig4_embarkation.png](fig4_embarkation.png) | Embarkation port analysis |
| [fig5_correlation_heatmap.png](fig5_correlation_heatmap.png) | Numeric feature correlation heatmap |
| [fig6_family_size.png](fig6_family_size.png) | Family size vs survival |
| [fig7_outliers.png](fig7_outliers.png) | Fare ও Age outlier detection |
| [fig8_engineered_features.png](fig8_engineered_features.png) | Engineered feature survival analysis |

---

## Files

```
task 1/
├── titanic_eda.ipynb          # Main notebook
├── Titanic-Dataset.csv        # Raw data
├── titanic_cleaned.csv        # Cleaned & feature-engineered data
├── README.md                  # This file
├── fig1_missing_heatmap.png
├── fig2_survival_distributions.png
├── fig3_age_fare_distributions.png
├── fig4_embarkation.png
├── fig5_correlation_heatmap.png
├── fig6_family_size.png
├── fig7_outliers.png
└── fig8_engineered_features.png
```

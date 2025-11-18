# E-commerce Data Diagnostics 🕵🏽‍♀️

> *"What on earth is wrong with this data?"*

This R project is a little different from a typical churn model.

Instead of bragging about sky-high accuracy, it's a data detective story about an e-commerce dataset where:

- **CLV behaves exactly as theory predicts** ✅
- **But churn stubbornly refuses to be explained by anything** ❌

## Core Mission

Use statistics, feature engineering, and modeling to figure out what's "off" in the data.

---

## 1. Project Overview

### Business Context

You're an analyst for an e-commerce brand trying to understand:

- Who are my high-value customers (CLV)?
- What drives customer churn?

You do everything "by the book": correlations, regressions, feature engineering, banding, CLV, etc. And then you realize:

> The models look clean. The code runs. The visuals are neat.  
> **But the data doesn't behave like real customers.**

This repo is about that moment.

---

## 2. Dataset at a Glance 📦

Each row represents one customer with:

### Demographics
- `age`
- `gender`
- `annual_income`

### Behavioral
- `total_purchases`
- `avg_purchase_value`
- `days_since_last_purchase`

### Perception
- `customer_satisfaction`

### Outcome
- `churn` (0/1)

### Engineered Variables

We engineer additional variables:

- **Monetary_Value** = `total_purchases * avg_purchase_value`
- **purchase_period** = banded `days_since_last_purchase` (e.g., "Purchased in last 1 month")
- **income_band** = income segmentation (Low / Lower-Middle / Upper-Middle / High)
- **purchase_frequency** = `total_purchases / 12`
- **CLV** = `avg_purchase_value * purchase_frequency * 2` (assuming a 2-year lifespan)

All transformations are done step-by-step in R and exported as new CSV versions for each stage.

---

## 3. Tools & Tech Stack 🛠️

- **Language:** R
- **Key packages:**
  - `dplyr`, `tidyverse` – data wrangling & transformation
  - `corrplot`, `ggcorrplot` – correlation heatmaps
  - `Hmisc` – correlation matrix with p-values
  - `glm`, `lm` – logistic and linear regression
  - `Quarto` – analysis document + narrative

---

## 4. The Analysis Journey 🧭

### 4.1. Step 1 – Correlation Reality Check

We first isolate numeric variables and run:

- Correlation matrix (`cor`)
- Visuals: `corrplot` & `ggcorrplot`
- Statistical significance: `rcorr` from `Hmisc`

#### What we find:

- Most correlations sit between **−0.05 and +0.05**
- No strong relationships between:
  - `churn` & demographics
  - `churn` & behavior
- No multicollinearity issues either

**This screams:**

> "Your churn outcome looks almost random with respect to your predictors."

---

### 4.2. Step 2 – Logistic Regression for Churn

We fit multiple logistic models:

#### Numeric only:
```
churn ~ age + annual_income + total_purchases + 
        avg_purchase_value + days_since_last_purchase + 
        customer_satisfaction
```

#### Numeric + Categorical:
```
churn ~ age + gender + annual_income + total_purchases + 
        avg_purchase_value + days_since_last_purchase + 
        customer_satisfaction
```

#### Behavior + CLV:
```
churn ~ avg_purchase_value + total_purchases + 
        customer_satisfaction + CLV
```

#### Across all models:

- All p-values **> 0.05**
- Coefficients have weak magnitudes
- Residual deviance barely improves over null deviance

**Translated:**

> The model can't meaningfully distinguish churners from non-churners.  
> Churn behaves like a coin toss.

---

### 4.3. Step 3 – Feature Engineering & CLV

Here, the data suddenly **does make sense**.

We engineer:
- `Monetary_Value`
- `purchase_frequency`
- `CLV` (simple formula based on purchase value, frequency, and assumed lifespan)

Then:
- Build a correlation plot with the engineered variables
- Fit a linear regression:

```
CLV ~ avg_purchase_value + purchase_frequency + 
      customer_satisfaction + annual_income + 
      days_since_last_purchase
```

#### Result:

- `avg_purchase_value` and `purchase_frequency` are **highly significant**
- Model explains **~94% of variance in CLV** (R² ≈ 0.936)
- Relationships are intuitive and strong

**So the engineered variables + CLV story is logically correct.**

The math checks out. The relationships are realistic for CLV.

---

## 5. So… What's "Wrong" with the Data? 🧩

This project suggests the problem is **not the code**, but the **data-generation logic behind churn**:

- Churn has almost **no relationship** to any available predictors.
- Demographics? **No signal.**
- Behavior? **No signal.**
- Even CLV? **No signal.**

Statistical tests confirm it:
- Correlations are near zero.
- Logistic regression finds no significant predictors.
- Model performance barely beats a naive baseline.

**Yet CLV is perfectly explainable.**

The CLV model behaves exactly as a textbook example.

This contrast makes churn look **suspiciously synthetic or poorly specified**.

In a real e-commerce environment, you would expect at least some directional relationship:

- Lower satisfaction → higher churn
- Fewer purchases / lower value → higher churn
- Longer time since last purchase → higher churn

**Here, those behavioural risk signals are missing.**

This project turns into a **data quality / data-design critique**:

> "If your churn label isn't connected to reality, even the best model can't save you."

---

## 6. Possible Next Steps 🚀

If this were a real business problem, the next move would be:

1. **Redefine churn** (e.g., "no purchase in 90 days")
2. **Bring in richer behavioral features:**
   - Campaign responses
   - Channel mix
   - Product categories
   - Membership tiers
3. **Explore non-linear models** (trees, ensembles) once better labels exist
4. **Conduct data audits:** How was churn created? Is it simulated? Random?

---

## 7. One-Line Summary

This project is an R-powered investigation into an e-commerce dataset where **CLV behaves like economics, but churn behaves like chaos** — and the whole point is to figure out why.

---

## Getting Started

### Prerequisites

- R (version 4.0 or higher recommended)
- RStudio (optional but recommended)

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/ecommerce-data-diagnostics.git
cd ecommerce-data-diagnostics
```

2. Install required R packages:
```r
install.packages(c("dplyr", "tidyverse", "corrplot", "ggcorrplot", 
                   "Hmisc", "Quarto"))
```

3. Run the analysis scripts in order (as documented in the project structure)

---

## Project Structure

```
├── README.md
├── data/
│   ├── raw/              # Original dataset
│   ├── processed/        # Transformed datasets at each stage
│   └── ...
├── scripts/
│   ├── 01_correlation_analysis.R
│   ├── 02_logistic_regression.R
│   ├── 03_feature_engineering.R
│   └── 04_clv_modeling.R
├── output/
│   ├── figures/          # Correlation plots, model diagnostics
│   └── reports/          # Analysis outputs
└── ...
```

---

## License

[Specify your license here]

---

## Contributing

Contributions, issues, and feature requests are welcome!

---

## Author

[Your name/contact information]

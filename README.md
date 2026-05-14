# Student Dropout Risk Prediction using Machine Learning

## Project Overview

This project explores how machine learning can be used to predict student dropout risk based on academic, lifestyle, and psychosocial factors.

The project follows a complete end-to-end regression machine learning workflow, including:

- Data exploration and preprocessing
- Leakage-safe train/test preparation
- Feature encoding and scaling
- Model training and evaluation
- Overfitting analysis
- Hyperparameter tuning with GridSearchCV
- Feature importance interpretation

The main goal was to identify which factors are most strongly associated with increased dropout risk and compare the performance of different regression models.

---

# Dataset

The project uses a synthetic student mental health and academic behavior dataset containing approximately **1,000,000 rows**.

(https://www.kaggle.com/datasets/sharmajicoder/student-mental-health-and-burnout)

### Target Variable

- `dropout_risk` (continuous numerical target)

### Feature Categories

The selected features covered three major domains:

### Academic
- academic_performance
- study_hours_per_day
- exam_pressure

### Lifestyle
- sleep_hours
- screen_time
- internet_usage
- physical_activity

### Psychosocial
- financial_stress
- social_support
- family_expectation

---

# Data Preparation & Leakage Prevention

Several variables were intentionally excluded because they had a very strong overlap with the target variable and created a high risk of data leakage.

### Excluded Features
- stress_level
- anxiety_score
- depression_score
- burnout_score
- mental_health_index

The preprocessing workflow followed leakage-safe machine learning practices:

1. Train-test split before preprocessing
2. OneHotEncoder fitted only on training data
3. MinMaxScaler fitted only on training data
4. Test data transformed only (never fitted)

---

# Machine Learning Models

The following regression models were tested:

- Linear Regression
- KNN Regressor
- Random Forest Regressor
- Tuned Random Forest (GridSearchCV)

---

# Model Evaluation

Models were evaluated using:

- R² Score
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

## Final Results

| Model | R² | MAE | RMSE |
|---|---|---|---|
| Linear Regression | ~0.441 | ~0.797 | ~1.005 |
| KNN Regressor | ~0.342 | ~0.840 | ~1.090 |
| Random Forest | ~0.453 | ~0.776 | ~0.994 |
| Tuned Random Forest | ~0.452 | ~0.777 | ~0.995 |

### Best Performing Model
The Random Forest Regressor achieved the best overall performance.

---

# Hyperparameter Tuning

GridSearchCV was used to reduce overfitting and improve model robustness.

### Best Parameters
- `max_depth = 10`
- `min_samples_leaf = 5`
- `n_estimators = 100`

### Key Insight
Hyperparameter tuning reduced model complexity and overfitting risk, but did not significantly improve test performance.

---

# Key Findings

The most important predictive features were:

1. financial_stress
2. social_support
3. exam_pressure
4. sleep_hours

The results suggest that psychosocial factors were stronger predictors of dropout risk than academic metrics alone.

---

# Challenges & Learnings

## Challenges
- Training time increased significantly with 1M rows
- KNN became computationally expensive
- Random Forest initially showed strong overfitting
- GridSearch required careful parameter selection

## Learnings
- Preprocessing order is critical for avoiding data leakage
- Comparing multiple models improves understanding
- Overfitting detection using train vs test scores is essential
- Hyperparameter tuning improves robustness, not guaranteed performance

---

# Limitations

- The dataset is synthetic and may not fully reflect real-world populations
- Correlation does not imply causation
- Some important real-world variables may be missing

---

# Future Improvements

Potential future extensions include:

- Testing XGBoost and other ensemble methods
- More advanced feature engineering
- Larger hyperparameter search spaces
- Faster experimentation using randomized subsets

---

# Repository Structure

├── README.md
└── notebooks
    └── student_dropout_risk_ml.ipynb

# Presentation Slides

[Project Presentation Slides](https://docs.google.com/presentation/d/1ugbYDulXWbsHSm9uDmIWEEAoMSe-qFdT/edit?usp=sharing&ouid=108976103241076061720&rtpof=true&sd=true)

---

# Author

Ludmilla Grefenstein

Ironhack Data Analytics Bootcamp — Machine Learning Project
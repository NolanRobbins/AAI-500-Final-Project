# Bank Marketing Campaign - Term Deposit Subscription Prediction

**AAI-500: Final Team Project**  
University of San Diego - Masters of Applied Artificial Intelligence

## Team Members
- Nolan Robbins
- Tushar Kumar
- Bidyut Prabha Sahu

## Project Overview
This project analyzes bank marketing campaign data to predict whether clients will subscribe to a term deposit. Using machine learning techniques and statistical analysis, we identify key factors that influence subscription decisions and build predictive models to optimize marketing strategies.

## Dataset
- **Source**: Bank Marketing Dataset (bank-full.csv)
- **Size**: 45,211 instances with 17 features
- **Target Variable**: `y` (yes/no - client subscribed to term deposit)
- **Features**: Demographics (age, job, marital status, education), financial information (balance, housing loan, personal loan), and campaign data (contact type, duration, number of contacts)

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Comprehensive univariate analysis for all features
- Distribution analysis and outlier detection
- Statistical testing (t-tests for continuous variables, chi-squared for categorical)

### 2. Data Preprocessing
- Outlier removal based on domain knowledge
- Binary encoding for yes/no variables
- One-hot encoding for multi-class categorical variables
- Feature engineering and selection

### 3. Feature Selection
Multiple criteria applied to select optimal features:
- **Multicollinearity Check**: Variance Inflation Factor (VIF) analysis
- **Correlation Analysis**: Removed features with correlation < 0.01 with target
- **Random Forest Feature Importance**: Removed features with importance < 0.01
- **Final Feature Set**: 27 features (removed 12 low-impact features)

### 4. Class Imbalance Handling
- Applied SMOTE (Synthetic Minority Over-sampling Technique)
- Original distribution: 90% No, 10% Yes

### 5. Model Training & Evaluation
Tested 5 machine learning models:
- Logistic Regression (Baseline)
- Decision Tree
- Random Forest
- XGBoost
- LightGBM

**Evaluation Metrics**: F1-Score, ROC-AUC, Accuracy

## Results

### Best Model: LightGBM
- **F1-Score**: 0.5631
- **ROC-AUC**: 0.9247
- **Accuracy**: 0.90

### Key Insights
1. **Duration** of contact is the strongest predictor
2. **Balance**, **campaign**, and **pdays** are important features
3. Contact **month** and client **job** type influence subscription likelihood
4. Model achieves 94% specificity and 61% sensitivity

## Files
- `Bank_Marketing_Final_Project_(1).ipynb` - Complete analysis notebook
- `bank-full.csv` - Raw dataset
- `README.md` - Project documentation

## Requirements
```python
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn (SMOTE)
xgboost
lightgbm
```

## Usage
1. Open the Jupyter notebook `Bank_Marketing_Final_Project_(1).ipynb`
2. Run cells sequentially to reproduce the analysis
3. The notebook includes all steps from EDA to final model evaluation

## Conclusion
The LightGBM model successfully predicts term deposit subscriptions with strong performance metrics. The model can help banks optimize marketing campaigns by targeting clients most likely to subscribe, improving resource allocation and conversion rates.

---
*Course: AAI-500 - Probability & Statistics for AI*  
*Institution: University of San Diego*

# Project 2 - Linear and Logistic Regression

## 📋 Project Description

This project performs multiple linear regression and logistic regression analyses in three different contexts: advertising impact analysis on sales, car price prediction, and SUV purchase prediction.

## 🎯 Objectives

### Exercise 1: Advertising and Sales Analysis
To analyze the impact of different types of advertising (TV, Radio, and Newspaper) on sales.

### Exercise 2: Car Price Prediction
To develop regression models to predict used car prices, comparing different variable selection strategies.

### Exercise 3: SUV Purchase Prediction
To determine the probability of a user buying an SUV based on age and salary, using logistic regression.

## 📊 Datasets

### Dataset 1: Advertising
- **TV**: Investment in TV advertising
- **Radio**: Investment in radio advertising
- **Newspaper**: Investment in newspaper advertising
- **Sales**: Resulting sales (target variable)

### Dataset 2: Car Prices
- **on road old**: Original vehicle price
- **on road now**: Current market price
- **years**: Vehicle age in years
- **km**: Mileage driven
- **rating**: Vehicle rating
- **condition**: Vehicle condition (1-10)
- **economy**: Fuel economy
- **top speed**: Maximum speed
- **hp**: Horsepower
- **torque**: Engine torque
- **current price**: Current price (target variable)

### Dataset 3: SUV Purchase
- **User ID**: User identifier
- **Gender**: User gender
- **Age**: User age
- **EstimatedSalary**: Estimated salary
- **Purchased**: Whether purchased SUV (0/1) - target variable

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numeric computing
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning modeling
- **Statsmodels**: Statistical analysis and regression
- **SciPy**: Statistical tests

## 📁 Project Structure

```
Statistical_Models - project_2/
│
├── datasets/
│   ├── propaganda (2).csv         # Advertising dataset
│   ├── preco_carro.csv            # Car prices dataset
│   └── SUV_Network_Ads.csv        # SUV purchase dataset
│
├── Stat_Models.ipynb         # Main notebook
│
└── README.md                      # This file
```

## 🚀 How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Running the Notebook

1. Clone the repository or download the files
2. Ensure CSV files are in the `datasets/` folder
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook Stat_Models.ipynb
   ```
4. Execute the cells sequentially

## 📈 Methodology

### Exercise 1: Advertising Analysis

#### Descriptive Analysis
- Descriptive statistics of variables
- Distribution of investments

#### Correlation Analysis
- Correlation and covariance matrix
- Correlation heatmap

#### Multiple Regression Model
- Variables: TV, Radio, Newspaper → Sales
- Coefficient and significance analysis

#### Validation
- Residual analysis
- Multicollinearity verification (VIF)

### Exercise 2: Car Price Prediction

#### Exploratory Analysis
- Descriptive statistics
- Correlation analysis

#### Comparative Modeling
- **Model 1**: All variables (10 features)
- **Model 2**: Top 3 most correlated variables
- **Model 3**: Top 5 most correlated variables

#### Evaluation
- Comparison of R², adjusted R², AIC and BIC
- Residual analysis
- Multicollinearity verification
- Outlier detection

### Exercise 3: SUV Purchase Prediction

#### Descriptive Analysis
- Purchase distribution
- Age and salary distribution
- Pairplot to visualize relationships

#### Logistic Regression
- Independent variables: Age, EstimatedSalary
- Dependent variable: Purchased (0/1)
- Split: 70% train / 30% test

#### Validation
- Confusion matrix
- Classification report (precision, recall, f1-score)
- ROC curve and AUC
- Odds Ratio interpretation

## 📊 Results

### Exercise 1: Advertising and Sales

**Correlations with Sales:**
- TV: 0.78 (strong)
- Radio: 0.58 (moderate)
- Newspaper: 0.23 (weak)

**Regression Model:**
- **R²**: 0.897 (89.7% of variance explained)
- **Significant coefficients**: TV (p < 0.001) and Radio (p < 0.001)
- **Non-significant coefficient**: Newspaper (p = 0.860)

**Interpretation:**
- TV has the greatest impact on sales
- Radio contributes significantly
- Newspaper shows no statistically significant effect

### Exercise 2: Car Prices

**Most Correlated Variables:**
1. km: -0.936 (strong negative)
2. on road now: 0.283
3. on road old: 0.233

**Model Comparison:**

| Model | R² | Adjusted R² | AIC | BIC |
|--------|-----|-------------|-----|-----|
| **All variables** | **0.995** | **0.995** | **20,999** | **21,053** |
| Top 3 variables | 0.143 | 0.141 | 26,180 | 26,199 |
| Top 5 variables | 0.147 | 0.143 | 26,179 | 26,208 |

**Best Model:** All variables
- Explains 99.5% of price variance
- Mileage is the most important predictor

### Exercise 3: SUV Purchase

**Logistic Regression Model:**
- **Pseudo R²**: 0.4196
- **Significant coefficients**: Age and EstimatedSalary (both p < 0.001)

**Test Performance:**
- **Accuracy**: 85%
- **Precision (class 1)**: 94%
- **Recall (class 1)**: 66%
- **F1-Score (class 1)**: 78%
- **AUC-ROC**: ~0.92

**Confusion Matrix:**
```
[[71  2]
 [16 31]]
```

**Odds Ratio Interpretation:**
- For each additional year of age, the chance of buying an SUV increases by **21.86%**
- For each additional R$ 1,000 in salary, the chance of buying an SUV increases by **3.31%**

## 🔍 Main Findings

### Advertising
1. TV is the most effective channel for sales
2. Radio complements the TV strategy well
3. Newspaper does not demonstrate significant impact
4. Robust model with R² of 89.7%

### Car Prices
1. Mileage is the most important factor (correlation -0.94)
2. Complete model outperforms simplified models
3. No significant outliers detected
4. Multicollinearity present in simplified models

### SUV Purchase
1. Age and salary are significant predictors
2. Model with good discriminative capability (AUC ~0.92)
3. High precision for predicting buyers (94%)
4. Moderate recall indicates some buyers not identified
5. Age has greater impact than salary in purchase decision

## 📝 Notes

- **Linear Regression**: Assumptions verified through residual analysis
- **Logistic Regression**: Model suitable for binary classification
- All analyses include statistical significance tests
- Visualizations assist in result interpretation

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This project demonstrates multiple linear regression and logistic regression techniques applied to real business and marketing problems.

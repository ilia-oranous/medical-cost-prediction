📊 Medical Cost Prediction - Linear Regression Analysis
Author: Ilia Oranous

🤖 AI Assistance Note
This project was developed with the assistance of AI tools (including Large Language Models) to accelerate coding, improve visualization design, and optimize the structure of the analysis. AI was specifically used for generating and refining Matplotlib/Seaborn plots, debugging gradient descent implementations, and enhancing the readability of the notebook. All core logic, data interpretation, and final conclusions remain my own work.

📋 Project Overview
This project analyzes a medical cost dataset to predict individual healthcare charges using various linear regression techniques. The analysis explores the relationship between patient characteristics (age, BMI, smoking status, etc.) and their medical expenses, comparing simple and multiple linear regression models, including implementations from scratch.

🎯 Key Findings
Most Important Factors Affecting Medical Costs:
Smoking Status - The single most dominant predictor (increases charges by ~$23,000 on average)

Age - Significant positive correlation with medical costs

BMI - Higher BMI associated with increased charges

Model Performance Comparison:
Model	R² Score	Improvement
Simple Linear (Smoker only)	0.6602	-
Multiple Linear (All features)	0.7836	+12.3%
🔧 Technical Implementation
Models Implemented:
✅ Simple Linear Regression (Smoker only)

✅ Multiple Linear Regression (All features)

✅ Ridge Regression (L2 Regularization) - From scratch & Scikit-learn

✅ Lasso Regression (L1 Regularization) - From scratch & Scikit-learn

Key Features:
Preprocessing: StandardScaler for numerical features, OneHotEncoder for categorical features

Feature Engineering: 8 total features after encoding (age, bmi, children, sex_male, smoker_yes, and 3 region dummies)

Gradient Descent: Custom implementation with configurable learning rate and iterations

Closed-Form Solution: Implemented Normal Equation for exact solution

📈 Results Visualization
The notebook includes comprehensive visualizations (developed with AI assistance):

Actual vs. Predicted plots for both models

Residual analysis for model diagnostics

Loss convergence curves for gradient descent

Coefficient comparison across models

Alpha parameter tuning for Ridge/Lasso

💡 Key Insights
1. Feature Importance
From Lasso feature selection:

smoker_yes: Strongest positive coefficient

age: Second most important

bmi: Third most important

region features: Minimal impact (near-zero coefficients)

2. Model Selection
Linear Regression (R² = 0.7836) - Best performing

Ridge Regression (α=0.1) - Nearly identical performance

Lasso Regression (α=0.001) - Good performance with feature selection

3. Practical Implications
Smoking cessation programs could significantly reduce healthcare costs

Age and BMI should be key factors in insurance pricing models

Geographic region has minimal predictive value for medical charges

🛠️ Technologies Used
Python 3.13

Pandas & NumPy - Data manipulation and numerical computations

Scikit-learn - Preprocessing, model implementation, metrics

Matplotlib & Seaborn - Data visualization (enhanced with AI)

Custom implementations - Gradient descent, closed-form solution, Ridge/Lasso from scratch

📁 Project Structure
text
Medical_Cost.ipynb
├── Data Loading & Exploration
├── Simple Linear Regression (Smoker only)
├── Multiple Linear Regression
│   ├── Gradient Descent (From Scratch)
│   ├── Closed-Form Solution (From Scratch)
│   └── Scikit-learn Implementation
├── Ridge Regression
│   ├── Custom Implementation
│   └── Scikit-learn (Alpha tuning)
├── Lasso Regression
│   ├── Custom Implementation
│   └── Scikit-learn (Alpha tuning)
├── Visualization & Analysis (AI-assisted)
└── Conclusions
🚀 How to Run
Ensure required packages are installed:

bash
pip install numpy pandas matplotlib seaborn scikit-learn
Update the dataset path in the notebook:

python
df = pd.read_csv("your_path/medical-cost.csv")
Run all cells sequentially

📊 Dataset Statistics
Total samples: 1,338

Features: 7 (age, sex, bmi, children, smoker, region, charges)

Target variable: Medical charges (continuous)

No missing values in any column

🎓 Learning Outcomes
This project demonstrates:

Implementation of linear regression from scratch (gradient descent & closed-form)

Understanding of regularization techniques (L1/L2)

Feature encoding and scaling best practices

Model evaluation using R² and MSE

Hyperparameter tuning for Ridge/Lasso

Visual interpretation of model coefficients

📝 Conclusion
Multiple Linear Regression achieves the best performance (R² = 0.7836), significantly outperforming the simple model. While Ridge and Lasso regression were implemented and tuned, they offered marginal improvement over standard linear regression, indicating that the dataset doesn't suffer from severe overfitting. The key insight is that smoking status, age, and BMI are the primary drivers of medical costs, with region having minimal impact.

Author: Ilia Oranous
AI Assistance: Used for code optimization, visualization design, and documentation structure.

Note: This analysis is for educational purposes. Real-world insurance pricing involves many additional factors not captured in this dataset.

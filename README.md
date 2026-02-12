# Predictive-Customer-Churn-Analysis-for-Retail-Banking


This project focuses on building and optimizing classification models to predict customer churn using structured banking/customer data.

The dataset exhibits class imbalance, making it a realistic business problem where proper evaluation metrics and model tuning are critical.

The objective was to:
Handle imbalanced data correctly
Compare multiple classification algorithms
Optimize model performance using hyperparameter tuning
Improve precision–recall tradeoffs

Technologies Used
Python
Pandas / NumPy
Matplotlib / Seaborn
Scikit-learn
Jupyter Notebook

Dataset Characteristics
Structured tabular banking/customer dataset
Binary target variable: Churn (Yes/No)
Class imbalance present
Includes demographic and behavioral features

Key Techniques
Data preprocessing & feature scaling
Precision, Recall, F1-score evaluation
Confusion Matrix & ROC-AUC analysis
GridSearchCV for hyperparameter tuning

Results
Tree-based models outperformed linear models.
Optimization improved recall for the churn class while maintaining precision balance.

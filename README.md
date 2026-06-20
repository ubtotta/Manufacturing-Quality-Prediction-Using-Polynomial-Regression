# 🏭 Manufacturing Quality Prediction Using Polynomial Regression

## 📌 Project Overview

This Machine Learning project predicts **Manufacturing Quality Ratings** based on the **Material Transformation Metric** using Polynomial Regression.

Initial analysis showed that the relationship between the feature and target variable was non-linear, making Simple Linear Regression unsuitable. To capture the complex relationship, Polynomial Regression was applied and evaluated using multiple polynomial degrees.

The project demonstrates the complete machine learning workflow, including data analysis, visualization, feature engineering, model training, model evaluation, and model selection.

---

## 🎯 Objective

To predict the quality rating of manufactured products by analyzing material transformation metrics and identifying the most suitable regression model for non-linear data.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn (sklearn)

---

## 📂 Dataset Information

### Input Feature
- Material Transformation Metric

### Target Variable
- Quality Rating

---

## 🔍 Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Performed initial inspection of data.

### 2. Exploratory Data Analysis
- Checked dataset information.
- Calculated correlation between variables.
- Identified a weak linear relationship.

### 3. Data Visualization
- Created scatter plots to visualize the relationship between feature and target.
- Observed a curved pattern indicating non-linearity.

### 4. Linear Regression Modeling
- Trained a Simple Linear Regression model.
- Evaluated model performance using R² Score.

### 5. Underfitting Analysis
- Observed low model performance.
- Determined that Linear Regression could not capture the non-linear relationship.

### 6. Polynomial Feature Engineering
- Generated polynomial features.
- Tested multiple polynomial degrees.

### 7. Model Comparison
- Compared polynomial degrees from 2 to 6.
- Evaluated training and testing performance.

### 8. Model Evaluation
Used the following metrics:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## 📊 Model Performance Comparison

| Degree | Training R² Score | Testing R² Score |
|----------|----------|----------|
| 2 | 88.39% | 87.18% |
| 3 | 96.08% | 95.09% |
| 4 | 98.71% | 98.31% |
| 5 | 99.46% | 99.24% |
| 6 | 99.79% | 99.67% |

---

## 🚀 Final Results

### Degree 6 Polynomial Regression

| Metric | Value |
|----------|----------|
| Training R² Score | 99.79% |
| Testing R² Score | 99.67% |
| Test MAE | 0.361 |
| Test RMSE | 0.758 |

### Conclusion

The Polynomial Regression model significantly outperformed the Linear Regression model by successfully capturing the non-linear relationship within the dataset.

The Degree 6 model achieved excellent predictive performance with nearly identical training and testing scores, indicating strong generalization and minimal overfitting.

---

## 📈 Key Learnings

- Understanding non-linear relationships in data
- Detecting underfitting in Linear Regression
- Polynomial Feature Engineering
- Comparing multiple model complexities
- Evaluating regression models using performance metrics
- Selecting the optimal model based on training and testing performance

---

## 💡 Skills Demonstrated

- Data Analysis
- Data Visualization
- Feature Engineering
- Polynomial Regression
- Model Evaluation
- Predictive Analytics
- Machine Learning

---

## 📁 Project Structure

```
Manufacturing-Quality-Prediction/
│
├── Manufacturing(Non-Linear).ipynb
├── dataset.csv
├── README.md
└── images/
    ├── scatter_plot.png
    └── regression_curve.png
```

---

## 🔮 Future Improvements

- Apply Regularization Techniques
- Experiment with other Regression Algorithms
- Perform Hyperparameter Optimization
- Deploy the model using Flask or Streamlit
- Build an interactive dashboard for predictions

---

## 👨‍💻 Author

**Udaya Kumar B Totta**

Computer Science Engineering Student  
Machine Learning | Data Science | Python Developer

---

⭐ If you found this project useful, feel free to star the repository.
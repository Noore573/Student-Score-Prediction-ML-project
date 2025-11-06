# 🎓 Student Score Prediction

## 📘 Project Overview
This project predicts students’ **exam scores** based on various academic, behavioral, and socio-economic factors such as study hours, attendance, motivation level, and parental involvement.  
The goal is to identify which factors most strongly influence academic performance and to build a regression model capable of making accurate predictions.

---

## 🧠 Objectives
- Analyze and clean the student performance dataset.  
- Perform **Exploratory Data Analysis (EDA)** to uncover key relationships.  
- Build a **Linear Regression model** to predict exam scores.  
- Evaluate model performance using standard metrics (MAE, MSE, RMSE, R²).  
- Compare Linear Regression with other regression techniques for improvement.

---

## 🧹 Dataset Description
The dataset contains 6,600+ student records with the following key features:

| Feature | Description |
|----------|-------------|
| `Hours_Studied` | Number of hours spent studying per week |
| `Attendance` | Class attendance percentage |
| `Motivation_Level` | Self-reported motivation (Low, Medium, High) |
| `Parental_Involvement` | Level of parental engagement |
| `Access_to_Resources` | Quality of study materials/resources |
| `Teacher_Quality` | Rating of teaching effectiveness |
| `Family_Income` | Economic background |
| `Exam_Score` | Final exam result (target variable) |

---

## 🔍 Exploratory Data Analysis (EDA)
The EDA revealed clear patterns and correlations:
- Exam scores follow a **normal distribution**, averaging around 67.  
- **Attendance (r = 0.58)** and **Hours Studied (r = 0.45)** are the strongest predictors of higher scores.  
- Motivation and previous performance show moderate relationships.  
- Sleep hours and physical activity have little direct impact.

**Key Visualizations:**
- Distribution of exam scores  
- Correlation heatmap of numeric features  
- Scatter plot: Hours Studied vs Exam Score  
- Box plot: Motivation Level vs Exam Score  

---

## ⚙️ Model Building
The dataset was split (80/20) into training and test sets.  
Features were standardized using **StandardScaler**, and a **Linear Regression** model was trained and evaluated.

### **Baseline Model: Linear Regression**

| Metric | Result |
|--------:|--------:|
| MAE | 0.44 |
| RMSE | 1.80 |
| R² | 0.77 |

The model explained approximately **77% of score variance**, indicating strong performance for real-world educational prediction.

### **Additional Models Tested**
- Polynomial Regression (degree = 2)  
- Random Forest Regressor  
- XGBoost Regressor  

Linear Regression remained the **most accurate and interpretable** model.

---

## 📊 Key Insights
- **Attendance** and **study consistency** have the largest positive impact on performance.  
- **Motivation** and **teaching quality** play supportive roles.  
- The dataset’s relationships are primarily **linear**, explaining why simpler models performed best.  

---

## 🚀 Technologies Used
- **Python** (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn)  
- **Jupyter Notebook** for exploration and model development  
- **Scikit-learn** for machine learning and evaluation metrics  

---

## ✅ Conclusion
The project successfully predicts exam scores using student-related data.  
Linear Regression provided accurate, interpretable results, revealing that **consistent attendance** and **dedicated study time** are the strongest indicators of success.  
These findings can guide educators and policymakers in supporting student achievement through targeted interventions.

---

# 🏨 Hotel Booking Cancellation Predictor

[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()
[![Code](https://img.shields.io/badge/Code-Private-red.svg)]()
[![Type](https://img.shields.io/badge/Type-Academic%20Project-blue.svg)]()

> Machine Learning analysis to predict hotel booking cancellations and optimize revenue management

![Project Banner](images/01_banner.png)

---

## 📌 Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Technical Stack](#technical-stack)
- [Key Insights](#key-insights)
- [Future Enhancements](#future-enhancements)
- [Documentation](#documentation)
- [Author](#author)

---

## 🎯 Overview

This project demonstrates a complete machine learning workflow for the hospitality industry, analyzing **119,390 hotel reservations** to predict cancellation patterns and provide actionable insights for revenue optimization.

**Key Metrics:**
- 📊 **Dataset**: 119,390 bookings with 32 features
- 🎯 **Best Model**: LightGBM achieving 96.9% accuracy
- 🔬 **Models Tested**: 6 different algorithms
- 📈 **Approach**: End-to-end data science pipeline

---

## 💼 Business Problem

![Problem Statement](images/02_problem_statement.png)

Hotels face significant revenue losses due to booking cancellations. This project aims to:

✅ Predict cancellation probability before check-in date  
✅ Identify high-risk booking patterns  
✅ Enable data-driven overbooking strategies  
✅ Optimize resource allocation and staff planning  

### Central Question

> *"How can we anticipate and reduce client cancellation rates to optimize our reservation management?"*

---

## 📊 Dataset

![Data Overview](images/03_data_overview.png)

**Source**: Hotel booking demand dataset

**Scope:**
- **119,390 records** from two hotel types (City Hotel & Resort Hotel)
- **32 features** including:
  - Temporal data (arrival dates, lead time, stays duration)
  - Booking information (adults, children, babies count)
  - Customer behavior (previous cancellations, bookings history)
  - Market data (segment, distribution channel, deposit type)
  - Target variable: `is_canceled` (binary classification)

---

## 🔬 Methodology

### Project Workflow (3 Phases)

![Project Plan](images/04_project_plan.png)

### Phase 1️⃣: Data Preparation

![Data Cleaning](images/06_data_cleaning.png)

**Steps executed:**
- ✅ Missing values handling and imputation
- ✅ Outlier detection and treatment
- ✅ Duplicate removal
- ✅ Feature correlation analysis
- ✅ Data type standardization
- ✅ Train-test split (80/20 stratified)

### Phase 2️⃣: Exploratory Data Analysis

![Seasonal Analysis](images/05_seasonal_analysis.png)

**Key Findings:**

📈 **Seasonal Patterns Identified:**
- City Hotels: **40% cancellation rate in Winter**
- Resort Hotels: **32% cancellation rate in Summer**
- Spring shows balanced rates across both hotel types

🔍 **Critical Features:**
- Lead time (booking advance)
- Previous cancellation history
- Deposit type
- Market segment

### Phase 3️⃣: Model Development & Evaluation

Six machine learning algorithms were trained and compared:

#### 1. Logistic Regression (Baseline)
![Logistic Regression](images/07_logistic_regression.png)
- **Accuracy**: 81.5%
- Simple, interpretable baseline model

#### 2. K-Nearest Neighbors (KNN)
![KNN Results](images/08_knn.png)
- **Accuracy**: 93.7%
- Distance-based classification

#### 3. Decision Tree Classifier
![Decision Tree](images/09_decision_tree.png)
- **Accuracy**: 95.1%
- Highly interpretable, rule-based

#### 4. Random Forest (Ensemble)
![Random Forest](images/10_random_forest.png)
- **Accuracy**: 96.6%
- Strong performance, reduced overfitting

---

## 📈 Results

### Model Performance Comparison

![Model Comparison](images/11_model_comparison.png)

| Algorithm           | Accuracy | Precision | Recall | F1-Score |
|---------------------|----------|-----------|--------|----------|
| **LightGBM** ⭐      | **96.9%** | 0.969    | 0.969  | 0.969    |
| Random Forest       | 96.6%    | 0.966    | 0.966  | 0.966    |
| Decision Tree       | 95.1%    | 0.951    | 0.951  | 0.951    |
| KNN                 | 93.7%    | 0.937    | 0.937  | 0.937    |
| AdaBoost            | 81.6%    | 0.816    | 0.816  | 0.816    |
| Logistic Regression | 81.5%    | 0.815    | 0.815  | 0.815    |

### Winner: LightGBM 🏆

**Why LightGBM performed best:**
- Gradient boosting optimization
- Efficient handling of large datasets
- Robust to overfitting
- Fast training and prediction

---

## 💻 Prototype & Implementation

![Application Prototype](images/12_prototype.png)

**Delivered Solution:**
- Interactive web interface for real-time predictions
- User-friendly dashboard for hotel managers
- Data visualization and analytics tools
- Model comparison capabilities

---

## 🛠️ Technical Stack

**Data Processing & Analysis:**
- Python 3.8+
- Pandas, NumPy
- Data cleaning & feature engineering

**Machine Learning:**
- Scikit-learn (models & evaluation)
- LightGBM (gradient boosting)
- Cross-validation & hyperparameter tuning

**Visualization:**
- Matplotlib
- Seaborn
- Statistical plotting

**Development Environment:**
- Jupyter Notebooks
- Git version control

---

## 💡 Key Insights

### Business Recommendations

**1. Seasonal Strategy:**
- 🌨️ **Winter**: Implement flexible cancellation policies for City Hotels
- ☀️ **Summer**: Secure Resort bookings with deposit requirements
- 🍂 **Spring/Fall**: Optimize pricing for stable demand periods

**2. Risk Mitigation:**
- Flag bookings with long lead times (>6 months)
- Monitor customers with previous cancellation history
- Require deposits for high-risk segments

**3. Operational Planning:**
- Adjust staffing based on predicted cancellation rates
- Implement dynamic pricing strategies
- Develop targeted retention campaigns

---

## 🚀 Future Enhancements

![Future Perspectives](images/13_future_perspectives.png)

**Planned Improvements:**

1. **🌐 Enhanced Web Application**
   - Advanced comparison interface for hotel managers
   - Real-time prediction dashboard
   - Interactive data exploration tools

2. **👥 B2B Platform**
   - Multi-hotel portfolio management
   - Benchmarking and competitive analysis
   - API integration for booking systems

3. **🔄 Continuous Learning**
   - Automated model retraining pipeline
   - Performance monitoring and alerting
   - A/B testing framework for strategies

---

## 📚 Documentation

**Full Technical Presentation:**  
📄 [View Complete PDF](docs/presentation.pdf)

**Includes:**
- Detailed methodology
- Complete statistical analysis
- Technical implementation details
- Extended results and visualizations

---

## 📜 License & Usage

**Code & Models**: Private - All Rights Reserved  
**Showcase Repository**: Demonstration purposes for portfolio

⚠️ This repository contains documentation and visualizations only. Source code is proprietary.

---

## 🎓 Academic Context

**Program**: CF2M / Digital City - Formation Développeur IA  
**Project Type**: Final Academic Project  
**Completion Date**: 2024-2025  
**Focus**: Machine Learning, Data Analysis, Full-Stack Development

---

## 👤 Author

**Florence Jaymes**  
AI Engineer | Data Analyst | Full-Stack Developer

Specialized in machine learning, web development, data analysis, and DevOps solutions.

**Connect with me:**

**Connect with me:**
- 🌐 [Portfolio](https://portfolio-v2-eight-mauve.vercel.app)
- 💻 [GitHub](https://github.com/flow3flow)
- 💼 [LinkedIn](https://www.linkedin.com/in/florence-jaymes)
- 📧 [Email](mailto:florence.jaymes@gmail.com)

---

## 🤝 Contact

Interested in discussing this project or exploring collaboration opportunities?

📩 Feel free to reach out via [LinkedIn](https://www.linkedin.com/in/florence-jaymes) or [Email](mailto:florence.jaymes@gmail.com)

---

<p align="center">
  <b>Built with analytical rigor, technical excellence, and business insight</b>
</p>

<p align="center">
  <sub>Data Science • Machine Learning • Python • Business Intelligence</sub>
</p>
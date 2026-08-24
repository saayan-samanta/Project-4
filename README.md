# 📱 Mobile Price Prediction & Feature Engineering

> **Transforming raw smartphone specifications into meaningful features for accurate and data-driven price prediction.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

The **Mobile Price Prediction & Feature Engineering** project focuses on analyzing smartphone specifications and engineering meaningful features to predict the **price of mobile phones**.

The project transforms raw smartphone attributes such as RAM, memory, battery, camera, processor, and brand into informative features that can help machine learning models understand the relationship between **smartphone specifications and pricing**.

The main objective is to build a data-driven system that can support **pricing strategy, product positioning, and business decision-making**.

---

## 🎯 Objectives

- Analyze smartphone specifications and their relationship with price.
- Clean and preprocess the mobile phone dataset.
- Extract meaningful information from existing features.
- Create new domain-specific features through **Feature Engineering**.
- Analyze important factors influencing smartphone prices.
- Train and compare multiple machine learning models.
- Identify the best-performing model for price prediction.
- Derive useful business insights from the model results.

---

## 📂 Dataset

The dataset contains smartphone information such as:

| Feature | Description |
|---|---|
| Model | Smartphone model name |
| Memory | Internal storage capacity |
| RAM | RAM capacity |
| Battery | Battery capacity |
| Rear Camera | Rear camera specification |
| Front Camera | Front camera specification |
| AI Lens | AI camera capability |
| Mobile Height | Physical height of the smartphone |
| Processor | Processor information |
| Brand | Smartphone manufacturer |
| Price | Smartphone selling price |

---

# ⚙️ Feature Engineering

Feature engineering was one of the most important stages of this project.

Instead of relying only on raw features, several meaningful features were created to better represent smartphone capabilities.

### 🔹 1. Brand Extraction

The **brand name was extracted from the smartphone model** to capture the effect of brand reputation and market positioning on price.

> Brand plays a crucial role in smartphone pricing.

---

### 🔹 2. Processor Brand

Processor information was processed to extract the **processor manufacturer/brand**, helping the model distinguish between different processor ecosystems.

---

### 🔹 3. Total Camera MP

A new feature was created by combining the rear and front camera specifications:

```python
Total Camera MP = Rear Camera MP + Front Camera MP
```
---

# 🤖 Machine Learning Model Development

After completing data preprocessing and feature engineering, multiple **Machine Learning regression models** were trained to predict smartphone prices.

The objective was to compare different algorithms and identify the model that provides the most accurate and reliable price predictions.

---

## 🧠 Models Implemented

The following regression algorithms were trained and evaluated:

### 1. 📈 Linear Regression

Used as a **baseline model** to understand the linear relationship between smartphone features and price.

**Advantages:**
- Simple and interpretable
- Fast to train
- Useful as a baseline for comparison

---

### 2. 👥 K-Nearest Neighbors (KNN)

KNN predicts the price of a smartphone based on the prices of similar smartphones in the feature space.

**Advantages:**
- Simple and intuitive
- Works well when similar products have similar prices

**Consideration:**
- Sensitive to feature scaling
- Prediction can become expensive with larger datasets

---

### 3. 🌳 Decision Tree Regressor

Decision Tree learns a series of decision rules based on smartphone specifications to predict price.

**Advantages:**
- Easy to interpret
- Captures non-linear relationships
- Does not require feature scaling

---

### 4. 🌲 Random Forest Regressor

Random Forest combines multiple decision trees to produce a more robust and accurate prediction.

**Advantages:**
- Handles non-linear relationships effectively
- Reduces overfitting compared with a single decision tree
- Provides feature importance
- Performs well with mixed and engineered features

---

# 📊 Model Evaluation

The models were evaluated using three key metrics:

### MAE – Mean Absolute Error ↓

Measures the average absolute difference between the actual and predicted prices.

**Lower MAE = Better performance**

---

### RMSE – Root Mean Squared Error ↓

Measures prediction error while giving greater weight to larger errors.

**Lower RMSE = Better performance**

---

### R² Score ↑

Measures how well the model explains the variation in smartphone prices.

**Higher R² = Better performance**

---

## 🏆 Model Comparison

| Model | MAE ↓ | RMSE ↓ | R² Score ↑ |
|---|---:|---:|---:|
| 🥇 **Random Forest** | **1193.58** | **2713.04** | **0.8739** |
| KNN | 2154.12 | 3301.57 | 0.8132 |
| Decision Tree | 1726.41 | 3397.04 | 0.8023 |
| Linear Regression | 2672.80 | 4022.11 | 0.7228 |

---

# 🥇 Best Performing Model

### Random Forest Regressor

**Random Forest achieved the best overall performance among the tested models.**

- ✅ Lowest **MAE**
- ✅ Lowest **RMSE**
- ✅ Highest **R² Score**
- ✅ Captures complex and non-linear relationships
- ✅ Works effectively with engineered features
- ✅ Provides useful **feature importance insights**

With an **R² score of 0.8739**, the model explains a large proportion of the variation in smartphone prices.

---

# 🔍 Feature Importance Analysis

Feature importance from the Random Forest model was analyzed to understand which factors contribute most to smartphone pricing.

### Key Findings

- 📷 **Camera-related features** have a strong influence on smartphone prices.
- 🔋 **Battery-related features** contribute significantly to price prediction.
- 🏷️ **Brand plays a crucial role** in determining smartphone prices.
- 💾 **Memory-related features** provide important pricing information.
- ⚙️ **Processor and performance characteristics** also influence pricing.
- 📱 **Physical characteristics** contribute to price but have comparatively less influence than internal hardware specifications.
- 🎮 Derived categories such as **Gaming Phone** and **Camera Phone** provide additional information but have relatively lower individual importance.

---

# 🔄 End-to-End Machine Learning Pipeline

```text
Raw Smartphone Dataset
          ↓
     Data Cleaning
          ↓
   Exploratory Data Analysis
          ↓
   Feature Engineering
          ↓
    Outlier Treatment
          ↓
   Feature Selection
          ↓
 Categorical Encoding
          ↓
    Data Standardization
          ↓
     Train-Test Split
          ↓
 ┌────────┬────────┬────────────┬──────────────┐
 ↓        ↓        ↓            ↓
Linear   KNN    Decision Tree  Random Forest
 ↓        ↓        ↓            ↓
 └────────┴────────┴────────────┴──────────────┘
                    ↓
            Model Evaluation
                    ↓
          Feature Importance
                    ↓
          Business Insights
```
---

# 👨‍💻 Author

## Saayan Samanta

Computer Science & Engineering Student

### Areas of Interest

- Data Science
- Artificial Intelligence
- Machine Learning
- Business Intelligence
- Software Development

📧 Email: saayansamanta2003@gmail.com

🐙 GitHub: https://github.com/SAAYAN-SAMANTA

🔗 LinkedIn: https://www.linkedin.com/in/saayan-samanta-103788261/

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

Feedback, suggestions, and contributions are always welcome.

---

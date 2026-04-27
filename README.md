# 🌱 ML Irrigation Level Predictor  
**Kaggle Playground Series S6E4 - Multiclass Classification**

A machine learning project that predicts irrigation needs (**Low, Medium, High**) using agricultural and environmental data. This project demonstrates a complete ML pipeline from preprocessing to model evaluation and Kaggle submission.

---

## 📌 Problem Overview
Efficient irrigation is essential for sustainable agriculture. The goal of this project is to classify irrigation needs based on environmental and crop-related features.

- **Problem Type:** Multiclass Classification  
- **Classes:** Low, Medium, High  
- **Evaluation Metric:** Accuracy  

---

## 📊 Dataset Insights
- **Training Samples:** 630,000  
- **Test Samples:** 270,000  
- **Features:** 19  
- **Missing Values:** None  

### Class Distribution
- Low: 58.7%  
- Medium: 38.0%  
- High: 3.3% (imbalanced)

---

## ⚙️ Data Preprocessing

### Encoding
Label Encoding applied to categorical features:
- Soil_Type  
- Crop_Type  
- Crop_Growth_Stage  
- Season  
- Irrigation_Type  
- Water_Source  
- Mulching_Used  
- Region  

### Feature Scaling
- StandardScaler used  
- Ensured normalized feature values  

### Train Split
- 80/20 split  
- Stratified to preserve class distribution  

---

## 🧠 Models & Performance

| Model               | Accuracy |
|--------------------|---------|
| Decision Tree       | 98.54%  |
| Naive Bayes         | 82.76%  |
| Logistic Regression | 74.88%  |
| K-Means             | 68.67%  |
| **Random Forest**   | **98.59%** |

---

## 🏆 Final Model: Random Forest
- **n_estimators:** 200  
- **max_depth:** 20  
- **Validation Accuracy:** 98.59%  

### Why Random Forest?
- Handles non-linear relationships  
- Robust to class imbalance  
- Reduces overfitting  
- Provides feature importance  

---

## 📈 Key Insights
- **Crop_Growth_Stage (31%)** and **Soil_Moisture (27%)** are the most important features  
- Together contribute over **58%** of model decisions  

---

## 🔄 Cross Validation
- **5-Fold CV:** ~98.5% – 98.6% accuracy  
- **LOOCV (subset):** ~98% accuracy  

---

## ❌ Failed Approaches
- Logistic Regression → Poor for non-linear data  
- K-Means → Not suitable for classification  
- Naive Bayes → Assumption of independence violated  

---

## 🏅 Kaggle Performance
- **Score:** 0.95575  

---

# Run notebook

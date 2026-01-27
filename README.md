# COFFEE-TALKIE ☕

## 📌 Project Overview
**COFFEE-TALKIE** is a data science and machine learning project focused on building a coffee recommendation system using product data from e-commerce platforms.

**Purpose:**  
This project aims to develop a **web-based coffee recommendation system** that allows users to generate **coffee profiles based on their preferences**.  
The **TF-IDF (Term Frequency–Inverse Document Frequency)** method is utilized to deliver **relevant and personalized coffee recommendations** for each user profile.

---

## 🧠 Problem Background
With the rapid growth of coffee products available on e-commerce platforms, users often struggle to find coffee that truly matches their taste preferences.  
Product descriptions are diverse, unstructured, and subjective, making manual comparison inefficient.

This project addresses the problem by applying **text-based feature extraction (TF-IDF)** and similarity analysis to recommend coffee products that best align with user-defined preferences.

---

## 🎯 Project Objectives
- Build a content-based coffee recommendation system  
- Generate personalized coffee profiles from user preferences  
- Apply TF-IDF for text vectorization  
- Compute similarity between coffee products  
- Prepare the system logic for web-based deployment  

---

## 📂 Repository Structure
```
.
├── README.md                        # Project documentation
├── decision_rules.py                # Business logic & decision rules
├── eda.ipynb                       # Exploratory Data Analysis notebook
├── feature_engineer_modeling.ipynb # Feature engineering & modeling notebook
├── feature_engineered_dataset.csv  # Processed dataset for modeling
└── tokopedia_products_ready.csv    # Raw / cleaned Tokopedia coffee data
```

---

## 📊 Data Description
The project uses coffee product data collected from an e-commerce platform.

- **tokopedia_products_ready.csv**  
  Contains cleaned coffee product data including names, descriptions, and attributes.

- **feature_engineered_dataset.csv**  
  Dataset that has undergone feature engineering and is ready for modeling and recommendation.

---

## ⚙️ Methodology
1. Data Collection & Cleaning  
2. Exploratory Data Analysis (EDA)  
3. Text Preprocessing  
4. Feature Engineering  
5. TF-IDF Vectorization  
6. Similarity Calculation  
7. Decision Rules Implementation  
8. Recommendation Generation  

---

## 🧪 Techniques Used
- Content-Based Recommendation System  
- TF-IDF Vectorization  
- Cosine Similarity  
- Rule-Based Filtering  

---

## 🛠️ Tech Stack
- Python  
- Jupyter Notebook  
- pandas  
- numpy  
- scikit-learn  
- matplotlib  

---

## 🚀 Future Work
- Deploy the recommendation system as a full web application  
- Improve recommendation quality with hybrid models  
- Add user interaction and feedback loop  
- Integrate real-time product data  

---

## 👤 Author
**Ghozie Ikhsan Fairuz**

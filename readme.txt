# Legal Clause Risk Classification using NLP & Machine Learning

## 📌 Project Overview
This project focuses on analyzing legal contract clauses and automatically classifying them into **risk levels (Low, Medium, High)** using **Natural Language Processing (NLP)** and **Machine Learning** techniques.

Legal documents often contain repetitive and complex clauses. Manual risk assessment is time-consuming and error-prone. This project demonstrates how data science can assist legal teams by identifying high-risk clauses efficiently.

## 🎯 Objectives
- Perform **Exploratory Data Analysis (EDA)** on legal clauses
- Analyze **clause types, text length, and word distribution**
- Map clause types to **risk levels**
- Build and compare **multiple ML models**
- Select the **best-performing model** for risk classification


## 🧾 Dataset Description
The dataset contains legal contract clauses with the following key columns:
- `document_id` – Unique document identifier  
- `clause_type` – Type of legal clause  
- `text` – Clause text  
- `risk_level` – Assigned risk category (Low / Medium / High)



## 🔍 Exploratory Data Analysis (EDA)
The following analyses were performed:
- Clause type frequency distribution  
- Text length and word count distribution  
- Average clause length per clause type  
- Duplicate clause detection  
- Risk level distribution  
- Clause types vs risk level heatmap  
- WordClouds for each risk category  



## ⚙️ Feature Engineering
- Converted text into numerical features using **TF-IDF Vectorization**
- Created a **risk score** for numerical analysis
- Handled **class imbalance** using stratified sampling and class weights



## 🤖 Models Implemented
The following models were trained and evaluated:
- Logistic Regression (with class balancing)
- Naive Bayes
- Random Forest
- Linear Support Vector Classifier (SVC)

### 📊 Evaluation Metric
- **Weighted F1-score** (chosen due to class imbalance)



## 🏆 Best Model
**Logistic Regression** performed the best overall, achieving the highest weighted F1-score while maintaining interpretability and stability on high-dimensional text data.

---

## 📌 Key Insights
- Most clauses fall under **Low risk**, indicating heavy class imbalance
- High-risk clauses are generally **longer and more detailed**
- Certain clause types (Termination, Liability) consistently map to higher risk
- Logistic Regression is well-suited for legal NLP tasks with TF-IDF features

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- NLP (TF-IDF, WordCloud)

---

## 🚀 Future Improvements
- Use **advanced NLP models** (BERT / Legal-BERT)
- Apply **SMOTE or data augmentation**
- Deploy as a **web app** using Streamlit or Flask
- Add explainability using **SHAP / LIME**

---

## 👨‍💻 Author
**Kanan**  
Data Science | Machine Learning | NLP  

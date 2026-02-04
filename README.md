# Fake and True News Detection using Machine Learning

##Project Overview
This project aims to combat misinformation by automating the detection of fake news articles. Using **Natural Language Processing (NLP)** and **Machine Learning**, the system classifies news content as either "Real" or "Fake" with high precision.

## Workflow & Methodology

### 1. Data Preprocessing
* **Source:** Kaggle Fake and Real News Dataset.
* **Cleaning:** Text lowercasing, removal of HTML tags, punctuation, and stopwords.
* **Lemmatization:** Converting words to their base form for better analysis.

### 2. Feature Engineering
* **Vectorization:** Used **TF-IDF** (Term Frequency-Inverse Document Frequency) with 5,000 max features to convert text into numerical vectors.

### 3. Model Architecture
* **Algorithm:** Logistic Regression.
* **Train/Test Split:** 80% Training, 20% Testing.
* **Explainability:** Integrated **SHAP (SHapley Additive exPlanations)** to interpret model decisions and identify keywords influencing predictions.

### 4. Key Results
* **Training Accuracy:** 99.06%
* **Test Accuracy:** 98.70%
* **F1-Score:** 0.99 for both classes.

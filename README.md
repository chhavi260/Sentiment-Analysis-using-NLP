# 💻 CodTech Internship – Task 4: Sentiment Analysis using NLP

## 🧑‍🎓 Intern Details
- **Name:** Chhavi Chhonker  
- **Intern ID:** CT04DZ1916  
- **Batch Duration:** 4 Weeks  
- **Mentor Name:** Neela Santhosh Kumar  
- **College:** CMR Engineering College  
- **Domain:** Data Analysis  

---

## 📘 Task Description
The goal of this task was to build a **Sentiment Analysis model** using Natural Language Processing (NLP) techniques.  
The model classifies text as **positive** or **negative** based on the sentiment expressed.  

I used the **IMDB Movie Reviews Dataset** (50,000 reviews) to train and evaluate the model.  
This dataset contains an equal number of positive and negative reviews, making it ideal for binary classification.  

---

## 🛠 Tools and Libraries Used
- **Language:** Python  
- **Libraries:** Pandas, NLTK, Scikit-learn, Matplotlib, Seaborn  
- **Platform:** Google Colab  
- **Dataset Source:** Kaggle – IMDB Dataset of 50K Movie Reviews  

---

## 🔹 Methodology

### 1. Data Loading and Exploration
- Loaded dataset from Kaggle using **KaggleHub**  
- Verified dataset shape, column names, sentiment distribution, and missing values  

### 2. Text Preprocessing
- Converted all text to lowercase  
- Removed HTML tags and punctuation  
- Removed stopwords  
- Lemmatized words for normalization  

### 3. Feature Extraction
- Used **TF-IDF Vectorization** (max 5000 features) to convert text into numerical format  

### 4. Model Training
- Algorithm: **Logistic Regression**  
- Train/Test Split: **80% / 20%**  

### 5. Evaluation
- **Accuracy:** 88.9%  
- Precision & Recall: Balanced for both classes  
- Generated Confusion Matrix and Classification Report  

---

## 📊 Results

**Accuracy:** `88.9%`  

**Insights:**
- Model performs equally well for both positive and negative reviews  
- Slightly more false negatives than false positives  
- Text preprocessing significantly improved accuracy  

---


Output:

<img width="526" height="394" alt="Image" src="https://github.com/user-attachments/assets/f4f0d64e-7b85-4018-ab44-d9ba25e729ec" />

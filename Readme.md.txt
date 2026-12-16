# 📧 Email Spam Detector

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Deployed-FF4B4B?logo=streamlit&logoColor=white)

A Machine Learning and Natural Language Processing (NLP) web application that classifies emails and messages as Spam or Ham (legitimate). Built with Scikit-Learn and deployed using Streamlit for real-time predictions.

## 🚀 Live Demo
[Click here to view the live Streamlit App] -->(e-mailspamdetector-cocg7bykudj3nfnbuw28pj.streamlit.app)

---

## ✨ Key Features
* Real-Time Classification: Paste any email or message content into the web interface to instantly check whether it is Spam or Ham.
* NLP Preprocessing Pipeline: Cleans raw text via lowercasing, tokenization, special character/punctuation removal, stop-word filtering, and stemming.
* TF-IDF Vectorization: Converts processed text into numerical feature vectors weighted by term importance.
* High-Precision Model Selection: Benchmarked multiple classifiers with a primary focus on Precision to ensure legitimate emails are not falsely flagged as spam.

---

## 🧠 Machine Learning Pipeline & Model Comparison

Multiple supervised classification algorithms were trained and evaluated on Accuracy and Precision:

| Algorithm | Code | Accuracy | Precision |
| :--- | :---: | :---: | :---: |
| Multinomial Naive Bayes | MNB | 97.29% | 99.19% |
| Support Vector Classifier | SVC | 97.67% | 95.48% |
| Logistic Regression | LSG | 94.68% | 86.88% |
| Random Forest Classifier | RFC | 97.19% | 97.54% |
| K-Nearest Neighbors | KNC | 91.68% | 100% |
| Decision Tree Classifier | DTC | 93.32% | 82.75% |


---

## 🛠️ Tech Stack
* Language: Python
* Data Manipulation: Pandas, NumPy
* NLP & Machine Learning: NLTK, Scikit-Learn
* Frontend & Deployment: Streamlit, Streamlit Community Cloud

---

## 📂 Project Structure
├── app.py                  # Streamlit web application script
├── spam-detection.ipynb    # Jupyter Notebook with EDA, preprocessing, and model training
├── vectorizer.pkl          # Saved TF-IDF Vectorizer
├── mnb.pkl               # Saved trained classification model
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
---

## ⚙️ Run Locally

1. Clone the repository:
  
   git clone [https://github.com/your-username/email-spam-detector.git](https://github.com/your-username/email-spam-detector.git)
   cd email-spam-detector
   
2. Install dependencies:
  
   pip install -r requirements.txt
   
3. Launch the Streamlit app:
  
   streamlit run app.py
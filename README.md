# 🎓 Student Feedback Sentiment Analysis

## 📌 Overview
This project performs sentiment analysis on student feedback collected across different aspects of academics such as teaching, course content, examination, lab work, library facilities, and extracurricular activities.

The goal is to classify feedback as positive or negative using Natural Language Processing (NLP) and Machine Learning techniques.

---

## 🎯 Objectives
- Analyze textual feedback from students
- Convert text data into numerical features using TF-IDF
- Build a classification model to predict sentiment
- Identify patterns in student opinions

---

## 📊 Dataset
The dataset contains student feedback in text form along with sentiment labels.

### Features:
- Teaching Feedback
- Course Content Feedback
- Examination Feedback
- Lab Work Feedback
- Library Facilities Feedback
- Extracurricular Activities Feedback

Each feedback is labeled as:
- **1 → Positive**
- **-1 → Negative**

---

## 🛠️ Technologies Used
- Python 🐍
- Pandas & NumPy
- NLTK (Text Processing)
- Scikit-learn
- Jupyter Notebook

---

## 🔍 Data Preprocessing
- Text cleaning (removing special characters)
- Stopword removal
- Lemmatization using NLTK
- Combining multiple feedback columns into a single dataset

---

## ⚙️ Model Used
- **TF-IDF Vectorizer**
- **Linear Support Vector Machine (LinearSVC)**

---

## 📈 Workflow
1. Load dataset
2. Merge feedback columns
3. Clean and preprocess text
4. Convert text → TF-IDF features
5. Train-test split
6. Train SVM model
7. Evaluate performance

--- 📁 Project Structure

├── FINALDATASET.csv
├── FINALNOTEBOOK.ipynb
├── README.md



---## ▶️ How to Run
1. Clone the repository:
```bash
git clone https://github.com/lek2345/Student-Feedback-Sentiment-Analysis.git
Install dependencies:
pip install pandas numpy scikit-learn nltk
Run the notebook:
jupyter notebook FINALNOTEBOOK.ipynb





## 📁 Project Structure

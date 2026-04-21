# 📊 Sentiment Analysis Web App (Python + ML + Flask)

## 🚀 Project Overview

This project is a **Sentiment Analysis Web Application** built using:

* Natural Language Processing (NLP)
* Machine Learning (Logistic Regression)
* Flask (Web Interface)

It analyzes user input text and predicts whether the sentiment is:

* 😊 Positive
* 😠 Negative

The model is trained on real text data from the novel **Emma by Jane Austen** (Project Gutenberg).

---

## 🧠 Features

* 📚 Real-world dataset (Jane Austen text)
* 🧹 Text preprocessing (cleaning, tokenization, stopword removal)
* 🤖 Machine Learning model (Logistic Regression)
* 🔍 Automatic sentiment labeling using VADER
* 🌐 Web interface using Flask
* ⚡ Real-time sentiment prediction

---

## 🏗️ Project Workflow

1. **Data Collection**

   * Text fetched from Project Gutenberg using `requests`

2. **Data Preprocessing**

   * Convert text to lowercase
   * Remove punctuation
   * Tokenization using NLTK
   * Remove stopwords

3. **Feature Engineering**

   * Convert text into numerical form using **TF-IDF**

4. **Model Training**

   * Logistic Regression classifier
   * Train-test split for evaluation

5. **Web Deployment**

   * Flask app to take user input and show prediction

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/sentiment-analysis-app.git
cd sentiment-analysis-app
```

### 2. Install dependencies

```bash
pip install pandas nltk matplotlib scikit-learn wordcloud requests flask
```

👉 If using specific Python version:

```bash
python -m pip install pandas nltk matplotlib scikit-learn wordcloud requests flask
```

---

## ▶️ Run the Project

```bash
python sentiment_analysis.py
```

Then open your browser:

```
http://127.0.0.1:5000
```

---

## 🖥️ Usage

1. Enter any text in the input box
2. Click **Analyze**
3. View sentiment result instantly

---

## 📊 Example

| Input                 | Output      |
| --------------------- | ----------- |
| "I love this project" | 😊 Positive |
| "This is terrible"    | 😠 Negative |

---

## ⚠️ Notes

* The model uses **auto-labeling (VADER)**, so accuracy may vary
* For better performance, use labeled datasets (IMDB, Twitter)
* Python 3.10/3.11 is recommended (3.14 may cause issues)

---

## 🔮 Future Improvements

* 🧠 Deep Learning (LSTM / BERT)
* 🌐 Deploy on cloud (Render / Heroku)
* 📊 Add dashboard & analytics
* 🎨 Improve UI design

---

## 👨‍💻 Author

Kironjyoti Deb

---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!

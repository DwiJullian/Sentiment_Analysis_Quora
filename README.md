# 💬 Sentiment_Analysis_Quora

**Sentiment_Analysis_Quora** is a Natural Language Processing (NLP) project that performs sentiment analysis on user reviews of the Quora application.

This project focuses on analyzing how users express their opinions about Quora based on real review data collected from the Google Play Store.

---

# 🎯 Background

Quora is considered one of the most insightful social media platforms because users tend to share:

* Thoughtful opinions
* Personal experiences
* In-depth discussions

Unlike many other platforms, Quora discussions are often experience-based and reflective.

This project was created to analyze how users emotionally respond to the platform through sentiment classification.

---

# 🧠 Project Objective

* Collect user reviews of Quora from the Google Play Store
* Perform text preprocessing and cleaning
* Classify reviews into sentiment categories:

  * **Positive**
  * **Neutral**
  * **Negative**
* Analyze the distribution of user sentiment

---

# 📥 Data Collection

The dataset was collected directly from the **Google Play Store** using an available scraping library in Python.

The collected data consists of user reviews of the Quora mobile application.

---

# 🔧 Data Preprocessing

Several preprocessing steps were applied to prepare the text data:

* Text cleaning
* Lowercasing
* Removing punctuation
* Removing stopwords
* Tokenization
* (Optional) Stemming or lemmatization

These steps were necessary to improve model performance and reduce noise in the dataset.

---

# 📊 Sentiment Distribution

After preprocessing and labeling, the dataset distribution is as follows:

| Label    | Count |
| -------- | ----- |
| Neutral  | 1777  |
| Positive | 715   |
| Negative | 60    |

### Observations:

* The dataset is **imbalanced**, with Neutral sentiment dominating.
* Negative reviews represent the smallest portion.
* This imbalance may affect model performance and evaluation.

---

# 🤖 Modeling Approach

The sentiment classification process includes:

1. Text preprocessing
2. Feature extraction (e.g., TF-IDF or similar vectorization method)
3. Training a classification model
4. Evaluating performance

The model aims to distinguish between neutral, positive, and negative sentiment effectively.

---

# 📌 Project Status

✅ Data collected from Google Play Store
✅ Text preprocessing completed
✅ Sentiment distribution analyzed
❌ No production deployment

This project focuses on model experimentation and sentiment analysis exploration.

---

# 💡 Key Insights

* Most users express **neutral opinions**, indicating balanced or informative feedback.
* Positive sentiment is significantly present, reflecting user appreciation.
* Negative sentiment is relatively low, suggesting generally favorable perception of Quora.

---

# 🚀 Future Improvements

* Handle class imbalance (e.g., resampling techniques)
* Experiment with deep learning models (LSTM, BERT)
* Perform aspect-based sentiment analysis
* Deploy as a sentiment monitoring dashboard
* Compare sentiment trends over time

---

# 🧾 Conclusion

Sentiment_Analysis_Quora demonstrates how NLP techniques can be applied to real-world user reviews to better understand public perception of a social media platform.

This project highlights:

* Practical data collection from app marketplaces
* Real-world text preprocessing challenges
* The impact of class imbalance in sentiment classification

It serves as a foundation for more advanced sentiment and opinion mining systems.

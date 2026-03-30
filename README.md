# 🏺Text and Social Analytics Project
> **An end-to-end NLP pipeline: Scraping dynamic e-commerce data, preprocessing text, and building a sentiment classification model for brand loyalty tracking.**

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Selenium](https://img.shields.io/badge/Scraping-SeleniumBase-red.svg)
![NLP](https://img.shields.io/badge/NLP-NLTK%20%7C%20Scikit--Learn-green.svg)
![Data](https://img.shields.io/badge/Data-CSV-orange.svg)

## 🌟 Project Overview
This project focuses on extracting and analyzing customer sentiment for popular water bottle brands (**Owala, Stanley, Yeti, Hydro Flask**) from different e-commerce platforms (**Target, Amazon, Walmart, Stanley1913**). By leveraging automated web scraping and Natural Language Processing (NLP), the system identifies brand loyalty trends and specific product pain points to assist in executive-level decision-making.

---

## 🛠️ Technical Workflow

### 1. Data Acquisition (Web Scraping)
* **Library:** Selenium (via SeleniumBase).
* **The Challenge:** Target.com is a dynamic Single-Page Application (SPA) that employs anti-scraping measures, often returning **403 Forbidden** errors to standard HTTP requests. This makes BeautifulSoup not effective in this scenario.
* **The Solution:** Used Selenium to simulate authentic user behavior. The script automates page scrolling and interacts with the "Show More Reviews" JavaScript elements to extract a robust dataset of over 5,000 reviews.

### 2. Preprocessing Pipeline
To ensure high model accuracy, the raw text underwent a rigorous 10-step cleaning process:
* **Contraction Expansion:** Normalizing "can't" to "can not" to maintain semantic consistency.
* **Noise Removal:** Eliminating Unicode characters, HTML tags, and non-alphabetic symbols.
* **Tokenization & Normalization:** Lowercasing and removing high-frequency stop words.
* **Lemmatization:** Converting words to their dictionary roots (e.g., "kept" → "keep") so the model recognizes identical concepts.
* **N-Grams:** Implemented **Bigrams** to capture context-sensitive phrases like "not cold" or "leaks everywhere."

### 3. Text Classification & Sentiment Analysis
* **Engine:** Scikit-Learn TF-IDF Vectorizer & Logistic Regression.
* **Evaluation Strategy:** Utilized a 95/5 split (Dataset A for training, Dataset B for unseen validation).
* **Performance Metrics:** * **98% Recall for Positive Reviews:** Exceptional at identifying brand advocates.
    * **60% Recall for Negative Reviews:** Successfully captures the majority of complaints, providing a foundation for automated customer service triggers.

---

## 📂 Project Structure & Execution
Execute the notebooks in the following sequence to replicate the results:

1.  **`IT2394_01_244423Q_DataScraping.ipynb`**: Performs the Selenium-based extraction from Target.
2.  **`split.ipynb`**: Segregates the data into `raw_dataset_a.csv` and `test_dataset_b.csv`.
3.  **`IT2394_01_244423Q_preprocessing.ipynb`**: Cleans and lemmatizes the text for modeling.
4.  **`IT2394_01_244423Q_TextClassification.ipynb`**: Trains the sentiment engine and evaluates performance on unseen data.

---

## 📈 Key Insights & Business Recommendations

* **Brand Sentiment:** Analysis reveals a high density of positive reviews, indicating strong market loyalty for these "status" water bottle brands.
* **Contextual Accuracy:** Moving from Unigrams to Bigrams allowed the model to detect functional issues (like insulation failure) that single-word analysis missed.
* **Automated Quality Alerts:** Businesses should implement a real-time "Negative Sentiment Trigger." When the model predicts a negative review, the system can automatically notify the Product Quality team for immediate customer outreach, potentially preventing 1-star ratings on public forums.

---

## 🗃️ Dataset Registry
* `combined_dataset.csv`: The master file of all scraped reviews.
* `244423Q_cleaned_data.csv`: The final, lemmatized text used for training.
* `test_dataset_b.csv`: A strictly unseen 5% sample used to verify model generalization.

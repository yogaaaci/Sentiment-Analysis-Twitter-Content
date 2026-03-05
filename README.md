# Twitter Entity Sentiment Analysis (NLP Project)

This project explores **Sentiment Analysis using Natural Language Processing (NLP)** on a Twitter dataset.  
The goal of this project is to understand the **end-to-end NLP pipeline**, starting from raw text preprocessing, feature engineering, model training, and evaluation.

The project compares the performance of both **traditional machine learning models and deep learning models** for sentiment classification.

---

# Project Objectives

The main objectives of this project are:

- Learn the **complete NLP workflow**
- Perform **text preprocessing for noisy social media data**
- Convert text into numerical features using **TF-IDF**
- Train multiple models for sentiment classification
- Compare performance between **machine learning and deep learning approaches**

---

# Dataset

The dataset comes from Kaggle:

**Twitter Entity Sentiment Analysis**

Each row in the dataset contains:

| Column | Description |
|------|------|
| Tweet ID | Unique identifier of the tweet |
| Entity | Brand or topic mentioned in the tweet |
| Sentiment | Sentiment label |
| Tweet Content | Raw tweet text |

The sentiment labels include:

- Positive
- Negative
- Neutral

Since the data comes from Twitter, the text contains various informal elements such as:

- Emojis
- Mentions
- URLs
- Hashtags
- Slang and informal writing

This makes the dataset suitable for experimenting with real-world NLP preprocessing.

---

# NLP Pipeline

The project follows a typical NLP pipeline consisting of several stages.

## 1. Data Cleaning

The raw tweets are cleaned using multiple preprocessing steps:

- Convert text to lowercase
- Convert emojis into text representation
- Remove URLs
- Remove user mentions
- Remove hashtag symbols
- Remove punctuation
- Remove numbers

These steps help standardize the text before further processing.

---

## 2. Tokenization

The cleaned tweets are split into individual words (tokens).  
Tokenization allows the model to process text at the word level.

---

## 3. Stopword Removal

Common words that do not carry meaningful information are removed.

Examples include:

- the
- is
- and
- to
- of

Removing stopwords helps reduce noise in the dataset.

---

## 4. Lemmatization

Words are reduced to their base form to reduce vocabulary size.

Examples:

This step improves model generalization.

---

## 5. Text Vectorization

After preprocessing, the text is converted into numerical features using:

**TF-IDF (Term Frequency – Inverse Document Frequency)**

TF-IDF helps represent text in a way that highlights important words while reducing the influence of very common words.

---

# Data Splitting

The dataset is divided into two subsets:

- **Train set**
- **Test set**

A column called **Subset** is created in the dataset to identify whether each row belongs to the training or testing data.

---

# Models Used

Three different models are trained and evaluated.

## 1. XGBoost

XGBoost is a gradient boosting model that performs well on structured numerical features such as TF-IDF vectors.

Advantages:
- Fast training
- Strong baseline for many NLP classification tasks

---

## 2. LSTM (Long Short-Term Memory)

LSTM is a type of recurrent neural network designed to capture sequential relationships in text.

It is commonly used in NLP tasks where word order matters.

---

## 3. Bidirectional LSTM (BiLSTM)

BiLSTM processes text in **both directions**:

- Forward sequence
- Backward sequence

This allows the model to capture richer contextual information compared to a standard LSTM.

---

# Model Prediction

For each model, predictions are generated on the **test subset**.

Two additional columns are created for analysis:

- **Predicted Label** – The predicted sentiment class
- **Confidence Score** – The highest probability predicted by the model

This helps analyze not only the prediction but also **how confident the model is**.

---

# Model Evaluation

Several visualization techniques are used to evaluate the models:

### Training Performance

Line charts are used to visualize:

- Training accuracy
- Validation accuracy

This helps detect **overfitting or underfitting** during training.

---

### Model Comparison

A bar chart is used to compare the final performance of:

- XGBoost
- LSTM
- BiLSTM

---

### Confusion Matrix

Confusion matrices are generated for each model to analyze:

- Correct predictions
- Misclassified samples
- Class-level performance

---

# Conclusion

This project demonstrates the full workflow of building a sentiment analysis system using NLP techniques.

Both machine learning and deep learning models were implemented and compared.

However, during experimentation, the models show signs of **overfitting**, especially in the deep learning models. This indicates that the models may perform well on training data but struggle to generalize to unseen data.

Since the main goal of this project is **learning and experimentation with NLP**, the results provide useful insights into the challenges of building robust sentiment analysis systems.

---

# Future Work

Several improvements could be explored in future iterations of this project.

### 1. Reduce Dataset Bias

The dataset may contain class imbalance or entity-specific bias. Techniques that could help include:

- class balancing
- data augmentation
- stratified sampling

---

### 2. Improve Model Generalization

To reduce overfitting, future experiments could include:

- regularization techniques
- dropout tuning
- cross-validation
- hyperparameter optimization

---

### 3. Experiment with Modern NLP Models

More advanced transformer-based models could significantly improve performance:

- BERT
- RoBERTa
- DistilBERT
- Sentence Transformers

These models represent the current **state-of-the-art for many NLP tasks**.

---

### 4. Build a Deployment Pipeline

Future versions of this project could include model deployment, such as:

- building a REST API with **FastAPI**
- creating a simple web interface for sentiment prediction
- integrating the model into a real-time application

---

# Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib
- NLP preprocessing libraries

---

# Author

This project was built as part of a **personal learning journey in Natural Language Processing (NLP)** and machine learning experimentation.

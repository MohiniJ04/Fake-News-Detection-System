# Fake-News-Detection-System
Developed an LSTM-based Natural Language Processing model to automatically classify news articles as real or fake. 

Fake News Detection Using LSTM
Project Overview

This project implements a Fake News Detection system using Long Short-Term Memory (LSTM) networks. The model classifies news articles as Real or Fake based on their textual content. Leveraging NLP preprocessing and deep learning, this project demonstrates high accuracy and robust performance in identifying misinformation.

Dataset

Source: Fake and Real News Dataset - Kaggle

Content: News articles labeled as True (real) or Fake

Size: ~20,000+ samples

Columns used:

title – Article title

text – Main news content

label – 0 for Real, 1 for Fake

Preprocessing

Clean text: remove punctuation, numbers, special characters, lowercase conversion

Stopword removal

Tokenization to convert text to integer sequences

Padding sequences for consistent input length

Train-test split (typically 80-20)

Model Architecture

Embedding Layer: Converts words into dense vectors

LSTM Layer: Captures sequential dependencies in text

Dense Layer: Sigmoid activation for binary classification

Optimizer: Adam

Loss Function: Binary Crossentropy

Optimizations:

GPU acceleration for faster training

Reduced sequence length & batch size tuning

GRU tried as alternative to LSTM for faster execution

Performance Metrics
Metric	Value
Accuracy	99.91%
Precision	99.83%
Recall	100%
F1-Score	99.91%
ROC-AUC	1.00

Confusion Matrix:

True Positives: 2348

True Negatives: 2138

False Positives: 4

False Negatives: 0

Usage

Clone the repository

git clone <repository_link>
cd fake-news-detection-lstm


Install dependencies

pip install -r requirements.txt


Run the notebook or script

python fake_news_lstm.py


Evaluate the model with provided metrics and visualize results

Dependencies

Python 3.x

TensorFlow / Keras

Pandas, Numpy

Scikit-learn

Matplotlib / Seaborn

Results

Model demonstrates near-perfect accuracy and recall

Effectively distinguishes real vs fake news with zero missed fake cases

Visualizations include confusion matrix and ROC curve

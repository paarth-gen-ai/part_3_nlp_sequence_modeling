# Customer Support Sentiment Classification using NLP

## Project Overview

This project focuses on Natural Language Processing (NLP) and sequence modeling techniques for customer support sentiment classification.

The objective is to classify customer messages into one of three sentiment categories:

- positive
- neutral
- negative

The project demonstrates:
- text preprocessing
- text vectorization
- baseline NLP modeling
- sequence modeling concepts
- RNN/LSTM understanding
- attention and transformer reflections

-----------

# Task 1: Dataset Understanding

## Dataset Summary

Dataset File:
- `customer_support_text_classification.csv`

Target Column:
- `sentiment_label`

Input Text Column:
- `customer_message`

Additional Columns:
- `channel`
- `word_count`
- `urgent_flag`

The dataset contains customer support messages collected from different support channels.

The sentiment labels are:
- positive
- neutral
- negative

-------------

# Task 2: Text Preprocessing

The following preprocessing steps were applied:

- Lowercasing text
- Removing special characters and punctuation
- Tokenization
- Removing stopwords
- Converting text into numerical vectors
- Padding sequences for sequence models

These preprocessing steps help improve text consistency and model performance.

-----------

# Task 3: Text Vectorization

TF-IDF vectorization was used to convert text into numerical format.

Machine learning models cannot directly process raw text because mathematical operations require numerical input.

Text vectorization transforms words into numerical representations that models can learn from.

-------------

# Task 4: Baseline Model

A Logistic Regression model was built using TF-IDF features.

The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

-------------

# Task 5: Sequence Model Architecture

An LSTM-based sequence model was created using:
- Input sequence layer
- Embedding layer
- LSTM layer
- Dense output layer

The sequence model processes text word-by-word while learning contextual dependencies.

------------

# Task 6: Attention and Transformer Reflection

## Why RNNs Struggle with Long-Term Dependencies

RNNs process text sequentially and may forget earlier information when sequences become long. This causes difficulty in learning long-term dependencies.

## How LSTMs Help

LSTMs use memory cells and gating mechanisms to preserve important information over longer sequences.

## What Attention Solves

Attention allows models to focus on the most relevant words in a sequence instead of compressing all information into a single hidden state.

## Why Transformers are Important

Transformers process sequences in parallel and use self-attention mechanisms. They power modern NLP systems such as:
- ChatGPT
- BERT
- Gemini
- Claude

Transformers are highly effective for Generative AI and large language models.

---------------

# Results

The NLP pipeline successfully classified customer support messages into sentiment categories.

The project includes:
- TF-IDF vectorization
- Baseline classification model
- Sequence model architecture
- Evaluation metrics
- Sample predictions

----------------

# Repository Structure

```text
part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_evaluation.csv
    └── sample_predictions.txt
```

---

# Dataset Source

(https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing)
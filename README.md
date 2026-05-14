# Amazon Product Review Sentiment Analysis

## Overview
This project uses Natural Language Processing (NLP) to analyze Amazon product reviews and classify sentiment as positive, negative, or neutral.

It also includes similarity analysis between product reviews using spaCy word embeddings.

---

## Dataset
Amazon product reviews dataset including:
- Review text
- Ratings
- Product metadata

---

## Tools & Technologies
- Python
- spaCy (en_core_web_lg)
- spaCyTextBlob
- Pandas

---

## Methodology
- Text preprocessing (stopword removal, tokenization)
- Sentiment analysis using polarity scoring
- Classification into positive/negative/neutral
- Semantic similarity using word vectors

---

## Results
- Successfully classifies sentiment with rule-based NLP
- Demonstrates semantic similarity between reviews

---

## How to Run
```bash
python sentiment_analysis.py
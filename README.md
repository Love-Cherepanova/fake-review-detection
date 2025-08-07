# 💬 Fake Review Detector

A small project for detecting fake reviews using ML.

## What it does
- Review visualization (length, score, fake/real)
- Text vectorization via TF-IDF
- Combining text and numeric features
- Model training (RandomForest)
- PCA and t-SNE visualizations

## Features used
- Rating ("score", "score_combined")
- User activity ("user_review_count", "user_order_count")
- "text_length", "char_repeats", "review_probability"
- Review text ("content")

## Model
- "RandomForestClassifier"  
- TF-IDF (500 features)
- Accuracy + confusion matrix + classification report

## How to run
1. Clone the repo
2. Install required libraries (or use "requirements.txt")
3. Open "fake_review_model.ipynb" in Jupyter

## Visualizations
- Text length distribution
- Genuine vs Fake
- Text length vs Score
- PCA and t-SNE (2D)

## Target variable
"authenticity":  
"1" fake  
"0" real

## Stack
"pandas", "numpy", "sklearn", "matplotlib", "seaborn", "jupyter"

---

Wrote it for myself, but maybe someone will find it useful :)
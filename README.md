# IMDb Movie Review Sentiment Analysis

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning to classify IMDb movie reviews into Positive and Negative sentiments.

## Dataset

- **Source:** Kaggle
- **Dataset:** IMDb Dataset of 50K Movie Reviews
- **Link:** https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- TF-IDF Vectorization
- Multinomial Naive Bayes
- Joblib
- Jupyter Notebook

## Project Workflow

1. Load and explore the IMDb dataset.
2. Clean and preprocess movie reviews.
3. Perform tokenization and text normalization.
4. Convert text into numerical features using TF-IDF.
5. Split data into training and testing sets.
6. Train a Multinomial Naive Bayes classifier.
7. Evaluate using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix
8. Test the model using new movie reviews.
9. Save the trained model and TF-IDF vectorizer using Joblib.

## Model

**Multinomial Naive Bayes**

## Model Evaluation

- Accuracy: [Your result]
- Precision: [Your result]
- Recall: [Your result]
- F1-score: [Your result]

## Model Testing

The model was tested with new movie reviews, including positive, negative, negation and mixed-sentiment examples.

## Saved Files

- `naive_bayes_model.pkl`
- `tfidf_vectorizer.pkl`

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Open `sentiment_analysis.ipynb` in Jupyter Notebook and run the cells.

## Future Improvements

- Experiment with Logistic Regression and other classifiers.
- Explore n-grams and word embeddings.
- Improve handling of negation and mixed sentiment.
- Compare model performance.

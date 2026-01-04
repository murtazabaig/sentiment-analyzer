# Sentiment Analyzer

Short description: Sentiment Analyzer is a Flask-based web app that trains and runs NLP sentiment models (NLTK, spaCy, scikit-learn) to classify text as positive, negative, or neutral.

Author: Murtaza Baig

## Features

- Text preprocessing with NLTK and spaCy
- Logistic Regression and Naive Bayes classifiers
- Model persistence for reuse
- Confidence scores for predictions
- Web UI for training and analysis

## Tech Stack

- Python 3.11.5
- Flask, scikit-learn, NLTK, spaCy

## Setup

```bash
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## Run

```bash
python app.py
```

Open `http://127.0.0.1:5000/`.

## Usage

- Upload a CSV from the UI to train a model.
- Select a trained model.
- Enter text and click Analyze.

## Project Structure

```
sentiment-analyzer/
  app.py
  main.py
  training_data.py
  sample_data_large.csv
  requirements.txt
  models/
  templates/
  static/
```

## License

MIT. See `LICENSE`.

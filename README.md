# Repository for final project

# Emotion Detection Web App

A Flask web application that analyzes text and identifies the emotions behind it using IBM Watson NLP. Given any sentence or paragraph, the app evaluates five emotions—anger, disgust, fear, joy, and sadness—and highlights which emotion is dominant.

## Features

- **Real-time emotion scoring:** Evaluates confidence scores for `anger`, `disgust`, `fear`, `joy`, and `sadness`.
- **Dominant emotion detection:** Automatically identifies the strongest emotion present in the input text.
- **Input validation:** Handles empty or invalid text submissions gracefully and prompts the user to try again.
- **Clean web interface:** Simple browser-based UI built with HTML, JavaScript, and Flask.
- **Unit tested & PEP 8 compliant:** Includes automated `unittest` cases and achieves a 10/10 score on PyLint.

## Project Structure

```text
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py             # Exposes the emotion_detection module
│   └── emotion_detection.py    # Sends requests to Watson NLP and parses the response
├── static/
│   └── mywebscript.js          # Frontend AJAX/fetch logic for calling the Flask API
├── templates/
│   └── index.html              # Main web interface
├── server.py                   # Flask server and route definitions
├── test_emotion_detection.py   # Unit tests covering all five emotion categories
├── LICENSE
└── README.md

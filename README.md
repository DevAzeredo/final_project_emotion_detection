# Final Project - Emotion Detection

A web application developed with Python and Flask that uses IBM Watson NLP to perform Emotion Detection on user-provided text.

## Overview
This application provides a web interface where users can enter a text string to analyze its emotional content. The backend sends the text to the Watson NLP Emotion Detection service and returns the detected emotion scores for **anger**, **disgust**, **fear**, **joy**, and **sadness**, along with the **dominant emotion**.

## Features
- **Watson NLP Integration**: Connects to the Watson NLP runtime service for emotion predictions.
- **Emotion Scoring**: Analyzes text for anger, disgust, fear, joy, and sadness.
- **Dominant Emotion Identification**: Identifies the emotion with the highest score.
- **Error Handling**: Gracefully handles invalid or blank input with status code 400.
- **Flask Web Server**: Deploys a user-friendly interface with asynchronous client-server communication.
- **Unit Testing**: Thoroughly tested using Python's `unittest` framework.
- **Static Code Analysis**: Evaluated with `pylint` achieving a perfect 10.00/10 rating.

## Project Structure
```
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── static/
│   └── mywebscript.js
├── templates/
│   └── index.html
├── test_emotion_detection.py
├── server.py
├── requirements.txt
└── README.md
```

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd coursera
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run unit tests:**
   ```bash
   python3 -m unittest test_emotion_detection.py
   ```

5. **Start the Flask server:**
   ```bash
   python3 server.py
   ```

6. **Access the application:**
   Open your browser and navigate to `http://localhost:5000`.

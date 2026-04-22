# Speech-Emotion-Recognition-Using-Acoustic-Features-and-Machine-Learning-with-Real-Time-Audio-Input
Speech Emotion Recognition system using acoustic feature extraction (MFCC, chroma, spectral contrast) and classical machine learning models (KNN, SVM, Random Forest) trained on the RAVDESS dataset. The project includes model evaluation, comparison with baselines, and a real-time audio input module for live emotion prediction.

# 🎤 Speech Emotion Recognition Using Machine Learning

## 📌 Project Overview

This project focuses on building a **Speech Emotion Recognition (SER) system** that classifies human emotions from speech signals using machine learning techniques. The system extracts acoustic features from audio recordings and trains multiple models to predict emotions such as *happy, sad, angry, neutral, and others*.

A real-time audio input module is also included to demonstrate live emotion prediction from microphone recordings.

---

## 🎯 Objectives

- Develop a machine learning-based speech emotion classifier
- Extract meaningful acoustic features from speech signals
- Compare multiple ML models for performance evaluation
- Implement a real-time emotion prediction system
- Evaluate models using standard classification metrics

---

## 📊 Dataset

The project uses the **RAVDESS dataset (Ryerson Audio-Visual Database of Emotional Speech and Song)**:

- Actors performing different emotional expressions
- High-quality audio recordings
- Emotion labels include:
  - Neutral
  - Calm
  - Happy
  - Sad
  - Angry
  - Fearful
  - Disgust
  - Surprised

---

## 🔧 Feature Extraction

The following acoustic features are extracted from each audio file:

- 🎵 MFCC (Mel-Frequency Cepstral Coefficients)
- 🎵 Chroma Features
- 🎵 Spectral Contrast

Each audio file is converted into a fixed-length feature vector for model training.

---

## 🤖 Machine Learning Models

The following models are used:

- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest Classifier
- Logistic Regression (baseline)

---

## 📈 Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🎤 Real-Time Emotion Detection

The system includes a real-time module that:

1. Records audio from microphone
2. Extracts acoustic features
3. Uses trained model for prediction
4. Outputs detected emotion with confidence score

---

## 🧠 System Pipeline

Audio Input → Feature Extraction → Feature Vector → ML Model → Emotion Prediction

---

## 🚀 How to Run
1. Clone the repository:
```bash
git clone https://github.com/your-username/speech-emotion-recognition.git

## install dependencies
pip install -r requirements.txt

##Run The Jupyter Notebook
jupyter notebook

⚠️ Limitations
Dataset contains studio-recorded audio (limited real-world noise robustness)
Some emotions may overlap acoustically (e.g., calm vs neutral)
Performance depends on recording quality



1. Clone the repository:
```bash
git clone https://github.com/your-username/speech-emotion-recognition.git

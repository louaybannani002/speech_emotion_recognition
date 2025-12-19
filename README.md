# Speech Emotion Recognition using Deep Learning

## Overview
This project implements a Speech Emotion Recognition (SER) system that classifies human emotions from speech audio signals.
The model is trained on labeled speech datasets and predicts emotional states directly from voice recordings.

## Dataset
- RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)
- Additional references: CREMA-D, SAVEE

Audio files are labeled based on emotion codes embedded in filenames.

## Feature Extraction
- MFCC (Mel-Frequency Cepstral Coefficients)
- Spectral-based audio features
- Audio preprocessing using Librosa

## Model Architecture
- 1D Convolutional Neural Network (Conv1D)
- Batch Normalization and Max Pooling
- Dropout for regularization
- Softmax output layer for multi-class emotion classification

## Emotions Classified
- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful

## Technologies
- Python
- TensorFlow / Keras
- Librosa
- NumPy, Pandas
- Scikit-learn

## Results
The model demonstrates effective emotion classification performance, validating the use of MFCC features combined with a CNN-based architecture.

## Notes
This project was developed as part of an academic final project (PFA).

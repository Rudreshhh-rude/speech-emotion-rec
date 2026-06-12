# Speech Emotion Recognition using Deep Learning

## Overview

This project develops a Speech Emotion Recognition (SER) system capable of identifying human emotions from speech recordings using Deep Learning.

The model was trained on the RAVDESS Emotional Speech Audio Dataset and uses MFCC (Mel Frequency Cepstral Coefficients) features extracted from audio signals.

## Objective

To classify speech recordings into one of eight emotional categories:

* Neutral
* Calm
* Happy
* Sad
* Angry
* Fearful
* Disgust
* Surprised

## Dataset

Dataset: RAVDESS Emotional Speech Audio Dataset

Total Audio Samples: 1440

## Feature Extraction

Audio features were extracted using:

* MFCC (40 coefficients)

Feature preprocessing included:

* Standardization using StandardScaler
* Label Encoding
* One-Hot Encoding

## Deep Learning Model

Architecture:

* Dense Layer (512 neurons)

* Batch Normalization

* Dropout (0.4)

* Dense Layer (256 neurons)

* Batch Normalization

* Dropout (0.4)

* Dense Layer (128 neurons)

* Batch Normalization

* Dropout (0.3)

* Dense Layer (64 neurons)

* Output Layer (8 emotions)

## Training Configuration

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Epochs: 100
* Batch Size: 32
* Early Stopping Enabled

## Results

Test Accuracy: 70.14%

The improvements that significantly increased performance included:

* Feature Standardization
* Batch Normalization
* Dropout Regularization
* Stratified Train-Test Split
* Improved Neural Network Architecture

## Technologies Used

* Python
* TensorFlow
* Keras
* Librosa
* NumPy
* Pandas
* Scikit-learn
* Matplotlib

## Future Improvements

* CNN-based Speech Emotion Recognition
* LSTM Networks
* Data Augmentation
* Real-time Emotion Detection
* Deployment using Streamlit

## Conclusion

The project successfully demonstrates emotion recognition from speech using MFCC features and Deep Learning, achieving a test accuracy of 70.14% on the RAVDESS dataset.

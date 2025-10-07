# 🎙️ Speech Emotion Recognition  

A deep learning project for recognizing emotions from speech audio using a **hybrid CNN-LSTM neural network architecture**.  

## 📌 Overview  

This project implements a **speech emotion recognition system** that classifies audio recordings into **8 emotional categories**:  
- 😠 Angry  
- 😌 Calm  
- 🤢 Disgust  
- 😨 Fearful  
- 😀 Happy  
- 😐 Neutral  
- 😢 Sad  
- 😲 Surprised  

## 🏗️ Model Architecture  

The system uses a **hybrid CNN-LSTM architecture**:  
- 🧩 **CNN layers** → Extract spatial features from MFCC spectrograms  
- ⏳ **LSTM layers** → Capture temporal patterns in speech  
- 🎯 **Dense layers** → Final classification with softmax activation  

## 🎼 Dataset  

- 📂 **RAVDESS** (Ryerson Audio-Visual Database of Emotional Speech and Song)  
- 🎤 2,880 audio files from 24 actors  
- ⚖️ Balanced across 8 emotion categories  

## 📊 Performance  

- ✅ **Test Accuracy**: **92.88%**  
- 🔎 **Validation Accuracy**: **94.10%**  

## ✨ Features  

- 🎶 **MFCC (Mel-Frequency Cepstral Coefficients)** feature extraction  
- ⏱️ **Temporal sequence modeling** with LSTM  
- 🧹 **Data preprocessing** with standardization  
- 🛑 **Early stopping** and 💾 **model checkpointing**  

## ⚙️ Requirements  

- 🐍 Python 3.x  
- 📦 TensorFlow / Keras  
- 📦 Librosa  
- 📦 NumPy, Pandas, Matplotlib  

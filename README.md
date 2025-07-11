# Deepfake Audio Detection using MFCC and Wav2Vec2 Features (Python)

This repository provides a comprehensive solution for detecting deepfake audio using a combination of Mel Frequency Cepstral Coefficients (MFCC) and Wav2Vec2 features. The project is aimed at researchers, practitioners, and students interested in audio forensics, security, and the latest developments in speech-based deepfake detection.

## Overview

Deepfake audio poses a significant threat to digital media authenticity. This project leverages advanced audio feature extraction techniques and machine learning models to classify audio samples as genuine or synthetic (deepfake). By combining traditional MFCC features with cutting-edge Wav2Vec2 embeddings, it achieves robust and accurate detection.

## Tech Stack

- **Python 3.x**: Main programming language for development.
- **Librosa**: Audio processing and MFCC feature extraction.
- **Transformers (Hugging Face)**: Utilized for Wav2Vec2 feature extraction.
- **PyTorch**: Backend for deep learning, especially for Wav2Vec2 models.
- **Scikit-learn**: Used for machine learning models, evaluation metrics, and data preprocessing.
- **NumPy & Pandas**: Data manipulation and analysis.
- **Matplotlib & Seaborn**: Visualization of results and exploratory data analysis.
- **Jupyter Notebook**: For experiments, prototyping, and sharing interactive results.

## Features

- **MFCC Extraction**: Extracts classical MFCC features from audio files for baseline detection.
- **Wav2Vec2 Embeddings**: Utilizes pre-trained transformer models to generate high-level features from raw audio.
- **Hybrid Detection Pipeline**: Combines MFCC and Wav2Vec2 features for improved classification.
- **Model Training and Evaluation**: Includes scripts and notebooks for training, validation, and testing.
- **Visualization Tools**: Generates plots for understanding feature distributions and model performance.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sharmeenabdulwaheed/Deepfake_audio_detection_using_mfcc_and_wav2vec2features_python.git
cd Deepfake_audio_detection_using_mfcc_and_wav2vec2features_python
```

### 2. Install Dependencies

It is recommended to use a virtual environment.

```bash
pip install -r requirements.txt
```

### 3. Download or Prepare Your Dataset

- Organize your dataset into appropriate folders (e.g., `real/` and `fake/`).
- Update any paths in the notebooks or scripts as needed.

### 4. Feature Extraction & Training

- Use the provided Jupyter notebooks or scripts to extract MFCC and Wav2Vec2 features.
- Train your classifier (e.g., SVM, RandomForest, or a neural network) using combined features.

### 5. Evaluation

- Evaluate the model's performance using accuracy, precision, recall, F1-score, and confusion matrix.
- Visualize results for deeper insight.

## Folder Structure

```
Deepfake_audio_detection_using_mfcc_and_wav2vec2features_python/
│
├── data/                # Place your audio data here
├── feature_extraction/  # Scripts for MFCC and Wav2Vec2 extraction
├── models/              # Trained models and checkpoints
├── notebooks/           # Jupyter Notebooks for experiments
├── utils/               # Utility functions and helpers
├── requirements.txt     # Python dependencies
└── README.md            # This file
```

## Usage Example

```python
from feature_extraction.mfcc import extract_mfcc
from feature_extraction.wav2vec2 import extract_wav2vec2
from sklearn.ensemble import RandomForestClassifier

# Example: Extract features and predict
mfcc_features = extract_mfcc("data/real/example.wav")
wav2vec2_features = extract_wav2vec2("data/real/example.wav")
features = np.concatenate([mfcc_features, wav2vec2_features])

model = RandomForestClassifier()
model.fit(X_train, y_train)
prediction = model.predict([features])
```

## Citation

If you use this repository or its code in your research, please cite or acknowledge the author.

## Contact

For questions, suggestions, or collaboration:

- **LinkedIn:** [Sharmeen Abdul Waheed](https://www.linkedin.com/in/sharmeenabdulwaheed/)
- **Email:** sharmeenabdulwaheed@gmail.com

---

Let’s advance the field of audio forensics and safeguard digital authenticity!

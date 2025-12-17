# Music-Genre-Classification
A multi-class machine learning project to classify music tracks into genres using extracted audio features from the GTZAN dataset.

🎵 Music Genre Classification using Machine Learning

This project classifies music tracks into different genres based on extracted audio features such as MFCCs, spectral features, and tempo.

📊 Dataset

GTZAN music genre dataset (features_30_sec.csv)

Audio features extracted over 30-second segments

Target variable: Music genre label

⚙️ Machine Learning Approach

Supervised learning (Multi-class Classification)

Algorithms used:

Random Forest Classifier

Support Vector Machine (SVM with RBF kernel)

🛠️ Libraries Used

Python

Pandas

Scikit-learn

Matplotlib, Seaborn

Joblib

🔍 Key Steps

Feature preprocessing and scaling

Label encoding of genres

Model training and evaluation

Confusion matrix visualization

Model persistence for inference

✅ Results

SVM achieved higher accuracy compared to Random Forest

Demonstrated effectiveness of audio feature-based classification

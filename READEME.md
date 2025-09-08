🌱 Plant Disease Prediction App

This project is a deep learning application that detects plant diseases from leaf images.
It uses a Convolutional Neural Network (CNN) trained on the PlantVillage dataset
, and a Streamlit web app for easy image uploads and predictions.

🚀 Features

Trains a CNN model with TensorFlow/Keras

Preprocesses images (resizing, normalization)

Classifies plant leaves into 38 disease/healthy categories

Simple Streamlit app for interactive predictions

Supports image upload (.jpg, .jpeg, .png)


▶️ Usage
1. Train the Model (Optional)

2. Run the Streamlit App

Upload a leaf image, and the app will predict the disease.

📊 Model

CNN with Conv2D, MaxPooling, Dense layers

Input size: 224x224

Output: 38 classes

Accuracy: (add your results here after training)


🌐 Deployment

You can deploy the app on Streamlit Cloud, Heroku, or Docker.
Example (Streamlit Cloud):

Push code + requirements.txt to GitHub

Connect GitHub repo to Streamlit Cloud

Deploy 🚀
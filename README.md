# Face Mask Detection using CNN

A Convolutional Neural Network (CNN)-based face mask detection system built with TensorFlow/Keras. The model classifies facial images into two categories: **With Mask** and **Without Mask**.

## 📌 Overview

This project demonstrates a complete deep learning pipeline for binary image classification, including:

* Data loading and preprocessing
* Label encoding
* Image normalization
* CNN model development
* Model training and validation
* Performance evaluation
* Visualization of training results

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* OpenCV
* Matplotlib
* Scikit-learn
* KaggleHub

## 📂 Dataset

The dataset contains two classes:

* With Mask
* Without Mask

Source: https://www.kaggle.com/datasets/omkargurav/face-mask-dataset

## 🚀 Workflow

1. Download the dataset
2. Preprocess and normalize images
3. Encode class labels
4. Split the dataset into training and testing sets
5. Build a CNN model
6. Train the model
7. Evaluate the model
8. Visualize training and validation accuracy/loss

## 📊 Results

The model learns to classify whether a person is wearing a face mask or not. Training and validation metrics are plotted to monitor the learning process and evaluate performance.

## 📦 Installation

Install the required packages:

```bash
pip install tensorflow numpy matplotlib scikit-learn opencv-python kagglehub
```

## ▶️ Usage

Open the notebook:

```bash
jupyter notebook Face_mask_detection_system_using_CNN.ipynb
```

or run it using **Google Colab**.

## 📁 Project Structure

```
Face-Mask-Detection-CNN/
│
├── Face_mask_detection_system_using_CNN.ipynb
└── README.md
```

## 🔮 Future Improvements

* Implement transfer learning (MobileNetV2, ResNet50)
* Real-time face mask detection using a webcam
* Hyperparameter tuning
* Deploy the model using Flask or Streamlit



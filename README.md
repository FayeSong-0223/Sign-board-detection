# 🚗 Traffic Sign Recognition with CNN for Autonomous Driving

This project builds a **Convolutional Neural Network (CNN)** model with **residual blocks** to classify road signs from image data, aiming to support vision-based decision-making in autonomous driving systems.

It was my **first computer vision project**, and it introduced me to CNN architecture design, image preprocessing, data augmentation, and model evaluation in a real-world application context.

---

## 📌 Project Objective

To classify traffic signs from images using a deep learning model trained on labeled road sign data. The goal is to enable automatic interpretation of visual signals in self-driving car systems under various visual conditions.

---

## 🧠 Key Features

- ✅ **CNN model** with two **residual blocks** for feature recovery  
- ✅ **Data augmentation** simulating weather distortions (rain, shift, zoom, flip, etc.)  
- ✅ **Functional API** used to design a flexible model architecture  
- ✅ **Image preprocessing**: resizing, normalization, label encoding  
- ✅ **Model evaluation**: accuracy, loss curves, confusion matrix, classification report  
- ✅ **Final model saved** as `.keras` file for reuse

---

## 🛠️ Technologies Used

- Python, OpenCV, NumPy, Pandas
- TensorFlow / Keras
- Scikit-learn
- Matplotlib for visualization

---

## 📈 Results

- Trained for 30 epochs using image augmentation
- Achieved solid accuracy on the test set (exact accuracy printed at runtime)
- Visualizations show smooth convergence in both accuracy and loss

Example Outputs:
- Training & validation accuracy/loss curves
- Confusion matrix of final predictions
- Detailed classification report (precision, recall, F1-score per class)

---

## 📁 Data

- Training & test image data organized in label folders
- Metadata provided in CSV files (`Train.csv`, `Test.csv`, `Meta.csv`)
- Images resized to **30x30** and normalized to [0, 1]

---

## 💬 Reflection

As my first deep learning project, this work helped me understand:
- The intuition behind CNN layers, residual learning, and dropout regularization
- The challenges of real-world image input and how data augmentation mitigates them
- The complete model lifecycle: from preprocessing to saving `.keras` models

This foundational experience motivated me to continue exploring machine learning and its applications in intelligent systems.

---

## 👤 Author

**Ziqi Song**  
Master of Computing and Innovation  
University of Adelaide  
GitHub: [FayeSong-0223](https://github.com/FayeSong-0223)

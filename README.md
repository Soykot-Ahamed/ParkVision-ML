# ParkVision-ML

ParkVision-ML is a machine learning-based smart parking analysis system that integrates classification, regression, and clustering techniques.  
This project focuses on parking occupancy detection using image data and annotation-based label conversion.

---

## 📂 Dataset

Dataset Source:
PKLot Dataset (Roboflow version with COCO annotations)

The dataset contains object detection annotations in COCO format.  
Each image includes bounding box annotations for detected vehicles.

---

## 🔄 Basic Operation: Converting YOLO/COCO Data to Binary Classification

The dataset originally contains object detection annotations (COCO format).

Since this project requires binary classification (Free vs Occupied), the annotations were converted as follows:

### Label Conversion Rule:

- If an image contains **at least one bounding box annotation**, it is labeled as:
  → **Occupied (1)**

- If an image contains **zero bounding box annotations**, it is labeled as:
  → **Free (0)**

### Mathematical Representation:

Let A(i) be the set of annotations for image i.

If |A(i)| > 0 → y(i) = 1 (Occupied)  
If |A(i)| = 0 → y(i) = 0 (Free)

This converts the object detection dataset into a binary classification dataset.

---

## 🔍 Exploratory Data Analysis (EDA)

The following EDA steps were performed:

- Class distribution analysis (Free vs Occupied)
- Sample image visualization
- Pixel intensity histogram
- Dataset size analysis

---

## ⚙️ Preprocessing Steps

- Converted annotation-based detection data to binary labels
- Resized all images to 128x128 pixels
- Normalized pixel values (0–255 → 0–1)
- Created Train / Validation / Test splits
- Built TensorFlow dataset pipeline

---

## 🤖 Classification Model

- Convolutional Neural Network (CNN)
- Binary Crossentropy Loss
- Adam Optimizer
- Accuracy Evaluation on Test Dataset

---

## 📊 Model Evaluation

- Training Accuracy
- Validation Accuracy
- Test Accuracy
- Performance Visualization (Accuracy Graph)

---

## 📈 Future Work

- Regression for parking duration prediction
- Clustering for demand-based zone grouping
- Real-time video integration

---

## 🛠 Requirements

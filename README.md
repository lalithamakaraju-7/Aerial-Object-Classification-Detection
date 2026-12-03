# Aerial Object Classification & Detection

## Project Overview
This project uses Deep Learning and Computer Vision to identify and detect aerial objects, specifically **Birds and Drones**, from images.

It combines two approaches:
1. **CNN Image Classification** – Classifies an input image as Bird or Drone.
2. **YOLOv8 Object Detection** – Detects and locates multiple objects in an image using bounding boxes.

## Project Objectives
- Classify aerial images into Bird and Drone categories.
- Detect and locate multiple objects in aerial images.
- Apply image preprocessing and augmentation techniques.
- Train and evaluate deep learning models.
- Compare classification and object detection performance.

## Technologies Used
- Python
- TensorFlow / Keras
- YOLOv8 (Ultralytics)
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Structure

```text
Aerial-Object-Classification-Detection/
│
├── classification_dataset/
│   ├── train/
│   ├── valid/
│   └── test/
│
├── detection_dataset/
│   ├── train/
│   ├── valid/
│   └── test/
│
├── detection_results/
│
├── Aerial_Object_Classification_Detection.ipynb
├── bird_drone_cnn.keras
├── bird_drone_yolov8_best.pt
└── README.md
```

## 1. CNN Image Classification

A

# Aerial Object Classification & Detection

## Project Overview
This project uses Deep Learning and Computer Vision to classify and detect aerial objects, specifically Birds and Drones.

Two models are developed:
1. CNN for image classification.
2. YOLOv8 for object detection using bounding boxes.

## Technologies Used
- Python
- TensorFlow / Keras
- YOLOv8
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Structure
- classification_dataset/
- detection_dataset/
- detection_results/
- bird_drone_cnn.keras
- bird_drone_yolov8_best.pt
- README.md

## 1. Image Classification - CNN

The CNN model classifies images into Bird or Drone.

### Test Results
- Test Accuracy: 82.33%
- Test Loss: 0.7137

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Bird | 80% | 91% | 85% |
| Drone | 86% | 71% | 78% |

## 2. Object Detection - YOLOv8

YOLOv8 detects Birds and Drones and identifies their locations using bounding boxes.

### Test Results

| Metric | Score |
|---|---:|
| Precision | 86.3% |
| Recall | 78.0% |
| mAP@50 | 83.15% |
| mAP@50-95 | 54.19% |

### Class-wise Results

| Class | Precision | Recall | mAP@50 |
|---|---:|---:|---:|
| Bird | 84.5% | 63.3% | 74.5% |
| Drone | 88.1% | 92.8% | 91.8% |

## Dataset
The dataset contains Bird and Drone images divided into training, validation, and testing sets.

## Project Results & Screenshots

### 1. CNN Image Classification
The CNN model classifies aerial images into Bird and Drone categories.

![CNN Classification](images/CNN%20Classification.jpeg)

### 2. YOLOv8 Object Detection
The YOLOv8 model detects Birds and Drones and displays bounding boxes around detected objects.

![YOLOv8 Detection](images/YOLOV8_detection.jpeg)

## Future Improvements
- Increase dataset diversity.
- Improve bird detection recall.
- Apply additional data augmentation.
- Experiment with larger YOLO models.
- Develop a Streamlit web application.

## Disclaimer
This project is developed for educational purposes and is not intended for safety-critical applications.

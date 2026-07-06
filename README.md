 # 🚦 YOLO VEHICLE Detection using YOLOv8

> Custom Vehicle Detection System for Intelligent Traffic Monitoring using YOLOv8, Roboflow, and Google Colab.

![YOLOv8](https://img.shields.io/badge/YOLOv8-Object%20Detection-blue)
![Python](https://img.shields.io/badge/Python-3.10-yellow)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-AI-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Project Overview

This project focuses on detecting and classifying vehicles in traffic scenes using the YOLOv8 object detection model.

A custom dataset was created and annotated using Roboflow. The model was trained and evaluated on Google Colab and is capable of detecting:

- 🚑 Ambulance
- 🚗 Car
- 🚕 Taxi
- 🚚 Truck

The project was developed as part of an AI-Driven Intelligent Traffic Control System.

---

## 🎯 My Contribution

As a contributor to this project, I was responsible for:

✅ Collecting vehicle images

✅ Creating and organizing the custom dataset

✅ Annotating images using Roboflow

✅ Exporting dataset in YOLOv8 format

✅ Dataset preprocessing and resizing

✅ Training YOLOv8 on Google Colab

✅ Model evaluation and validation

✅ Generating performance metrics and graphs

✅ Testing the trained model on images and videos

---

## 📊 Dataset Information

| Property | Value |
|-----------|---------|
| Total Images | 470 |
| Classes | 4 |
| Format | YOLOv8 |
| Annotation Tool | Roboflow |
| Image Size | 640 × 640 |

### Classes

| Class ID | Class Name |
|-----------|------------|
| 0 | Ambulance |
| 1 | Car |
| 2 | Taxi |
| 3 | Truck |

## 📂 Dataset

The dataset used for this project was manually collected and annotated using Roboflow.

🔗 Dataset available on Kaggle:

[Vehicle Detection Dataset](https://www.kaggle.com/datasets/shayaanmoullim/vehicle-detection-dataset-for-yolov8)


---

## 🧠 Model Configuration

```python
Model: YOLOv8n
Epochs: 50
Image Size: 640x640
Framework: Ultralytics YOLOv8
Platform: Google Colab
```

---

## 📈 Model Evaluation

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Precision-Recall Curve

![PR Curve](results/BoxPR_curve.png)

### F1 Score Curve

![F1 Curve](results/BoxF1_curve.png)

### Confusion Matrix Normalized
![Confusion Matrix Normalized](results/confusion_matrix_normalized.png)



## 📊 Results and Analysis

The trained YOLOv8 model demonstrated strong performance in detecting and classifying vehicles across the custom dataset.

### Key Observations

- Successfully detected Ambulance, Car, Taxi, and Truck classes.
- High classification accuracy with minimal confusion between classes.
- Strong Precision and Recall performance across all categories.
- Consistent detection results on unseen validation images.
- Effective real-time vehicle detection suitable for intelligent traffic monitoring applications.

### Performance Evaluation

The confusion matrix shows that most vehicles were classified correctly, indicating that the model learned class-specific features effectively.

The Precision-Recall curve demonstrates the model's ability to maintain high precision while achieving strong recall.

The F1 Score curve represents the balance between Precision and Recall, indicating stable overall performance.

---

## 🔍 Sample Detection Results

### Detection Output

![Prediction 1](results/val_batch0_pred.jpg)

![Prediction 2](results/val_batch1_pred.jpg)

![Prediction 3](results/val_batch2_pred.jpg)

---

## 📁 Project Structure

```text
Vehicle-Detection-YOLOv8/
│
├── README.md
│
├── model/
│   └── best.pt
│
├── results/
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│   ├── BoxPR_curve.png
│   ├── BoxP_curve.png
│   ├── BoxR_curve.png
│   ├── BoxF1_curve.png
│   ├── val_batch0_pred.jpg
│   ├── val_batch1_pred.jpg
│   └── val_batch2_pred.jpg
│
│
│── output/
├──├──sample_output 1.jpg
│  ├──sample_output 2.jpg
│  ├──sample_output 3.jpg
│  └──sample_output 4.jpg
│   
│
│ 
├── docs/
│   ├── Project_Report.pdf
│   └── Presentation.pdf
│
└── requirements.txt
```

---
## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/ShayaanMoullim/YOLO-Vehicle-Detection-System.git
cd YOLO-Vehicle-Detection-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```


## ▶️ Run Detection

```python
from ultralytics import YOLO

model = YOLO("best.pt")

results = model.predict(
    source="video.mp4",
    save=True,
    conf=0.25
)
```

---

## 🛠️ Technologies Used

- Python
- YOLOv8
- Roboflow
- Google Colab
- OpenCV
- NumPy

---

## 📚 Learning Outcomes

Through this project I learned:

- Dataset Creation and Annotation
- Object Detection Fundamentals
- YOLOv8 Architecture
- Model Training and Validation
- Precision, Recall, F1 Score and mAP Metrics
- AI Deployment Workflow
- Real-Time Vehicle Detection

---

## 🌟 Future Improvements

- Real-Time Traffic Monitoring
- Emergency Vehicle Prioritization
- Traffic Density Estimation
- Smart Traffic Signal Control
- Edge Deployment on Embedded Devices

---

## 👨‍💻 Author

**Shayaan Sarosh Moullim**

Second-Year Computer Engineering Student

Passionate about:

- Artificial Intelligence
- Computer Vision
- Machine Learning
- Web Development
- Open Source Technologies

---

⭐ If you found this project interesting, feel free to star the repository.
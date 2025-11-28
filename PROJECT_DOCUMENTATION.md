
# Aerial Object Classification & Detection — Project Documentation

## 1. Introduction
Aerial surveillance, wildlife monitoring, and defense sectors require precise classification of flying objects to differentiate **birds** from **drones**. Misinterpretation can cause security breaches, wildlife harm, or aviation risks.  
This project presents an end-to-end AI system that performs:

- **Image Classification (Bird / Drone)**  
- **Optional Object Detection using YOLOv8**  
- **Streamlit Deployment for real-time inference**

---

## 2. Objectives
### ✔ Build a complete computer vision pipeline:
- Custom CNN Model  
- Transfer Learning Models (ResNet50, MobileNetV2, EfficientNetB0)  
- YOLOv8 Object Detection  
- Streamlit Application  

### ✔ Deliverables:
- Trained Models  
- Preprocessing Scripts  
- Evaluation Metrics & Visualizations  
- Deployment App  
- Documented Codebase  

---

## 3. Dataset Description

### 3.1 Classification Dataset
| Split | Bird | Drone |
|-------|-------|--------|
| Train | 1414 | 1248 |
| Validation | 217 | 225 |
| Test | 121 | 94 |

**Type:** RGB JPG images  
**Task:** Binary classification — Bird / Drone  

---

### 3.2 Object Detection Dataset (YOLOv8 Format)
- Total images: **3319**  
- Splits:
  - Train: **2662**
  - Val: **442**
  - Test: **215**

**Annotation Format:**  
```
<class_id> <x_center> <y_center> <width> <height>
```

---

## 4. Project Architecture
```
project/
│── data/
│   ├── classification_dataset/
│   ├── object_detection_dataset/
│
│── models/
│   ├── custom_cnn.h5
│   ├── mobilenetv2_best.h5
│   ├── yolov8n.pt
│
│── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_training_classification.ipynb
│   ├── 03_model_evaluation.ipynb
│   ├── 04_yolov8_training.ipynb
│
│── src/
│   ├── dataloader.py
│   ├── train_custom_cnn.py
│   ├── train_transfer_learning.py
│   ├── evaluate.py
│   ├── streamlit_app.py
│
│── streamlit/
│   ├── app.py
│
└── documentation/
    ├── model_report.md
    ├── graphs/
```

---

## 5. Data Preprocessing Pipeline
Steps:
1. Load images  
2. Resize → **224×224**  
3. Normalize pixels → `[0, 1]`  
4. Split into generators  

Augmentations:
- Rotation  
- Flip  
- Zoom  
- Brightness changes  
- Crop  

---

## 6. Classification Models

### 6.1 Custom CNN
Architecture:
```
Conv2D → ReLU → BatchNorm → MaxPool  
Conv2D → ReLU → BatchNorm → MaxPool  
Dropout  
Flatten  
Dense(128) → Dense(1, sigmoid)
```

### 6.2 Transfer Learning
Models:
- MobileNetV2  
- EfficientNetB0  
- ResNet50  

Techniques:
- EarlyStopping  
- ModelCheckpoint  
- ReduceLROnPlateau  

---

## 7. Evaluation
- Accuracy  
- Precision  
- Recall  
- F1  
- Confusion Matrix  

Plots:
- Accuracy/Loss Curves  
- ROC  
- Heatmaps  

---

## 8. Model Comparison
| Model | Accuracy | F1 | Time | Notes |
|--------|-----------|---------|---------|--------|
| Custom CNN | ~90% | ~89% | Fast | Good baseline |
| MobileNetV2 | ~95% | ~94% | Medium | Best |
| EfficientNetB0 | ~93% | ~92% | Medium | Decent |
| ResNet50 | ~94% | ~93% | Slow | Heavy |

Winner → **MobileNetV2**

---

## 9. YOLOv8 Object Detection
Training:
```
yolo detect train data=data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

Output:
- Bird/Drone bounding boxes
- Confidence scores

---

## 10. Streamlit Deployment
Features:
- Upload an image  
- Show prediction + confidence  
- Optional YOLOv8 detection  
- Display output image  

Run:
```
streamlit run app.py
```

---

## 11. Final Deliverables
- Trained models  
- Training notebooks  
- Streamlit UI  
- Documentation  
- Inference pipeline  

---

## 12. Use Cases
- Airport bird-strike prevention  
- Defense & security  
- Wildlife conservation  
- Environmental monitoring  

---

## 13. Timeline (14 Days)
| Day | Task |
|------|--------|
| 1–2 | Dataset study |
| 3–5 | Preprocessing |
| 6–8 | Training |
| 9 | Evaluation |
| 10–11 | YOLO |
| 12 | Streamlit |
| 13 | Docs |
| 14 | Testing |

---

## 14. Tech Stack
Python, TensorFlow, PyTorch, OpenCV, YOLOv8, Streamlit.

---

## 15. Conclusion
The project provides a complete aerial object detection pipeline using classification + YOLOv8 + Streamlit deployment.


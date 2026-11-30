# AI-Based Forest Fire Detection Using Satellite Imagery

**Project ID:** **26P_3CSE013**
**Degree:** B.Tech – Computer Science and Engineering
**Academic Session:** 2026–2027
**Institution:** IILM University, Greater Noida

**Team Members:**

- Raj Kunwar Rai
- Mohammad Anas
- Aman Singh
- Disha Kumari

**Project Guide:** Mr. Vikas Singh

---

## 1. Project Overview

Forest fires are a major environmental threat, causing extensive damage to ecosystems, wildlife, biodiversity and human settlements. Traditional fire-monitoring techniques often depend on ground-based surveillance and manual observation, which may not provide sufficiently early detection across large and remote forest regions.

This project, **AI-Based Forest Fire Detection Using Satellite Imagery**, explores deep learning techniques for automated fire identification and localization using image data.

The system investigates two complementary computer vision approaches:

1. **ResNet-18:** A convolutional neural network used for binary image classification into Fire and Non-Fire categories.
2. **YOLOv8n:** An object detection model used to identify and localize fire and smoke regions through bounding boxes.

The project also explores hard-negative training examples to improve classification performance and reduce false fire predictions.

## 2. Objectives

- Develop an AI-based approach for automated forest fire identification.
- Apply deep learning models to fire and non-fire image classification.
- Detect and localize fire and smoke using object detection.
- Investigate hard-negative examples to improve model robustness.
- Evaluate model performance using standard machine learning metrics.
- Explore the potential integration of the models into a real-time fire-monitoring framework.

## 3. Technologies and Tools

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| Python           | Primary programming language    |
| PyTorch          | Deep learning framework         |
| Torchvision      | ResNet-18 implementation        |
| YOLOv8n          | Fire and smoke object detection |
| Ultralytics      | YOLO training and evaluation    |
| OpenCV           | Image processing                |
| NumPy            | Numerical operations            |
| Matplotlib       | Data visualization              |
| Scikit-learn     | Classification evaluation       |
| Google Colab     | Cloud-based model training      |
| Jupyter Notebook | Experimentation and development |

## 4. System Architecture

The project follows two parallel deep learning pipelines.

### Pipeline A: Image Classification using ResNet-18

1. Input forest and fire-related images.
2. Resize and preprocess images to 224 × 224 pixels.
3. Pass the images through the ResNet-18 architecture.
4. Classify each image into Fire or Non-Fire.
5. Evaluate predictions using classification metrics.

### Pipeline B: Fire and Smoke Detection using YOLOv8n

1. Input annotated fire and smoke images.
2. Preprocess images to 640 × 640 pixels.
3. Train the YOLOv8n object detection model.
4. Predict fire and smoke regions.
5. Generate bounding boxes and confidence scores.
6. Evaluate the model using precision, recall and mean Average Precision.

## 5. Dataset Description

### ResNet-18 Classification Dataset

The classification dataset contains two categories:

- Fire
- Non-Fire

The improved V2 training configuration includes 92 manually approved hard-negative images in the Non-Fire category.

Hard-negative examples are intended to help the model distinguish actual fire from visually similar objects and environmental conditions.

### YOLOv8n Detection Dataset

The object detection pipeline uses the **D-Fire dataset**.

| Dataset Split | Number of Images |
| ------------- | ---------------: |
| Training      |           14,122 |
| Validation    |            3,099 |
| Testing       |            4,306 |
| **Total**     |       **21,527** |

Annotation statistics:

| Category  | Bounding Boxes |
| --------- | -------------: |
| Smoke     |         11,854 |
| Fire      |         14,685 |
| **Total** |     **26,539** |

Additional dataset information:

- Empty label files: 9,838
- Invalid annotations after repair: 0

## 6. Model Configuration

### ResNet-18

| Parameter                 | Configuration |
| ------------------------- | ------------- |
| Architecture              | ResNet-18     |
| Input Resolution          | 224 × 224     |
| Classes                   | 2             |
| Training Epochs           | 15            |
| Baseline Test Accuracy    | 98%           |
| Improved V2 Test Accuracy | 100%          |
| Improved V2 Test Loss     | 0.0122        |
| Test Samples              | 50            |

### YOLOv8n

| Parameter        | Configuration      |
| ---------------- | ------------------ |
| Model            | YOLOv8n            |
| Input Resolution | 640 × 640          |
| Training Epochs  | 50                 |
| Batch Size       | 16                 |
| Training Seed    | 42                 |
| Initial Weights  | Pretrained YOLOv8n |
| Classes          | Fire, Smoke        |

## 7. Experimental Results

### A. ResNet-18 Classification Results

| Metric        |      Baseline | Improved V2 |
| ------------- | ------------: | ----------: |
| Test Accuracy |           98% |        100% |
| Test Samples  |            50 |          50 |
| Test Loss     | Not specified |      0.0122 |

The improved V2 configuration achieved 100% accuracy on its documented test set of 50 images.

The inclusion of manually approved hard-negative examples represents an additional training strategy intended to improve classification robustness.

*Note: The reported accuracy is based on the documented test set and should not be interpreted as a guarantee of real-world performance.*

### B. YOLOv8n Object Detection Results

The following metrics were obtained during validation:

| Metric        | Result |
| ------------- | -----: |
| Precision     | 77.79% |
| Recall        | 70.11% |
| mAP\@50       | 77.20% |
| mAP\@50–95    | 45.02% |
| Smoke mAP\@50 | 83.10% |
| Fire mAP\@50  | 71.30% |

These results indicate that the model can identify and localize fire and smoke regions, with further scope for improving detection performance.

*Note: These are validation metrics, not independent test-set results.*

## 8. Evaluation Metrics

The project uses the following evaluation metrics:

- **Accuracy:** Measures the proportion of correctly classified images.
- **Precision:** Measures the proportion of predicted positive detections that are correct.
- **Recall:** Measures the proportion of actual positive instances successfully detected.
- **F1-Score:** Represents the harmonic mean of precision and recall.
- **mAP\@50:** Measures mean Average Precision at an Intersection over Union threshold of 0.50.
- **mAP\@50–95:** Evaluates detection performance across multiple IoU thresholds.

## 9. Project Structure

```text
BT013-AI-Based-Forest-Fire-Detection/
│
├── notebooks/
│   └── WildForest_Fire_Detection.ipynb
│
├── results/
│   ├── classification/
│   └── detection/
│
├── weights/
│   ├── resnet18/
│   └── yolov8/
│
├── dataset/
│
├── README.md
└── requirements.txt
```

*The directory structure above represents the intended organization; actual folder and file names should match the repository.*

## 10. Installation and Requirements

### Software Requirements

- Python 3.9 or later
- Jupyter Notebook or Google Colab
- PyTorch
- Torchvision
- Ultralytics
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

### Installation

Clone the repository:

```bash
git clone https://github.com/Aman-singh0513/BT013---AI-Based-Forest-Fire-Detection-Using-Satellite-Imagery.git
```

Navigate to the project directory:

```bash
cd BT013---AI-Based-Forest-Fire-Detection-Using-Satellite-Imagery
```

Install dependencies:

```bash
pip install -r requirements.txt
```

For YOLOv8:

```bash
pip install ultralytics
```

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, upload the notebook to Google Colab and configure the dataset paths before executing the cells.

## 11. Current Limitations and Future Scope

Although the project demonstrates promising experimental results, several improvements remain possible.

### Current Limitations

- The independent YOLO test-set evaluation is pending.
- Real-time detection integration is not yet completed.
- Classification performance requires validation on larger and more diverse datasets.
- Satellite-specific imagery and deployment conditions require further investigation.

### Future Scope

- Integrate ResNet-18 and YOLOv8n into a unified monitoring pipeline.
- Evaluate the models using independent test datasets.
- Explore satellite imagery from different geographical regions.
- Investigate temporal fire monitoring using successive satellite observations.
- Develop a real-time monitoring dashboard.
- Explore alert generation and geographical visualization for early warning.

## 12. Research and Development

This project is part of the undergraduate major project under the School of Computer Science and Engineering, IILM University, Greater Noida.

The research focuses on exploring deep learning-based classification and object detection approaches for automated forest fire monitoring.

Further experimentation and evaluation will be used to establish the reliability and practical applicability of the proposed framework.

## 13. Contributors

| Name           | Role                |
| -------------- | ------------------- |
| Raj Kunwar Rai | Project Team Member |
| Mohammad Anas  | Project Team Member |
| Disha Kumari   | Project Team Member |
| Aman Singh     | Project Team Member |

**Project Guide:** Mr. Vikas Singh

---

**Institution:** IILM University, Greater Noida
**Department:** School of Computer Science and Engineering
**Project ID:** **26P_3CSE013**
**Academic Session:** 2026–2027

---

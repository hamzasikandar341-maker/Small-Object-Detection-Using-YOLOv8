# Small-Object-Detection-Using-YOLOv8
Small Object Detection using YOLOv8 on the VisDrone dataset. Compares baseline and fine-tuned models using Precision, Recall, mAP, inference time, and FPS.
# Small Object Detection Using YOLOv8 – Baseline vs Fine-Tuned Model

## 1. Project Overview

This project focuses on small object detection using YOLOv8 and the VisDrone dataset.

The main objective is to compare the performance of a pretrained YOLOv8 model (Baseline) with a fine-tuned YOLOv8 model trained on the VisDrone dataset.

The project evaluates how fine-tuning improves the detection of small and crowded objects such as vehicles, pedestrians, and bicycles in aerial images.

## 2. Objectives

- Implement a pretrained YOLOv8 baseline model.
- Prepare the VisDrone dataset for object detection.
- Fine-tune YOLOv8 using the training dataset.
- Evaluate both models on the same test dataset.
- Compare Precision, Recall, mAP50, mAP50-95, inference time, and FPS.
- Visualize detection results using images, graphs, and bounding boxes.
- Demonstrate real-time object detection using the fine-tuned model.

## 3. Dataset Description

**Dataset:** VisDrone Dataset

**Source:** 
- https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset/data
- https://github.com/VisDrone/VisDrone-Dataset

The VisDrone dataset contains aerial images captured by drones.

It includes objects such as:
- Pedestrians
- People
- Bicycles
- Cars
- Vans
- Trucks
- Tricycles
- Awning-tricycles
- Buses
- Motor

**Dataset Splits:**
- Training: [Insert actual number of images]
- Validation: [Insert actual number of images]
- Testing: [Insert actual number of images]

## 4. Dataset Preprocessing

The following preprocessing steps were performed:

1. Downloaded the VisDrone dataset.
2. Prepared training, validation, and testing datasets.
3. Converted annotations into YOLO format where required.
4. Created the data.yaml configuration file.
5. Prepared images and bounding box annotations for model training.
6. Visualized sample images with ground-truth bounding boxes.

## 5. Execution Environment

The project was implemented using Google Colab.

**Environment:**
- Platform: Google Colab
- Programming Language: Python
- Framework: PyTorch
- Object Detection Library: Ultralytics YOLOv8
- Hardware: [Insert actual GPU name]
- Image Resolution: 640 × 640

## 6. Required Libraries

The main libraries used in this project include:

- Ultralytics
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Pandas
- PyYAML

Install the main dependencies using:

```bash
pip install ultralytics opencv-python numpy matplotlib pandas pyyaml
```

## 7. Model Implementation

### A. Baseline Model

The pretrained YOLOv8n model was used as the baseline model without fine-tuning.

It was evaluated on the VisDrone test dataset to measure its original detection performance.

### B. Fine-Tuned Model

The same YOLOv8n architecture was fine-tuned using the VisDrone training dataset.

The validation dataset was used to monitor training performance and select the best model weights.

**Training Configuration:**

- Model: YOLOv8n
- Epochs: [Actual epochs]
- Batch Size: [Actual batch size]
- Image Size: 640
- Learning Rate: [Actual learning rate]
- Optimizer: [Actual optimizer]
- Random Seed: [Actual random seed]

## 8. Evaluation Metrics

Both models were evaluated using the following metrics:

- **Precision:** Measures how many detected objects are correct.
- **Recall:** Measures how many actual objects are detected.
- **mAP50:** Mean Average Precision at IoU 0.5.
- **mAP50-95:** Mean Average Precision across multiple IoU thresholds.
- **Inference Time:** Time required to process an image.
- **FPS:** Number of frames processed per second.

## 9. Performance Comparison

The baseline and fine-tuned models were compared using the same test dataset.

| Metric | Baseline | Fine-Tuned |
|---|---|---|
| Precision | [Actual value] | [Actual value] |
| Recall | [Actual value] | [Actual value] |
| mAP50 | [Actual value] | [Actual value] |
| mAP50-95 | [Actual value] | [Actual value] |
| Inference Time | [Actual value] | [Actual value] |
| FPS | [Actual value] | [Actual value] |

## 10. Results and Visualization

The project includes:

- Baseline detection images.
- Fine-tuned model detection images.
- Ground-truth bounding boxes.
- Detection confidence scores.
- Training and validation loss curves.
- Baseline vs fine-tuned performance comparison graph.

## 11. Project Structure

```text
YOLOv8-Small-Object-Detection/
│
├── YOLOv8_Assignment.ipynb
├── README.md
├── Technical_Report.pdf
│
├── results/
├── graphs/
├── detection_images/
├── weights/
│   └── best.pt
│
└── Demo.mp4
```

## 12. How to Run the Project

1. Clone or download this repository.
2. Open Google Colab.
3. Upload the Jupyter Notebook.
4. Select a GPU runtime if available.
5. Install the required libraries.
6. Prepare the VisDrone dataset.
7. Run the notebook cells in order.
8. Evaluate the baseline and fine-tuned models.
9. View the generated results, graphs, and detection images.

## 13. Reproducibility

To reproduce the experiments:

- Use the same VisDrone dataset and dataset splits.
- Use the same YOLOv8 architecture.
- Use the documented training configuration.
- Use the same image resolution.
- Use the same random seed.
- Evaluate both models on the same test dataset.

Actual results may vary depending on hardware and software environments.

## 14. Conclusion

This project demonstrates the use of YOLOv8 for small object detection using aerial images from the VisDrone dataset.

The baseline and fine-tuned models are compared to analyze the impact of fine-tuning on object detection performance.

The experimental results help evaluate the effectiveness and limitations of YOLOv8 for detecting small and crowded objects.

## 15. Author

**Student:** Hamza Sikandar

**Course:** AI 375 – Computer Vision

**Assignment:** Assignment 2

**Project:** Small Object Detection Using YOLOv8 – Baseline vs Fine-Tuned Model

**GitHub Repository:** [Insert Repository URL]

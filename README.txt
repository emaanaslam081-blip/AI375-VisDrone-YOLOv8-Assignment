AI 375 - COMPUTER VISION
ASSIGNMENT 2: SMALL OBJECT DETECTION USING YOLOv8

1. PROJECT
This project compares pretrained YOLOv8n (baseline) with a
fine-tuned YOLOv8n model on the VisDrone object detection dataset.

2. DATASET
Dataset: VisDrone2019-DET
Evaluation subset: 1,610 test images
Evaluation classes:
person, bicycle, car, motorcycle, bus, truck.

The six evaluation classes were harmonized from the original
VisDrone labels. Van, tricycle and awning-tricycle were excluded.
Original VisDrone training and validation splits were used for
model training and validation. Do not train on test data.

3. PREPROCESSING
- Converted retained annotations into a common six-class format.
- Mapped original VisDrone categories to unified categories.
- Prepared corresponding image and label files.
- Used 640 x 640 input resolution for model inference.
- Both models were evaluated on the same 1,610 images.

4. MODEL TRAINING
Architecture: YOLOv8n
Pretrained weights: YOLOv8n
Epochs requested: 50 (early stopping at epoch 47)
Batch size: 16
Image size: 640
Learning rate: 0.001
Optimizer: SGD
Random seed: 42
Best validation epoch: 37

5. EXECUTION ENVIRONMENT AND LIBRARIES
Environment: Google Colab
Language: Python
Libraries:
- ultralytics
- torch
- opencv-python
- numpy
- matplotlib
- pycocotools

Install dependencies in Colab using pip as required by the notebook.
Use the paths and dataset configuration specified in the notebook.

6. FAIR EVALUATION RESULTS
Metric                 Baseline      Fine-tuned
Macro AP50-95           3.07%          15.60%
AP50                    5.61%          27.65%
Precision              65.35%          61.19%
Recall                  6.94%          35.96%
Inference FPS          104.39          101.30

Macro AP50-95 is the macro average of six per-class AP50-95
values at maxDets=300. Precision and recall use confidence
0.25 and IoU 0.50.

7. REPRODUCIBILITY
1. Open Computer_Vision_Assignment_2_FINAL.ipynb in Google Colab.
2. Mount Google Drive.
3. Install the libraries required by the notebook.
4. Prepare the VisDrone dataset and its configuration.
5. Run the notebook cells in order.
6. Load the trained best.pt checkpoint for inference.
7. Run the evaluation and visualization cells.

8. IMPORTANT FILES
- best_visdrone_yolov8n.pt: best trained model
- Training_Results/: training logs, plots and checkpoints
- Final_Fair_Evaluation/: evaluation files and predictions
- GroundTruth_Comparisons/: ground-truth and prediction comparisons
- Baseline_Detection_Images/: baseline outputs
- FineTuned_Detection_Images/: fine-tuned outputs
- YOLOv8_RealTime_Demo_20sec.avi: 20-second detection video

9. GITHUB
Repository URL: TO BE ADDED AFTER UPLOADING THE NOTEBOOK.

10. LIMITATIONS
Bicycle and small crowded-object detection remains challenging.
Fine-tuning improves recall and AP, while precision decreases
slightly and inference speed is marginally lower.

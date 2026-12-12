# Assignment2
Small Object Detection Using YOLOv8: Baseline vs Fine-Tuned
AI 375 Computer Vision, Assignment 2 - F2023376026

GITHUB REPOSITORY: [ADD LINK]

DATASET
VisDrone2019-DET (Kaggle: banuprasadb/visdrone-dataset)
Full splits used: train 6471 images, val 548, test-dev 1610 (75,102 objects).
10 classes: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor.

PREPROCESSING
The dataset's YOLO-format labels were used as supplied. visdrone.yaml was rewritten
(visdrone_corrected.yaml) to point at the Kaggle folders. Images are resized to 640 px
by Ultralytics. Test data was not used for training or model selection.

BASELINE EVALUATION
yolov8n.pt predicts COCO classes, so predictions are mapped to VisDrone ids before scoring:
person->pedestrian, bicycle->bicycle, car->car, motorcycle->motor, bus->bus, truck->truck.
All other COCO predictions are discarded. Head-to-head metrics are means over these 6 classes.

ENVIRONMENT
Google Colab, Tesla T4 GPU, Python 3.13.18, PyTorch 2.14.1+cu130, Ultralytics 8.4.235.
The corrected baseline accuracy was also run on CPU with Ultralytics 8.4.235 and PyTorch 2.15.

LIBRARIES
pip install ultralytics==8.4.235 kagglehub pandas matplotlib opencv-python pyyaml

RANDOM SEED
0 (Ultralytics default), deterministic=True.

HOW TO REPRODUCE
1. Open Assignment_02_F2023376026_fixed.ipynb in Colab and select a T4 GPU.
2. Run all cells from the top. Training takes about 1.8 hours.
3. For the demo, upload a video as /content/my_drone_video.mp4 and run the demo cell.
4. The last cell downloads best.pt, args.yaml, results.csv and the result files.

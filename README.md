# Dataset Preparation and the YOLO11n Training Results:
In this repository, I included documentation that consists of outputs that cover the Raspberry Pi (RPi) setup and the ROS 2 installation, as well with my folder structure ('PrepareTheDataScreenshot'), dataset configuration ('data.yaml'), and the training results in YOLO11n ('results.png', 'results.csv', and 'Training YOLO.png').

# Configuration of Dataset and Training
Classes: '0: human', '1: bus', '2: semi'
Dataset: I have the extracted frames from the first 40 minutes from a video of the Crazy Taxi game.
Hyperparameters and Model: Ultralytics 'YOLO11n' trained for 15 epochs ('imgsz=320', 'batch=2', total training time: '70.76s').

# Training and Validation Performance Metrics
* Training Losses (Epoch 15):
* Box Loss ('box_loss'): '1.943'
* Classification Loss ('cls_loss'): '1.839'
* Distribution Focal Loss ('dfl_loss'): '1.357'
* Validation Summary (10 images, 13 instances):
* 'human' (10 instances):
* Precision = '0.278' (27.8%),
* Recall = '0.800' (80.0%),
* mAP50 = '0.521' (52.1%),
* mAP50-95 = '0.205' (20.5%)
* 'bus' (3 instances):
* Precision = '0.141' (14.1%),
* Recall = '0.333' (33.3%),
* mAP50 = '0.0689' (6.9%),
* mAP50-95 = '0.0391' (3.9%)
* Overall:
* Precision = '0.210' (21.0%),
* Recall = '0.567' (56.7%),
* mAP50 = '0.295' (29.5%),
mAP50-95 = '0.122' (12.2%)

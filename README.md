My Version: In this repository, I have included files that consists of images of setting up the RPi (Raspberry Pi) and installing the ROS2 onto the RPi and their outputs.
I also included screenshots of a list my folder structure for the PrepareTheDataScreenshot, results.png, results.csv, Training YOLO.png, and data.yaml.

## Additional Dataset Preparation & YOLO11n Training Results: Refined Version:

In this repository, I have included documentation and outputs covering the Raspberry Pi (RPi) setup and ROS 2 installation, alongside my custom dataset configuration (`data.yaml`), directory structure verification (`PrepareTheDataScreenshot`), and YOLO11n training results (`results.png`, `results.csv`, and `Training YOLO.png`).

### Dataset & Training Configuration
* **Dataset:** Extracted frames (1 Hz) from the first 40 minutes of Crazy Taxi gameplay footage, split 80/20 into `train` and `val` sets.
* **Classes:** `0: human`, `1: bus`, `2: semi`
* **Model & Hyperparameters:** Ultralytics `YOLO11n` trained for **15 epochs** (`imgsz=320`, `batch=2`, total training time: `70.76s`).

### Training & Validation Performance Metrics
* **Final Training Losses (Epoch 15):**
  * **Box Loss (`box_loss`):** `1.943`
  * **Classification Loss (`cls_loss`):** `1.839`
  * **Distribution Focal Loss (`dfl_loss`):** `1.357`
* **Validation Set Performance (10 images, 13 instances):**
  * **Overall:** Precision = `0.210` (21.0%), Recall = `0.567` (56.7%), mAP50 = `0.295` (29.5%), mAP50-95 = `0.122` (12.2%)
  * **`human` (10 instances):** Precision = `0.278` (27.8%), Recall = `0.800` (80.0%), mAP50 = `0.521` (52.1%), mAP50-95 = `0.205` (20.5%)
  * **`bus` (3 instances):** Precision = `0.141` (14.1%), Recall = `0.333` (33.3%), mAP50 = `0.0689` (6.9%), mAP50-95 = `0.0391` (3.9%)

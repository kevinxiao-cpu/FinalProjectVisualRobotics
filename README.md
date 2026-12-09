# Robot YOLO Detector

This repository contains the dataset configuration, training scripts, trained weights, evaluation evidence, Raspberry Pi inference code, and ROS2 nodes for the final project. The detector uses three classes:

- `0`: human
- `1`: bus
- `2`: semi

The training data comes only from the first 40 minutes of the assigned video. Frames were extracted at 1 Hz and annotated in YOLO format with an Ultralytics-assisted labeling workflow. Vehicle candidates were then reviewed on contact sheets. The player's yellow taxi, passenger cars, and uncertain vehicles were removed from the `semi` class.

## Submission files

- Corrected dataset YAML: [`data/data_corrected.yaml`](data/data_corrected.yaml)
- Complete training screenshot: [`results/training_process_screenshot.png`](results/training_process_screenshot.png)
- Folder structure screenshot: [`results/folder_structure_screenshot.png`](results/folder_structure_screenshot.png)
- Results summary: [`results/RESULTS.md`](results/RESULTS.md)
- Complete console log: [`results/training_complete.log`](results/training_complete.log)
- Corrected PyTorch checkpoint: [`models/best_human_bus_semi_corrected.pt`](models/best_human_bus_semi_corrected.pt)
- Final clean-v3 deployment checkpoint: [`models/best_human_bus_semi_clean_v3.pt`](models/best_human_bus_semi_clean_v3.pt)
- Clean-v3 dataset YAML: [`data/data_clean_v3.yaml`](data/data_clean_v3.yaml)
- Final deployment results: [`results/clean_v3/RESULTS.md`](results/clean_v3/RESULTS.md)
- TorchScript export: [`models/best_human_bus_semi.torchscript`](models/best_human_bus_semi.torchscript)
- Annotated demo: [`demo/crazy_taxi_annotated.mp4`](demo/crazy_taxi_annotated.mp4)
- Final presentation with compressed embedded robot videos and saved detection frames: [`presentation/CS570_Final_Project_Presentation_with_Demo_Compact.pptx`](presentation/CS570_Final_Project_Presentation_with_Demo_Compact.pptx)

## Dataset layout

The current `data_corrected.yaml` points to the completed local dataset at `/Users/heshanzhang/Documents/New project/yolo_assignment/dataset_corrected_human_bus_semi`. If the repository moves to another computer, edit only the `path` field so it points to the dataset root.

```text
dataset_corrected_human_bus_semi/
├── images/
│   ├── train/       1,920 JPG files
│   ├── val/           240 JPG files
│   └── test/          240 JPG files
└── labels/
    ├── train/       YOLO TXT labels
    ├── val/         YOLO TXT labels
    └── test/        YOLO TXT labels
```

The split uses non-overlapping 30-second blocks. Eight blocks in each ten-block cycle go to training, one to validation, and one to testing. This keeps adjacent video frames in the same split and reduces temporal leakage.

## Dataset statistics

| Split | Images | Human boxes | Bus boxes | Semi boxes |
| --- | ---: | ---: | ---: | ---: |
| Train | 1,920 | 1,702 | 136 | 42 |
| Validation | 240 | 216 | 10 | 2 |
| Test | 240 | 337 | 12 | 11 |

The old automatic pass produced 1,704 `semi` candidates. Manual review rejected 1,649 of them because they were the player taxi, passenger vehicles, or uncertain detections. The corrected dataset contains 55 verified truck/semi boxes. Seven taxi-only negative frames were also tested after training; the corrected model produced zero `semi` predictions on all seven.

## Training

The corrected run used YOLO11n, 12 epochs, 320 px images, batch size 32, and seed 42.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python training/train.py --data data/data_corrected.yaml --epochs 12 --imgsz 320 --batch 32
```

Run held-out test evaluation with:

```bash
python training/evaluate.py \
  --model models/best_human_bus_semi_corrected.pt \
  --data data/data_corrected.yaml \
  --output results/corrected/test_metrics.json
```

## Results

### Best corrected validation checkpoint

| Class | Precision | Recall | mAP50 | mAP50-95 |
| --- | ---: | ---: | ---: | ---: |
| Overall | 0.430 | 0.377 | 0.424 | 0.254 |
| Human | 0.582 | 0.731 | 0.674 | 0.352 |
| Bus | 0.707 | 0.400 | 0.516 | 0.334 |
| Semi | 0.000 | 0.000 | 0.083 | 0.074 |

### Held-out test set

| Class | Precision | Recall | mAP50 | mAP50-95 |
| --- | ---: | ---: | ---: | ---: |
| Overall | 0.444 | 0.459 | 0.419 | 0.222 |
| Human | 0.433 | 0.680 | 0.565 | 0.286 |
| Bus | 0.190 | 0.250 | 0.216 | 0.112 |
| Semi | 0.710 | 0.447 | 0.474 | 0.268 |

The held-out test has 11 verified semi boxes, while validation has only 2, so per-class semi metrics are sensitive to a small number of detections. Test inference took about 6.7 ms per image on an Apple M2 at 320 px. This workstation timing does not represent Raspberry Pi performance.

### Final clean-v3 Raspberry Pi deployment

The final checkpoint restores manually reviewed large trucks that appear beside
or overlap the player taxi, while continuing to reject the taxi, ordinary cars,
SUVs, vans, buses, HUD elements, and 227 repetitive yellow title/menu frames.
The v3 training split contains 146 audited `semi` boxes and 221 cropped taxi
hard negatives. At 320 px, deployment thresholds are `human=0.30`,
`bus=0.55`, and `semi=0.30`.

| Class | Precision | Recall | mAP50 | mAP50-95 |
| --- | ---: | ---: | ---: | ---: |
| Overall | 0.547 | 0.482 | 0.548 | 0.343 |
| Human | 0.689 | 0.612 | 0.636 | 0.363 |
| Bus | 0.198 | 0.308 | 0.299 | 0.150 |
| Semi | 0.754 | 0.526 | 0.708 | 0.515 |

These are Ultralytics held-out test metrics. At the deployment threshold of
0.30, the full 2,400-frame scan produced no `semi` prediction on the yellow
player taxi itself. The bus and semi test sets remain small, so the hardware
demonstration is reported separately rather than treating these figures as
final-world accuracy.

![Training and test summary](results/training_process_screenshot.png)

## Standalone Raspberry Pi inference

On the project's Ubuntu 24.04 / ROS 2 Jazzy Raspberry Pi installation:

```bash
chmod +x rpi/install_rpi.sh
./rpi/install_rpi.sh
```

Camera input:

```bash
.venv/bin/python rpi/standalone_inference.py \
  --model models/best_human_bus_semi_clean_v3.pt \
  --source 0 \
  --output output/camera_annotated.mp4
```

Video input:

```bash
.venv/bin/python rpi/standalone_inference.py \
  --model models/best_human_bus_semi_clean_v3.pt \
  --source input.mp4 \
  --output output/video_annotated.mp4
```

## ROS2 nodes

The package contains:

- `camera_publisher`: publishes OpenCV camera frames on `/camera/image_raw`
- `yolo_detector`: subscribes to camera frames and publishes annotated images on `/yolo/annotated`
- `yolo_detector`: also publishes JSON detections on `/yolo/detections` and periodically saves annotated JPEG files
- `robot_controller`: opt-in legacy GoPiGo control; moves forward only while
  fresh detection messages report a clear view and stops for `human`, `bus`,
  or `semi`

The final hardware configuration uses the ACR010 USB webcam through OpenCV at
640x480 MJPG and 5 FPS. The camera node also retains a `raw_bayer` mode for the
Raspberry Pi CSI camera. Build and launch from the repository root:

```bash
source /opt/ros/jazzy/setup.bash
source .venv/bin/activate
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
cd ..
ros2 launch crazy_taxi_detector detector.launch.py
```

On Ubuntu, colcon may generate ROS console scripts using the system Python.
The provided launcher exposes the project's virtual-environment packages to
those scripts and starts both nodes from the correct working directory:

```bash
chmod +x rpi/run_ros2.sh
./rpi/run_ros2.sh
```

The command above is detection-only and never drives the motors. For the
reactive driving demonstration, first lift the wheels off the floor for the
preflight test, then deliberately start the autonomous launch:

```bash
./rpi/run_ros2.sh --autonomous
```

This mode starts stopped, waits for fresh YOLO messages and a clear two-second
window, then drives forward at speed 60. It stops when any of the three target
classes is visible, when YOLO messages stop for three seconds, on `Ctrl+C`, or
after 90 seconds. It is a controlled object-detection demonstration, not a
general obstacle-avoidance or navigation system.

Confirm the required topics from a second terminal:

```bash
source /opt/ros/jazzy/setup.bash
source .venv/bin/activate
source ros2_ws/install/setup.bash
ros2 topic list
ros2 topic hz /camera/image_raw
ros2 topic echo /yolo/detections --once
```

View the annotated image topic:

```bash
ros2 run rqt_image_view rqt_image_view /yolo/annotated
```

## Corrected label example

This frame comes from the permitted first 40 minutes. The `semi` label covers
the large tanker truck on the left. The player's yellow taxi has no bounding
box and is retained as a hard negative, so it is not learned as a semi.

![Corrected semi label with the taxi left unboxed](demo/demo_frame.jpg)

## Limitations and next steps

Bus performance is lower because the manually audited test set contains only 12
bus boxes. Model-assisted annotations also require spot checks for hard game
scenes and HUD elements. The remaining submission evidence must come from the
physical robot: record the robot moving while the USB camera captures the three
classes, save annotated ROS2 output, show `/camera/image_raw` and
`/yolo/detections`, and include that hardware footage in the final video.

See [`FINAL_DEMO_CHECKLIST.md`](FINAL_DEMO_CHECKLIST.md) before recording and
submitting the project.



# Initial Baseline Dataset Preparation and the YOLO11n Training Results:
In this repository, I included the initial baseline run documentation that consisted of outputs that cover the Raspberry Pi (RPi) setup and the ROS 2 installation, as well with the folder structure ('PrepareTheDataScreenshot'), dataset configuration ('data.yaml'), and the training results in YOLO11n ('results.png', 'results.csv', and 'Training YOLO.png').

# Initial Baseline Configuration of Dataset and Training
* Classes: '0: human', '1: bus', '2: semi'
* Dataset: I have the extracted frames from the first 40 minutes from a video of the Crazy Taxi game.
* Hyperparameters and Model: Ultralytics 'YOLO11n' trained for 15 epochs ('imgsz=320', 'batch=2', total training time: '70.76s').

# Initial Baseline Training and Validation Performance Metrics
* Epoch 15 (Training Losses):
* train/box_loss (Box Loss): 1.943
* train/cls_loss (Classification Loss): 1.839
* train/dfl_loss (Distribution Focal Loss): 1.357
* Validation Summary (10 images, 13 instances):
* 'human' (10 instances):
* Precision = 0.278 (27.8%),
* Recall = 0.800 (80.0%),
* mAP50 = 0.521 (52.1%),
* mAP50-95 = 0.205 (20.5%)
* 'bus' (3 instances):
* Precision = 0.141 (14.1%),
* Recall = 0.333 (33.3%),
* mAP50 = 0.0689 (6.9%),
* mAP50-95 = 0.0391 (3.9%)
* Overall:
* Precision = 0.210 (21.0%),
* Recall = 0.567 (56.7%),
* mAP50 = 0.295 (29.5%),
* mAP50-95 = 0.122 (12.2%)


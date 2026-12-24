# Camera- and Sensor-based System for Automated Fruit Yield Estimation and Crop Health Assessment

**Lillian Miao, Dexter Burns, Sanjeev Koppal** · SSTP Research Project

A low-cost, multi-sensor system for estimating fruit yield and monitoring the health of a potted, fruit-bearing plant, aimed at small farms without access to expensive agricultural technology. The system combines an RGB camera running a YOLOv8 fruit detection model with a 2D LiDAR, a thermal camera and a soil moisture probe, coordinated by an Arduino Uno.

## Results at a glance

The YOLOv8 model was trained on about 1,280 labeled images of five fruit classes and tested live on artificial fruit.

| Fruit | mAP@0.5 | Correct classification rate |
|---|---|---|
| Pineapple | 0.965 | 0.98 |
| Strawberry | 0.932 | 0.93 |
| Apple | 0.910 | 0.90 |
| Watermelon | 0.896 | 0.91 |
| Orange | 0.767 | 0.73 |
| **All classes** | **0.894** | |

- Maximum F1-score of **0.83** across all classes, at a confidence threshold of 0.465.
- Orange scored lowest in validation, often confused with background, but it was detected with the **highest** confidence (0.94) in live testing. The artificial orange's distinctive color and shape is the likely reason.
- The LiDAR and soil moisture sensor sent data to the computer through the Arduino. The full hardware setup was not finished within the six-week project.

## How it works

1. **Multi-angle imaging.** The plant sits on a motorized turntable. A camera captures frames every half second for a full 360° view.
2. **Fruit detection.** Each frame goes through the YOLOv8 model. Detections are kept only if they score above a confidence threshold and their centers fall inside a region of interest (ROI).
3. **Counting without duplicates.** Boxes whose centers are closer than a set Euclidean distance count as the same fruit. Automatic snapshots every few seconds, plus manual ones, record counts and keep the maximum number of unique fruits seen.
4. **Plant health data.** A 2D LiDAR at canopy height records the plant's outline. A thermal camera tracks leaf surface temperature, since high temperatures can signal water stress. A resistive probe measures soil moisture near the roots.

## Repository layout

| Folder | What's in it |
|---|---|
| [`fruitdetection/`](fruitdetection) | Google Colab notebook that trains YOLOv8 on the custom fruit dataset, following Roboflow's guide: 25 epochs from pre-trained COCO weights (`yolov8s`), 800 px images |
| [`yolov8/`](yolov8) | Real-time detection and counting with the trained model: `yolo.py` (live detection), `yolocapture.py` (detection with frame capture and counts), `fix.py` (`SnapshotFruitCounter`, with ROI, duplicate filtering and snapshots), `test1.py` (Ultralytics `ObjectCounter` region counting) |
| [`Sensor-Code/`](Sensor-Code) | Reads Arduino sensors over serial: `basicLiDAR.py` (TFmini-S distance and signal strength), `soilMoisture.py` (converts the analog reading to a calibrated moisture % and logs it to `moisture_log.txt`) |
| [`summerresearch/`](summerresearch) | Camera capture and serial control of an electrically tunable lens: `lens.py` (driver), `example.py` (setting focal power), `test.py` (logs lens data to `lens_data.csv`), `camera.py` and `test1.py` (OpenCV capture, with focus control in `test1.py`) |

## Hardware

- Arduino Uno
- Camera module or USB webcam
- Benewake TFmini-S single-point LiDAR
- Infrared (thermal) camera
- Resistive soil moisture sensor
- Motorized turntable
- microSD card breakout module
- 5 V / 3 A and 3.3 V regulated power supplies

## Getting started

Developed in Python on Ubuntu Linux, with the Arduino IDE for the microcontroller.

```bash
pip install ultralytics opencv-python numpy pyserial
```

- **Train the model:** open `fruitdetection/notebooks/train-yolov8-object-detection-on-custom-dataset.ipynb` in Google Colab with a GPU runtime. The trained weights end up at `runs/detect/train/weights/best.pt`.
- **Run live detection:** save the trained weights as `fruitDetect.pt` in the `yolov8/` folder (the weights file isn't in this repository), then run `python yolov8/yolo.py`. Change the `cv2.VideoCapture(...)` index if your camera isn't device 0.
- **Read sensors:** upload a sketch to the Arduino that prints readings over serial at 9600 baud, then run `python Sensor-Code/soilMoisture.py` or `python Sensor-Code/basicLiDAR.py`. Set the serial port in the script (`/dev/ttyACM0` on Linux, for example, or `COM3` on Windows).

## Limitations and future work

- Testing was done indoors with artificial fruit. Real fruit, with leaves in the way, outdoor lighting and weather, will be harder to detect.
- The thermal camera, LiDAR and soil moisture sensor were tested separately and not yet combined into one system.
- Next steps: test on real plants outdoors, add more varied training data (lighting, partly hidden fruit, different angles) and finish integrating the hardware.

## Acknowledgments

The model training notebook is based on Roboflow's [How to Train YOLOv8 Object Detection on a Custom Dataset](https://blog.roboflow.com/how-to-train-yolov8-on-a-custom-dataset/). Detection uses [Ultralytics YOLOv8](https://docs.ultralytics.com/).

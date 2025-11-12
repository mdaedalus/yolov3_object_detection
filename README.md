# YOLOv3 Object Detection with OpenCV

A Python script for detecting objects in images using the **YOLOv3** model and OpenCV's Deep Neural Network (DNN) module. It draws bounding boxes and class labels on detected objects.

---

## Features

- Detects multiple objects in an image
- Uses YOLOv3 pre-trained on the COCO dataset (80 classes)
- Applies Non-Maximum Suppression (NMS) to reduce overlapping boxes
- Customizable confidence and NMS thresholds
- Works with any input image

---

## Demo

*Detected objects are highlighted with colored bounding boxes.*

---

## Requirements

- Python 3.6+
- [OpenCV](https://pypi.org/project/opencv-python/)
- [NumPy](https://pypi.org/project/numpy/)

Required files:

- `yolov3.weights` – Pre-trained YOLOv3 weights  
- `yolov3.cfg` – YOLOv3 configuration file  
- `coco.names` – Class names file  

Install dependencies:

```bash
pip install opencv-python numpy
```
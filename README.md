# Real-Time Object Detection with YOLOv3 & OpenCV

A lightweight, real-time object detection application built with Python, OpenCV (DNN module), and YOLOv3. This project captures video input (such as webcams or IP camera streams), processes frames to detect objects across 80 different categories, and overlays bounding boxes with labels in real-time.

---

## 🚀 Features

- **Real-Time Detection:** Powered by the YOLOv3 deep learning model via OpenCV's highly optimized DNN module.
- **Performance Optimized:** Features frame skipping to maintain a high processing rate on standard hardware.
- **Clean Overlays:** Draws precise bounding boxes and labels using Non-Maximum Suppression (NMS) to eliminate duplicate detections.
- **Customizable Inputs:** Ready to connect with webcams, local video files, or IP camera streams.

---

## 🛠️ Prerequisites & Setup

Ensure you have Python 3.8+ installed on your system.

### 1. Clone & Navigate to the Project Directory
```bash
cd Object-Detection
```

### 2. Set Up a Virtual Environment (Recommended)
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Download YOLOv3 Weights (If not already present)
The model requires the pre-trained weights to function. If you need to download them again, retrieve them from the official darknet source:
```bash
curl -O https://pjreddie.com/media/files/yolov3.weights
```

---

## 💻 Usage

1. Open `object.py`.
2. Configure your video source on line 10:
   - For a **default webcam**, change it to:
     ```python
     cap = cv2.VideoCapture(0)
     ```
   - For an **IP Camera Stream**, provide the stream URL:
     ```python
     cap = cv2.VideoCapture('http://your-ip-camera-link/video')
     ```
3. Run the script:
   ```bash
   python object.py
   ```
4. **Exit the App:** Press the `Esc` key on the image window to close the video stream and exit.

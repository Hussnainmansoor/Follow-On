# 🚗 Advanced Vehicle Tracking with Persistent Re-ID

This repository contains a **high-performance vehicle tracking system** built using **YOLOv8** for object detection and **DeepSORT** for multi-object tracking.

Beyond standard tracking, this system introduces a **Persistent Re-Identification (Re-ID) Engine** combined with an **Adaptive 2D Kalman Filter**, enabling vehicles to be consistently tracked even after occlusions or brief exits from the frame.

---

## 🌟 Key Features

- 🚘 **Intelligent Detection**  
  Optimized vehicle detection for **cars, buses, and trucks** using YOLOv8.

- 🔁 **Persistent IDs (Re-ID Engine)**  
  Custom appearance-based matching using **HSV color histograms + edge features** to recover lost vehicle identities.

- 📐 **Motion Prediction**  
  Adaptive **2D Kalman Filter** for smooth trajectory estimation and reduced bounding box jitter.

- 🧭 **Behavioral Analysis**  
  Real-time trajectory angle computation to classify vehicle motion as **LEFT**, **RIGHT**, or **STRAIGHT**.

- 📊 **Performance HUD**  
  On-screen panel displaying **FPS**, **active tracks**, **detections**, and **Re-ID success rate**.

---

## ⚙️ Core Parameters for Tuning

You can fine-tune the tracking behavior inside the `ImprovedCarTracker` class.

| Parameter             | Default | Description                                                |
|-----------------------|---------|------------------------------------------------------------|
| `conf`                | 0.45    | YOLO detection confidence (higher = fewer false positives) |
| `max_cosine_distance` | 0.25    | DeepSORT appearance similarity threshold                   |
| `MIN_STABILITY`       | 5       | Frames required before a track is considered stable        |
| `max_distance`        | 300     | Maximum pixel distance allowed during Re-ID matching       |

---

## 🚀 Step-by-Step Implementation Guide

### 1️⃣ Clone the Repository


```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2️⃣ Set Up a Virtual Environment (Recommended)


```bash
python -m venv venv
Activate the environment
```
##Windows

```bash
Copy code
venv\Scripts\activate
```
##Linux / macOS

```bash
Copy code
source venv/bin/activate
```
### 3️⃣ Install Dependencies


```bash
Copy code
pip install -r requirements.txt
```
### 4️⃣ Running the Code


You can run the tracker by initializing the ImprovedCarTracker class in your Python script.

```bash
Copy code
from tracker import ImprovedCarTracker
import cv2

# Initialize tracker (YOLOv8 model auto-downloads on first run)
tracker = ImprovedCarTracker()

cap = cv2.VideoCapture("your_video.mp4")

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break

    output_frame, info = tracker.process_frame(frame)

    cv2.imshow("Tracking", output_frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### 🛠 Project Structure


KalmanFilter2D
Implements adaptive motion prediction and noise handling.

ImprovedCarTracker
Main controller integrating YOLOv8, DeepSORT, Re-ID logic, and visualization.

_extract_roi_features
Appearance feature extractor using HSV color histograms and edge maps for vehicle re-identification.



###  🤝 Contributing



Contributions are welcome!
Feel free to fork, submit pull requests, or open issues.

If you find this project useful, please consider giving it a ⭐ on GitHub.
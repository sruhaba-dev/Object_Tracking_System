# Real-Time Object Detection & Tracking System

A real-time computer vision application for detecting, tracking, counting, and analyzing objects in video streams. The system combines **YOLOv8**, **Deep SORT**, **OpenCV**, **Streamlit**, and **SQLite** to provide both a live monitoring dashboard and a command-line interface.

## Overview

The system processes frames from a webcam or uploaded video and performs the following pipeline:

```text
Video Source
     ↓
YOLOv8 Object Detection
     ↓
Deep SORT Object Tracking
     ↓
Analytics
     ↓
Visualization
     ↓
Streamlit Dashboard / OpenCV Window
     ↓
SQLite Session Logs
```

Each detected object receives a persistent tracking ID, allowing the application to follow objects across frames and perform additional analytics.

## Key Features

### Object Detection
- YOLOv8-based real-time object detection
- Configurable confidence and IoU thresholds
- Support for the COCO object classes
- Optional class filtering

### Object Tracking
- Deep SORT multi-object tracking
- Persistent track IDs
- Bounding-box tracking
- Configurable tracking parameters
- Visual movement trails

### Analytics
- Current object counts
- Cumulative unique-object counts
- Line-crossing detection
- Approximate speed estimation in km/h
- Configurable object-count alerts
- Detection history

### Dashboard
- Streamlit-based command console
- Live video feed
- FPS monitoring
- Person and vehicle KPIs
- Live object breakdown
- Alert panel
- Detection history
- Reports tab
- Webcam and uploaded-video support

### Recording & Database
- Optional annotated-video recording
- SQLite session management
- Detection-count logging
- Line-crossing logs
- Alert logs
- Session reports

### Testing
The project includes tests for:
- Line-side calculation
- Object counting
- Cumulative unique-object counting
- Line-crossing detection
- Alert generation
- SQLite database operations

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application language |
| YOLOv8 / Ultralytics | Object detection |
| Deep SORT | Multi-object tracking |
| OpenCV | Video processing and visualization |
| Streamlit | Interactive web dashboard |
| SQLite | Local session and analytics storage |
| NumPy | Numerical and image-processing support |
| Pandas | Dashboard/report data handling |
| Altair | Data visualization |
| Pillow | Image processing support |
| PyYAML | Configuration/data support |
| Loguru | Logging support |

## Project Structure

```text
object-tracking-system/
├── app.py
├── run_cli.py
├── requirements.txt
│
├── config/
│   ├── __init__.py
│   └── settings.py
│
├── src/
│   ├── __init__.py
│   ├── detector.py
│   ├── tracker.py
│   ├── analytics.py
│   ├── visualizer.py
│   ├── database.py
│   ├── pipeline.py
│   └── theme.py
│
├── scripts/
│   └── download_models.py
│
├── tests/
│   └── test_core_modules.py
│
├── models/
├── data/
│   ├── videos/
│   └── recordings/
│
├── database/
└── docs/
```

## Requirements

- Python 3.10+ recommended
- Webcam or video file for input
- Windows, Linux, or macOS
- NVIDIA GPU with compatible CUDA setup is recommended for faster inference
- CPU fallback is supported by the detector

The project pins the main Python dependencies in `requirements.txt`.

## Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd object-tracking-system
```

### 2. Create a virtual environment

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install PyTorch

For an NVIDIA CUDA 12.1 environment, the project includes the following example:

```bash
pip install torch==2.3.1 torchvision==0.18.1 --index-url https://download.pytorch.org/whl/cu121
```

If your system uses a different CUDA version or CPU-only PyTorch, install the appropriate PyTorch build for your environment.

### 5. Download the YOLO model

Run:

```bash
python scripts/download_models.py
```

The project is configured to use:

```text
models/yolov8m.pt
```

The Ultralytics package handles model downloading when required.

## Running the Application

### Streamlit Dashboard

Start the main dashboard with:

```bash
streamlit run app.py
```

The dashboard provides:

- Webcam detection
- Video-file detection
- Confidence control
- Class filtering
- Line-crossing counter
- Optional output recording
- Live KPIs
- Alerts
- Detection history
- Reports

### Command-Line Mode

For webcam input:

```bash
python run_cli.py --source webcam
```

For a video file:

```bash
python run_cli.py --source data/videos/sample.mp4
```

To enable a horizontal counting line:

```bash
python run_cli.py --source data/videos/sample.mp4 --line 360
```

To record the processed output:

```bash
python run_cli.py --source data/videos/sample.mp4 --record data/recordings/output.mp4
```

Press **Q** in the OpenCV window to stop CLI processing.

## Configuration

Central configuration is available in:

```text
config/settings.py
```

Important settings include:

```text
YOLO_MODEL_PATH
CONFIDENCE_THRESHOLD
IOU_THRESHOLD
DEVICE
DEEPSORT_MAX_AGE
DEEPSORT_N_INIT
WEBCAM_INDEX
FRAME_WIDTH
FRAME_HEIGHT
COUNTING_LINE
PIXELS_PER_METER
ALERT_THRESHOLDS
RECORDING_CODEC
LOG_TO_DB_EVERY_N_FRAMES
```

### CPU / GPU

The default configuration uses:

```text
DEVICE = "cuda:0"
```

If an NVIDIA CUDA environment is unavailable, the detector contains a CPU fallback.

For CPU-only execution, you can also change the setting to:

```text
DEVICE = "cpu"
```

## Analytics Details

### Object Counting

The application maintains both:

- **Current count** — objects detected in the current frame
- **Cumulative count** — unique tracking IDs observed during the session

### Line Crossing

A configurable counting line can be used to detect when a tracked object moves from one side of the line to the other.

Each crossing is logged with:

- Track ID
- Object class
- Timestamp

### Speed Estimation

Speed is estimated from pixel movement between frames and converted to km/h using the configured:

```text
PIXELS_PER_METER
```

Because this is a pixel-based estimation, accurate real-world speed measurement requires camera-specific calibration.

### Alerts

The system can generate alerts when configured object-count thresholds are exceeded.

Example configuration:

```python
ALERT_THRESHOLDS = {
    "person": 10,
    "car": 20
}
```

## Database

The application automatically creates an SQLite database at:

```text
database/tracking_logs.db
```

The database stores:

- Detection sessions
- Detection counts
- Line-crossing events
- Alerts

This allows processed sessions to be summarized through the application's reporting functionality.

## Testing

The project contains core-module tests.

Run them with:

```bash
python tests/test_core_modules.py
```

If `pytest` is installed, you can also run:

```bash
python -m pytest tests/ -v
```

## Important Implementation Notes

- Deep SORT generates tracking IDs as strings, so track IDs are handled as strings throughout the project.
- The speed calculation is an approximation and depends on the `PIXELS_PER_METER` calibration value.
- YOLOv8 model performance depends on available CPU/GPU hardware.
- The Streamlit dashboard is the primary interactive interface, while `run_cli.py` provides an OpenCV-based alternative.
- The SQLite database is created automatically when the pipeline initializes the database manager.

## Future Enhancements

Potential improvements include:

- Add user authentication and role-based access
- Add cloud/database deployment options
- Improve camera calibration for accurate speed estimation
- Add configurable virtual zones
- Add directional counting
- Add object re-identification improvements
- Add email or notification-based alerts
- Add downloadable PDF/CSV reports
- Add multi-camera support
- Add Docker deployment
- Add model-selection support for different YOLOv8 variants
- Improve dashboard analytics with long-term charts

## Project Highlights

This project demonstrates practical implementation of:

- Computer vision
- Real-time object detection
- Multi-object tracking
- Video processing
- Object-oriented Python development
- Data persistence with SQLite
- Real-time analytics
- Streamlit dashboard development
- Automated testing
- Configurable software architecture

## Author

**Humaira**

## License

This project is intended for educational and academic purposes.

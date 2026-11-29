# smart_readind_monitor
# Smart Study Monitor

Smart Study Monitor is a Python-based project that uses a webcam to keep track of some common distractions while studying.

The idea is simple: monitor a few activities that can interrupt a study session and show a warning when something is detected.

The project currently checks for:

- Eyes remaining closed for a certain number of frames
- Face not being detected by the camera
- Mobile phone appearing in the camera frame

It also plays different audio alerts depending on the detected condition.

## Features

- Live webcam monitoring
- Face and eye landmark detection
- Basic sleepiness detection using eye measurements
- Face visibility monitoring
- Mobile phone detection using YOLOv8
- On-screen warning messages
- Separate audio alerts for different warnings

## Technologies Used

- Python
- OpenCV
- CVZone
- MediaPipe
- YOLOv8 (Ultralytics)
- Pygame

## Project Structure

```text
Smart_Study_Monitor/
│
├── app.py
├── alarm.mp3
├── faudio.mp3
├── paudio.mp3
├── face_landmarker.task
├── hand_landmarker.task
├── yolov8n.pt
└── README.md
```

## Requirements

Before running the project, make sure you have:

- Windows 10 or 11
- Python 3.11
- A working webcam
- Speakers or headphones
- Internet connection for installing the required packages

Python 3.11 is recommended for this project.

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Dibyendu8389/Smart_Study_Monitor-main.git
```

**2. Open the project folder**

```bash
cd Smart_Study_Monitor-main
```

**3. Create a virtual environment**

```bash
py -3.11 -m venv .venv
```

**4. Activate the environment**

For Windows PowerShell:

```powershell
.\.venv\Scripts\activate
```

**5. Install the required packages**

```bash
python -m pip install --upgrade pip
```

```bash
pip install opencv-python cvzone ultralytics pygame mediapipe
```

## Run the Project

After completing the installation, run:

```bash
pyt
```

Thon app.pyhe webcam window should open and start monitoring.

Press **Q** on your keyboard to close the application.

## How It Works

The application processes webcam frames continuously.

**1. Sleepiness Detection**

It checks eye landmarks and calculates an eye measurement. If the eyes remain closed for a certain number of frames, a warning appears with an audio alert.

**2. Face Visibility**

The application checks whether a face is detected by the camera. If the face is missing for a certain number of frames, it displays a warning.

**3. Mobile Phone Detection**

YOLOv8 is used to detect mobile phones in the camera frame. When a phone is detected with sufficient confidence, the application displays a warning and plays an alert sound.

## Important Notes

- Keep all model and audio files in the project directory.
- Allow camera access in Windows settings.
- Good lighting and a clear camera view help detection.
- Detection results may not always be accurate.
- The application currently runs locally on a desktop and requires a webcam.
- This is an educational project, not a professional monitoring or security system.

## Future Improvements

Some improvements that could be added later:

- A web-based interface
- Study session timer
- Daily study activity reports
- Improved face and distraction detection
- Session history



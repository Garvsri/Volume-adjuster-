# Volume Adjuster using Hand Gestures

Control your system volume using hand gestures via webcam — no buttons needed.

## How It Works

Uses your webcam to track your hand in real time. The distance between your **thumb** and **index finger** controls the volume.

- **Fingers close together** → Volume down
- **Fingers far apart** → Volume up
- **Fingers touching** → Mute (green dot appears)

## Requirements

- Python 3.x
- Webcam

## Libraries Used
opencv-python
mediapipe
numpy
pycaw
comtypes

## Installation
pip install opencv-python mediapipe numpy pycaw comtypes
```

## Usage

```bash
python volumeHandControl.py
```

- Show your hand in front of the webcam
- Move thumb and index finger apart or together to adjust volume
- Press **Q** to quit

## Files
Volume_adjuster/
│
├── Handtrackingproject/
│   ├── volumeHandControl.py
│   └── handtrackingmodule.py
│
└── README.md

## Platform

Windows only (uses `pycaw` for audio control)
Copy this into a file named README.md in your Volume_adjuster/ folder, then push it with:
bashgit add README.md
git commit -m "Add README"
git push

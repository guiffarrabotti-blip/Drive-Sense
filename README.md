# DriveSense

An educational driver-attention monitoring prototype using computer vision. The system analyzes camera footage for signs of drowsiness and distraction, generates alerts, and organizes events in dashboards for trip and fleet monitoring.

**Context:** Developed for a science and technology fair.

> DriveSense is an experimental prototype. It is not a vehicle safety device and does not replace the driver's attention.

## Features

- Camera monitoring with attention indicators and alerts.
- Driver dashboard with a timeline and trip summary.
- Fleet, vehicle, trip, and report management through the administration dashboard.
- Individual calibration of detection parameters.
- Hand gestures for turn indicators and optional Arduino Uno integration.
- Simulation mode for demonstrations without a webcam.

## Technology stack

| Component | Technology |
| --- | --- |
| Backend | Python, Flask |
| Computer vision | OpenCV, MediaPipe |
| Interface | HTML, CSS, JavaScript, Chart.js |
| Data | SQLite |
| Optional hardware | Arduino Uno, serial communication |

## Project structure

The source code is packaged in `drivesense-github.zip`, inside the `drivesense/` directory.

```text
drivesense/
├── backend/        # Application, detection, calibration, and data
│   └── models/     # MediaPipe models
├── frontend/       # Interface pages and resources
├── arduino/        # Arduino Uno sketch
├── database/       # Local application data
├── requirements.txt
└── README.md
```

## Local setup

### Requirements

- Python 3.10 to 3.12
- A webcam for live monitoring
- An optional Arduino Uno for LED integration

Extract the ZIP and open a terminal in the `drivesense/` directory. Create a virtual environment and install the dependencies.

**Windows**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python backend/app.py
```

**Linux or macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python backend/app.py
```

For a demonstration without a camera, run `python backend/app.py --sim`.

Open the address displayed by the server in your browser.

### MediaPipe models

Models are stored in `backend/models/`. The hand model can be downloaded automatically on first launch. If models are missing, download them from the following locations and save them under the indicated names.

- [Face Landmarker](https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task) as `face_landmarker.task`
- [Hand Landmarker](https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task) as `hand_landmarker.task`

## Application routes

| Route | Description |
| --- | --- |
| `/` | Project presentation page |
| `/app` | Driver dashboard |
| `/viagem` | Trip history and details |
| `/admin` | Fleet, camera, and calibration management |
| `/login` | Client access |

The administration dashboard allows users to select and test the camera source and adjust calibration. Demonstration trips use simulated GPS data.

## Arduino integration

Open `arduino/drivesense/drivesense.ino` in the Arduino IDE and upload it to an Arduino Uno. The optional integration displays system states through LEDs. Close the IDE's Serial Monitor before starting the application.

## Limitations and privacy

Detection depends on lighting, camera placement, and calibration. FleetScore is experimental and does not assess driving ability. Maps and some chart features require an internet connection.

The event photo option can store images of the driver locally. Obtain consent before using the camera with other people and delete stored images after the demonstration.

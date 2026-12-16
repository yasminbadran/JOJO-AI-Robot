# 🤖 JOJO AI Robot

An AI-powered smart robot project that integrates **Robotics, Artificial Intelligence, Computer Vision, Hand Tracking, Object Detection, and Voice Interaction** into one interactive system.

JOJO is designed to support multiple robot control modes through a local web-based dashboard, combining real-time camera processing, AI-powered features, and voice-based interaction.

---

## 📌 Project Overview

JOJO AI Robot is a multi-mode robotic system that connects an ESP32-based robot with a Python application running on a computer.

The application provides a web dashboard for controlling the robot, viewing its live camera stream, monitoring its status, and interacting with the JOJO voice assistant.

The project explores how AI and computer vision can be integrated with robotics to create an interactive and intelligent robotic experience.

## ✨ Features

### 🎮 1. Manual Robot Control
- Control robot movement through dashboard buttons or keyboard input.
- Support for forward, backward, left, right, and stop commands.
- Real-time communication with the robot.

### 🛣️ 2. IR Sensor Line Following
- Line-following mode using IR sensors.
- Arduino-based automatic movement control.

### 👁️ 3. AI Camera-Based Line Tracking
- Detect and track a line using the robot camera.
- Process camera frames using OpenCV.
- Estimate the line position to determine movement direction.

### ✋ 4. Hand Gesture Control
- Use the computer's webcam to track hand movements.
- Detect hand landmarks using MediaPipe.
- Control robot steering through hand gestures.

### 🎯 5. AI Object Detection
- Detect objects in the robot camera feed using YOLO11.
- Display detected objects and bounding boxes.
- Enable optional object detection through the dashboard.

### 🚶 6. Follow Me Mode
- Detect a visible person using YOLO11.
- Estimate the person's position and apparent size in the camera frame.
- Adjust robot movement based on the detected person's position.

### 🎙️ 7. JOJO Voice Assistant
- Interact with JOJO using voice or text.
- Support Arabic and English input.
- Speech recognition using Local Whisper or Google Speech Recognition.
- Generate AI responses using the local Ollama model `qwen2.5:3b`.
- Optional text-to-speech responses.

### 🌐 8. Web-Based Dashboard
A local interactive dashboard that includes:

- Drive Control
- IR Line Tracking
- AI Line Tracking
- Hand Steering
- Follow Me
- AI Vision
- Camera Settings
- JOJO Assistant

The dashboard also displays the robot camera feed and connection status.

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Main application and robot control |
| OpenCV | Image processing and computer vision |
| NumPy | Numerical operations |
| YOLO11 | Object detection |
| MediaPipe | Hand landmark detection |
| ESP32 | Robot camera and communication |
| Arduino | IR sensor-based line following |
| HTML, CSS, JavaScript | Embedded web dashboard |
| Ollama | Local AI model execution |
| Qwen 2.5 3B | Local AI assistant |
| Faster-Whisper | Local speech recognition |
| SpeechRecognition | Voice input |
| pyttsx3 | Text-to-speech |

---

## 📂 Project Structure

```text
JOJO-AI-Robot/
│
├── README.md
│
├── JOJO_VOICE_FIXED.py
│
├── hand_landmarker.task
│
└── yolo11n.pt
```

### File Description

- `JOJO_VOICE_FIXED.py` — Main Python application, robot communication, AI processing, voice assistant, and embedded web dashboard.
- `hand_landmarker.task` — MediaPipe hand landmark detection model.
- `yolo11n.pt` — YOLO11 object detection model.
- `README.md` — Project documentation.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yasminbadran/JOJO-AI-Robot.git
cd JOJO-AI-Robot
```

### 2. Install Python Dependencies

```bash
python -m pip install opencv-python numpy requests ultralytics mediapipe SpeechRecognition pyaudio faster-whisper pyttsx3
```

### 3. Set Up Ollama

Install Ollama and download the required model:

```bash
ollama pull qwen2.5:3b
```

Make sure Ollama is running locally before using the JOJO Assistant.

### 4. Connect the Robot

- Connect the ESP32-based robot to the same accessible network as the computer.
- Make sure the ESP32 camera stream is available on port `81`.
- Make sure the robot command and status endpoints are available on port `82`.
- Ensure the Arduino and ESP32 firmware support the communication endpoints expected by the Python application.

### 5. Run the Application

```bash
python JOJO_VOICE_FIXED.py
```

The dashboard will open in your browser at:

```text
http://127.0.0.1:8765/
```

### 6. Configure the Robot IP

The default ESP32 IP address is:

```text
192.168.100.77
```

To use a different IP address:

```bash
python JOJO_VOICE_FIXED.py --ip YOUR_ESP32_IP
```

To select a different computer webcam:

```bash
python JOJO_VOICE_FIXED.py --webcam 1
```

---

## 🎥 Project Demo

Watch the project demonstration:

**Website Dashboard Demo:** Add your demo video link here.

The demonstration will showcase the web dashboard and the available robot control features.

---

## 🔒 Safety Features

JOJO includes several software-level safety mechanisms:

- Emergency stop functionality.
- Automatic stop when the dashboard heartbeat is lost.
- Movement restrictions when camera or telemetry data becomes outdated.
- Explicit arming before automatic driving modes.
- Neutral gesture requirement before hand-controlled movement resumes.
- Voice-based movement requests require user confirmation through a hold-to-move button.

**Important:** These are software safeguards and do not replace physical emergency-stop hardware or proper robot testing.

---

## ⚠️ Important Notes & Limitations

- The Python dashboard runs locally on the computer at `127.0.0.1:8765`.
- The ESP32 firmware is required for robot camera streaming and movement communication.
- The Arduino firmware is required for IR sensor-based line following.
- The Follow Me feature detects a visible person; it does not identify a specific individual.
- Follow Me uses apparent bounding-box size as a rough proximity indicator, not an actual distance measurement.
- Object detection and voice recognition may require additional model downloads on first use.
- Hardware behavior depends on the robot's firmware, network connection, camera, and sensors.

---

## 🚀 Future Improvements

- Improve object tracking and target selection.
- Enhance navigation and obstacle detection.
- Add more intelligent voice interactions.
- Improve dashboard design and user experience.
- Expand autonomous driving capabilities.
- Add more AI-powered robot features.

---

## 👩‍💻 Author

**Yasmin Badran**

Computer Science Student  
AI & Data Science

GitHub: [@yasminbadran](https://github.com/yasminbadran)

---

⭐ If you find this project interesting, feel free to explore the repository!

**Building, Learning, and Exploring AI & Robotics.** 🤖

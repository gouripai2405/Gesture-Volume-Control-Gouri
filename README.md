# ✋Gesture Volume Control using Hand Gestures

An **Infosys Springboard Internship Project** that enables real-time system volume control using hand gestures through a webcam.

This project uses **MediaPipe** for hand tracking, **OpenCV** for video processing, and **Flask** to provide a live web-based interface.

---

## 🚀 Overview

The system detects the distance between the **thumb** and **index finger** and maps it to system volume levels.  
It provides real-time visual feedback and gesture status through a browser interface.

---

## 🧠 How It Works

1. Webcam captures live video frames  
2. MediaPipe detects 21 hand landmarks  
3. Distance between thumb tip and index tip is calculated  
4. Distance is mapped to volume range (0–100%)  
5. Gesture conditions are applied:
   - Small distance → Volume Down  
   - Large distance → Volume Up  
   - Mid-range → Hold  
6. Volume is controlled using **PyAutoGUI**  
7. Flask streams video and data to the web UI  

---

## 🛠️ Tech Stack

- **Python**
- **OpenCV** – Video capture & processing  
- **MediaPipe** – Hand landmark detection  
- **Flask** – Backend & API handling  
- **PyAutoGUI** – Volume key simulation  
- **Pycaw** – System volume access  
- **NumPy** – Mathematical calculations  

---

## 🌐 Features

- Real-time gesture-based volume control  
- Live webcam streaming in browser  
- Volume bar with percentage display  
- Gesture and detection status display  
- Start/Stop camera control via UI  
- REST API integration  

---

## 📡 API Endpoints

| Endpoint | Description |
|--------|-------------|
| `/` | Load main UI |
| `/start` | Start webcam |
| `/stop` | Stop webcam |
| `/video` | Live video stream |
| `/volume` | Get current volume |
| `/gesture` | Get gesture & status |

---

## 👨‍💻 Team Members

- Alok Kumar Agrahari  
- Gokul Raj R  
- Gouri Pai  
- Shubh Sahu  
- Sabarinath KR

## 📄 License

This project is licensed under the MIT License.

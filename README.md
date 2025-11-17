# AI Virtual Mouse

This project is a simple experiment where I tried to control my computer using nothing but hand gestures. Using MediaPipe for hand tracking and OpenCV for video processing, the system detects my index and thumb movements and maps them to real mouse actions. The index finger moves the cursor, and bringing the thumb close triggers a click.

It’s surprisingly smooth and works well with any webcam. This version includes basic movement and click functionality, but I plan to add scrolling, right-click, and drag-and-drop gestures next.

---

## Features
- Real-time hand tracking  
- Cursor control using index finger  
- Click action using index–thumb pinch  
- Works on any standard webcam  
- Lightweight and fun to experiment with  

---

## Technologies Used
- Python  
- OpenCV  
- MediaPipe  
- PyAutoGUI  

---

## Setup

Install the required packages:

```bash
1- pip install opencv-python mediapipe pyautogui

2- python virtual_mouse.py

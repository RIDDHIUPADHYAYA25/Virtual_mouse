🖐️ Virtual Mouse Using Hand Gestures
📌 Project Overview

The Virtual Mouse is a computer vision–based project that allows users to control the mouse cursor using hand gestures captured through a webcam.
This project uses MediaPipe Hand Tracking to detect hand landmarks and PyAutoGUI to perform mouse actions such as cursor movement, left click, and right click—without using a physical mouse.

🎯 Objectives

Control mouse movement using hand gestures

Perform left and right mouse clicks using finger combinations

Reduce dependency on physical input devices

Demonstrate real-time computer vision and Human–Computer Interaction (HCI)

🛠️ Technologies & Libraries Used

Python 3

OpenCV – Webcam access and image processing

MediaPipe – Hand landmark detection

PyAutoGUI – Mouse control

NumPy – Mathematical operations

CTypes – Window handling (Always-on-top feature)

✋ Hand Gestures Used
Gesture	Action
Index finger up	Move cursor
Thumb + Index close	Left click
Thumb + Middle close	Right click
Index + Middle up	YES gesture detection
ESC key	Exit program
⚙️ System Requirements

Windows OS (due to ctypes usage)

Webcam (built-in or external)

Python 3.8 or above

📦 Installation & Setup

Clone the repository

git clone https://github.com/riddhiupadhyaya25/virtual-mouse.git
cd virtual-mouse


Install required libraries

pip install opencv-python mediapipe pyautogui numpy


Run the program

python virtual_mouse.py

🧠 How It Works

The webcam captures live video frames.

MediaPipe detects hand landmarks in real time.

Specific finger positions are interpreted as gestures.

Cursor movement is mapped from camera space to screen space.

Mouse actions are triggered using PyAutoGUI.

Smoothing is applied for stable cursor movement.

🪟 Features

Smooth cursor movement using index finger

Gesture-based left and right click

Cooldown system to avoid accidental clicks

Always-on-top webcam preview window

Real-time hand landmark visualization

📸 Output Preview

Live webcam feed with hand landmarks

Cursor moves according to hand motion

Console prints mouse action status

⚠️ Limitations

Works best in good lighting conditions

Supports only one hand

Optimized mainly for Windows OS

🚀 Future Enhancements

Scroll gesture support

Multi-hand detection

Custom gesture mapping

Cross-platform compatibility

Gesture-based drag and drop

👩‍💻 Author

Riddhi Upadhyaya
Computer Science Engineering Student
Focus Areas: AI, Cybersecurity, Computer Vision

📜 License

This project is for educational purposes only.
You are free to modify and use it for learning and academic projects.

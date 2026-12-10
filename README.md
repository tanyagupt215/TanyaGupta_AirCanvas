# Air Canvas — Real-Time Hand-Tracking Drawing App

A computer vision virtual whiteboard built with Python, OpenCV, and MediaPipe Hands. Track your hand through a live webcam feed to draw in mid-air, switch ink colors, and clear the canvas using hand gestures.

## Features
- **Real-Time Hand Tracking:** Detects 21 hand landmarks in real time using MediaPipe Hands.
- **Pinch-to-Lift Gesture:** Bring your thumb and index finger together to start a new stroke without connecting lines.
- **Interactive Toolbar:** Hover your index fingertip over the top bar to pick **Blue**, **Green**, **Red**, or **Yellow**, or hit **CLEAR**.
- **Dual Windows:** Displays strokes on both the mirrored webcam feed (`Output`) and a white canvas (`Paint`).

## Tech Stack
- Python 3.12
- OpenCV (`opencv-contrib-python`)
- MediaPipe (`0.10.21`)
- NumPy (`<2.0`)

## Setup & Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
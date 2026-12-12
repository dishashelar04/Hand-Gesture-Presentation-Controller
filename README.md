# Hand Gesture Presentation Controller

## About the Project
The Hand Gesture Presentation Controller is a Python-based application that enables users to control presentation slides using hand gestures through a webcam.

It uses computer vision and hand gesture recognition to provide a hands-free presentation experience.

## Features
- Move to the previous slide using a thumb gesture.
- Move to the next slide using a little-finger gesture.
- Draw or highlight content using the index finger.
- Erase annotations using the index, middle and ring fingers.
- Use the index and middle fingers as a pointer.
- Detect both left and right hands.

## Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy
- CVZone (if used in the implementation)

## Requirements
- Python
- Webcam
- Required Python libraries listed in `requirements.txt`

## How to Run

1. Clone this repository:
   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder in PyCharm.

3. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the main Python file:
   ```bash
   python main.py
   ```

## Hardware Requirements
- Webcam
- Intel i5 processor or equivalent
- 8 GB RAM recommended

## Project Objective
To provide hands-free presentation control using real-time hand detection and gesture recognition, reducing dependence on traditional keyboards and presentation clickers.
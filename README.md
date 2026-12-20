# Face Recognition Using Python & OpenCV

## Overview
A real-time face recognition system developed using Python, OpenCV and the face_recognition library. The application detects faces through a webcam and identifies known individuals by comparing their facial encodings with pre-stored reference images.

## Technologies Used
- Python
- OpenCV
- NumPy
- face_recognition
- dlib
- os

## How It Works
1. Loads reference images from the `images` folder and extracts the names from their filenames.
2. Detects faces and generates 128-dimensional facial encodings.
3. Captures live video through the webcam.
4. Compares live facial encodings with the stored encodings using face comparison and facial distance.
5. Displays the recognized person's name or labels the face as "Unknown".

## Concepts Covered
- Face Detection and Facial Encoding
- Face Comparison and Facial Distance
- Real-Time Webcam Processing
- OpenCV Image Processing

## How to Run
1. Install the libraries: `numpy`, `opencv-python`, `cmake`, `dlib` and `face_recognition`.
2. Put clear face photos in the `images` folder. Name each file after the person, like `name.jpg`.
3. Open the notebook and run all the cells.
4. The webcam opens. Press **q** to quit.

Note: if `dlib` fails to install on Windows, use a pre-built wheel. If `face_recognition` gives errors, use `numpy==1.24.4`.

## Output
Recognizes known individuals in real time and displays their names with bounding boxes around their faces. Unrecognized individuals are labelled as "Unknown".

![Demo](1_demo.png)

## Conclusion
Explored facial feature extraction and distance-based comparison to build a real-time face recognition application using Python and OpenCV.

*Sample images are used for demo purposes only.*

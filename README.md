# Face Recognition Using Python & OpenCV

## Overview
A real-time face recognition system developed using Python, OpenCV and the face_recognition library. The application detects faces through a webcam and identifies known individuals by comparing their facial encodings with pre-stored reference images.

## Technologies Used
- Python
- OpenCV
- NumPy
- face_recognition
- dlib

## How It Works
1. Loads reference images and extracts the names from their filenames.
2. Detects faces and generates 128-dimensional facial encodings.
3. Captures live video through the webcam.
4. Compares live facial encodings with the stored encodings using face comparison and facial distance.
5. Displays the recognized person's name or labels the face as "Unknown".

## Concepts Covered
- Face Detection
- Facial Encoding
- Face Comparison
- Facial Distance
- Real-Time Webcam Processing
- OpenCV Image Processing

## Output
Recognizes known individuals in real time and displays their names with bounding boxes around their faces. Unrecognized individuals are labelled as "Unknown".

## Conclusion
Explored facial feature extraction and distance-based comparison to build a real-time face recognition application using Python and OpenCV.

# Face Detection and Recognition System

A Python-based Computer Vision project that detects and recognizes human faces from images and live webcam feeds using OpenCV, YuNet, and SFace.

## Features

- Face detection from uploaded images.
- Real-time face detection using webcam.
- Face recognition using facial feature embeddings.
- Person registration with facial images.
- Face bounding boxes with identity labels.
- Unknown face detection.
- Graphical User Interface using Tkinter.
- Automatic storage of recognition results.

## Technologies Used

- Python 3.11
- OpenCV
- NumPy
- Pillow
- Tkinter
- YuNet Face Detection Model
- SFace Face Recognition Model

## Project Structure

```text
Face_Recognition_Project/
│
├── main.py
├── requirements.txt
├── face_database.json
│
├── models/
│   ├── face_detection_yunet_2023mar.onnx
│   └── face_recognition_sface_2021dec.onnx
│
├── dataset/
└── results/
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/face-detection-and-recognition-system.git
```

### 2. Open project directory

```bash
cd face-detection-and-recognition-system
```

### 3. Create virtual environment

```bash
python -m venv venv
```

### 4. Activate virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Download AI Models

Download the pretrained models from OpenCV Zoo:

- [YuNet Face Detection Model](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet)
- [SFace Face Recognition Model](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface)

Place both ONNX files inside the `models/` directory.

### 7. Run the application

```bash
python main.py
```

## How to Use

1. Launch the application.
2. Click **Register Person** to enroll a consenting participant using an image.
3. Enter the person's name.
4. Click **Upload Image** to detect and recognize faces in an image.
5. Click **Start Webcam** for real-time face detection and recognition.
6. Click **Stop Webcam** to stop the camera.

## Recognition Results

- Green bounding box: Recognized enrolled person.
- Red bounding box: Unknown person.
- Name label: Identity matched against the registered face database.

## Applications

- Computer Vision learning projects.
- Face detection demonstrations.
- Image processing applications.
- Educational AI and Machine Learning projects.

## Privacy and Limitations

This project is intended for educational and demonstration purposes. Only enroll people who have given consent. Facial embeddings are biometric data and should be stored securely. Recognition results may be inaccurate and should not be used as the sole basis for identity verification or access decisions.

## Author
Huzaifa Ijaz

## License

This project is available for educational purposes.

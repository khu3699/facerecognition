# Face Recognition System

## Description
Face Recognition is a face detection and recognition system developed using Python, OpenCV, the face_recognition library, and Tkinter.

The project implements a GUI-based facial recognition system that identifies registered individuals using facial encodings.

## Features
- Recognizes faces stored in the `images/` directory.
- Real-time face detection using a camera.
- Identifies registered individuals by matching facial encodings.
- Displays recognized names on the camera feed.
- GUI built using Tkinter.
- Supports multiple camera selections.
- Open and close camera functionality.

## Technologies Used
- Python
- OpenCV
- face_recognition
- NumPy
- Tkinter
- Pillow

## Installation

### Prerequisites
- Python 3.x
- Webcam
- Required Python libraries

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Usage

1. Clone the repository:

```bash
git clone https://github.com/khu3699/facerecognition.git
cd facerecognition
```

2. Add PNG images of individuals you want to recognize inside the `images/` directory.

3. Run the application:

```bash
python main.py
```

4. Select your camera and click **Open Camera** to begin face recognition.

## Project Structure

```text
facerecognition/
│
├── images/
│   └── known_faces.png
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Future Improvements
- Improve recognition accuracy.
- Add a database for registered users.
- Integrate face recognition with an actual door-lock mechanism.
- Improve camera compatibility.

## Credits
Developed by Khushi.


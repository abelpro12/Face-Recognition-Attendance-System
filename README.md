# Face Recognition Attendance System

A Flask web app that registers people's faces and marks their attendance automatically from a webcam.

## Features

- **Face registration:** add a new person; the app captures face images from the webcam
- **Automatic recognition:** detects faces with OpenCV and identifies them with a K-Nearest Neighbors model trained on the registered faces
- **Daily attendance files:** each day's attendance is saved as a CSV file with name, ID and time
- **East Africa Time:** dates and times use the Africa/Nairobi time zone

## Tech stack

Python, Flask, OpenCV (Haar cascade face detection), scikit-learn (KNN), NumPy, pandas, joblib

## How it works

1. Open the app and add a person: the camera captures face images and saves them
2. The KNN model is retrained on all registered faces
3. Click start: the camera recognizes faces and adds each person once to today's attendance CSV

## Run it locally

```bash
git clone <this-repo-url>
cd face-recognition-attendance
pip install -r requirements.txt
python app.py
```

## Credits

Built on top of an open-source face recognition attendance project, extended with East Africa Time support.

## Author

Abel Dereje · Full-stack Python developer

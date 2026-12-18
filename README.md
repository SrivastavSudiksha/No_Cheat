# No_Cheat

Remote online examination proctoring system that monitors candidate's webcam feed and detects suspicious behavior making cheating difficult to pull off during online exams.

## Behavior Detection

- No face detected
- Multiple people in the frame
- Gazing away from the monitor
- Phone/books, trained on our recorded videos

All detections are accompanied with timestamp and a screenshot for later review by admins.

## System architecture

![No_Cheat architecture](docs/architecture.png)

Candidate portal requests a token from the stream service and sends events to it through webcams. The python service does face detection, gaze estimation and phone/book detection and saves event snapshots. Events flagged as suspicious are posted by it to Spring Boot backend for further storage and review by admins. Scoring, liveness and identity checks are performed in the same service, while a metric script evaluates detection performance.

## Made using

Python, OpenCV, MediaPipe, YOLOv8, ONNX Runtime · Java, Spring Boot · MySQL/PostgreSQL · REST APIs

## To run

```bash
# detection service
cd detection_service
pip install -r requirements.txt
python app.py

# backend
cd backend
./mvnw spring-boot:run
```

## Project status

Under development. Next steps: browser tab switching detection, background audio detection, cloud deployment.

Developed by Sudiksha Srivastav

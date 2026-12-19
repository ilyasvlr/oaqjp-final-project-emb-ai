# Final project

Emotion Detection web application built for the IBM "Developing AI Applications with Python and Flask" final project.

The app analyses customer feedback text with the Watson NLP **EmotionPredict** service and returns the scores for anger, disgust, fear, joy and sadness, along with the dominant emotion.

## Project structure

- `EmotionDetection/` – package containing `emotion_detector`, which calls Watson NLP and formats the result
- `server.py` – Flask web server (`/emotionDetector` route), deployed on `localhost:5000`
- `test_emotion_detection.py` – unit tests for the five emotions
- `templates/index.html`, `static/mywebscript.js` – web interface

## Run

```bash
python3 -m pip install requests flask
python3 server.py
```

Blank input returns `Invalid text! Please try again!`. `server.py` scores 10/10 with pylint.

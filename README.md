# TruthLens AI — AI Image & Video Detection System

TruthLens AI is a full-stack AI media forensics web application that analyzes uploaded images and videos to classify whether they are **AI Generated**, **Real / Original**, **Possibly Manipulated**, or **Uncertain**.

It combines a dark-navy glassmorphism frontend (`HTML5`, `CSS3`, `JavaScript`) with a `Python Flask` backend, `SQLite` persistence, `OpenCV` video frame extraction, and a real pretrained Vision Transformer image detection model (`Smogy/SMOGY-Ai-images-detector` via Hugging Face `transformers` & `PyTorch`).

---

## Features

- **User Authentication & Profile Management**
  - Account registration (`signup.html`), login (`login.html`), show/hide password toggles, client + server validation, password reset workflow, profile editing (`profile.html`), password change, and logout.
  - Secure password hashing via `werkzeug.security` and signed bearer tokens via `itsdangerous`.
- **Interactive Cybersecurity Dashboard (`dashboard.html`)**
  - Welcome header, total images analyzed, total videos analyzed, AI-generated detections, original detections, SVG authenticity distribution chart, pipeline breakdown bars, and recent detection history.
- **Image Detection (`image-detection.html`)**
  - Drag-and-drop and click upload for `JPG`, `JPEG`, `PNG`, and `WEBP` (max 15 MB).
  - Live preview, loading scanner animation, neural probability bars, regional quadrant consistency check, EXIF metadata extraction, Error Level Analysis (ELA) metrics, Laplacian sharpness score, and downloadable TXT/JSON forensic reports.
- **Video Detection (`video-detection.html`)**
  - Drag-and-drop and click upload for `MP4`, `MOV`, and `WEBM` (max 50 MB).
  - Video player preview, OpenCV multi-frame sampling (up to 10 evenly spaced frames), batched neural inference on every frame, frame-by-frame thumbnail cards with timestamps & confidence scores, overall video authenticity verdict, and downloadable TXT/JSON reports.
- **Detection History (`history.html`)**
  - Search by file name, filter by media type (`Image` / `Video`) and verdict, inspect detailed modal reports, download reports, and delete records.
- **Honest Probabilistic Output**
  - Never generates random or simulated verdicts.
  - Reports `Uncertain` when model confidence falls in the ambiguous range (below 70%) without localized divergence.
  - Displays clear error messages (`HTTP 503`) if the pretrained model cannot be loaded.

---

## Project Structure

```text
c:\AI_IMAGE_DETECTER\
  frontend/
    index.html
    login.html
    signup.html
    dashboard.html
    image-detection.html
    video-detection.html
    history.html
    profile.html
    css/
      styles.css
    js/
      api.js
    assets/
      logo.svg
  backend/
    app.py
    auth.py
    database.py
    image_detector.py
    video_detector.py
    requirements.txt
    uploads/
    models/
  README.md
```

---

## Prerequisites

- Python 3.10+ (tested on Python 3.15.2)
- Internet access on first run only if `Smogy/SMOGY-Ai-images-detector` is not already present in your local Hugging Face cache (`~/.cache/huggingface/hub`).

---

## Installation & Setup

1. Open a terminal in the project root (`c:\AI_IMAGE_DETECTER`).
2. Install the backend Python dependencies:

```powershell
pip install -r backend\requirements.txt
```

---

## Running the Application

Start the Flask backend (which also serves the frontend pages and REST API):

```powershell
cd c:\AI_IMAGE_DETECTER\backend
python app.py
```

Then open your browser and visit:

```text
http://127.0.0.1:5000
```

By default, the server binds to `127.0.0.1:5000`. You can override `TRUTHLENS_HOST` and `TRUTHLENS_PORT` via environment variables if needed.

---

## Disclaimer

> AI detection is probabilistic and analyzes statistical patterns learned by the underlying neural model. No automated detector can guarantee 100% authenticity or definitively prove whether media was generated or edited.

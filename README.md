# AISG — Vision-Based Assistive Navigation System

A computer-vision-based assistive mobility prototype designed to help visually impaired users understand their surroundings through object detection, spatial awareness, obstacle tracking, scene descriptions, and audio guidance.

## Overview

AISG combines YOLOv8 object detection with computer vision and audio technologies to analyse camera input and provide spoken descriptions of detected objects and potential hazards.

The system processes images, videos, and camera streams to identify objects, estimate their relative spatial positions, track obstacles, and generate navigation-oriented audio guidance.

**This is a software prototype, not a certified assistive device or a replacement for a mobility aid.**

## Key Features

- **Object Detection:** YOLOv8n-based detection using the COCO object classes.
- **Spatial Localization:** Classifies detected objects into horizontal and vertical viewing zones.
- **Distance Estimation:** Uses bounding-box area heuristics and object-specific scaling factors to estimate distance categories.
- **Obstacle Tracking:** Tracks detected objects across frames using Intersection over Union (IoU).
- **Hazard Prioritization:** Categorizes selected objects by hazard level and generates navigation decisions.
- **Scene Description:** Produces contextual descriptions of detected objects and groups people in the scene.
- **Audio Guidance:** Converts descriptions and navigation messages into spoken announcements using gTTS and an audio playback backend.
- **OCR Sign Reading:** Optional text recognition using EasyOCR.
- **Multiple Input Modes:** Supports single images, batch images, laptop camera, phone-camera browser streaming, and video files.
- **Session Analytics:** Records inference timing, frame statistics, hazard counts, and generates session reports.

## System Architecture

```mermaid
flowchart TD
    A[Image / Video / Camera Stream] --> B[YOLOv8 Object Detection]
    B --> C[Spatial Localization]
    C --> D[Obstacle Tracking]
    D --> E[Hazard Prioritization]
    E --> F[Scene Description]
    F --> G[Navigation Engine]
    G --> H[Text-to-Speech Audio Guidance]
    B --> I[Visualization and Analytics]
    A --> J[Optional OCR Sign Reader]
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Object Detection | Ultralytics YOLOv8n |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV |
| OCR | EasyOCR |
| Audio | gTTS, Pygame, IPython Audio |
| Web Streaming | Flask, Flask-CORS |
| Data Processing | NumPy |
| Visualization | Matplotlib |
| Environment | Google Colab |

## Input Modes

1. Single image inference
2. Batch image inference
3. Laptop webcam
4. Phone-camera browser streaming
5. Video file processing

The phone-camera mode uses a Flask-based browser interface to receive camera frames.

## Getting Started

### Recommended Environment

The notebook is designed primarily for Google Colab.

1. Clone or download this repository.
2. Open `SMARTGLASSES.ipynb` in Google Colab.
3. Run the notebook cell to initialize dependencies and load the model.
4. Select an available input mode from the interactive menu.

The YOLOv8n model weights are downloaded through Ultralytics when required.

### Optional OCR Setup

Install EasyOCR if sign and text recognition is required:

```python
!pip install easyocr
```

### ngrok Configuration

Phone-camera streaming may use ngrok to expose the Flask application.

Configure the `NGROK_AUTHTOKEN` environment variable securely. Do not hardcode authentication tokens in the notebook or commit them to the repository.

## Testing

The notebook includes a built-in system validation suite covering:

- Spatial localization and distance categorization
- Obstacle tracking and object IDs
- Scene description and people grouping
- Object detection inference
- Navigation decisions
- Session analytics
- Audio announcement deduplication

**Latest validation result: 15/15 tests passed.**

These are software-level functional checks, not real-world mobility or safety validation.

## Limitations

- Distance categories are estimated using bounding-box area heuristics; they are not calibrated real-world depth measurements.
- Object detection uses a pretrained YOLOv8n model and its supported classes.
- Navigation decisions depend on visual detections and heuristic rules.
- OCR functionality requires EasyOCR and its model dependencies.
- Performance depends on hardware, camera quality, lighting, and processing conditions.
- The prototype has not been validated as a safety-critical navigation system.
- No physical smart-glasses hardware integration is included.

## Project Structure

```text
AISG/
├── SMARTGLASSES.ipynb
├── SMARTGLASSES.pdf
├── README.md
└── .gitignore
```

## Future Improvements

- Improved distance estimation using depth information.
- More robust obstacle detection and tracking.
- Expanded multilingual audio guidance.
- Improved OCR and environmental text recognition.
- Testing across diverse real-world environments.
- Integration with wearable camera hardware.

## Disclaimer

AISG is an experimental assistive-vision prototype developed for educational and research purposes. It should not be relied upon for independent navigation or collision avoidance.
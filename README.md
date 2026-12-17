# SentinelAI – AI-Powered Media Forensics Platform

**SentinelAI** is a Python-based media forensics project designed to analyze digital images and videos using computer vision and image processing techniques.

The project aims to provide useful technical indicators that help users inspect digital media and support the investigation of potentially manipulated content.

### Key Features

- **Image Analysis:** Extracts image dimensions, format, brightness, contrast, and sharpness indicators.
- **Video Analysis:** Extracts video metadata, including frame rate, duration, resolution, and frame count.
- **Face Detection:** Uses OpenCV to detect faces in images and sampled video frames.
- **REST API:** Provides an API built with FastAPI for uploading and analyzing media files.
- **Automated Processing:** Processes uploaded files and returns structured JSON analysis results.
- **Docker Support:** Makes deployment and environment setup easier.

### Technologies Used

- Python
- OpenCV
- PyTorch (planned model integration)
- FastAPI
- NumPy
- Pillow
- Docker
- Pytest

### Project Goals

The main goal is to develop a scalable AI-powered media analysis platform that can eventually integrate deep learning models for deepfake detection, image manipulation analysis, and digital media verification.

### Future Improvements

- Deep Learning-based Deepfake Detection.
- CNN and Vision Transformer integration.
- ONNX model optimization.
- Explainable AI and visual heatmaps.
- Advanced video frame analysis.
- Model performance monitoring.

### Important Note

The current version provides descriptive media analysis and face detection. It does not yet include a trained deepfake classifier or determine whether media is authentic.

**Developer:** Samil Sayedali

**Project Category:** Artificial Intelligence | Computer Vision | Python Development | Digital Media Forensics

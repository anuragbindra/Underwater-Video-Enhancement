# Underwater Video Enhancement Using AI

## Overview
Deep learning-based underwater video enhancement
project designed to improve underwater video quality.

## Objectives
- Improve underwater image clarity.
- Reduce color distortion.
- Enhance visibility and contrast.

## Technologies Used
- Python
- PyTorch / TensorFlow
- OpenCV
- NumPy

## Model Architecture

The project is based on DBR-Net (Dual-Branch Refinement Network), a deep learning-based architecture designed for underwater image enhancement.

The architecture uses a dual-branch refinement approach to improve underwater image quality by addressing common degradation issues, including:

- Color distortion caused by underwater light absorption.
- Reduced visibility and contrast.
- Loss of image details and clarity.

The network processes underwater images and produces enhanced outputs with improved visual quality.

The model is designed to support underwater image enhancement and can be integrated into a video enhancement pipeline by processing individual video frames.

## Dataset
UIEB, EUVP, UVE-38K, SUVE


## Execution

Follow these steps to set up and execute the project.

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Underwater-Video-Enhancement
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
python app.py
```

### 4. Input

Provide the underwater image or video through the application interface.

### 5. Output

The application generates an enhanced output with improved underwater visibility, color representation, and image quality.

## Authors
Anurag Bindra

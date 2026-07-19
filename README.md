# SIFT Real Madrid - Computer Vision Project

A computer vision project demonstrating SIFT (Scale-Invariant Feature Transform) keypoint detection on Real Madrid imagery.

## Overview

This project uses OpenCV's SIFT algorithm to extract and visualize distinctive keypoints from images of Real Madrid. SIFT is a powerful technique for identifying invariant features in images that remain consistent across scaling, rotation, and other transformations.

## Project Contents

- **SIFT_real_madrid.ipynb** - Main Jupyter notebook containing the complete analysis

## Features

The notebook demonstrates:

1. **Image Loading & Display**
   - Loading images from Google Drive
   - Converting between color spaces (BGR ↔ RGB)
   - Image visualization with matplotlib

2. **SIFT Keypoint Detection**
   - Full image keypoint detection and analysis
   - Extraction of SIFT descriptors (128-dimensional feature vectors)
   - Visualization of detected keypoints with rich markers

3. **Image Cropping & Analysis**
   - Region-based cropping for focused analysis
   - Comparative SIFT detection on cropped vs. original images
   - Keypoint statistics and descriptor shapes

## Key Results

- **Original Image**: 303 keypoints detected (500×350 pixels)
- **Cropped Image**: 337 keypoints detected (290×290 pixels)
- Each keypoint is represented by a 128-dimensional descriptor vector

## Requirements

- Python 3
- OpenCV (cv2)
- NumPy
- Matplotlib
- Google Colab (for the notebook execution)

## Installation

```bash
pip install opencv-python numpy matplotlib
```

## Usage

1. Open `SIFT_real_madrid.ipynb` in Google Colab or Jupyter Notebook
2. Mount your Google Drive (includes real_madrid.jpg)
3. Run the cells sequentially to:
   - Load and display the image
   - Detect SIFT keypoints
   - Visualize results with keypoint markers
   - Compare full vs. cropped image analysis

## Algorithm Overview

**SIFT (Scale-Invariant Feature Transform)** works by:
1. Building a scale-space pyramid of the image
2. Computing Difference of Gaussians (DoG) to find potential keypoints
3. Refining keypoints based on contrast and curvature
4. Assigning dominant orientations to each keypoint
5. Computing 128-dimensional descriptor vectors for each keypoint

These features are robust to:
- Scale changes
- Rotation
- Illumination variations
- Affine transformations

## Output Visualizations

- Keypoint locations marked on the original image
- Rich keypoint visualization showing scale and orientation
- Comparative analysis between full and cropped regions

## Author

MKbioinfo

## License

MIT

---

*This project is part of the Computer Vision learning series.*

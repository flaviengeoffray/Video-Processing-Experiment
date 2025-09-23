# Video Processing Experiment

## Description

This repository contains a university project focused on **motion estimation** techniques in computer vision. The project explores different approaches to estimate motion vectors between consecutive video frames, including:

- **Pixel-wise motion estimation**: Computing motion vectors for individual pixels
- **Block-based motion estimation (BMA)**: Using block matching algorithms with various block sizes
- **Node-based motion estimation**: Estimating motion at feature points (corners, textures)
- **Motion vector field regularization**: Applying smoothing techniques to improve vector field quality

The implementation includes visualization tools to compare the different methods and analyze their trade-offs between accuracy and regularity.

## ⚠️ Academic Project Warning

**This is a university project created for educational purposes.**

- The code and methods implemented here may contain errors or suboptimal approaches
- The content should not be considered as reference material for production use
- This work is part of a learning process and may not reflect best practices in computer vision
- Results and conclusions drawn may be incomplete or incorrect

## Usage

1. Ensure you have the required dependencies installed:
   ```bash
   pip install opencv-python numpy matplotlib scipy
   ```

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook 1_motion_estimation.ipynb
   ```

3. Run the cells sequentially to see the different motion estimation techniques in action.

## Author

Flavien Geoffray - EPITA SCIA 2026 - Computer Vision Course

---

*This project is submitted as part of the TVID course at EPITA.*

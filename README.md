# Image-Analysis-and-Steganography

This repository contains Python implementations for core Digital Image Processing (DIP) tasks, focusing on object detection via connected component analysis and data hiding through steganography.

## Features

- **Object Detection & Labeling (`q1.ipynb`)**
  - Custom image binarization.
  - Implementation of a 4-connectivity Connected Component Labeling (CCL) algorithm from scratch to detect and count objects (e.g., coins).
  - Car detection in images utilizing Depth First Search (DFS) on binary images to find connected components and bounding boxes.

- **Steganography & Image Superimposition (`q2.ipynb`)**
  - **Text Steganography**: Hiding secret text messages within an image using Least Significant Bit (LSB) encoding.
  - **Image Steganography**: Hiding a secret image within a cover image.
  - Extracting hidden data (text/images) from stego-images.
  - Image resizing and superimposition techniques.

- **Documentation (`REPORT.docx`)**
  - Comprehensive report outlining the methodologies, algorithms, and results of the implemented techniques.

## Files and Assets

- **Notebooks**: `q1.ipynb`, `q2.ipynb`
- **Input Images**: `coinn.jpg`, `finalcar.jpg`, `nplate1.png`, `selfie.webp`, `cars.jpg`, `coins.jpg`
- **Output Images**: `binarized_image.jpg`, `output_stages.jpg`, `stego_image.png`, `stego_image2.png`, `imgINimg.png`, `extracted_image.png`, `resized_secret.png`, `superimposed_image.png`

## Requirements

Ensure you have the following libraries installed:
- `numpy`
- `opencv-python` (`cv2`)
- `matplotlib`
- `jupyter`

## Usage

1. Clone the repository.
2. Ensure the required input images are present in the directory.
3. Run the Jupyter notebooks (`q1.ipynb` and `q2.ipynb`) to see the step-by-step implementation and output.

## Project Overview

This project analyzes and stabilizes a full classical CV pipeline for image understanding.  
The tasks include:

- Correcting faulty implementations (Gaussian smoothing, Canny, Harris, RANSAC)
- Designing a new local feature descriptor (HOG + personal variant)
- Performing image correspondence + geometric verification
- Evaluating performance across real-world variations (lighting, scale, angle)
- Conducting a cross-descriptor comparison with quantitative results

## Table of Contents

1. Algorithmic Instability Analysis
2. Local Feature Descriptor Redesign
3. Image Correspondence & Recognition Pipeline
4. Comparative Descriptor Experiment
5. Results Summary

## Algorithmic Instability Analysis

### 1. Gaussian Smoothing
- Fixed incorrect exponent and missing normalization.
- Buggy kernel sum: ~12.28 → image saturation.
- Fixed kernel sum: ~1.0 → brightness preserved.

### 2. Canny Edge Detection
- Fixed reversed threshold (low < high).
- Restored proper hysteresis behavior.

### 3. Harris Corner Detection
- Added normalization, adaptive thresholding, NMS, and subpixel refinement.
- Example improvement: Pair 1A corners → 6 (buggy) to 5,131 (fixed).

### 4. RANSAC Homography
- Threshold raised to 3.0.
- Iterations increased to 2000.
- Invalid match filtering added.

## Local Feature Descriptor Redesign

### HOG Descriptor
- Gradient-based histogram.
- L2-Hys normalization.
- Strong invariance to illumination.

### Performance
- Pair H: 9/10 inliers
- Pair H2: 19/51 inliers
- Pair H3: 4/6 inliers

HOG is selective and robust to lighting but not rotation-invariant.

## Image Correspondence & Recognition Pipeline

### Steps:
1. Descriptor matching
2. RANSAC geometric verification
3. Compute inliers + reprojection error

Results:
- Reprojection error < 3 px consistently.
- HOG yields high-quality but sparse matches.

## Comparative Descriptor Experiment

### Descriptors:
1. Base descriptor
2. HOG descriptor
3. Personal descriptor (mean/std normalization + L2 + 15×15 patch)

### Findings:
- Base: Balanced performance.
- Personal: Highest inlier count, best overall for homography estimation.
- HOG: Highest selectivity but lowest match density.

## Results Summary

### Strengths:
- Robust to illumination changes.
- Stable feature detection after fixes.
- Reliable homography estimation.

### Limitations:
- HOG struggles with rotation.
- Low matches in low-texture areas.

## Technologies Used
- Python  
- OpenCV  
- NumPy  
- Matplotlib
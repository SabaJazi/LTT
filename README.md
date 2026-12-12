# 3D Lung Tumor Tracking via Kalman Filtering (LTT)

A markerless 3D motion-tracking framework that uses **Kalman filtering and state estimation** to track dynamic respiratory tumor motion in synthetic 3D lung imaging—eliminating the need for invasive external fiducial markers.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-Signal%20%26%20Image%20Processing-0076A8?style=flat)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=flat&logo=opencv&logoColor=white)

---

## Overview

During radiation therapy and image-guided interventions, respiratory motion causes continuous 3D displacement of lung tumors. Traditional clinical workflows rely on implanted fiducial markers, which carry surgical risks. 

This project implements a non-invasive, algorithmic alternative:
- **3D State-Space Modeling:** Models tumor position and velocity across $(x, y, z)$ axes under cyclic and irregular respiratory motion patterns.
- **Kalman Filter Prediction & Correction:** Predicts tumor coordinates across sequential volumetric frames and updates state estimates using noisy imaging observations.
- **Synthetic 3D Lung Validation:** Evaluated on synthetic respiratory lung sequences to benchmark localization accuracy and noise resilience.

---

## Methodology & Pipeline

![Tracking Pipeline](assets/pipeline.png)

1. **Volumetric Preprocessing & ROI Extraction:** Isolates the target tumor region across 3D imaging frames using OpenCV / MATLAB image processing routines.
2. **State Formulation:** Defines a 6D state vector $\mathbf{x}_k = [x, y, z, v_x, v_y, v_z]^T$ capturing 3D spatial coordinates and instantaneous velocity.
3. **Recursive State Estimation:**
   - **Predict:** Projects tumor position forward using the motion transition model and process noise covariance $Q$.
   - **Update:** Incorporates noisy 3D measurements via the Kalman gain $K_k$ to minimize mean squared localization error.

---

# ROI-Free VFSS Analysis of Swallowing Motion Characteristics in Parkinson's Disease and Stroke

## Overview

This repository provides the analysis code for a study investigating swallowing motion characteristics in patients with Parkinson's disease and stroke using videofluoroscopic swallowing study (VFSS) recordings.

The proposed framework quantifies global swallowing motion without predefined anatomical regions of interest (ROIs) or manual landmark tracking.

## Analysis Pipeline

- Dense optical flow using the Farnebäck algorithm
- Global motion energy extraction
- Temporal normalization
- Jiggle and stability calculation
- Between-group statistical comparisons
- Segment-wise analysis with BH-FDR correction
- Pneumonia association analysis
- Robustness analysis
- Visualization of motion features and statistical results

## Usage

Open `VFSS_Numerical_Analysis.ipynb` in Google Colab or Jupyter Notebook and execute the cells sequentially.

The notebook uses synthetic numerical data by default, allowing users to examine the analysis pipeline without access to clinical VFSS recordings.

The synthetic data are provided for demonstration purposes and do not represent the actual clinical findings.

## Requirements

- Python 3
- NumPy
- Pandas
- SciPy
- Statsmodels
- Matplotlib
- OpenCV (for optional video processing)

## Data Availability

The original VFSS recordings and patient-level numerical data are not publicly available due to patient privacy and institutional restrictions.

Requests for access to the research data may be directed to the corresponding authors and will be considered subject to applicable ethical and institutional approvals.

## Authors

Wiha Choi, Hieyong Jeong, Jaeho Jang, HyungGi Jo, and Tae-Du Jung.

# Camera Calibration and Stereo Depth Estimation

A complete stereo vision pipeline built with OpenCV: calibrating a camera with a checkerboard, correcting lens distortion, matching features between a stereo image pair, and estimating the real-world depth of objects in the scene.

*ENGR 422 – Computer Vision, American University of Iraq, Sulaimani (AUIS), Spring 2026*

## Pipeline

1. **Camera calibration:** 15 checkerboard images (10 × 7 inner corners, 25 mm squares). Corners detected with `findChessboardCorners` and refined to sub-pixel accuracy, then `calibrateCamera` estimates the intrinsic matrix and distortion coefficients.
2. **Undistortion / rectification:** The camera was shifted along a straight edge with no rotation (80 mm baseline), forming a parallel stereo rig, so only lens distortion needs correcting.
3. **Feature matching:** SIFT keypoints with a FLANN matcher and Lowe's ratio test (12,786 good matches).
4. **Depth from disparity:** Depth is computed with the stereo equation **Z = f · b / d** for three objects at known distances.
5. **Dense disparity map:** A full-scene disparity map generated with `StereoSGBM`.
6. **Error analysis:** Calculated depth compared with tape-measured ground truth.

## Results

**Calibration:** RMS reprojection error of 1.64 px; focal length fx ≈ 2027 px, fy ≈ 2021 px.

| Object | Disparity (px) | Measured depth (mm) | Calculated depth (mm) | Error |
|---|---|---|---|---|
| Red Box | 508.3 | 350 | 319.0 | 8.9% |
| Pringles Can | 294.2 | 650 | 551.1 | 15.2% |
| Hedgehog Figurines | 196.7 | 950 | 824.3 | 13.2% |

Error grows with distance. Because depth is inversely proportional to disparity, a one-pixel matching error affects distant objects (small disparity) much more than close ones.

## Repository structure

```
├── stereo_depth_estimation.ipynb   # Full pipeline, results and discussion
├── Checkerboard-A4-25mm-10x7.pdf   # Printable calibration target
└── images/
    ├── calibration/                # 15 checkerboard images
    ├── stereo/                     # Left and right stereo pair
    └── setup/                      # Photo of the physical setup
```

## Run it

```bash
pip install opencv-python numpy matplotlib pandas
jupyter notebook stereo_depth_estimation.ipynb
```

## Tools

Python · OpenCV · NumPy · Matplotlib · pandas

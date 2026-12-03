# HandGuard CV

Real-time hand tracking using classical computer vision. HandGuard detects a hand in a webcam feed, estimates the fingertip location, measures its distance to a virtual on-screen boundary, and classifies the interaction into **SAFE**, **WARNING**, or **DANGER** states. The entire pipeline is built with **OpenCV** and **NumPy** only — no MediaPipe, no OpenPose, no deep-learning models, no cloud APIs.

## Technical Overview

The project is a single Jupyter notebook (`hand_boundary_poc.ipynb`) implementing a proof-of-concept real-time safety-zone monitor. It reads frames from a webcam, segments skin-colored regions, isolates the largest contour as the hand, estimates a fingertip point, and compares that point's distance to a fixed rectangular "virtual boundary" drawn on screen against two thresholds to decide the current safety state.

## Problem Statement

Detecting whether a hand is dangerously close to a restricted zone (e.g. a marked-off area, a virtual control panel, a hazard boundary) typically requires either specialized hardware or heavyweight pose-estimation models. This project explores whether a lightweight, dependency-light, CPU-only pipeline built from classical image-processing primitives can achieve usable real-time hand/fingertip tracking and proximity alerting without any learned models.

## Proposed Solution

A classical CV pipeline that:
1. Segments skin-colored pixels from each frame using combined HSV and YCrCb color thresholding.
2. Cleans the resulting binary mask with morphological operations.
3. Selects the largest contour above a minimum area as the hand region.
4. Computes the contour's centroid and the contour point farthest from that centroid as an estimated fingertip.
5. Measures the fingertip's distance to a fixed virtual rectangle drawn on the frame.
6. Maps that distance against two thresholds to a state machine: SAFE → WARNING → DANGER, with a blinking full-screen overlay on DANGER.

## Key Features

- Real-time detection of a user's hand, tracking of its fingertip, and triggering of safety warnings when the hand approaches a virtual on-screen boundary, built entirely with classical CV techniques.
- Hand/fingertip localization via skin color segmentation (HSV + YCrCb), morphological filtering, largest-contour selection, and centroid + farthest-point analysis.
- A configurable virtual rectangular boundary with distance-based SAFE / WARNING / DANGER classification, including a blinking "DANGER DANGER" full-frame overlay when the fingertip touches or nearly touches the boundary.
- Live on-screen FPS counter and an optional side-by-side debug view of the raw skin mask (toggled with the `c` key).
- Visual debug overlays: hand contour, convex hull, centroid marker, and the live fingertip-to-boundary distance in pixels.

## Technology Stack

- **OpenCV (`cv2`)** — video capture, color space conversion, thresholding, morphological operations, contour detection, convex hull, drawing/overlay rendering.
- **NumPy** — array operations for the color thresholds and the centroid-to-point distance calculation.
- **Python's `time` module** — FPS measurement and the DANGER-state blink timing.
- No MediaPipe, no pose-estimation frameworks, no GPU dependency — the pipeline is CPU-only.

## Methodology / Approach

- **Skin segmentation**: Each frame is Gaussian-blurred, then converted to both HSV and YCrCb color spaces. `cv2.inRange` thresholds are applied in each space (`HSV_LOWER`/`HSV_UPPER` and `YCRCB_LOWER`/`YCRCB_UPPER`), and the two binary masks are combined with a bitwise AND to reduce false positives from either color space alone. The mask is then cleaned with morphological close, open, and dilate operations.
- **Hand/fingertip localization**: `cv2.findContours` finds external contours in the cleaned mask; the largest one above `MIN_CONTOUR_AREA` (2000 px²) is treated as the hand. Its centroid is computed from image moments, and the contour point with the maximum Euclidean distance from that centroid is taken as the estimated fingertip — a simple heuristic that works well when the hand is in an open, extended pose.
- **Boundary and thresholding**: A rectangle is placed at the center of the frame, sized as a fraction of frame width/height (`RECT_W_FRAC = 0.30`, `RECT_H_FRAC = 0.25`). The fingertip's shortest distance to this rectangle (0 if inside) is computed geometrically, then compared against `WARNING_DIST_FRAC` (0.18) and `DANGER_DIST_FRAC` (0.06), each scaled by the frame's minimum dimension, to pick the current state.
- **Rendering**: Frame overlays (rectangle, state label, FPS, fingertip marker, contour/hull, DANGER blink) are drawn with OpenCV drawing primitives each frame.

## Installation

```bash
git clone https://github.com/nishi-kasat/handguard-cv.git
cd handguard-cv
pip install opencv-python numpy jupyter
```

A connected webcam is required to run the live demo.

## Usage

Open and run all cells in `hand_boundary_poc.ipynb` (e.g. via Jupyter Notebook/Lab or VS Code's notebook interface). The final cell calls `main()`, which opens the default camera (`CAMERA_INDEX = 0`) and starts the live window.

Controls while the window is active:
- `q` — quit
- `c` — toggle the side-by-side raw skin-mask debug view

Key parameters can be tuned at the top of the notebook: camera index/resolution, blur and morphology kernel sizes, boundary size fractions, warning/danger distance fractions, the HSV/YCrCb skin color ranges, and the minimum contour area.

## Limitations

- Skin-color segmentation is sensitive to lighting conditions, skin tone range, and background objects with similar coloring, and the fixed HSV/YCrCb ranges are not adaptive.
- The "farthest point from centroid" heuristic approximates a fingertip but can be thrown off by other extended parts of the hand, arm, or sleeve, or by multiple objects passing the area threshold.
- Only a single contour (the largest) is tracked, so the system does not handle multiple hands or distinguish a hand from another skin-colored object.
- The virtual boundary is a single fixed, centered rectangle with no support for custom shapes, multiple zones, or boundaries defined interactively.
- Performance and accuracy depend on hardware, camera quality, and ambient lighting; no automated tests or benchmark suite are included.

## Future Scope

- Adaptive or learned skin-color models (e.g. per-session calibration) to improve robustness across lighting and skin tones.
- Convexity-defect-based fingertip detection for more robust localization than the single farthest-point heuristic.
- Support for multiple simultaneous hands/contours and multiple or custom-shaped boundary zones.
- Packaging the notebook logic into a standalone script/module with command-line configuration instead of hard-coded constants.
- Automated evaluation (e.g. recorded test clips) to measure detection accuracy and false-alarm rate rather than relying on live manual testing.

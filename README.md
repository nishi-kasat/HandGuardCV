# HandGuard: Real-Time Virtual Boundary Protection Using Classical Computer Vision

HandGuard is a real-time computer vision prototype that detects a user’s hand, tracks its fingertip, and triggers safety warnings when the hand approaches a virtual on-screen boundary.  
The system is built entirely using **classical CV techniques** — *no MediaPipe, no OpenPose, no cloud APIs* — and runs at real-time speeds on CPU.

---

##  Features

###  Real-Time Hand Tracking (No Pose-Detection APIs)
Uses a combination of:
- Skin color segmentation (HSV + YCrCb)
- Morphological filtering  
- Largest contour selection  
- Centroid + farthest-point analysis to estimate fingertip  

###  Virtual Boundary Interaction
A virtual rectangle is drawn on the screen.  
The system measures fingertip distance to this boundary and classifies interaction into:

- **SAFE** – Hand is far from the virtual object  
- **WARNING** – Hand is approaching the boundary  
- **DANGER** – Hand is extremely close or touching  
  - Displays a large blinking overlay: **“DANGER DANGER”**

###  Real-Time Performance
- CPU-only execution  
- OpenCV + NumPy only  
- Runs at **8–25 FPS** depending on hardware and resolution  

---

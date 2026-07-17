# Motion & Face Detection

A simple OpenCV script that detects motion via frame differencing and highlights
faces using a Haar cascade classifier, all from a live webcam feed.

## How it works

- Captures consecutive frames from the default webcam.
- Converts frames to grayscale and applies Gaussian blur to reduce noise.
- Computes the absolute difference between frames and thresholds it to find
  regions of movement.
- Draws green bounding boxes around contours large enough to be considered
  motion (area > 1000 px).
- Runs a Haar cascade face detector on each frame and draws red bounding
  boxes around detected faces.
- Displays the annotated feed in a window until `q` is pressed.

## Requirements

- Python 3.7+
- OpenCV (`opencv-python`)

Install dependencies:

```bash
pip install opencv-python
```

## Usage

```bash
python motionDetection.py
```

Press `q` to quit.

## Files

- `motionDetection.py` — main script (motion + face detection)
- `haarcascade_frontalface_default.xml` — pre-trained Haar cascade for frontal
  face detection (from OpenCV)

## Notes / possible improvements

- The face detector is currently re-instantiated every frame; loading it once
  before the loop would be more efficient.
- Motion detection currently compares `frame1` vs `frame2` but only advances
  one frame per loop in a way that reuses the previous `frame2` as the new
  `frame1` — works, but could be clarified.
- Consider adding a `requirements.txt` and command-line args for camera index
  or detection thresholds.

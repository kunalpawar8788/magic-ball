# Hand Control · Particle Sphere

A single-file web toy: a 3D sphere of 3,000 particles that you steer with your hands through the webcam, using MediaPipe Hands (Tasks Vision `HandLandmarker`). No frameworks, no build step; everything lives in `index.html`.

## Run

Camera access needs a secure context, so serve the folder over `localhost` (opening the file directly works in some browsers but not all):

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Click **Enable camera**, allow access, and hold a hand up. The MediaPipe library and model load from jsDelivr and Google Storage on first use.

## Gestures

| Gesture | Effect |
| --- | --- |
| One hand | The sphere follows your palm; moving or flicking the hand spins it, tilting the hand adds a slow roll |
| Pinch and hold (thumb + index) | A charge ring fills over ~1.4 s; release to blast the particles across the screen, then they spring back into the sphere. More charge means a bigger blast |
| Two hands | The sphere sits between your hands; spread them apart to grow it, bring them together to shrink it |
| Fingers raised (0 to 5, summed across hands) | Changes the particle colour: bone, ice, mint, amber, rose, violet |

**Webcam background** shows the mirrored camera feed full screen behind the particles.

Without a camera: drag to spin, scroll to resize, double-click to explode.

## Tuning

Constants at the top of the script control particle count, pinch thresholds, charge time, reform delay, scale limits and the colour palette.

## Author

[kunalpawar8788](https://github.com/kunalpawar8788)

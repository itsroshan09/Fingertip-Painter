# Fingertip Painter

A webcam drawing tool built with MediaPipe Hands and HTML Canvas. A double pinch toggles the pen, so the user can move between strokes without drawing a connecting line.

## How it works

| Source | Responsibility |
| --- | --- |
| [index.html](index.html) | Loads MediaPipe camera and hand tracking scripts alongside the controls. |
| [app.js](app.js) | Smooths fingertip positions, detects pinch transitions, stores strokes and exports a PNG. |
| [styles.css](styles.css) | Defines the drawing workspace and control layout. |

## Local setup

Serve the repository root with Python 3 using `python -m http.server 8000 --bind 127.0.0.1`. Open [localhost:8000](http://localhost:8000/) in a modern browser. Enable the webcam and allow the external MediaPipe assets to load. Use HTTPS for a remotely hosted demo.

## Walkthrough

1. Start the camera and hold one hand in view.
2. Pinch twice to enter drawing mode. Move your index finger to draw.
3. Double pinch again to stop. Change the brush size or color for the next stroke.
4. Undo a stroke or export the canvas as `fingertip-paint.png`.

## Gesture detection

A pinch is detected when normalized thumb and index fingertip distance falls below `0.06`. The app counts the transition into a pinch, so holding the fingers together counts once. The image-to-image integration contains a placeholder endpoint. PNG export uses the local canvas.

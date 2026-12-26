# Fingertip Painter

A webcam drawing tool built with MediaPipe Hands and HTML Canvas. A double pinch toggles the pen, so the user can move between strokes without drawing a connecting line.

## Why I built this

I wanted to draw in the air without keeping the pen down every time my hand moved. The core interaction problem was separating where the fingertip is from whether the user intends to draw. A double pinch acts as a switch between those states.

## How it works

| Source | Responsibility |
| --- | --- |
| [index.html](index.html) | Loads MediaPipe camera and hand tracking scripts alongside the controls. |
| [app.js](app.js) | Smooths fingertip positions, detects pinch transitions, stores strokes and exports a PNG. |
| [styles.css](styles.css) | Defines the drawing workspace and control layout. |

## Design decisions and trade-offs

The app reads hand landmarks and smooths the screen position before recording a point. Each update moves the cursor a quarter of the remaining distance toward the observed fingertip. This reduces jitter at the cost of a small delay. A minimum distance test prevents a stationary hand from adding large numbers of nearly identical points.

A stroke is stored as points with brush size and color. Replaying those points lets the app redraw earlier work and remove an entire stroke when Undo is selected.

## Parameters worth experimenting with

| Constant | Current value | Effect |
| --- | --- | --- |
| `SMOOTHING_ALPHA` | 0.25 | Fraction of the distance applied to the next cursor position |
| `DOUBLE_PRESS_WINDOW` | 400 ms | Upper time limit between two pinch starts |
| `MIN_DIST` | 2 | Minimum movement required to add the next stroke point |

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/Fingertip-Painter.git
cd Fingertip-Painter
```

### 2. Prepare the runtime

Serve the repository root with Python 3 using `python -m http.server 8000 --bind 127.0.0.1`. Open [localhost:8000](http://localhost:8000/) in a modern browser. Enable the webcam and allow the external MediaPipe assets to load. Use HTTPS for a remotely hosted demo.

### 3. Configure the demo

Use a well-lit background with one hand fully visible. If the canvas appears but tracking does not start, check camera permission and verify that the external camera and hand tracking scripts loaded before `app.js`. On Windows the local server command can also be run with `py -3` in place of `python`.

## Walkthrough

1. Start the camera and hold one hand in view.
2. Pinch twice to enter drawing mode. Move your index finger to draw.
3. Double pinch again to stop. Change the brush size or color for the next stroke.
4. Undo a stroke or export the canvas as `fingertip-paint.png`.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| Hold a single pinch | A held gesture should not toggle the pen repeatedly. |
| Pinch, release and pinch within 400 ms | Watch the indicator switch between Idle and Drawing. |
| Draw in two colors and undo | The earlier stroke should remain with its original color. |
| Export after moving the cursor | Inspect the PNG and compare it with the accumulated artwork. |

## What I would improve next

Calibrate the pinch distance relative to hand size, expose a smoothing control and provide a keyboard toggle for people who cannot reliably perform a double pinch. I would test gesture detection with recorded landmark coordinates independently of camera access.

## Gesture detection

A pinch is detected when normalized thumb and index fingertip distance falls below `0.06`. The app counts the transition into a pinch, so holding the fingers together counts once. The image-to-image integration contains a placeholder endpoint. PNG export uses the local canvas.

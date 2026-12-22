# AI Hand Draw

Draw in the air and pop bubbles with your hand, straight from the browser. The camera tracks your hand and the app turns its movement into drawing and a small game. The interface is in Persian.

Live demo: <https://ai.velaryon.ir>

## Features

- Real-time tracking of 21 hand landmarks using Google's MediaPipe Hand Landmarker
- **Light painting:** draw with your index finger, change colours, clear the screen
- **Bubble hunt:** a 30-second game; smaller bubbles are worth more points
- Synthesised sound effects and haptic feedback
- Lighter rendering on phones and tablets
- All processing runs on the device; camera frames are never uploaded

## Gestures

| Gesture | Draw mode | Bubble hunt |
|---|---|---|
| Index finger up | Draw a line | Pop bubbles |
| Fist | Lift the pen | - |
| Victory sign | Change colour | - |
| Open palm (hold) | Clear the screen | Start a round |

## Getting started

Requirements: [Node.js](https://nodejs.org), a camera and an up-to-date browser.

```bash
node server.js
```

Open <http://localhost:8080>, wait for the model to load and allow camera access.

Set the `PORT` environment variable to use another port. Browsers only allow camera access on `localhost` or over HTTPS.

`server.js` is meant for local testing only. It serves every file in the project folder, so do not use it in production.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `1` | Light painting |
| `2` | Bubble hunt |
| `F` | Full screen |
| `M` | Mute / unmute |

## Project structure

```text
index.html                  Interface, gesture logic and game
server.js                   Minimal local static server
project-report.md / .pdf    Project overview (Persian)
vendor/
  vision_bundle.mjs         MediaPipe Tasks Vision library
  wasm/                     WebAssembly runtime
  hand_landmarker.task      Hand landmark model
  font/Vazirmatn.woff2      Persian font
```

## Tips

- Use a well-lit room.
- Keep your whole hand inside the frame.
- Stay about 0.5 to 1 metre from the camera.

## Credits

- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) by Google (Apache License 2.0). The hand model is pre-trained; it was not trained as part of this project.
- [Vazirmatn](https://github.com/rastikerdar/vazirmatn) font (SIL Open Font License)

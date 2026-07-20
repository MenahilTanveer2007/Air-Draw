# Air Draw ✋🎨

Draw in thin air — no mouse, no stylus, no touchscreen. Just your hand and a webcam.

Air Draw uses **MediaPipe** for real-time hand landmark detection and **OpenCV** for rendering, letting you sketch on a live video canvas by moving your index finger through the air.

## Demo

> Raise your index finger to draw. Raise index + middle together to pause or pick a color. That's it.

## Features

- 🖐️ Real-time hand & finger tracking (MediaPipe Hands)
- ✏️ Draw by moving your index finger in the air
- 🎨 On-screen color palette (magenta, blue, green, orange)
- 🧽 Built-in eraser mode
- 💾 Save your sketch as a PNG anytime
- ⚡ Live FPS counter for performance monitoring

## Controls

| Action | Gesture / Key |
|---|---|
| Draw | Raise **only** your index finger |
| Pause / Select color | Raise **index + middle** fingers together |
| Pick a color | While pausing, hover over a swatch at the top |
| Erase | Select the "ERASE" swatch |
| Clear canvas | Press `c` |
| Save drawing | Press `s` |
| Quit | Press `q` |

## Installation

```bash
git clone https://github.com/<your-username>/air-draw.git
cd air-draw
pip install -r requirements.txt
```

## Usage

```bash
python src/air_draw.py
```

Make sure your webcam is connected and not in use by another application.

## Project Structure

```
air-draw/
├── src/
│   └── air_draw.py      # Main application
├── assets/               # Screenshots / demo media
├── requirements.txt
├── .gitignore
└── README.md
```

## Tech Stack

- Python 3.8+
- [OpenCV](https://opencv.org/) — video capture & rendering
- [MediaPipe](https://google.github.io/mediapipe/) — hand landmark detection
- NumPy — canvas/array operations

## How It Works

1. OpenCV captures live webcam frames.
2. MediaPipe detects 21 hand landmarks per frame.
3. The app checks which fingers are extended to decide the mode (draw / pause / select).
4. Index fingertip coordinates are used to draw lines on a persistent canvas layer.
5. The canvas is masked and blended with the live video feed each frame.

## Future Improvements

- [ ] Multi-hand support for two-handed drawing
- [ ] Shape recognition (auto-detect circles, lines, rectangles)
- [ ] Adjustable brush thickness via pinch gesture
- [ ] Undo/redo history

## License

MIT License — free to use, modify, and share.

## Author

Built by Menahil, Biomedical Engineering student exploring computer vision beyond the core curriculum.

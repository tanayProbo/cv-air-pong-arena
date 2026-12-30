# CV Air Pong Arena

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Webcam motion-controlled arcade Pong game pitting your movement against an AI paddle.**

Category: **Interactive Games & Gesture Apps**

## Features

- Detects vertical centroid of motion on the left side to steer your paddle
- Smart AI opponent on the right side with scorekeeping
- Live motion overlay + arcade neon styling

## Installation

```bash
git clone https://github.com/tanayProbo/cv-air-pong-arena.git
cd cv-air-pong-arena
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `r`: Reset score
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)

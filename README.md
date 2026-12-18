# Softball Exit Speed from Video

Estimates the exit speed of a softball hit off a tee from a single high-fps video. The notebook finds the ball in each frame, removes outliers with RANSAC, fits a velocity, and converts pixels to mph using the known size of a 12" softball.

It compares two ball detectors:

- **color**: finds the largest yellow blob in each frame
- **blob**: subtracts the background and finds a ball-shaped blob moving fast in a straight line

On the 6 labeled swings, mean absolute error is 2.09 mph for color and 1.86 mph for blob.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

Open `eval.ipynb` in VS Code, select the `.venv` kernel, and click **Run All**.

Or run it in the browser:

```bash
pip install notebook
jupyter notebook eval.ipynb
```

Metrics and figures appear in the notebook. Predictions are saved to `eval_results.csv`, and extracted frames to `eval_frames/`.

## Adding videos

1. Put the video in `eval_videos/`. Use the original high-fps recording (not a slow-mo export), with a still camera, one swing, and the ball on the tee in the first frame.
2. Add a row to `eval_videos/labels.csv` with `filename,speed_mph`. Use `x` if the speed is unknown.

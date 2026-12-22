# S2 – Basics of Object Detection with YOLO (Revision Notes)

Notebook: M1S2_object_detection_yolo.ipynb. Task: real-time **pedestrian detection** using a **pre-trained YOLO v11** (Ultralytics). No training is done; this is about applying a ready model (inference).

Legend: **[NB]** = taught in the notebook. **[Extra]** = my added background, not stated in the notebook.

---

## 1. What is object detection?
Image classification answers "what is in the image?". **Object detection** answers "what is where?" by producing, for every object:
1. **Bounding box coordinates**
2. **Confidence score** (how sure the model is)
3. **Class label** (person, car, dog...)

Use cases **[NB]**: autonomous driving, video surveillance, smart cities, human-computer interaction.

## 2. What is YOLO?
**YOLO = "You Only Look Once"**.
- **Single-stage detector**: looks at the image once and predicts boxes and class labels in **one forward pass**.
- Older approaches scanned the image multiple times. YOLO is therefore very fast, which suits **real-time video**.
- **[Extra]** Two-stage detectors (e.g. Faster R-CNN) first propose regions, then classify them. They are often more accurate but slower. YOLO trades a little accuracy for speed.

## 3. Pre-trained model and dataset
- Model: **YOLO11** from the `ultralytics` package. Weights file `yolo11n.pt` (**n = Nano**, about 5 to 10 MB), auto-downloaded on first use.
- Trained on the **COCO dataset: 80 object categories**. **Class ID 0 = "person"**, so pedestrian detection works without any custom dataset.
- `model.names` prints the id-to-label mapping.
- Model size trade-off: swap `yolo11n.pt` for `yolo11x.pt` to get **higher accuracy but lower speed**. **[Extra]** The sizes are n, s, m, l, x, from small/fast to large/accurate.

## 4. Inputs supported
Images (`.jpg`, `.png`), videos (`.mp4`), and webcam streams (real time).

## 5. Setup
```python
# pip install ultralytics opencv-python matplotlib
from ultralytics import YOLO
import cv2, matplotlib.pyplot as plt
model = YOLO("yolo11n.pt")
print(model.names)
```

## 6. Inference on a static image
```python
results = model("data/pedestrian_image.jpg", conf=0.4, classes=[0])
detections = results[0].boxes
```
Key arguments:
| Arg | Meaning |
|---|---|
| `conf=0.4` | Confidence threshold: drop detections with confidence below 0.4 |
| `classes=[0]` | Only keep class 0 (person); filters out cars, dogs, etc. |
| `verbose=False` | Silence per-frame logging (used in the video loop) |

Reading results:
- `results[0]` is the result for the first (only) image. `.boxes` holds all detections.
- For each `box`:
  - `box.xyxy[0]` gives `(x1, y1, x2, y2)`: top-left and bottom-right corners. Cast with `map(int, ...)`.
  - `box.conf[0]` gives the confidence.
- Draw with `cv2.rectangle(img, (x1,y1), (x2,y2), (0,255,0), 2)` and label with `cv2.putText(..., (x1, y1-10), ...)` (the label sits just above the box).
- Convert BGR to RGB before `plt.imshow` (same trap as in S1).

## 7. Inference on video (frame by frame)
A video is a sequence of images (frames). The pipeline:
1. `cap = cv2.VideoCapture(path)`. Use `0` instead of a path for a webcam.
2. Read properties: `cap.get(cv2.CAP_PROP_FRAME_WIDTH)`, `..._HEIGHT`, `..._FPS`.
3. Create a writer: `cv2.VideoWriter(out_path, cv2.VideoWriter_fourcc(*'mp4v'), fps, (w, h))`.
4. Loop: `success, frame = cap.read()`. Break when `not success`. Run `model(frame, classes=[0], conf=0.5, verbose=False)`, draw boxes and labels, then `out.write(frame)`.
5. Release: `cap.release()`, `out.release()`.
6. Display with `IPython.display.Video(path, embed=True)`.

Notes:
- The output frame size passed to `VideoWriter` **must match** the frames you write, or the output file will be broken or empty.
- On Google Colab, the optional `ffmpeg` command re-encodes to **H.264** so browsers can play it (the `mp4v` codec often doesn't play in-browser).
- The notebook uses `conf=0.4` for the image and `conf=0.5` for the video.

## 8. Confidence threshold trade-off
- **Lower `conf`** catches more people but can create **"ghost" detections** (false positives).
- **Higher `conf`** gives cleaner results but may miss people (false negatives).

## 9. Suggested extensions from the notebook
- Try other model sizes (`yolo11x.pt`).
- Tune `conf`.
- Add a **counter** for the number of people in each frame (`len(result.boxes)`).
- Run on a **webcam stream**.

## 10. Background (not in the notebook, useful for interviews)
- **NMS (Non-Maximum Suppression)**: YOLO may predict several overlapping boxes for one object. NMS keeps the highest-confidence box and discards boxes that overlap it too much.
- **IoU (Intersection over Union)** = overlap area / union area of two boxes. It is used in NMS and in evaluating detection quality.
- **mAP (mean Average Precision)** is the standard metric to compare detectors.
- **Fine-tuning** YOLO on your own labelled data is the next step when the 80 COCO classes aren't enough.

## Quick revision
- YOLO = single-stage, one forward pass, fast, real-time.
- Output per object = box + confidence + class.
- `yolo11n.pt` pre-trained on COCO (80 classes); person = class 0.
- `model(source, conf=..., classes=[0])`, then `results[0].boxes`, `box.xyxy`, `box.conf`.
- Video = `VideoCapture` loop, detect on each frame, `VideoWriter` to save.

## Self-test questions
1. What does "single-stage detector" mean, and why does it suit real-time use?
2. What three things does a detection contain?
3. How do you restrict detection to pedestrians only?
4. What happens when you lower the confidence threshold?
5. Why must `VideoWriter` be given the same width/height/fps as the source frames?
6. Nano vs X model: what is the trade-off?

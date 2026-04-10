# Road Damage Detection (Streamlit + YOLOv8)

This repository contains a **Road Damage Detection web application** built with **Streamlit** and powered by a **YOLOv8 object detection model**. The app lets you detect common road issues from:

- **Realtime webcam feed**
- **Images**
- **Videos**

### Detected classes

The detector is configured for 4 road-damage categories:

- Longitudinal Crack
- Transverse Crack
- Alligator Crack
- Potholes

---

## Demo preview

### Image detection

![Image demo](resource/RDD_Image_Example.gif)

### Video detection

![Video demo](resource/RDD_Video_Example.gif)

---

## Project structure (important files)

- `Home.py`: Streamlit home page
- `pages/1_Realtime Detection.py`: webcam detection (Streamlit WebRTC)
- `pages/2_Image Detection.py`: upload image → predict → download result
- `pages/3_Video Detection.py`: upload video → process → download result
- `scripts/download_rdd2022.py`: optional dataset downloader (RDD2022)
- `training/`: dataset prep + training + evaluation notebooks

---

## Run locally

### 1) Create environment (recommended)

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Start the app

```bash
streamlit run Home.py
```

### Model weights

This project **does not commit model weights to GitHub**.  
When you open any detection page, the app automatically downloads the pretrained weight file into `models/`.

---

## Dataset (optional, for training/evaluation)

You can use the app without any dataset (just upload your own images/videos).  
If you want the public **RDD2022** dataset locally for training or evaluation, use the downloader script:

```bash
# Example: download + extract RDD2022 India (large download)
python scripts/download_rdd2022.py --countries india

# Example: download India + Japan
python scripts/download_rdd2022.py --countries india japan
```

The extracted data will be placed under `training/dataset/` and is **ignored by `.gitignore`** (so you don’t accidentally push GBs of data).

---

## Training workflow (what the notebooks do)

The `training/` folder contains 3 notebooks:

- `0_PrepareDatasetYOLOv8.ipynb`
  - Converts **PascalVOC XML** annotations into **YOLO format** labels
  - Keeps only the 4 classes used by this app
  - Creates a **train/val split** (RDD2022 test labels are not provided publicly)
  - Filters most “background-only” images to reduce imbalance

- `1_TrainingYOLOv8.ipynb`
  - Trains a YOLOv8 model using Ultralytics training APIs

- `2_EvaluationTesting.ipynb`
  - Runs validation and prints metrics (Precision / Recall / mAP)

---

## Notes / limitations

- Realtime webcam uses `streamlit-webrtc`, so webcam permissions and browser support matter.
- Video processing runs inference per-frame and can be slow on CPU.

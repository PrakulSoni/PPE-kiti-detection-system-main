# 🛠️ PPE Kit Detection System

**Personal Protective Equipment (PPE) Detection** using **YOLOv8** for workplace safety monitoring.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FF00?style=for-the-badge&logo=ultralytics&logoColor=black)
![Ultralytics](https://img.shields.io/badge/Ultralytics-%23000000.svg?style=for-the-badge&logo=ultralytics&logoColor=white)

## 📋 Overview

This project aims to detect workers and their **Personal Protective Equipment (PPE)** such as helmets, safety vests, gloves, etc., in real-time or on images/videos using the YOLOv8 object detection model.

It includes training, evaluation, and inference scripts for a PPE detection system.

## ✨ Features

- YOLOv8n model training on custom PPE dataset
- Model validation and evaluation
- Support for image inference
- Easy-to-use training and evaluation scripts
- Jupyter Notebook for experimentation and visualization

## 📁 Project Structure

```bash
PPE-Kit-Detection-System/
├── dataset/                  # Your dataset folder
│   ├── data.yaml
│   ├── train/
│   ├── val/
│   └── test/
├── runs/detect/train/        # Training results (auto-generated)
├── train.py                  # Training script
├── eval.py                   # Model validation script
├── inference.py              # (Optional) Inference script
├── YOLO_on_trial_images.ipynb # Experimentation notebook
├── requirements.txt
└── README.md
🚀 Installation
Bashgit clone https://github.com/yourusername/PPE-Kit-Detection-System.git
cd PPE-Kit-Detection-System

# Create virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows

pip install -r requirements.txt
📦 Requirements
Create a requirements.txt file with:
txtultralytics
opencv-python
matplotlib
numpy
💻 Usage
1. Train the Model
Bashpython train.py
2. Evaluate the Model
Bashpython eval.py
3. Run Inference (You can create inference.py)
Pythonfrom ultralytics import YOLO

model = YOLO("runs/detect/train/weights/best.pt")
results = model("path/to/test/image.jpg", conf=0.25, save=True)
📊 Dataset

Custom PPE dataset (currently in dataset/ folder)
Format: YOLOv8 compatible (labels in .txt format)
Classes: Person, Helmet, Vest, etc. (update according to your data.yaml)

🔧 Current Status

Basic training pipeline implemented
Model trained on limited trial images (~19-20 images)
Experimentation done on person detection + nested object detection
Currently working on improving PPE-specific detection accuracy

📌 Future Improvements

Increase dataset size with more diverse PPE images
Fine-tune with more epochs and better hyperparameters
Add real-time video detection
Deploy model using Flask / FastAPI / Streamlit
Add tracking (using ByteTrack or Norfair)
Improve nested detection (PPE items inside person bounding boxes)

🤝 Contributing
Contributions are welcome! Feel free to open issues or submit pull requests.
📄 License
This project is licensed under the MIT License.

Made with ❤️ for Workplace Safety
text---

### Quick Tips:

1. Replace `yourusername` with your actual GitHub username.
2. Update the **Classes** in the Dataset section based on what you have in `data.yaml`.
3. Add some screenshots/gifs of your model detections in the repo and link them in the README (highly recommended).
4. Add a badge for your best model mAP if you have good results.
2. Update the **Classes** in the Dataset section based on what you have in `data.yaml`.
3. Add some screenshots/gifs of your model detections in the repo and link them in the README (highly recommended).
4. Add a badge for your best model mAP if you have good results.

# 🕵️ DeepFake Detector

This project is a simple **image-based DeepFake detection app** built using **TensorFlow** and **Gradio**.

## 🚀 Features
- Upload any image to check if it's **real** or **AI-generated (DeepFake)**.
- Displays probability (p) and a clear explanation of threshold-based confidence.
- Easy-to-use browser interface built with Gradio.

## 🧠 Model
The model (`best_model.keras`) is a binary classifier trained on a DeepFake vs. Real dataset using CNN-based architecture.

## 🧩 Installation

```bash
git clone https://github.com//DeepFake-Detector.git
cd DeepFake-Detector
pip install -r requirements.txt

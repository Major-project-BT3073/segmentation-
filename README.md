Leaf Disease Detection using Deep Learning
Overview

This project uses deep learning to automatically detect plant leaf diseases from images. It combines image segmentation (U-Net) and classification (EfficientNet) to improve accuracy and reliability.

Key Features
Leaf segmentation using U-Net
Disease classification using EfficientNet
Supports binary and multi-class prediction
Model interpretability with Score-CAM
Dataset

PlantVillage Dataset
https://github.com/spMohanty/PlantVillage-Dataset

Tech Stack
Python
PyTorch
EfficientNet
Grad-CAM / Score-CAM
Project Workflow
Data preprocessing and augmentation
Leaf segmentation using U-Net
Feature extraction and classification
Visualization using Score-CAM
How to Run
1. Install Dependencies
pip install torch torchvision efficientnet_pytorch grad-cam
2. Run the Project
jupyter notebook
Results
Accurate detection of leaf diseases
Improved performance using segmentation + classification
Visual explanation of model predictions
Applications
Smart agriculture
Crop monitoring systems
AI-based disease detection tools
Future Work
Deploy as a web application
Add real-time detection
Extend to multiple crops

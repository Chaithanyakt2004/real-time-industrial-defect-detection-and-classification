# Real-Time Industrial Defect Detection and Classification

A deep learning computer vision system built for automated quality inspection and real-time industrial defect detection and classification.

## Overview
Manual visual inspection in manufacturing is slow and prone to inconsistency. This project combines object segmentation, dataset balancing, multi-backbone CNN classifiers, pseudo-label fine-tuning, and an interactive Gradio interface to identify and classify industrial defects efficiently.

## Key Features
- **Segmentation & Object Isolation:** Segments target items/regions before defect classification to reduce background noise.
- **Dataset Balancing & Augmentation:** Handles class imbalance between normal and defective samples using targeted augmentation.
- **Multi-Backbone Deep Learning:** Explores and compares architectures such as ResNet, MobileNet, and EfficientNet alongside pseudo-label fine-tuning.
- **Interactive Inference UI:** Provides a Gradio-based interface for testing images and inspecting classification results.

## Tech Stack
- **Language & Frameworks:** Python, PyTorch
- **Computer Vision & UI:** OpenCV / Torchvision, Gradio

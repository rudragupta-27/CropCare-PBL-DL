# 🌱 CropCare AI – Crop Disease and Pest Surveillance System

CropCare AI is a deep learning-based agricultural assistance system designed to identify plant diseases through leaf image classification. The project leverages Convolutional Neural Networks (CNNs) and Transfer Learning with ResNet50 to classify plant leaf images into different disease categories using the PlantVillage dataset.

The system provides an interactive Gradio-based GUI where users can upload plant leaf photographs and receive disease classification predictions along with confidence scores.

## Key Features
- **Plant Disease Classification:** Identifies plant diseases using leaf images.
- **CNN Model:** Implements a custom CNN as a baseline classification model.
- **ResNet50 Transfer Learning:** Uses a pretrained ResNet50 architecture for image classification.
- **Model Evaluation:** Evaluates performance using accuracy, F1-score, classification reports, and confusion matrices.
- **Interactive GUI:** Provides an easy-to-use Gradio interface for image uploads and predictions.
- **Prediction Validation:** Includes confidence-based rejection to handle uncertain predictions.

## Technology Stack
- Python
- TensorFlow / Keras
- CNN
- ResNet50
- NumPy
- Matplotlib
- Scikit-learn
- Gradio
- Google Colab

## Advanced Modules (Experimental)
The project also includes architecture implementations for:
- U-Net for disease segmentation.
- YOLO for pest detection.
- LSTM for disease progression analysis.
- Variational Autoencoder (VAE) for image generation.

These modules require additional task-specific datasets and training before they can be used for actual predictions.

## Dataset
PlantVillage dataset – used for training and evaluating the plant disease classification models.

## Objective
To explore the application of Artificial Intelligence and Deep Learning in agriculture by developing an accessible system for automated plant disease identification.
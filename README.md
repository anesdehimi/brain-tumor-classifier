# Brain Tumor Classifier

A deep learning CNN model built with PyTorch that classifies MRI brain scans into four tumor categories.

## Features

- Convolutional Neural Network
- PyTorch implementation
- Image preprocessing and normalization
- Training and evaluation pipeline

## Dataset Structure

data/
training/
testing/

## Model Architecture

Conv2D → ReLU → MaxPool
Conv2D → ReLU → MaxPool
Conv2D → ReLU → MaxPool
Flatten → Linear → Dropout → Linear

## Installation

pip install -r requirements.txt

## Training

python train.py

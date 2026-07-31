# Rock Paper Scissors CNN

This project classifies rock, paper, and scissors images with a basic CNN model.

## Project Goal

The goal is to build an image classification model that predicts one of three classes from an uploaded hand gesture image.

## Dataset

The dataset contains image folders for:

- rock
- paper
- scissors

## Workflow

- checked image folders and class counts
- created train and validation image data with ImageDataGenerator
- built a basic CNN model
- used Conv2D, MaxPooling2D, Flatten, Dense, and Dropout layers
- trained the model for 3 epochs
- visualized accuracy and loss curves

## Result

The model reached about 0.94 validation accuracy.

## Tools

- tensorflow
- keras
- matplotlib
- numpy

## Files

- `rock_paper_scissors_cnn.ipynb`: project notebook
- `README.md`: project summary
- `requirements.txt`: required Python libraries


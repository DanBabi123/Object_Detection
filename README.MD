Object Detection on MNIST Digits:

This project implements a simple object detection model using TensorFlow and Keras to detect and classify handwritten digits from the MNIST dataset. It includes custom data loading with synthetic bounding box generation, a custom model architecture with separate classification and regression heads, and visualization tools for ground truth and predictions.

Table of Contents:

Features
Installation
Usage
Project Structure
Results

Features:
Custom Data Loader: Loads the MNIST dataset and generates synthetic bounding boxes for each digit.
DetectionModel: A custom Keras Model with a shared convolutional backbone and two heads: one for digit classification (softmax) and one for bounding box regression (linear output).
IoU Calculation: Implements Intersection over Union (IoU) for evaluating bounding box predictions.
DetectionMetrics: Custom metrics class for tracking classification loss, regression loss, accuracy, and IoU during training.
Training Loop: A custom training loop that combines classification and regression losses.
DetectionVisualizer: Displays sample images with ground truth bounding boxes and compares predictions against ground truth.
Model Evaluation: Evaluates the trained model on both training and validation sets, providing classification accuracy, mean IoU, and percentage of good detections.
Model Saving: Saves the trained model for future use.

Installation:
To run this notebook, you'll need the following Python libraries. You can install them using pip:

pip install tensorflow numpy matplotlib scikit-learn
Usage
Clone the repository or download the notebook file.
Open the notebook in a Jupyter environment (like Google Colab, Jupyter Lab, or Jupyter Notebook).
Run all cells sequentially. The notebook will:
Load the MNIST dataset.
Preprocess the images and generate synthetic bounding boxes.
Initialize and train the DetectionModel.
Visualize training progress and final predictions.
Save the trained model.
Project Structure
jke0REo7bqZE: Imports necessary libraries.
Unotv6DWbwpy: Defines MMinDataLoader for data loading and synthetic bounding box generation.
W4VFziApc4Hq: Prints shapes of the processed training and validation data.
39BpA03pdInz: Defines DetectionVisualizer for displaying images and bounding boxes, and shows sample training data.
Cmqv78Z7eK0v: Defines DetectionModel, the core neural network architecture.
1d1JsPF7edGX: Implements the calculate_iou function.
387_4BXueoo1: Defines DetectionMetrics for custom metric tracking.
jb-w6DQJezD6: Defines train_step function and sets up tf.data.Dataset pipelines.
B0CK4W1BfAeS: Contains the main training loop, running for 5 epochs and printing metrics.
19vtCs4TkOy6: Plots the training history for accuracy, IoU, and loss components.
VNqN-WXNv9pH: Defines evaluate_model and runs evaluation on training and validation sets, including visualization of predictions.
2wof5OvIw1O6: Saves the trained DetectionModel to object_detection_model.h5.

Results:
The model achieves high classification accuracy and IoU scores on both the training and validation sets, indicating successful learning of both digit classification and bounding box prediction. The plot_training_history function provides a visual overview of the model's performance convergence over epochs.

# Handwritten Digit Recognition Using Neural Network From Scratch

## Project Overview

This project implements an Artificial Neural Network (ANN) from scratch using NumPy to recognize handwritten digits from 0 to 9.

The model is trained and evaluated using the MNIST handwritten digit dataset.

The main objective is to understand the internal working of a neural network, including forward propagation, backpropagation, loss calculation, and gradient descent, without using high-level machine learning or deep learning libraries.

## Project Results

- **Test Accuracy:** 92.44%
- **Correct Predictions:** 9,244
- **Total Test Images:** 10,000
- **Training Epochs:** 10

## Dataset

The project uses the MNIST dataset in CSV format.

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10 (digits 0–9)
- Features per image: 784 pixel values

**Dataset Source:** [MNIST in CSV Format – Kaggle](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv)

Download the dataset and place these files in the project directory:

- `mnist_train.csv`
- `mnist_test.csv`

## Neural Network Architecture

The network contains three layers:

| Layer | Neurons | Activation |
|---|---:|---|
| Input Layer | 784 | None |
| Hidden Layer | 64 | ReLU |
| Output Layer | 10 | Softmax |

## Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab / Jupyter Notebook

## Implementation Steps

1. Load the MNIST dataset using NumPy.
2. Visualize handwritten digit images.
3. Normalize pixel values between 0 and 1.
4. Flatten 28 × 28 images into 784 features.
5. Initialize weights and biases using He initialization.
6. Implement ReLU and Softmax activation functions.
7. Implement forward propagation.
8. Implement Cross-Entropy Loss.
9. Implement One-Hot Encoding.
10. Implement backpropagation.
11. Implement gradient descent.
12. Train the neural network using mini-batches.
13. Evaluate the model on unseen test data.
14. Analyze incorrect predictions.
15. Create a confusion matrix using NumPy.
16. Save and load the trained model.

## Model Performance

The neural network achieved **92.44% accuracy** on the 10,000 test images after 10 training epochs.

The project also includes:
- Training loss analysis
- Prediction visualization
- Incorrect prediction analysis
- Confusion matrix
- Single-image digit prediction
- Model saving and loading

## How to Run the Project

1. Clone or download this repository.
2. Download the MNIST CSV dataset from Kaggle.
3. Place `mnist_train.csv` and `mnist_test.csv` in the project directory.
4. Install the required dependencies:

```bash
pip install -r requirements.txt
```

5. Open `MNIST_Neural_Network.ipynb` in Jupyter Notebook or Google Colab.
6. Run all notebook cells sequentially.

## Important Note

This neural network is implemented using NumPy from scratch. TensorFlow, Keras, and Scikit-learn are not used for model implementation or training.

## Author

**Hemansi**  
Data Analytics & AI/ML Learner  
GitHub: https://github.com/hemansi-data-ai 

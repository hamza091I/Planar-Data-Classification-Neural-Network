# Planar Data Classification with a 2-Layer Neural Network

A clean, from-scratch implementation of a deep learning neural network built using **Python** and **NumPy**. This project demonstrates binary classification on non-linear planar datasets (such as scikit-learn's `make_moons`) by utilizing a single hidden layer and custom backpropagation.

---

## Features
* **Built from Scratch:** No high-level deep learning frameworks (like TensorFlow or PyTorch) were used for the core architecture; everything is implemented manually via NumPy matrices.
* **Non-Linear Classification:** Capable of learning complex decision boundaries using the `tanh` activation function for the hidden layer and the `sigmoid` activation function for the output layer.
* **Vectorized Implementation:** Fully vectorized forward and backward propagation for optimal performance.
* **Decision Boundary Visualization:** Includes plotting utilities to visually inspect how well the model separates classes.

---

## Project Structure
```text
├── dataset/             # Generated non-linear datasets
├── .gitignore           # Git ignore configurations
├── requirements.txt     # Required Python packages
└── neural_network.ipynb # Main Jupyter Notebook containing the implementation

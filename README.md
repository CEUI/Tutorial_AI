# Tutorial AI

Tutorial notebooks for Computer Engineering students at **Universitas Indonesia** — course **Artificial Intelligence**.

Each tutorial introduces one core deep-learning model on a small, representative dataset that highlights *why* the model is designed the way it is. All notebooks use **TensorFlow / Keras**, tiny datasets, and minimal training so they run end-to-end on a free **Google Colab CPU** in a few minutes.

## Contents

| # | Notebook | Model | Dataset / Task | What you will learn |
|---|----------|-------|----------------|---------------------|
| 1 | `01_MLP_Iris_Classification.ipynb` | Multi-Layer Perceptron | Iris flowers (tabular, 3 classes) | MLP anatomy, loss/accuracy curves, decision boundary, PCA of hidden activations |
| 2 | `02_CNN_MNIST_Digits.ipynb` | Convolutional Neural Net | MNIST handwritten digits | Convolution + pooling, learned filters, feature maps, confusion matrix, error analysis |
| 3 | `03_GCN_Karate_Club.ipynb` | Graph Convolutional Net | Zachary's Karate Club (34 nodes) | GCN layer from scratch, semi-supervised learning with only 2 labels, 2-D embedding trajectory |
| 4 | `04_LSTM_Airline_Passengers.ipynb` | LSTM | Monthly airline passengers 1949–1960 | Sliding windows, scaling, one-step vs. recursive forecast, seasonal-naive baseline |
| 5 | `05_Transformer_Sequence_Reverse.ipynb` | Encoder–Decoder Transformer | Toy task: reverse a digit sequence | Positional encoding, self-/cross-attention, attention visualization, LSTM baseline comparison |

## How to run

1. Open any notebook directly in Google Colab (File → Open notebook → GitHub → paste URL).
2. `Runtime → Run all`. No GPU required.

## Focus

- Each notebook includes many **plots as study guides** so students can *see* what the model is doing.
- Exercises at the bottom of every notebook invite students to modify the model and observe the effect.

---
Materials prepared for teaching purposes.

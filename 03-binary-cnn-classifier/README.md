# 03 · Binary CNN image classifier

**Goal:** build a CNN that distinguishes two playing cards, the **ace of hearts** and the **ace of spades**, from the [Cards Image Dataset](https://www.kaggle.com/datasets/gpiosenka/cards-image-datasetclassification).

**Approach**
- Grayscale 64×64 images scaled to [0, 1], split 70/15/15: 246 train, 53 validation, 53 test.
- **Model 1 (light):** Conv(16, 3×3) → MaxPool(2×2) → Dense(32). 0.49M parameters.
- **Model 2 (heavier):** Conv(32, 5×5) → MaxPool(3×3) → Conv(64, 3×3) → Dense(64). 1.35M parameters.
- Model 2 overfits: its validation loss rises after epoch 8. It is rebuilt with **Dropout** (0.2 after pooling, 0.3 before the output) and retrained.
- The best model is saved as `.keras`, reloaded and re-evaluated.

**Results (test set, 15 epochs)**

| Model | Test accuracy | Training time (Colab) |
|---|---|---|
| Model 1 (light) | 88.68% | 11.7 s |
| Model 2 (heavier) | 92.45% | 21.6 s |
| **Model 2 + Dropout** | **96.23%** | — |

Dropout raised test accuracy from **92.45% to 96.23%**. Some overfitting remains in late epochs, which is expected with fewer than 250 training images. The reloaded model reproduces 96.23%.

Notebook: [binary_cnn_classifier.ipynb](binary_cnn_classifier.ipynb)

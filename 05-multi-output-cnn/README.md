# 05 · Multi-output CNN with the Keras functional API

**Goal:** classify satellite images by two independent attributes with one branched network: **weather** (clear vs cloudy/haze) and **human impact** (natural landscape vs agriculture, roads, mining or habitation).

**Data:** 2,000 images from the [Planet: Understanding the Amazon from Space](https://www.kaggle.com/datasets/nikitarom/planets-dataset) dataset, resized to 64×64. Both binary labels are derived from the image tags. The 80/20 split is stratified by a composite label so that all four label combinations are balanced.

**Approach** (Keras `Model`, two sigmoid heads, a separate `binary_crossentropy` loss for each)
- **Model 1:** two fully independent CNN branches from a shared input.
- **Model 2:** a shared Swish convolutional block. The weather head uses a 5×5 convolution and global average pooling, because weather is a diffuse, image-wide feature. The impact head uses two convolutions and Flatten to keep geometric detail.
- **Model 2 (corrected):** Model 2 with input BatchNormalization, retrained.

**Results (test set, 400 images, 15 epochs)**

| Model | Weather acc. | Impact acc. | Total loss |
|---|---|---|---|
| Model 1 (parallel branches) | 88.25% | **78.25%** | **0.780** |
| Model 2 (shared block + Swish) | 84.25% | 76.00% | 0.891 |
| Model 2 + BatchNormalization | **89.50%** | 77.25% | 1.473 |

Independent branches give the most balanced result. Input normalisation gave the best weather accuracy, but the impact head became overconfident on its errors: its loss rose from 0.52 to 1.21.

Notebook: [multi_output_cnn.ipynb](multi_output_cnn.ipynb)

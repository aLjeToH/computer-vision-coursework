# Computer Vision Coursework

Coursework from the master's course **"AI for Optimal Decision Making"**, completed in Google Colab. These are educational lab assignments. Each notebook keeps its original cell outputs (plots, metrics) from the Colab run, so the results can be viewed directly on GitHub.

| # | Project | Description |
|---|---|---|
| 01 | [Colab basics](01-colab-basics/) | Colab environment, cloning a library from GitHub, OpenCV image operations, downloading a Kaggle dataset |
| 02 | [Image denoising](02-image-denoising/) | Gaussian vs median blur before Canny edge detection; preprocessing images into a normalised `(n, 64, 64)` tensor |
| 03 | [Binary CNN classifier](03-binary-cnn-classifier/) | CNN that tells the ace of hearts from the ace of spades; Dropout raises test accuracy from 92.45% to 96.23% |
| 04 | [Digital twin regression](04-digital-twin-regression/) | Fully connected network approximating a black-box function; effects of noise, Dropout, BatchNormalization and extrapolation |
| 05 | [Multi-output CNN](05-multi-output-cnn/) | Keras functional API model with two heads (weather + human impact) on Planet satellite images |

**Stack:** Python, TensorFlow / Keras, OpenCV, scikit-learn, NumPy, pandas, Matplotlib, kagglehub, Google Colab.

## Running the notebooks

Each notebook is meant to run in [Google Colab](https://colab.research.google.com/): open the `.ipynb` file on GitHub and choose *Open in Colab*, or upload it. Datasets are downloaded from Kaggle with `kagglehub`. Notebooks 01, 02 and 04 also clone the course helper library [Viols-Edducan/All_lab](https://github.com/Viols-Edducan/All_lab) at runtime. That library is not part of this repository.

Notes:
- Plots were rendered in the original Colab runs, so their titles and legends are in Ukrainian. The code that produces them has been translated to English.
- Neural network training is not seeded, so re-running a notebook gives slightly different numbers.

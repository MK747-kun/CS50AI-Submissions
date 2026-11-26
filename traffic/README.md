# CS50 AI - Project 5: Traffic

Convolutional Neural Network (CNN) built with TensorFlow/Keras and OpenCV to classify German Traffic Sign Recognition Benchmark (GTSRB) images across 43 traffic sign categories.

## Setup & Running Locally

Requires **Python 3.12** and the project dependencies (`opencv-python`, `scikit-learn`, `tensorflow`):

```bash
pip install -r requirements.txt
python traffic.py gtsrb
```

*(Ensure the extracted `gtsrb` dataset directory is placed inside this folder when running locally, and **exclude** `gtsrb` when pushing to GitHub.)*

## Experimentation Process

I began with a single-block baseline convolutional neural network consisting of one `Conv2D(32, (3, 3), activation="relu")` layer, a `MaxPooling2D(pool_size=(2, 2))` layer, a `Flatten` layer, a `Dense(128, activation="relu")` hidden layer, and a 43-unit `softmax` output layer trained directly on raw `[0, 255]` pixel values. While this initial baseline trained quickly (~4 seconds per epoch), test accuracy plateaued around **86%–89%**, with noticeable confusion between visually similar speed-limit signs and circular warning signs.

To improve feature extraction and convergence stability, I iteratively tested several architectural changes:

1. **Pixel Normalization (`Rescaling(1.0 / 255)`):** Adding an explicit rescaling layer at the start of the network stabilized gradient updates under the Adam optimizer and immediately boosted test accuracy from ~88% to over **92%** without adding trainable parameters.
2. **Adding a Second Convolutional + Pooling Block (`Conv2D(64, (3, 3))` + `MaxPooling2D(2, 2)`):** Introducing a deeper 64-filter convolutional stage enabled the network to combine low-level edges from the first block into higher-level geometric shapes and digits (such as speed numbers and directional arrows). This raised validation accuracy to **~95%–96%** while keeping training time fast (~5–8 seconds per epoch on CPU).
3. **Regularization with Dropout (`Dropout(0.5)` vs `Dropout(0.2)` vs None):** Without dropout, training accuracy reached ~99% by epoch 10 while test accuracy lagged behind due to overfitting on smaller sign classes. Adding `Dropout(0.5)` before the output layer narrowed the train/test gap and produced consistent **95%+ test accuracy**. Increasing dropout further to `0.7` slowed convergence within the fixed 10-epoch budget, dropping accuracy back down to ~91%.
4. **Filter & Dense Layer Sizing:** Testing three convolutional blocks on `30x30` inputs shrank the spatial feature maps too aggressively (down to `1x1` before flattening) and hurt accuracy (~90%). Keeping two convolutional blocks (`32` then `64` `3x3` filters) paired with a `128`-unit dense hidden layer provided the best balance between spatial preservation, generalization accuracy, and runtime speed.

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `traffic.py` and `README.md`** (never upload the `gtsrb` dataset folder):

```bash
git init
git checkout -b ai50/projects/2024/x/traffic
git add traffic.py README.md
git commit -m "Submit CS50 AI Traffic"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/traffic
```

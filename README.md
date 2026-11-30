# Kurdish Handwritten Character Recognition (KHCR)

[![Paper](https://img.shields.io/badge/Paper-Gene%20Expression%20Patterns%202022-blue)](https://doi.org/10.1016/j.gep.2022.119278)
[![Dataset paper](https://img.shields.io/badge/Dataset-Data%20in%20Brief%202021-blue)](https://doi.org/10.1016/j.dib.2021.107479)
[![Kaggle](https://img.shields.io/badge/Kaggle-dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/rebinma/central-kurdish-handwritten-characters)
[![Mendeley Data](https://img.shields.io/badge/Mendeley-dataset-9D1620)](https://doi.org/10.17632/f8z9jts5nb)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository contains the code for **offline recognition of handwritten Central Kurdish (Sorani) characters** using a Convolutional Neural Network (CNN) built in TensorFlow/Keras. It accompanies the paper [*Kurdish handwritten character recognition using deep learning techniques*](https://doi.org/10.1016/j.gep.2022.119278) (Gene Expression Patterns, 2022).

| | |
|---|---|
| **Task** | Classify an image of one handwritten character into one of 35 classes |
| **Dataset** | 40,826 images from 390 writers |
| **Model** | 7-block CNN, ≈1.64 M parameters |
| **Results (paper)** | **97%** training accuracy · **96%** test accuracy |

---

## Contents

- [Background](#background)
- [Dataset](#dataset)
- [Model](#model)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [Changes from the published version](#changes-from-the-published-version)
- [Citation](#citation)
- [Contributing](#contributing)
- [License](#license)

---

## Background

Handwriting recognition is an active and challenging research area in image processing and pattern recognition. Its uses include reading aids for blind people, automated processing of bank cheques, and making handwritten documents searchable or converting them into structured text. Recognition systems already reach high accuracy for English, Chinese, Arabic, Persian and many other languages, but before this work there was no system for **offline Kurdish** handwriting recognition.

Central Kurdish (Sorani) is written in a modified Arabic/Persian script. In this project we:

1. **Built a dataset** of more than 40,000 images of handwritten Kurdish characters ([Data in Brief, 2021](https://doi.org/10.1016/j.dib.2021.107479)).
2. **Trained a deep CNN** on that dataset to classify the characters.

The model reaches **96% test accuracy**, which is comparable to handwriting recognition systems for other languages.

---

## Dataset

**Download:** [Kaggle](https://www.kaggle.com/datasets/rebinma/central-kurdish-handwritten-characters) · [Mendeley Data](https://doi.org/10.17632/f8z9jts5nb) · full description in [Data in Brief](https://doi.org/10.1016/j.dib.2021.107479)

| Property | Value |
|---|---|
| Images | 40,826 (JPEG, 460 × 460) |
| Classes | 35, one folder per class (`01` … `35`) |
| Writers | 390 |

### How it was collected

We designed a printed form for each letter. The letter is printed in the top-right corner of the form, followed by 125 empty boxes. Each writer wrote the letter **three times**, each time in its own box. The writers were:

- academic staff of the Information Technology department at **Tishk International University**, and
- university students at the **University of Kurdistan Hewlêr**, **Salahaddin University** and **Tishk International University**.

The forms were printed in **ten sets**, each with 35 forms (one per letter). We first planned nine sets, which would give at least 1,100 images per letter. During pre-processing we found printing mistakes that had made some classes much smaller than others. For example, Set 2 contained two forms for **چ** and none for **ج**, and after nine sets the letter **ڤ** had only 504 images while most letters had more than 1,000. To balance the classes, a **tenth, complementary set** was collected with only the under-represented letters:

> ز · ژ · ش · غ · ڤ · ق · ک · ل · ن · ی

### Sample images

One sample from each class folder (from the [`Samples/`](Samples) directory):

<table>
  <tr>
    <td align="center"><img src="Samples/01_01_07.jpg" width="80" alt="Class 01 sample"><br><code>01</code></td>
    <td align="center"><img src="Samples/02_01_07.jpg" width="80" alt="Class 02 sample"><br><code>02</code></td>
    <td align="center"><img src="Samples/03_01_03.jpg" width="80" alt="Class 03 sample"><br><code>03</code></td>
    <td align="center"><img src="Samples/04_01__18.jpg" width="80" alt="Class 04 sample"><br><code>04</code></td>
    <td align="center"><img src="Samples/05_01_04.jpg" width="80" alt="Class 05 sample"><br><code>05</code></td>
    <td align="center"><img src="Samples/06_03_42.jpg" width="80" alt="Class 06 sample"><br><code>06</code></td>
    <td align="center"><img src="Samples/07_03_34.jpg" width="80" alt="Class 07 sample"><br><code>07</code></td>
  </tr>
  <tr>
    <td align="center"><img src="Samples/08_03_29.jpg" width="80" alt="Class 08 sample"><br><code>08</code></td>
    <td align="center"><img src="Samples/09_01_23.jpg" width="80" alt="Class 09 sample"><br><code>09</code></td>
    <td align="center"><img src="Samples/10_02_26.jpg" width="80" alt="Class 10 sample"><br><code>10</code></td>
    <td align="center"><img src="Samples/11_02_12.jpg" width="80" alt="Class 11 sample"><br><code>11</code></td>
    <td align="center"><img src="Samples/12_01_18.jpg" width="80" alt="Class 12 sample"><br><code>12</code></td>
    <td align="center"><img src="Samples/13_05_10.jpg" width="80" alt="Class 13 sample"><br><code>13</code></td>
    <td align="center"><img src="Samples/14_03_05.jpg" width="80" alt="Class 14 sample"><br><code>14</code></td>
  </tr>
  <tr>
    <td align="center"><img src="Samples/15_01_05.jpg" width="80" alt="Class 15 sample"><br><code>15</code></td>
    <td align="center"><img src="Samples/16_01___06.jpg" width="80" alt="Class 16 sample"><br><code>16</code></td>
    <td align="center"><img src="Samples/17_03_18.jpg" width="80" alt="Class 17 sample"><br><code>17</code></td>
    <td align="center"><img src="Samples/18_03_08.jpg" width="80" alt="Class 18 sample"><br><code>18</code></td>
    <td align="center"><img src="Samples/19_02_16.jpg" width="80" alt="Class 19 sample"><br><code>19</code></td>
    <td align="center"><img src="Samples/20_03_28.jpg" width="80" alt="Class 20 sample"><br><code>20</code></td>
    <td align="center"><img src="Samples/21_05_25.jpg" width="80" alt="Class 21 sample"><br><code>21</code></td>
  </tr>
  <tr>
    <td align="center"><img src="Samples/22_04_38.jpg" width="80" alt="Class 22 sample"><br><code>22</code></td>
    <td align="center"><img src="Samples/23_02_12.jpg" width="80" alt="Class 23 sample"><br><code>23</code></td>
    <td align="center"><img src="Samples/24_02_68.jpg" width="80" alt="Class 24 sample"><br><code>24</code></td>
    <td align="center"><img src="Samples/25_03_08.jpg" width="80" alt="Class 25 sample"><br><code>25</code></td>
    <td align="center"><img src="Samples/26_02_10.jpg" width="80" alt="Class 26 sample"><br><code>26</code></td>
    <td align="center"><img src="Samples/27_05_90%20%281%29.jpg" width="80" alt="Class 27 sample"><br><code>27</code></td>
    <td align="center"><img src="Samples/28_03_41.jpg" width="80" alt="Class 28 sample"><br><code>28</code></td>
  </tr>
  <tr>
    <td align="center"><img src="Samples/29_01_10.jpg" width="80" alt="Class 29 sample"><br><code>29</code></td>
    <td align="center"><img src="Samples/30_04_10.jpg" width="80" alt="Class 30 sample"><br><code>30</code></td>
    <td align="center"><img src="Samples/31_02_13.jpg" width="80" alt="Class 31 sample"><br><code>31</code></td>
    <td align="center"><img src="Samples/32_02_19.jpg" width="80" alt="Class 32 sample"><br><code>32</code></td>
    <td align="center"><img src="Samples/33_02_10.jpg" width="80" alt="Class 33 sample"><br><code>33</code></td>
    <td align="center"><img src="Samples/34_03_27.jpg" width="80" alt="Class 34 sample"><br><code>34</code></td>
    <td align="center"><img src="Samples/35_02_36.jpg" width="80" alt="Class 35 sample"><br><code>35</code></td>
  </tr>
</table>
---

## Model

The full pipeline is in [`Classification.ipynb`](Classification.ipynb).

**Preprocessing**

- Images are loaded with `tf.keras.utils.image_dataset_from_directory` and resized to **180 × 180 RGB**.
- They are split **80% / 20%** into training and validation sets (`seed=123`): 32,661 training and 8,165 validation images.
- Pixel values are rescaled to `[0, 1]` by a `Rescaling` layer inside the model.

**Architecture**: seven `Conv2D (3×3, ReLU) → MaxPooling2D` blocks followed by a dense classifier.

```
Input 180×180×3
 └─ Rescaling(1/255)
 └─ Conv2D(8)  + L2(0.001) → MaxPool   →  90×90×8
 └─ Conv2D(16)             → MaxPool   →  45×45×16
 └─ Conv2D(32)             → MaxPool   →  22×22×32
 └─ Conv2D(64)             → MaxPool   →  11×11×64
 └─ Conv2D(128)            → MaxPool   →   5×5×128
 └─ Conv2D(256)            → MaxPool   →   2×2×256
 └─ Conv2D(512)            → MaxPool   →   1×1×512
 └─ Dropout(0.5) → Flatten → Dense(128, ReLU) → Dense(35)  (logits)
```

**Training**

| Setting | Value |
|---|---|
| Optimizer | Adam (default learning rate) |
| Loss | Sparse categorical cross-entropy (`from_logits=True`) |
| Batch size | 32 |
| Epochs | Up to 10, with `EarlyStopping(monitor='val_loss', patience=3)` |
| Regularisation | L2 (0.001) on the first convolution layer, Dropout 0.5 |
| Logging | TensorBoard (`logs/fit/<timestamp>`) |

---

## Getting started

### 1. Install the requirements

The notebook was originally run in 2022 with **Python 3.9** and TensorFlow 2.x on an Apple M1 Pro (`tensorflow-macos` + `tensorflow-metal`). Any machine with a TensorFlow 2.x release from that period should work:

```bash
pip install tensorflow matplotlib numpy pillow pydot jupyter
# Graphviz is only needed for the model diagram (plot_model):
#   macOS:   brew install graphviz
#   Ubuntu:  sudo apt-get install graphviz
```

> On Apple Silicon, install `tensorflow-macos` and `tensorflow-metal` instead of `tensorflow` to train on the GPU.

### 2. Download the dataset

Download and extract the dataset from [Kaggle](https://www.kaggle.com/datasets/rebinma/central-kurdish-handwritten-characters) or [Mendeley Data](https://doi.org/10.17632/f8z9jts5nb). You should end up with a folder that contains the 35 class sub-folders:

```
KHCR/
├── 01/
├── 02/
├── ...
└── 35/
```

### 3. Run the notebook

```bash
git clone https://github.com/RebinMA/KHCR.git
cd KHCR
jupyter notebook Classification.ipynb
```

Put the `KHCR/` folder next to the notebook, or change `dataset_url` in the notebook to point to it. Then run the cells from top to bottom. To follow training live:

```bash
tensorboard --logdir logs/fit
```

---

## Repository structure

```
.
├── Classification.ipynb   # Full pipeline: data loading, model, training, plots
├── Samples/               # One example image per class (01–35)
├── README.md
├── LICENSE                # MIT License
├── .gitignore
└── _config.yml            # GitHub Pages theme
```

---

## Changes from the published version

The model architecture, preprocessing, data split and training setup are **the same as in the published paper**. Only these bug fixes have been made to the notebook code:

1. **Added missing imports.** `layers`, `regularizers` and `Sequential` were used but never imported, so the notebook failed on a fresh kernel.
2. **Fixed the training plot.** `range(epochs)` became `range(len(acc))`, so the plot no longer crashes when early stopping ends training before 10 epochs.
3. **Removed an outdated import.** `from keras.utils.vis_utils import plot_model` does not exist in recent Keras versions and was never used (the cell calls `tf.keras.utils.plot_model`).
4. **Made the dataset path portable.** `dataset_url` now defaults to a `KHCR/` folder next to the notebook instead of the author's local path.

---

## Citation

If you use this code or the dataset, please cite:

**Recognition model**

> Rebin M. Ahmed, Tarik A. Rashid, Polla Fattah, Mohammed Kamal Majeed, Abeer Alsadoon, Nebojsa Bacanin, Seyedali Mirjalili, S. Vimal, Amit Chhabra (2022). *Kurdish handwritten character recognition using deep learning techniques.* **Gene Expression Patterns**, 119278. https://doi.org/10.1016/j.gep.2022.119278

**Dataset**

> Rebin M. Ahmed, Tarik A. Rashid, Polla Fatah, Abeer Alsadoon, Seyedali Mirjalili (2021). *An extensive dataset of handwritten central Kurdish isolated characters.* **Data in Brief**, 107479. https://doi.org/10.1016/j.dib.2021.107479

> Rebin M. Ahmed, Tarik Rashid, Polla Fattah (2020). *An extensive dataset of Handwritten Central Kurdish Isolated characters.* **Mendeley Data**. https://doi.org/10.17632/f8z9jts5nb

The dataset is also maintained in a separate repository: [An Extensive Dataset of Handwritten Central Kurdish Isolated Characters](https://github.com/RebinMA/An-Extensive-Dataset-of-Handwritten-Central-Kurdish-Isolated-characters).

---

## Contributing

Suggestions and contributions are welcome. Please [open an issue](https://github.com/RebinMA/KHCR/issues) or contact rebin.mahmed@gmail.com.

## License

This project is released under the [MIT License](LICENSE).

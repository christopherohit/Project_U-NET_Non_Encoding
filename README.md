# unet-lung-segmentation

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Task-CT%20Lung%20Segmentation-539bf5?style=flat-square" alt="Segmentation" />
</p>

CT lung segmentation data preprocessing, synchronized Keras augmentation/batch generation, and OpenCV mask-overlay visualization utilities supporting U-Net training workflows.

![Attention U-Net Chest CT Segmentation](assets/teaser-covid-unet.jpg)

---

## Award & Publication

- **Best Paper Award — S.O.M.E.T Conference 2022**: Improved Attention U-Net model for COVID-19 lesion segmentation on chest CT imaging achieving `99.61%` accuracy and `80.43%` precision.
- **Paper**: *"Segmentation on Chest CT Imaging in COVID-19 Based on the Improvement Attention U-Net Model"*, *SOMET 2022 (IOS Press FAIA Vol. 355)*, pp. 596–606 · [DOI: 10.3233/FAIA220288](https://doi.org/10.3233/FAIA220288)

```bibtex
@inproceedings{huynh2022segmentation,
  title={Segmentation on Chest CT Imaging in COVID-19 Based on the Improvement Attention U-Net Model},
  author={Huynh, Nhan and others},
  booktitle={New Trends in Intelligent Software Methodologies, Tools and Techniques (SOMET 2022)},
  series={Frontiers in Artificial Intelligence and Applications},
  volume={355},
  pages={596--606},
  year={2022},
  publisher={IOS Press},
  doi={10.3233/FAIA220288}
}
```

---

## Overview

This repository provides modular preprocessing and visualization scripts in `src/` tailored for CT lung segmentation datasets:

- **Mask & Image Normalization (`src/preprocess_data.py`)**: Scales pixel intensities to `[0, 1]`, binarizes ground-truth segmentation masks at a `0.5` threshold via `adjust_data`, and manages dataset directory paths.
- **Synchronized Data Generator (`src/generator.py`)**: Implements `Load_train_test.train_generator` using Keras `ImageDataGenerator` to stream paired grayscale CT images and segmentation masks (`256×256`) with identical random seeds and normalization.
- **Mask & Dilation Visualization (`src/mask.py`, `src/colored_dilate.py`)**: Overlays predicted or ground-truth segmentation masks (`diff_mask`, `add_colored_mask`) and dilated boundary masks (`add_colored_dilate`) onto reference CT images with OpenCV alpha blending.

---

## Pipeline Overview

```mermaid
flowchart LR
    A["CT Lung Images & Masks"] --> B["Directory & Path Setup (src/preprocess_data.py)"]
    B --> C["Paired Keras ImageDataGenerator (src/generator.py)"]
    C --> D["Intensity Scaling & Binary Mask Thresholding (adjust_data)"]
    D --> E["U-Net Segmentation Training / Inference"]
    E --> F["Mask & Dilated Boundary Overlay (src/mask.py, src/colored_dilate.py)"]
```

---

## Repository Structure

```text
unet-lung-segmentation/
├── src/
│   ├── preprocess_data.py   # Directory helpers, CT Lung paths, and adjust_data() normalization
│   ├── generator.py         # Paired Keras ImageDataGenerator for images and masks
│   ├── mask.py              # OpenCV mask overlay helper (diff_mask)
│   └── colored_dilate.py    # Ground-truth mask & dilated region overlay (Add_color)
├── Final Assignment.ipynb   # Jupyter notebook included in the repository root
└── README.md                # Project documentation
```

---

## Setup & Usage

1. Install Python dependencies used by the `src/` utilities:

```bash
pip install numpy opencv-python tensorflow
```

2. Use `Load_train_test.train_generator` from `src/generator.py` to yield normalized `(img, mask)` batches from your CT lung `image` and `mask` directories, and use `Add_color.add_colored_mask` / `Add_color.add_colored_dilate` in `src/colored_dilate.py` to inspect segmentation overlays.

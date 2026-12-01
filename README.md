# Computer Vision & Deep Learning Lab

A progressive, experiment-driven learning project that builds an understanding of computer vision from numerical image representation through convolutional neural networks and transfer learning with VGG16.

**Current milestone:** 01 — Digital Image Processing (Experiments 1–4).

## What is implemented

| Experiment | Focus |
| --- | --- |
| 1 | Pixel values, RGB arrays, dimensions, memory and pixel manipulation |
| 2 | RGB channel extraction, visualization and exact reconstruction |
| 3 | Weighted grayscale conversion |
| 4 | Directional intensity differences and combined edge detection |

The notebook uses a real cat photograph from the Dogs vs. Cats dataset. The saved outputs show that RGB reconstruction is exact and demonstrate how edges can be extracted without training a neural network. No CNN or VGG16 model has been trained in this learning repository yet.

## Project structure

- [notebooks/01_image_processing.ipynb](notebooks/01_image_processing.ipynb) — Experiments 1–4, including saved visualizations.
- [docs/learning_roadmap.md](docs/learning_roadmap.md) — ten-milestone publication plan.
- [assets/](assets/) — location for future project-generated visual assets.
- [requirements.txt](requirements.txt) — Python dependencies.
- .gitignore — excludes local environments, datasets and model artifacts.

## Run the notebook

Google Colab is recommended. Open the notebook and run the cells from top to bottom. GPU acceleration is optional for the current milestone; later training stages will benefit from it.

For a local compatible Python environment:

```bash
git clone https://github.com/shainaulakh/computer-vision-deep-learning-lab.git
cd computer-vision-deep-learning-lab
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook under `notebooks/`. The notebook downloads the dataset through KaggleHub; internet access and sufficient disk space are required. The dataset is not included in Git. The saved run used TensorFlow 2.21.0 in Colab; dependency versions below are not a locked environment.

## Data and scope

[Dogs vs. Cats — Kaggle](https://www.kaggle.com/datasets/biaiscience/dogs-vs-cats): the notebook verifies 12,500 images for each class. The future modeling stage plans to use a 5,000-image subset; splitting, training and evaluation are not yet implemented.

This is an incremental educational portfolio, separate from the completed coursework submission. Each milestone will add new experiments and documented findings.

**Next:** Convolution and Feature Extraction — kernels, filters, stride, padding and feature maps.

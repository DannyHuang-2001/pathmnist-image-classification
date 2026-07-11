# PathMNIST Image Classification

A comparative machine learning project evaluating Random Forest, multilayer perceptron (MLP), and convolutional neural network (CNN) models for nine-class histopathology image classification.

The project demonstrates an end-to-end ML workflow covering data preprocessing, model development, hyperparameter optimisation, performance evaluation, and error analysis.

## Key Result

The tuned CNN achieved:

- **84.70% test accuracy**
- **0.8472 weighted F1-score**
- A **20.24 percentage-point improvement** over the Random Forest baseline
- A **6.85 percentage-point improvement** over the tuned MLP

The results demonstrate the advantage of preserving spatial information when working with image data.

## Model Performance

| Model | Test Accuracy | Weighted Precision | Weighted Recall | Weighted F1 |
|---|---:|---:|---:|---:|
| Random Forest | 64.46% | 0.6422 | 0.6446 | 0.6243 |
| Tuned MLP | 77.85% | 0.7785 | 0.7785 | 0.7768 |
| **Tuned CNN** | **84.70%** | **0.8587** | **0.8470** | **0.8472** |

## Problem

PathMNIST contains low-resolution RGB histopathology images across nine tissue classes.

The classification task presents several challenges:

- Images are only 28 × 28 pixels.
- Several tissue classes have similar colour and texture patterns.
- Class imbalance can reduce minority-class recall.
- Flattening images removes important spatial relationships.

The project investigates whether deep learning models can overcome the limitations of traditional machine learning approaches on this task.

## Experimental Pipeline

```mermaid
flowchart LR
    A["PathMNIST images"] --> B["Preprocessing"]
    B --> C["Random Forest"]
    B --> D["MLP"]
    B --> E["CNN"]
    C --> F["Hyperparameter search"]
    D --> F
    E --> F
    F --> G["Model evaluation"]
    G --> H["Performance comparison"]
```

## Approach

### 1. Data Preparation

- Loaded RGB histopathology images and class labels
- Inspected image dimensions, value ranges, and class distribution
- Normalised pixel values from `[0, 255]` to `[0, 1]`
- Flattened images into 2,352 features for Random Forest
- Preserved the original image tensors for neural-network models
- Applied image augmentation during neural-network training

### 2. Model Development

Three model families were evaluated:

#### Random Forest

Used as an interpretable traditional machine learning baseline. Images were flattened before training, allowing the model to process pixel values but removing spatial relationships.

#### Multilayer Perceptron

Used dense layers to learn nonlinear representations from flattened image vectors. This improved performance over Random Forest but still could not explicitly model local image structure.

#### Convolutional Neural Network

Used convolutional layers to learn spatial and hierarchical features such as textures, edges, and tissue patterns directly from image tensors.

### 3. Hyperparameter Optimisation

| Model | Search Strategy | Selected Configuration |
|---|---|---|
| Random Forest | Grid Search | 100 estimators, maximum depth 20, minimum split 2, minimum leaf 2 |
| MLP | Random Search | Three hidden layers `[1024, 768, 768]`, RMSprop, learning rate 0.000598 |
| CNN | Hyperband | 32/64 convolution filters, 256 dense units, dropout 0.3, learning rate 0.000912 |

### 4. Evaluation

Models were compared using:

- Test accuracy
- Weighted precision
- Weighted recall
- Weighted F1-score
- Confusion matrices
- Training and validation curves
- Per-class error analysis

## Key Findings

### Spatial information matters

The CNN substantially outperformed both models that relied on flattened image vectors. Convolutional layers preserved local spatial relationships and learned hierarchical visual representations.

### Accuracy alone was insufficient

Class-level precision, recall, F1-scores, and confusion matrices revealed that some visually similar tissue classes remained difficult to distinguish, even when overall accuracy was relatively strong.

### Better performance introduced computational trade-offs

| Model | Reference Training Time |
|---|---:|
| Random Forest | 56.76 seconds |
| Tuned MLP | 250.14 seconds |
| Tuned CNN | 387.70 seconds |

The CNN required the greatest computational cost but delivered the strongest overall classification performance.

## Technology Stack

- **Language:** Python
- **Data processing:** NumPy, pandas
- **Machine learning:** scikit-learn
- **Deep learning:** TensorFlow, Keras
- **Hyperparameter tuning:** Keras Tuner
- **Visualisation:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Repository Structure

```text
pathmnist-image-classification/
├── notebooks/
│   └── pathmnist_model_comparison.ipynb
├── data/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/DannyHuang-2001/pathmnist-image-classification.git
cd pathmnist-image-classification
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook notebooks/pathmnist_model_comparison.ipynb
```

The notebook automatically downloads the official PathMNIST dataset through the `medmnist` package when local NumPy arrays are unavailable.

## Reproducibility

- Random seeds are set for NumPy and TensorFlow.
- Model performance may vary slightly across hardware and library versions.
- Hyperparameter tuning can require significant memory and training time.
- The reported metrics represent a fixed reference experiment.
- Large datasets, trained models, and tuner caches are excluded from version control.

## Limitations

- The 28 × 28 image resolution removes fine-grained tissue detail.
- Class imbalance may reduce performance on less represented categories.
- The models have not undergone clinical validation.
- This project is an educational machine learning experiment and must not be used for medical diagnosis.

## Next Steps

- Apply class weighting or focal loss to improve minority-class recall
- Add Grad-CAM visual explanations
- Evaluate transfer learning and stronger CNN architectures
- Introduce experiment tracking and automated testing
- Package inference behind a lightweight API or interactive demo

## Dataset

This project uses [PathMNIST](https://medmnist.com/), part of the MedMNIST collection of lightweight biomedical image-classification datasets.

Relevant publication:

> Yang, J. et al. “MedMNIST v2: A Large-Scale Lightweight Benchmark for 2D and 3D Biomedical Image Classification.” *Scientific Data*, 2023.

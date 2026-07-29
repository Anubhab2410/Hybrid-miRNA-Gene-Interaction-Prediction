# Hybrid miRNA Gene Interaction Prediction

A machine learning and deep learning framework for predicting **miRNA–Gene interactions** using handcrafted sequence features extracted from miRNA and gene sequences. The project compares multiple classical machine learning algorithms with deep learning architectures and proposes a Hybrid CNN–BiGRU model with an Attention mechanism for improved prediction performance.

---

## Project Overview

MicroRNAs (miRNAs) regulate gene expression by interacting with target genes. Accurate prediction of these interactions is important for understanding gene regulation, disease mechanisms, and biomarker discovery.

This project:

- Performs data preprocessing and feature engineering on miRNA and gene sequences.
- Extracts biologically relevant sequence features.
- Trains multiple Machine Learning and Deep Learning models.
- Proposes a Hybrid CNN–BiGRU with Attention architecture.
- Compares model performance using multiple evaluation metrics.

---

## Features

- Data preprocessing and cleaning
- Feature extraction from miRNA and Gene sequences
- Machine Learning models
- Deep Learning models
- Hybrid CNN–BiGRU with Attention
- Performance comparison
- Confusion matrices
- Training and validation curves

---

## Dataset

The dataset consists of experimentally validated miRNA–Gene interaction data.

Sequence features include:

- 1-mer composition
- 2-mer composition
- 3-mer composition
- GC Content
- Minimum Free Energy (MFE)

---

## Models Implemented

### Machine Learning

- Decision Tree
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Support Vector Machine (SVM)
- XGBoost

### Deep Learning

- CNN
- RNN
- GRU
- Bi-GRU
- LSTM
- Bi-LSTM
- Hybrid CNN–BiGRU with Attention

---

## Hybrid Model Architecture

The proposed architecture consists of:

Input Features
→ CNN Branch
→ Bi-GRU Branch
→ Attention Mechanism
→ Feature Concatenation
→ Fully Connected Layers
→ Softmax Classifier

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|---------:|----------:|-------:|---------:|
| Decision Tree | 93.28% | 93.26% | 93.28% | 93.23% |
| KNN | 90.53% | 91.88% | 90.53% | 90.24% |
| Naive Bayes | 59.92% | 61.26% | 59.92% | 59.14% |
| SVM | 95.82% | 95.84% | 95.82% | 95.81% |
| XGBoost | **98.66%** | **98.66%** | **98.66%** | **98.66%** |
| CNN | **97.78%** | **97.78%** | **97.78%** | **97.78%** |
| GRU | 91.80% | 91.81% | 91.80% | 91.76% |
| Bi-GRU | 94.84% | 94.81% | 94.84% | 94.81% |
| RNN | 85.01% | 85.18% | 85.01% | 84.90% |
| LSTM | 90.63% | 90.63% | 90.63% | 90.61% |
| Bi-LSTM | 95.39% | 95.39% | 95.39% | 95.37% |
| Hybrid CNN–BiGRU | **96.87%** | **96.99%** | **96.87%** | **96.86%** |

---

## Repository Structure

```
Hybrid-miRNA-Gene-Interaction-Prediction/

│── Data/
│── Images/
│── Notebooks/
│── Results/
│── requirements.txt
│── README.md
│── LICENSE
```

---

## Installation

```bash
git clone https://github.com/yourusername/Hybrid-miRNA-Gene-Interaction-Prediction.git

cd Hybrid-miRNA-Gene-Interaction-Prediction

pip install -r requirements.txt
```

---

## Technologies Used

- Python
- TensorFlow / Keras
- Scikit-learn
- XGBoost
- NumPy
- Pandas
- Matplotlib

---

## Future Work

- Transformer-based architectures
- Explainable AI (SHAP/LIME)
- Hyperparameter optimization
- External dataset validation

---

## License

This project is released under the MIT License.

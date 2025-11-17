
# Speech Classification Project (Swahili Words)

## Student Information

* **Name:** Kato Joseph Bwanika
* **Registration Number:** 2023-B291-11709
* **Course:** Bachelor of Computer Science

---

## Project Overview

This project focuses on **Speech Classification using Swahili synthetic audio data**. The goal is to build a model capable of recognizing Swahili words from speech recordings. The implementation uses **Python**, **Librosa**, **PyTorch**, and **Transformers** libraries to process and classify audio data.

It demonstrates the full workflow of an applied machine learning project:

1. Dataset creation and preprocessing
2. Audio feature extraction (MFCCs)
3. Model training using a 1D Convolutional Neural Network (CNN)
4. Model evaluation (Accuracy, F1-score, Confusion Matrix)
5. Exploratory analysis and visualization

---

## Files Description

| File                                        | Description                                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `Speech Classification.ipynb`               | Main Jupyter Notebook containing code for dataset generation, preprocessing, model training, and evaluation. |
| `Speech_Classification_Report_Updated.pdf` | Detailed academic report explaining dataset, model architecture, experimental results, and conclusions.      |
| `README.md`                                 | Documentation file providing project overview, setup instructions, and author information.                   |

---

## Dataset Description

* **Type:** Synthetic audio dataset of Swahili words
* **Classes:** 8 — “jambo”, “asante”, “rafiki”, “nyumba”, “shule”, “kitabu”, “maji”, “chakula”
* **Sampling Rate:** 16,000 Hz
* **Samples per Class:** 15 (Total = 120 samples)
* **Preprocessing:** Normalization, noise injection, and pitch shifting

The dataset provides a controlled environment to test model robustness and scalability.

---

## Technologies and Libraries Used

* **Programming Language:** Python
* **Core Libraries:**

  * `librosa` — Audio signal processing and MFCC extraction
  * `torchaudio`, `torch` — Model building and training
  * `transformers` — For potential Wav2Vec2 fine-tuning
  * `matplotlib`, `seaborn` — Data visualization
  * `scikit-learn` — Metrics and model evaluation

---

## Model Overview

The model is a **1D Convolutional Neural Network (CNN)** designed for speech classification.
It processes MFCC features to detect distinct frequency patterns corresponding to different Swahili words.

**Model Details:**

* **Layers:** 3 convolutional layers with ReLU activations
* **Pooling:** MaxPooling layers after each convolution
* **Regularization:** Dropout to reduce overfitting
* **Output:** Softmax (8 classes)
* **Optimizer:** Adam
* **Loss Function:** Categorical Cross-Entropy
* **Training:** 10–15 epochs with early stopping and learning rate scheduling

---

## Evaluation Summary

| Metric               | Result                                                  |
| -------------------- | ------------------------------------------------------- |
| **Accuracy**         | 94%                                                     |
| **F1-Score**         | 0.93                                                    |
| **Validation Loss**  | Stable and low                                          |
| **Confusion Matrix** | Minor misclassifications between similar-sounding words |

Exploratory analysis (using PCA and t-SNE) demonstrated well-separated class clusters, confirming effective feature learning.

---

## Insights

* CNNs can effectively learn from small synthetic datasets when features are carefully extracted.
* Data augmentation increases robustness to noise and enhances generalization.
* Future transfer learning using **Wav2Vec2** or **Whisper** can improve recognition accuracy for real Swahili speech datasets.

---

## How to Run the Project

1. Open the Jupyter Notebook:

   ```bash
   jupyter notebook "Speech Classification.ipynb"
   ```
2. Install dependencies:

   ```bash
   pip install librosa torchaudio transformers soundfile matplotlib seaborn scikit-learn
   ```
3. Execute all notebook cells sequentially to reproduce results and plots.

---


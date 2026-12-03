# Simple Naive Bayes Classifier

A beginner-friendly **Gaussian Naive Bayes** classification project built in a Jupyter Notebook using `scikit-learn` and `pandas` on the built-in Iris dataset.

## Project Structure

```text
.
├── naive_bayes_classifier.ipynb   # Jupyter notebook implementing the Naive Bayes classifier
└── README.md                      # Project documentation
```

## Overview

The notebook [`naive_bayes_classifier.ipynb`](naive_bayes_classifier.ipynb) walks through an end-to-end supervised machine learning workflow:

1. **Import Libraries** — `pandas`, `load_iris`, `train_test_split`, `GaussianNB`, and evaluation metrics (`accuracy_score`, `classification_report`, `confusion_matrix`).
2. **Load Dataset** — Loads `scikit-learn`'s built-in Iris dataset (`150` samples, `4` features, `3` classes) into a `pandas.DataFrame` (no external CSV required).
3. **Train/Test Split** — Splits the dataset into 80% training and 20% testing data (`test_size=0.2`, `random_state=42`).
4. **Train Model** — Fits a `GaussianNB` classifier on the training split.
5. **Evaluate** — Computes test accuracy, confusion matrix, and a full classification report across all Iris target classes.
6. **Predict on a New Sample** — Runs inference on a sample feature vector (`[5.1, 3.5, 1.4, 0.2]`) and prints the predicted class name.

## Getting Started

### Prerequisites

- Python 3.8+
- `pandas`
- `scikit-learn`
- `jupyter` (or VS Code with the Jupyter extension)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/jayalakshminatarajan99-ux/Jaya_day3.git
   cd Jaya_day3
   ```

2. Install the required packages:

   ```bash
   pip install scikit-learn pandas jupyter
   ```

### Running the Notebook

Launch Jupyter Notebook from the project directory:

```bash
jupyter notebook naive_bayes_classifier.ipynb
```

Or open `naive_bayes_classifier.ipynb` directly in VS Code / JupyterLab and run all cells.

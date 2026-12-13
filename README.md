# Fashion-MNIST Classifier Comparison (CS 6220 Final Project)

This project compares ten classifiers on the Fashion-MNIST dataset (70,000 28x28 grayscale
images of clothing in 10 classes), from a majority-class baseline up to a convolutional neural
network. Everything lives in one Jupyter notebook that runs top to bottom.

## Models compared

| Phase | Models |
|-------|--------|
| Baseline | Majority-class classifier |
| 1 | Logistic regression (softmax), Gaussian Naive Bayes |
| 2 | k-Nearest Neighbors, Decision Tree, QDA (all on 50 PCA components) |
| 3 | Random Forest (raw pixels), SVM with RBF kernel (PCA features) |
| 4 | Multilayer perceptron (Keras) |
| 5 | Convolutional neural network (Keras) |
| 6-7 | Validation comparison, final test evaluation, and error analysis |

Models are selected on a validation split (20% of the 60,000 training images). The 10,000-image
test set is used only in Phase 7.

## Repository layout

```
.
├── Final Project - CS 6220 - revised.ipynb   # the full project (all code and results)
├── requirements.txt                          # Python dependencies
└── README.md                                 # this file
```

## Requirements

- Python 3.10, 3.11 or 3.12 (use a version supported by your TensorFlow release)
- Internet access on the first run, because Keras downloads Fashion-MNIST (about 30 MB) automatically
- About 4 GB of free RAM
- No GPU is needed; the notebook runs on CPU

## Dependencies

Listed in `requirements.txt`:

- numpy, pandas, matplotlib, seaborn
- scikit-learn
- tensorflow (includes Keras)
- jupyter

## Build and run

1. Clone the repository and enter it:

   ```bash
   git clone <your-repo-url>
   cd <repo-folder>
   ```

2. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the notebook, using either option:

   - **Interactive:** run `jupyter notebook`, open `Final Project - CS 6220 - revised.ipynb`,
     then choose **Kernel > Restart & Run All**.
   - **Command line (no browser):**

     ```bash
     jupyter nbconvert --to notebook --execute --inplace \
         "Final Project - CS 6220 - revised.ipynb"
     ```

   The notebook must be run in order, from the first cell to the last, because later phases reuse
   variables and the `results` store built by earlier ones.

## Expected runtime (CPU)

| Section | Approximate time |
|---------|------------------|
| Data loading and logistic regression sweep | 2 to 6 minutes |
| kNN, Decision Tree, QDA | 1 to 2 minutes |
| Random Forest and SVM | 4 to 6 minutes |
| MLP | 1 to 3 minutes |
| CNN (up to 30 epochs with early stopping) | 10 to 20 minutes |
| Final test evaluation | 2 to 4 minutes |

The full notebook takes roughly 30 to 45 minutes on a typical laptop CPU. Times vary by machine.

## Output

- Printed validation accuracies for every model and hyperparameter setting
- A sorted validation comparison table and bar chart (Phase 6)
- Final test accuracy for the SVM and CNN, plus a CNN classification report (Phase 7)
- CNN loss and accuracy curves, a normalized confusion matrix, and per-class accuracy

## Reproducibility

Random seeds are set to 42 for Python, NumPy, scikit-learn and TensorFlow. Results from
scikit-learn models should repeat exactly. Neural network results can still vary slightly
across machines and library versions.

## Troubleshooting

- **`ModuleNotFoundError`:** the virtual environment is not active or `pip install -r requirements.txt` did not finish.
- **Dataset download fails:** check your internet connection; Keras caches the data in `~/.keras/datasets` after the first success.
- **TensorFlow will not install:** use a Python version your TensorFlow release supports (see the TensorFlow install guide).

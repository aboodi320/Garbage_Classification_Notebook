# Garbage Classification Notebook

This repository contains a single Jupyter Notebook that demonstrates garbage/waste image classification using a trained deep learning model.

The notebook includes:

- Installing required libraries
- Downloading a public Kaggle dataset (`zlatev/garbage-dataset-classification`)
- Loading a pre-trained ensemble model
- Converting the model from `.h5` to `.keras`
- Evaluating model performance
- Generating metrics such as:
  - Accuracy
  - F1-score
  - Classification report
  - Confusion matrix

This project is intended for educational use to explore deep learning model evaluation.

---

##  File

- **`garbage_classification_evaluation.ipynb`** — Main notebook with the entire workflow.

---

##  Notes

- The dataset and model files are **not included** in this repository.
- The notebook must be run on Google Colab or Kaggle because it downloads the dataset automatically.
- You may need a Kaggle API key for dataset access.

---

##  How to Use

1. Open the notebook in **Google Colab**
2. Run all cells
3. The notebook will:
   - Install dependencies  
   - Download data  
   - Load model  
   - Evaluate and display results  

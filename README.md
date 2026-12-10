# Heart Disease Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RishitPathak/Heart-Disease-Prediction/blob/main/YOUR_NOTEBOOK_NAME.ipynb)

A machine learning project built in Python and Google Colab to predict the likelihood of heart disease based on clinical and demographic patient attributes.

---

## Overview

Early detection of cardiovascular disease can significantly improve patient outcomes. This project explores a structured healthcare dataset, performs exploratory data analysis (EDA) and feature preprocessing, and compares multiple classification algorithms to accurately predict the presence of heart disease.

## Dataset

* **Source:** [e.g., UCI Heart Disease Dataset / Kaggle Heart Failure Prediction Dataset]
* **Target Variable:** `target` / `HeartDisease` (`1` = Heart Disease, `0` = Normal)
* **Key Features:**
  * `age`: Age of the patient (years)
  * `sex`: Biological sex
  * `cp`: Chest pain type
  * `trestbps`: Resting blood pressure (mm Hg)
  * `chol`: Serum cholesterol (mg/dl)
  * `thalach`: Maximum heart rate achieved
  * `exang`: Exercise-induced angina
  * `oldpeak`: ST depression induced by exercise relative to rest

## Workflow & Methodology

1. **Data Cleaning & Preprocessing:** Handled missing values, encoded categorical features, and applied feature scaling (`StandardScaler` / `MinMaxScaler`).
2. **Exploratory Data Analysis (EDA):** Visualized feature distributions, correlation heatmaps, and class balance using `Matplotlib` and `Seaborn`.
3. **Model Training:** Trained and evaluated multiple models, including:
   * Logistic Regression
   * Random Forest Classifier
   * Support Vector Machine (SVM)
   * [Add any other models you used, e.g., XGBoost, KNN]
4. **Evaluation:** Assessed model performance using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | `[XX.X%]` | `[0.XX]` | `[0.XX]` | `[0.XX]` |
| Random Forest | `[XX.X%]` | `[0.XX]` | `[0.XX]` | `[0.XX]` |
| `[Best Model Name]` | **`[XX.X%]`** | **`[0.XX]`** | **`[0.XX]`** | **`[0.XX]`** |

## Tech Stack

* **Environment:** Google Colab
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## How to Run

1. **Run in Google Colab (Recommended):**
   Click the **Open in Colab** badge at the top of this README to launch the notebook directly in your browser.
2. **Run Locally:**
   ```bash
   git clone [https://github.com/RishitPathak/Heart-Disease-Prediction.git](https://github.com/RishitPathak/Heart-Disease-Prediction.git)
   cd Heart-Disease-Prediction
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   jupyter notebook

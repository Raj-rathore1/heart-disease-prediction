# Heart Disease Prediction

Predicts whether a patient has heart disease from clinical measurements.

- **Dataset:** [Heart Disease UCI](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data): 920 patient records, 16 columns
- **Model:** `DecisionTreeClassifier(max_depth=5, min_samples_split=20)`
- **Notebook:** [heart_disease_decision_tree.ipynb](heart_disease_decision_tree.ipynb)

## Steps
- Converted the target `num` (0–4) to binary: 0 = no disease, 1 = disease
- Filled missing numeric values with the median and categorical values with the mode
- One-hot encoded 8 categorical features
- 80/20 train-test split

## Results

| Metric | Value |
|---|---|
| Test accuracy | **82.1%** |

The notebook ends with a prediction for a new, hand-entered patient.

## How to run

Built on Kaggle; the notebook reads data from `/kaggle/input/...`. Run it on Kaggle with the dataset attached, or download the CSV and change the `pd.read_csv(...)` path.

```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook
```

**Tech stack:** Python · Pandas · NumPy · scikit-learn

## Author

**Raj Rathore** · AI Engineer | Data Analyst · [LinkedIn](https://www.linkedin.com/in/raj-rathore-b776b1311) · [Kaggle](https://www.kaggle.com/rathor8454123)

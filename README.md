# 📈 Adult Income Analysis 💰 🧮

Predicting whether a person's annual income exceeds $50K/yr based on 1994 US Census data.

## 🧩 The Problem

Given someone's demographic and employment attributes — age, education, occupation, hours worked per week, marital status, etc. — can a model classify whether their income is above or below $50K/yr? This is the classic **UCI Adult / Census Income dataset**, a standard benchmark for binary classification problems in data science.

## 📊 Dataset

[UCI Machine Learning Repository — Adult Dataset](http://archive.ics.uci.edu/ml/datasets/Adult)
32,561 records, 15 features (mix of categorical and numeric).

## 🤖 Classification Models Used

- Decision Tree
- Linear Regression 💥 used as a classifier 💥
- Logistic Regression
- Random Forest
- k-Nearest Neighbours
- Support Vector Machine
- *(Ridge Classifier in the ColumnTransformer version)*

Two notebooks cover the same analysis with two different preprocessing approaches:
- `Adult_income_analysis.ipynb` — manual encoding of categorical features
- `Adult_income_analysis_ColumnTransformer.ipynb` — same models, rebuilt using sklearn's `Pipeline` + `ColumnTransformer` for cleaner preprocessing

## 📷 Results

**Feature wordcloud:**
![Wordcloud](images/wordcloud.png)

**ROC Curve comparison across models:**
![ROC Curve](images/ROC.png)

**ROC Curve (ColumnTransformer version):**
![ROC Curve ColumnTransformer](images/ROC_ColumnTransformer.png)

## 🛠️ How to Run This Project

**Requirements:** Python 3.9–3.11, pip

1. Clone the repo and enter the folder:
```bash
   git clone https://github.com/RajatBhardwaj7/AdultIncomeAnalysis.git
   cd AdultIncomeAnalysis
```

2. Create and activate a virtual environment:
```bash
   python3 -m venv venv
   source venv/bin/activate   e
```

3. Install dependencies:
```bash
   pip install pandas numpy matplotlib seaborn jupyter wordcloud statsmodels "scikit-learn==1.1.3" "numpy<2"
```

4. Open either notebook in VS Code or Jupyter, select the `venv` kernel, and run all cells.

## ⚠️ Compatibility Notes (fixed in this fork)

This project was originally written a few years ago, and a couple of library APIs have since changed. I ran into and fixed the following while getting it working on a modern Python/macOS setup:

- **NumPy/scikit-learn binary mismatch**: `scikit-learn==1.1.3` was compiled against NumPy 1.x. Installing NumPy 2.x alongside it throws `ValueError: numpy.dtype size changed`. Fix: pin `numpy<2`.
- **`df.corr()` no longer auto-drops non-numeric columns**: modern pandas raises `ValueError: could not convert string to float` instead of silently skipping text columns. Fix: use `df.corr(numeric_only=True)`.
- **`plot_confusion_matrix` was removed in scikit-learn 1.2+**: this project intentionally pins `scikit-learn==1.1.3` to keep that function working without rewriting the confusion matrix code to the newer `ConfusionMatrixDisplay` API.

## 🙏 Acknowledgements

Built on top of the original analysis structure and the UCI Adult dataset. This fork updates the environment/dependency setup for current Python tooling and documents the fixes needed to run it in 2026.
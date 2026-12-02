# Will a graduate get a job related to their studies?

Logistic regression on the Statistics Canada National Graduates Survey.
Author: Akmeiir Amirseit, SDU (course SDS 307 Modern Regression Analysis, Homework 2).

**Repository:** [github.com/akmeir07/graduate-jobs-logistic-regression](https://github.com/akmeir07/graduate-jobs-logistic-regression) · **Portfolio:** [akmeir07.github.io](https://akmeir07.github.io) · **All my projects:** [github.com/akmeir07](https://github.com/akmeir07)

| File | What it is |
|---|---|
| [`graduate_jobs_logistic_regression.ipynb`](graduate_jobs_logistic_regression.ipynb) | The full analysis, runs from top to bottom |
| `ngs2020_pumf.csv` | The data, downloaded from Statistics Canada (see below) |
| [`key_chart.png`](key_chart.png) | The key chart shown below |

## 1. Question

Which features of a graduate and of their study program are linked to working in a job closely related to the program, and how well can a model predict it?

## 2. Data

- **Source:** [National Graduates Survey, class of 2020, Public Use Microdata File](https://www150.statcan.gc.ca/n1/en/catalogue/81M0011X2024001), Statistics Canada, catalogue number 81M0011X ([DOI 10.25318/81M0011X-eng](https://doi.org/10.25318/81M0011X-eng)).
- **One row:** one graduate.
- **Size:** the raw file has 16,138 rows and 116 columns. I kept graduates who were working and answered the question, and removed "not stated" answers. This leaves 12,180 graduates and 17 features, such as field of study, region, part-time study, work placement, student loan, sources of funding, age at graduation and parents' education.
- **Target:** 1 if the job is closely related to the program (63% of graduates), 0 if it is only somewhat related or not related (37%).
- Answers about the job itself and sensitive attributes such as race and disability were left out on purpose.

## 3. Method

- **Logistic regression,** because the answer is yes or no. The model gives a probability for each graduate and odds ratios that are easy to explain: an odds ratio of 2 means the odds are two times higher.
- **A simple model** with the two strongest features (field of study and work placement), to read their effects clearly, and **a full model** with all 17 features, to predict as well as possible.
- **Preparation inside a pipeline:** categories were turned into 0/1 columns (one-hot encoding) and all features were put on the same scale (standardization). Both steps were learned on the training data only (70% of the rows), and the test data (30%) was used once at the end.
- **Threshold:** the cut-off probability for saying "yes" was chosen with 5-fold cross-validation on the training data, which tests the model on five different parts of the data in turn.
- **Checks:** 95% bootstrap intervals for the odds ratios (the model was fitted again on 200 resampled versions of the data), a model trained on shuffled labels, 10 different train and test splits, and L2 regularization (a penalty that keeps coefficients small) for three strengths.

## 4. Main result

The full model is right for 68.4% of graduates in the test set, against 63.7% for a model that always says "yes" (area under the ROC curve 0.69). A work placement during studies is the strongest factor: in the simple model, graduates with a work placement have 2.21 times higher odds of a closely related job. Field of study also matters: education and health graduates do best, arts and social sciences graduates do worst.

![A work placement raises the odds of a related job the most](key_chart.png)

## 5. What I learned

Accuracy alone can hide a weak model when one answer is much more common, so I compared it with a simple baseline and looked at both kinds of errors. I also learned to check a result with shuffled labels and with 10 different data splits before trusting it.

## How to run

1. Download the public use microdata file from the Statistics Canada link above and save it as `ngs2020_pumf.csv` in the same folder as the notebook.
2. Open the notebook in Jupyter or Google Colab and choose **Run all**.

Python libraries: pandas, NumPy, SciPy, scikit-learn, Plotly.

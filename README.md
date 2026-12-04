<p align="center"><img src="images/header.svg" alt="Customer churn prediction (telecom)" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/telco-churn-classification/blob/main/notebooks/telco_churn_classification.ipynb)

</p>

<h3 align="center">Customer churn prediction (telecom)</h3>

Predicting which telecom customers will cancel their subscription, so a retention team can contact them first, and explaining what drives churn.

<table align="center"><tr>
<td align="center" width="25%"><h2>🎯<br>0.84</h2><sub>ROC-AUC on the test set</sub></td>
<td align="center" width="25%"><h2>📣<br>78%</h2><sub>of churners caught</sub></td>
<td align="center" width="25%"><h2>⚖️<br>26.5%</h2><sub>churn rate → imbalance</sub></td>
<td align="center" width="25%"><h2>🧪<br>4 models</h2><sub>compared with CV</sub></td>
</tr></table>

**Dataset:** [Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d) (IBM sample data, Apache-2.0), 7,043 customers, churn rate 26.5%. A copy is in `data/`.

**Topics:** data cleaning · EDA · leakage check · scikit-learn `ColumnTransformer` pipelines · logistic regression, KNN, SVM, Naive Bayes, decision tree, random forest, gradient boosting · stratified cross-validation · class imbalance (`class_weight`) · ROC-AUC, recall/precision · decision-threshold tuning · permutation importance.

## 📊 Model comparison (5-fold stratified CV, training set)

| Model | CV ROC-AUC | CV recall | CV precision | CV F1 | CV accuracy |
|---|---|---|---|---|---|
| Gradient boosting | 0.849 | 0.520 | 0.668 | 0.584 | 0.804 |
| Logistic regression | 0.846 | 0.544 | 0.653 | 0.593 | 0.802 |
| Logistic regression (balanced) | 0.846 | 0.801 | 0.517 | 0.628 | 0.749 |
| Random forest | 0.845 | 0.504 | 0.673 | 0.576 | 0.803 |
| KNN (k=25) | 0.831 | 0.583 | 0.608 | 0.595 | 0.790 |
| Decision tree (depth 5) | 0.829 | 0.513 | 0.634 | 0.565 | 0.791 |
| Naive Bayes | 0.822 | 0.847 | 0.459 | 0.595 | 0.695 |
| SVM (RBF) | 0.798 | 0.498 | 0.672 | 0.572 | 0.802 |
| Baseline (majority) | 0.500 | 0.000 | 0.000 | 0.000 | 0.735 |

## 🧪 Test set

| Model | Test ROC-AUC | Recall | Precision | F1 | Accuracy |
|---|---|---|---|---|---|
| Logistic regression (balanced) | 0.842 | 0.783 | 0.505 | 0.614 | 0.739 |
| Gradient boosting | 0.846 | 0.524 | 0.674 | 0.589 | 0.806 |

**Business threshold:** a retention call is cheaper than a lost customer, so I tuned the threshold for ≥80% recall on cross-validated training predictions (threshold 0.50). On the test set it catches **78% of churners** with 51% precision, flagging 41% of customers.

<p align="center"><img src="images/roc_confusion.png" alt="ROC and confusion matrix" width="85%"></p>
## 🔎 What drives churn
- **Contract type** matters most: month-to-month churn is about 43%, compared to 11% for one-year and 3% for two-year contracts.
- **Tenure:** most churn happens in the first months.
- **Fiber-optic internet**, **electronic-check payment** and **high monthly charges** go with higher churn.

<p align="center"><img src="images/importance.png" alt="Feature importance" width="85%"></p>
**Recommendation:** focus retention offers on new month-to-month customers, especially fiber users paying by electronic check, and offer incentives to move to longer contracts.

## 🗂️ Repository structure
```
data/telco_customer_churn.csv               dataset copy
notebooks/telco_churn_classification.ipynb  full analysis (executed, with outputs)
images/                                     figures used in this README
results/metrics.json                        CV / test metrics
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/telco-churn-classification.git
cd telco-churn-classification
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/telco_churn_classification.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>

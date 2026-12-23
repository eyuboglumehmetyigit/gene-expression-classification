# Gene Expression Classification

A binary classification experiment using 500 histone-mark features across 100 genomic positions. The project compares classical machine learning models, an XGBoost baseline, and a dense neural network implemented in Keras.

## Notebooks

| Notebook | Methods |
| --- | --- |
| model_comparison.ipynb | Logistic regression, SVM, random forest, extra trees, gradient boosting and XGBoost; accuracy, F1 and ROC-AUC |
| neural_network.ipynb | Dense layers, GELU, dropout, batch normalization, L2 regularization, AdamW, early stopping and learning-rate reduction |
| xgboost_baseline.ipynb | XGBoost baseline and test predictions |

The comparison and neural network notebooks use a stratified validation split. Scaling in the neural network is fitted on training data only. The neural network notebook includes plots for learning curves and a confusion matrix.

## Run

The original local datasets have 10,436 training rows and 5,049 test rows. The source files are not redistributed. Obtain authorized copies of the original `data_train.csv` and `data_test.csv` and put them next to the notebooks. Expected columns include `GeneId`, histone-mark measurements and the training label `Label`.

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open and execute one notebook at a time. Model comparison selects the best validation accuracy and refits on the full dataset; that validation score is not an independent test score. The neural network retains the validation split and generates predicted probabilities. Output CSVs follow the original experiments and may differ in column names. Notebook outputs were cleared before publication; no benchmark score is claimed.

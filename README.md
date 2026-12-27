# Loan status classification · COE 292

Which model best separates four loan status categories? Our team compared K-nearest neighbors, a linear support vector machine and a one-dimensional convolutional neural network on 614 applications. The [notebook](analysis.ipynb) covers feature preparation, model training and class-level evaluation.

The **linear SVM** led with **76% test accuracy** and a **73% weighted F1 score**. Its recall varied sharply by class, from 37% for class 3 to 100% for class 2.

## Reported results

The COE 292 final report used an 80/20 split with 123 applications in the test set. Precision, recall and F1 are weighted by the number of test examples in each class.

| Model | Test accuracy | Precision | Recall | F1 | 10-fold CV accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Linear SVM** | **76%** | **83%** | **76%** | **73%** | **77.05%** |
| K-nearest neighbors (k = 11) | 65.85% | 71.34% | 65.85% | 62.59% | 66.31% |
| 1D convolutional neural network | 33% | 13% | 33% | 18% | 64.68%† |

### What the models missed

- **Linear SVM** correctly identified all 51 examples of class 2, but only 37% of the 43 examples of class 3. Its overall accuracy masks that difference.
- **KNN** trailed the SVM by about 10 percentage points in test accuracy. The team selected k = 11 using test error, so this score is not an independent estimate after tuning.
- **CNN** predicted class 3 for 119 of 123 applications and missed every example of classes 0 and 2.

Figures are from pages 6–11 of the COE 292 team final report. The SVM cross-validation figure is the mean of the ten fold scores listed in the report.



## Run locally

The source data is private. Place an authorized `modified_loan_data.csv` beside the notebook with this header.

```csv
Gender,Married,Dependents,Education,Self_Employed,Applicant_Income,Coapplicant_Income,Loan_Amount,Term,Credit_History,Area,Status
```

Use an isolated Python 3.11 environment. Run `python -m pip install -r requirements.txt`, then `jupyter lab analysis.ipynb`. Run cells in order. Outputs were cleared for privacy. The reported results have not been independently reproduced.

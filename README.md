![Hazem Elsayed: AI Engineering and Applied ML](assets/banner.svg)

Computer Science student at Ain Shams University. I build machine learning and retrieval systems in Python and evaluate them with held-out data, tests, and CI. [LinkedIn](https://www.linkedin.com/in/hazem-elsayed-5b0940165/)

## Featured projects

### [Financial Complaint Classifier](https://github.com/hazem-elsayed1/financial-complaint-classifier)

Classifies consumer financial complaints into 11 product categories with TF-IDF and Logistic Regression, served through FastAPI, Docker, and Streamlit.

**Result:** 82.16% accuracy and 72.14% macro-F1 on a frozen, group-disjoint holdout of 4,142 complaints.

[Watch demo](https://github.com/hazem-elsayed1/financial-complaint-classifier#demo) · [Evaluation](https://github.com/hazem-elsayed1/financial-complaint-classifier#56-group-disjoint-evaluation-results)

### [DocGround RAG](https://github.com/hazem-elsayed1/docground-rag)

Answers questions about four pinned scikit-learn 1.9.1 documentation chapters with hybrid retrieval, and checks every quoted passage against the exact document revision.

**Result:** hybrid retrieval found complete evidence for 19 of 20 answerable questions at K=10 on a 24-question development set. This is a small development sample, not a held-out estimate.

[Retrieval screenshot](https://raw.githubusercontent.com/hazem-elsayed1/docground-rag/main/docs/images/streamlit-sources.png) · [Development results](https://github.com/hazem-elsayed1/docground-rag#development-results)

### [Customer Churn ML](https://github.com/hazem-elsayed1/customer-churn-ml)

Predicts telecom customer churn with a tuned scikit-learn pipeline. The decision threshold is chosen from training-only out-of-fold predictions.

**Result:** held-out ROC-AUC 0.8408 and recall 75.7% at the 0.54 threshold on 1,409 test customers.

[Held-out results](https://github.com/hazem-elsayed1/customer-churn-ml#held-out-test-results) · [Threshold trade-off](https://github.com/hazem-elsayed1/customer-churn-ml#precision-and-recall-across-thresholds)

![Hazem Elsayed: AI Engineering and Applied ML](assets/banner.svg)

## About me

I’m an AI student at Ain Shams University focused on AI engineering. I build machine learning and retrieval systems in Python and document how I evaluate them, including held-out tests where applicable.

[LinkedIn](https://www.linkedin.com/in/hazem-elsayed-5b0940165/)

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

## Tech stack

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![scikit-learn](https://img.shields.io/badge/scikit--learn-AA6515?style=for-the-badge&logo=scikit-learn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-0C55A5?style=for-the-badge&logo=scipy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0980A6?style=for-the-badge&logo=docker&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-D63F3F?style=for-the-badge&logo=streamlit&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-087EB0?style=for-the-badge&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1C75DB?style=for-the-badge&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-D1462C?style=for-the-badge&logo=git&logoColor=white)

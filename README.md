# Bank Marketing Campaign Analysis and Subscription Prediction

A Google Colab / Python data science project that explores a bank's direct-marketing campaign data and builds machine-learning models to identify customers more likely to subscribe to a term deposit.

## Business problem
A bank has limited time for outbound calls. Can historical campaign and customer information help the team prioritise whom to contact?

## What this project covers
- Business problem definition and exploratory data analysis
- Data quality checks and target imbalance inspection
- Preprocessing with scikit-learn pipelines
- Logistic Regression baseline and Random Forest comparison
- ROC-AUC, PR-AUC, precision, recall, F1 and confusion matrix
- A top-20%-versus-random contact prioritisation scenario
- Business interpretation, limitations and responsible-use notes

## Run it in Google Colab
1. Download `bank_marketing_campaign_analysis.ipynb` from this repository.
2. Open https://colab.research.google.com/.
3. Choose **File → Upload notebook** and select the downloaded notebook.
4. Run **Runtime → Run all**. The notebook downloads the dataset from UCI automatically.

No local dataset file is required. The notebook uses Python, pandas, matplotlib and scikit-learn, which are available in a standard Colab runtime.

## Dataset
Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing*. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

The project uses `bank-additional-full.csv` (41,188 records). Dataset page: https://archive.ics.uci.edu/dataset/222/bank+marketing

License: CC BY 4.0. Please retain attribution when redistributing adapted material.

## Important modelling decision
The `duration` feature is excluded from the main model because it measures the length of the current phone call. That information is unavailable when deciding whom to call before a call begins. This makes the model framing more relevant to a pre-call targeting decision.

## Limitations
This is a learning project using historical data from 2008–2010. The contact-prioritisation comparison is illustrative and is not a financial ROI estimate: the dataset does not include call costs, deposit values or customer lifetime value. The notebook uses a stratified random split; a chronological evaluation would be a useful next step. Model scores should not be used to automatically deny products or exclude customers.

## Repository structure
```
.
├── bank_marketing_campaign_analysis.ipynb
└── README.md
```

## Author
Add your name and LinkedIn/GitHub profile here before publishing.

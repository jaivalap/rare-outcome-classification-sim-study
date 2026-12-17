# Rare Outcomes, Misleading Metrics

A simulation study of how classifiers are evaluated when the outcome is rare (disease screening, fraud, churn), and where the standard tools break.

> **Work in progress.** I'm building this one experiment at a time. See the commit history for the order.

## Plan

1. **AUC bias and confidence-interval coverage**: can you trust a reported AUC and its 95% CI when there are few cases?
2. **Power and sample size**: how many patients does a diagnostic accuracy study need?
3. **Prevalence**: which metrics (ROC-AUC, PR-AUC, PPV) change when the outcome gets rarer?
4. **Class-imbalance corrections**: do class weights, undersampling and SMOTE help a risk model, or hurt it?

Every dataset is simulated from a model with a known true answer, so each method can be checked against the truth.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -q
```

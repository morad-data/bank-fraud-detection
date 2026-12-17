# 🏦 Bank Fraud Detection

Machine learning project (PFE) to detect fraudulent bank transactions, built on the **PaySim** synthetic financial dataset.

## 📊 Dataset
- 6,362,620 transactions · 11 columns
- 8,213 fraudulent transactions (**0.129%** — extreme class imbalance)
- Fraud occurs only in `TRANSFER` and `CASH_OUT` transaction types

## 🗺️ Roadmap
- [x] Dataset exploration
- [x] Data preprocessing design (leakage columns removed, feature engineering, stratified split)
- [ ] Preprocessing workflow in KNIME
- [ ] Modelling (class-weighted algorithms, no SMOTE)
- [ ] Evaluation (precision / recall / F1 — accuracy is misleading at 0.129% fraud)
- [ ] Web application

## 🧰 Tools
Python · pandas · scikit-learn · KNIME · Jupyter

## ⚠️ Note
Code and notebooks are added step by step as the project progresses. Dataset: PaySim (Kaggle) — not redistributed here.

# Leakage-Free Intrusion Detection in IoT Networks (ToN-IoT)

**B.Tech Project (BTP) — IIIT Sri City (November 2026)**  
**Authors:** P. Dileep Kumar, T. Rajesh  
**Supervisor:** Dr. Uppalapati Somalatha  

## 📌 Overview
This project audits a published ToN-IoT Intrusion Detection System (IDS) and eliminates data leakage by removing ground-truth and session-identifying features (`type`, `src_ip`, `dst_ip`, `ts`). Using only the **top 15 behavioral traffic features** selected via the **ANOVA F-test**, we tune four base classifiers using `GridSearchCV` and combine them into a **3-fold out-of-fold Stacking Ensemble** with a Logistic Regression meta-learner.

## 📂 Repository Structure
* [`BTP__report.pdf`](./BTP__report.pdf) — Complete B.Tech Project report detailing the leakage audit, methodology, and evaluation.
* [`code.ipynb`](./code.ipynb) — Interactive Jupyter Notebook with full preprocessing, model training, and result visualizations.
* [`source code.py`](./source%20code.py) — Standalone Python script implementing the end-to-end leakage-free IDS pipeline.
* [`README.md`](./README.md) — Project summary and documentation.

## 📊 Dataset & Behavioral Features
* **Dataset:** ToN-IoT Network Dataset (`211,045` total network flows)
* **Train / Test Split:** 80% Training (`168,836` flows) / 20% Held-Out Test (`42,209` flows: `10,000` normal, `32,209` attack)
* **Top 15 Behavioral Features (ANOVA F-test):**  
  `proto`, `dns_AA`, `dns_RD`, `dns_RA`, `dns_rejected`, `dns_qtype`, `dns_query`, `src_port`, `dst_port`, `dns_qclass`, `src_pkts`, `ssl_version`, `ssl_resumed`, `ssl_established`, `weird_notice`

## 🏆 Test Set Results
| Model | Accuracy | Precision | Recall | F1-Score | FPR | Total Errors |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Gaussian NB | 83.49% | 85.90% | 93.75% | 89.66% | 49.55% | 6,968 |
| SVM (RBF) | 98.84% | 99.06% | 99.43% | 99.24% | 3.04% | 488 |
| Random Forest | 99.73% | 99.70% | 99.95% | 99.82% | 0.97% | 113 |
| KNN | 99.74% | 99.80% | 99.86% | 99.83% | 0.63% | 108 |
| **Stacking Ensemble** | **99.86%** | **99.87%** | **99.96%** | **99.91%** | **0.43%** | **57** |

## 🚀 How to Run
1. **Install required libraries:**
   ```bash
   pip install numpy pandas scikit-learn

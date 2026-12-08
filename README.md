# IoT Intrusion Detection System Using Machine Learning (ToN-IoT)

## 📌 Overview
This project develops a leakage-free Intrusion Detection System (IDS) for IoT networks using the ToN-IoT dataset. It removes leakage-prone features (`type`, `src_ip`, `dst_ip`, `ts`), selects the top 15 behavioral features using ANOVA F-test, and trains four machine learning classifiers.

A **3-fold Stacking Ensemble with Logistic Regression** achieves 99.86% accuracy and a 99.91% F1-score.

## 📂 Repository Structure

```text
Intrusion-Detection-IoT/
│
├── data/
│   └── README.md
├── notebooks/
│   └── code.ipynb
├── src/
│   └── source_code.py
├── results/
│   └── confusion_matrices/
├── BTP__report.pdf
├── requirements.txt
├── README.md
└── LICENSE
```

## 📊 Dataset
- **Dataset:** ToN-IoT Network Dataset
- **Total Records:** 211,045
- **Training Samples:** 168,836 (80%)
- **Testing Samples:** 42,209 (20%)
- **Selected Features:** Top 15 behavioral features using ANOVA F-test.

## ⚙️ Models Used
1. Gaussian Naive Bayes
2. Support Vector Machine (RBF)
3. Random Forest
4. K-Nearest Neighbors
5. Stacking Ensemble (Logistic Regression Meta-Learner)

## 🏆 Test Set Results

| Model | Accuracy | F1-Score | FPR |
|---|---:|---:|---:|
| Gaussian NB | 83.49% | 89.66% | 49.55% |
| SVM | 98.84% | 99.24% | 3.04% |
| Random Forest | 99.73% | 99.82% | 0.97% |
| KNN | 99.74% | 99.83% | 0.63% |
| **Stacking** | **99.86%** | **99.91%** | **0.43%** |

**Best Model:** Stacking Ensemble with only 57 total errors.

## 🛠️ Technologies Used
Python, NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

## 🚀 How to Run

```bash
git clone https://github.com/your-username/Intrusion-Detection-IoT.git

cd Intrusion-Detection-IoT

pip install -r requirements.txt

jupyter notebook notebooks/code.ipynb
```

Ensure the ToN-IoT dataset is downloaded and its paths are configured before running.

## 📄 Project Report
[View Complete B.Tech Project Report](./BTP__report.pdf)

## 👨‍💻 Authors
**P. Dileep Kumar & T. Rajesh**

Indian Institute of Information Technology (IIIT), Sri City

**Supervisor:** Dr. Uppalapati Somalatha

---

⭐ If you find this project useful, consider giving the repository a star!

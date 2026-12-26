# 🧬 Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

## 📌 Project Overview

This project focuses on **ECG Arrhythmia Classification using Federated Learning** with the **MIT-BIH heartbeat dataset**.

Multiple simulated clients train a shared deep learning model **without sharing their raw ECG data**. Only model weights are sent to the server.

A **1D Convolutional Neural Network (1D CNN)** is used for classification. Client models are combined with **Federated Averaging (FedAvg)**, and **FedProx** is used as an additional comparison.

Four experiments are implemented:

- 🌐 Federated Learning with IID data (FedAvg)
- 🔀 Federated Learning with Non-IID data (FedAvg)
- ⚖️ Federated Learning with Non-IID data (FedProx)
- 🧠 Centralized CNN training (baseline)

---

## 🎯 Project Objectives

1. Preprocess the MIT-BIH ECG heartbeat data.
2. Implement a 1D CNN for arrhythmia classification.
3. Simulate 10 clients with IID and Non-IID data.
4. Apply FedAvg and FedProx.
5. Compare federated learning with centralized training.

---

## 📊 Dataset

| File | Heartbeats |
|---|---|
| `mitbih_train.csv` | 87,554 |
| `mitbih_test.csv` | 21,892 |

Each heartbeat has 187 signal values and one label.

**Classes:** N (Normal), S (Supraventricular), V (Ventricular), F (Fusion), Q (Unknown)

The dataset is highly imbalanced, so **Macro F1-score** is reported along with accuracy. The CSV files are not included in this repository.

---

## ⚙️ Method

| Setting | Value |
|---|---|
| Clients | 10 |
| Client participation | 0.8 |
| Communication rounds | 20 |
| Local epochs | 2 |
| Batch size | 128 |
| Optimizer | Adam (learning rate 0.001) |
| Non-IID split | Dirichlet (alpha = 0.3) |
| FedProx mu | 0.01 |
| Local validation split | 15% |

**Preprocessing:** checks for invalid, flat and duplicate records, and removal of training beats that also appear in the test set. The signals are already scaled to 0–1.

**Model:** three convolution blocks (32, 64, 128 filters) with GroupNorm, followed by fully connected layers.

---

## 📈 Results

> These results use **20,000 training beats** and the full test set.

| Method | Accuracy | Macro Precision | Macro Recall | Macro F1 | ROC-AUC |
|---|---|---|---|---|---|
| Centralized | 0.9765 | 0.8931 | 0.8785 | 0.8856 | 0.9852 |
| FedAvg (IID) | 0.9678 | 0.8905 | 0.7812 | 0.8250 | 0.9773 |
| FedAvg (Non-IID) | 0.9513 | 0.5689 | 0.5585 | 0.5633 | 0.9120 |
| FedProx (Non-IID) | 0.9533 | 0.7607 | 0.5748 | 0.5879 | 0.9329 |

### Key Findings

- Centralized training gave the best performance.
- FedAvg with IID data came close to centralized accuracy.
- Non-IID data reduced Macro F1 from 0.825 to 0.563.
- FedProx was slightly better than FedAvg on Non-IID data (single run).

---

## 🖼️ Figures

![Accuracy](results/accuracy_comparison.png)
![Precision](results/precision_comparison.png)
![Recall](results/recall_comparison.png)
![F1-score](results/f1_comparison.png)
![AUC](results/auc_comparison.png)
![IID vs Non-IID](results/iid_vs_noniid_gap.png)
![Confusion Matrix](results/confusion_matrix_MIT-BIH.png)
![Training Rounds](results/rounds_curves_MIT-BIH.png)

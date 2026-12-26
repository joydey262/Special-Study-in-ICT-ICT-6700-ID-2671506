# 🧬 Privacy-Preserving Federated Learning for ECG Arrhythmia Classification
---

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

Results after round 20 on the full test set (21,892 beats), using the full training data.

| Method | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|---|
| Centralized | 0.9851 | 0.9382 | 0.8993 | 0.9176 | 0.9847 | 0.9935 | 0.9442 |
| FedAvg (IID) | 0.9815 | 0.9410 | 0.8643 | 0.8976 | 0.9807 | 0.9894 | 0.9265 |
| FedAvg (Non-IID) | 0.9278 | 0.8205 | 0.5897 | 0.6289 | 0.9069 | 0.9643 | 0.7862 |
| FedProx (Non-IID) | 0.9355 | 0.8683 | 0.6836 | 0.7263 | 0.9213 | 0.9760 | 0.8350 |

### Per-Class Recall

| Method | N | S | V | F | Q |
|---|---|---|---|---|---|
| Centralized | 0.9964 | 0.7806 | 0.9448 | 0.7901 | 0.9845 |
| FedAvg (IID) | 0.9954 | 0.6727 | 0.9482 | 0.7160 | 0.9894 |
| FedAvg (Non-IID) | 0.9999 | 0.0234 | 0.3474 | 0.5926 | 0.9851 |
| FedProx (Non-IID) | 0.9991 | 0.5540 | 0.2735 | 0.6111 | 0.9801 |

### System Metrics

| Method | Parameters | Train + Eval Time (s) | Communication (MB) | Raw ECG Shared |
|---|---|---|---|---|
| Centralized | 101,637 | 98.5 | 0.0 | Yes |
| FedAvg (IID) | 101,637 | 81.9 | 130.1 | No |
| FedAvg (Non-IID) | 101,637 | 74.9 | 130.1 | No |
| FedProx (Non-IID) | 101,637 | 122.6 | 130.1 | No |

### Key Findings

- Centralized training gave the best overall performance.
- FedAvg with IID data was close to it, about 2 points lower in Macro F1.
- Non-IID data reduced Macro F1 from 0.898 to 0.629. Client sizes ranged from 146 to 29,363 beats.
- FedProx raised Non-IID Macro F1 to 0.726, but its recall for class V was lower than FedAvg's.
- Non-IID scores changed sharply between rounds, so final-round results should be read with care.
- Accuracy stayed above 92% even when minority classes were poorly detected.

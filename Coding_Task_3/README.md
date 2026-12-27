# 🔐 Zero-Knowledge Proofs & Oblivious Transfer in Federated Learning

**Assignment 3** | **Course Code:** ICT 6700  
**Name:** Joy Kumar Dey | **Program:** M.Sc. in IICT | **ID:** 2671506

## 📌 Overview
ECG arrhythmia classification (MIT-BIH, 5 classes) with federated learning, extending Assignment 2. Three methods are compared: **Plain FedAvg**, **FedAvg + ZKP** and **FedAvg + ZKP + OT**.

## ⚙️ Setup
- 10% of the training data is a **public** set used to pretrain the 1D CNN backbone, which is then frozen.
- The other 90% is split over 8 clients (Non-IID, Dirichlet alpha 0.5).
- Clients train only the classification head (325 parameters), for 15 rounds with 2 local epochs.
- One random client attacks in every round (update multiplied by -25).

## 🧩 Protocol Design
1. **Commit:** each client clips its update (norm 3.0) and makes a Pedersen commitment to every value.
2. **Prove:** Sigma protocols show each square is correct, and a bit-decomposition range proof shows the L2 norm is within the bound. Fiat–Shamir binds the proof to the round and client.
3. **Verify:** invalid proofs are rejected.
4. **Secure aggregation:** accepted clients send pairwise-masked updates. The server checks the sum against the commitments, and drops the round if they differ.
5. **OT:** a client fetches one of 5 class-emphasis profiles (for its rarest class) with 1-out-of-5 OT, so the server does not learn which one.

## 🛡️ Security Assumptions
- Semi-honest server for OT and secure aggregation; no collusion; authenticated channels.
- Hardness of discrete logarithm and Diffie–Hellman; hash functions act as random oracles.
- The 1536-bit group is for demonstration. Use 3072-bit or elliptic curves in practice.

## 📈 Results (round 15, full test set)

| Metric | Plain FedAvg | FedAvg + ZKP | FedAvg + ZKP + OT |
|---|---|---|---|
| Accuracy | 0.0982 | 0.9667 | 0.9669 |
| Precision (Macro) | 0.0822 | 0.9179 | 0.9160 |
| Recall (Macro) | 0.0351 | 0.7577 | 0.7589 |
| F1 (Macro) | 0.0390 | 0.8179 | 0.8180 |
| F1 (Weighted) | 0.1505 | 0.9644 | 0.9646 |
| Proof time (s/client) | – | 0.122 | 0.119 |
| Verify time (s/client) | – | 0.244 | 0.235 |
| Proof size (KB) | – | 314.5 | 314.5 |
| OT time (ms/client) | – | – | 1.50 |
| OT transfer (KB/client) | – | – | 0.63 |
| Attack rejection | 0% | 100% | 100% |
| False rejection | 0% | 0% | 0% |

Reference: Plain FedAvg **without attacks** reached accuracy 0.9662 and macro F1 0.810 (a separate check, not part of the notebook). Timings depend on the machine.

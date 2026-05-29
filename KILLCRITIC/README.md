# KILLCRITIC

## System Call Based Anomaly Detection Using Machine Learning

---

# 📌 Project Overview

KILLCRITIC is a Machine Learning-based Host Intrusion Detection System (HIDS) that detects malicious system behavior using Linux system call traces from the ADFA-LD dataset.

The project analyzes sequential syscall patterns using N-Gram feature extraction and applies machine learning algorithms to classify processes as either:

* Normal
* Attack

The system focuses on behavior-based anomaly detection rather than traditional signature-based detection.

---

# 🎯 Objectives

The main goals of this project are:

* Understand system-level anomaly detection
* Learn syscall-based behavioral analysis
* Apply machine learning to cybersecurity data
* Build an end-to-end ML pipeline
* Compare multiple ML models for attack detection

---

# 🧠 Core Concept

Every running process interacts with the Operating System using system calls such as:

* open()
* read()
* write()
* exec()
* fork()

The ADFA-LD dataset converts these syscalls into numeric IDs.

Example trace:

265 168 168 265 5 3

Instead of analyzing individual syscalls, this project extracts syscall patterns using N-Grams.

Example 3-Grams:

(265,168,168)
(168,168,265)
(168,265,5)

These patterns help the model learn behavioral differences between normal and malicious processes.

---

# 📂 Dataset

## Dataset Used

ADFA-LD Dataset

The dataset contains:

* Normal system traces
* Multiple cyber attack traces

Attack categories include:

* Hydra-FTP
* Hydra-SSH
* Adduser
* Java Meterpreter
* Meterpreter
* Web Shell

---

# 📁 Project Structure

```text
AnomalyDetection/
│
├── ADFA-LD/
│   ├── Training_Data_Master/
│   ├── Validation_Data_Master/
│   └── Attack_Data_Master/
│
├── TRAINING/
├── VALIDATE/
│
├── notebooks/
│
├── preprocess.py
├── train.py
├── model.py
├── README.md
│
└── requirements.txt
```

---

# ⚙️ Machine Learning Pipeline

```text
Raw Trace Files
        ↓
Read Syscall Sequences
        ↓
Generate 3-Grams
        ↓
Frequency Counting
        ↓
Feature Vector Creation
        ↓
Train/Test Dataset
        ↓
Machine Learning Models
        ↓
Prediction
```

---

# 🔥 Feature Engineering

## 3-Gram Extraction

A sliding window of size 3 is used to extract syscall patterns.

Example:

Sequence:

[1,2,3,4,5]

Generated 3-Grams:

(1,2,3)
(2,3,4)
(3,4,5)

---

# Frequency-Based Features

Each file is converted into a frequency vector.

Example:

| Feature | Frequency |
| ------- | --------- |
| (1,2,3) | 10        |
| (2,3,4) | 5         |
| (3,4,5) | 0         |

This transforms sequential syscall traces into ML-compatible numerical data.

---

# 🏷 Labels

Binary classification was used:

| Label | Meaning |
| ----- | ------- |
| 0     | Normal  |
| 1     | Attack  |

---

# 🤖 Machine Learning Models Used

## 1. Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees.

### Advantages

* Works well on sparse data
* Handles high-dimensional features
* Good baseline performance
* Easy to interpret

### Hyperparameters Used

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
```

### Important Hyperparameters

| Parameter         | Description                   |
| ----------------- | ----------------------------- |
| n_estimators      | Number of trees               |
| max_depth         | Maximum tree depth            |
| min_samples_split | Minimum samples to split node |
| class_weight      | Handles class imbalance       |
| random_state      | Reproducibility               |

### Hyperparameter Tuning Suggestions

```python
RandomForestClassifier(
    n_estimators=200,
    max_depth=20,
    class_weight='balanced',
    random_state=42
)
```

---

## 2. XGBoost Classifier

XGBoost is a gradient boosting algorithm optimized for performance and accuracy.

### Advantages

* High attack recall
* Strong classification performance
* Handles complex feature relationships

### Hyperparameters Used

```python
XGBClassifier(
    n_estimators=100,
    learning_rate=0.1,
    max_depth=6,
    random_state=42
)
```

### Important Hyperparameters

| Parameter        | Description               |
| ---------------- | ------------------------- |
| n_estimators     | Number of boosting rounds |
| learning_rate    | Step size                 |
| max_depth        | Tree depth                |
| subsample        | Fraction of samples used  |
| colsample_bytree | Feature sampling          |
| gamma            | Minimum loss reduction    |

### Hyperparameter Tuning Suggestions

```python
XGBClassifier(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=8,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42
)
```

---

# 📊 Model Results

## Random Forest Results

Accuracy: 92.2%

### Classification Report

| Metric    | Normal | Attack |
| --------- | ------ | ------ |
| Precision | 0.99   | 0.36   |
| Recall    | 0.93   | 0.75   |
| F1-Score  | 0.96   | 0.49   |

### Confusion Matrix

```text
[[4073  300]
 [  55  169]]
```

---

## XGBoost Results

Accuracy: 86.4%

### Classification Report

| Metric    | Normal | Attack |
| --------- | ------ | ------ |
| Precision | 1.00   | 0.25   |
| Recall    | 0.86   | 0.93   |
| F1-Score  | 0.92   | 0.40   |

### Confusion Matrix

```text
[[3765  608]
 [  16  208]]
```

---

# 📈 Model Comparison

| Metric          | Random Forest | XGBoost |
| --------------- | ------------- | ------- |
| Accuracy        | 92.2%         | 86.4%   |
| Attack Recall   | 75%           | 93%     |
| False Positives | Lower         | Higher  |
| Missed Attacks  | Higher        | Lower   |

---

# 🔍 Observations

* Random Forest achieved higher overall accuracy and fewer false positives.
* XGBoost achieved significantly higher attack recall.
* XGBoost missed fewer attacks but generated more false alarms.
* In cybersecurity applications, higher recall is often preferred because missing attacks can be more dangerous than extra alerts.

---

# 🛠 Technologies Used

| Technology          | Purpose               |
| ------------------- | --------------------- |
| Python              | Programming           |
| Pandas              | Data handling         |
| NumPy               | Numerical computation |
| Scikit-learn        | ML models             |
| XGBoost             | Boosting model        |
| Collections.Counter | Frequency counting    |

---

# 🚀 Future Improvements

Possible future enhancements include:

* Real-time process monitoring
* Streamlit dashboard
* Deep Learning models (LSTM)
* Isolation Forest anomaly detection
* 5-Gram and 7-Gram analysis
* Explainable AI visualization
* Threat score generation

---

# ▶️ How To Run

## Install Dependencies

```bash
pip install pandas numpy scikit-learn xgboost
```

---

## Run Training Script

```bash
python train.py
```

---

# 📚 Useful Links

## ADFA-LD Dataset

[https://research.unsw.edu.au/projects/adfa-ids-dataset](https://www.kaggle.com/datasets/yianqaq/adfa-ld?utm_source=chatgpt.com)s

---

## Scikit-Learn Documentation

https://scikit-learn.org/stable/

---

## Random Forest Documentation

https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html

---

## XGBoost Documentation

https://xgboost.readthedocs.io/

---

## N-Gram Explanation

https://en.wikipedia.org/wiki/N-gram

---

# 🎓 Learning Outcomes

This project helped in understanding:

* Cybersecurity anomaly detection
* System call analysis
* N-Gram feature extraction
* Feature engineering
* Binary classification
* Precision vs Recall tradeoff
* Machine learning pipelines

---

# 📌 Conclusion

KILLCRITIC demonstrates how system call behavior can be analyzed using Machine Learning techniques for anomaly detection.

The project successfully converts raw syscall traces into numerical feature vectors using N-Gram analysis and applies machine learning algorithms to identify malicious activity.

The results show that syscall pattern analysis is an effective approach for host intrusion detection and cybersecurity anomaly detection systems.

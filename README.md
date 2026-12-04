# 🛡️ Network Intrusion Detection System

### Machine Learning-Based Network Traffic Classification

A Machine Learning-based Network Intrusion Detection System that analyzes network traffic and classifies it into two categories: **Normal Traffic** and **Malicious Traffic**.

The project uses the UNSW-NB15 dataset and a Random Forest classification model to identify potentially malicious network traffic.

## 📌 Project Overview

Network security is an important part of modern computing. Cyberattacks and malicious network activities can affect the security of computer systems.

This project provides a web-based application that analyzes network traffic records and predicts whether the traffic is normal or potentially malicious.

## ✨ Features

- Interactive Streamlit dashboard.
- Single network traffic prediction.
- Bulk prediction using CSV file upload.
- Normal and malicious traffic classification.
- Model performance evaluation.
- Confusion matrix visualization.
- Feature importance analysis.
- Downloadable prediction results.

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Random Forest
- Joblib
- Matplotlib
- Seaborn

## 📊 Dataset

**Dataset Name:** UNSW-NB15

The UNSW-NB15 dataset is used for network intrusion detection and classification.

The model uses 42 input features:
- 39 numerical features.
- 3 categorical features.

## 🤖 Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve classification performance.

The model classifies network traffic into:

- Normal (0)
- Malicious (1)

## 📈 Model Performance

The application displays the following evaluation results on the official UNSW-NB15 test set:

| Metric | Score |
|---|---:|
| Accuracy | 87.10% |
| Precision | 81.78% |
| Recall | 98.52% |
| F1-Score | 89.37% |

## 📂 Project Structure

```text
network-intrusion-detection/
│
├── app.py
├── requirements.txt
├── model_config.json
├── runtime.txt
├── sample_records.csv
├── model_artifacts/
│   ├── network_intrusion_model.joblib
│   └── model_config.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/aeshasharma/network-intrusion-detection.git
```

### Step 2: Open Project Folder

```bash
cd network-intrusion-detection
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

### Step 5: Open in Browser

Streamlit will provide a local URL, usually:

```text
http://localhost:8501
```

## 🚀 Application Modules

1. **Dashboard:** Displays project overview and model information.
2. **Single Prediction:** Analyzes one network traffic record.
3. **Bulk Prediction:** Uploads a CSV file and predicts multiple records.
4. **Model Performance:** Displays accuracy, precision, recall, F1-score and confusion matrix.
5. **Feature Importance:** Shows important features used by the model.

## ⚠️ Limitations

- The system analyzes structured network traffic records.
- It does not capture live network packets.
- It does not automatically block malicious connections.
- Predictions depend on the trained model and input data quality.

## 🎯 Future Scope

- Real-time network traffic monitoring.
- Integration with live packet capture tools.
- Detection of more attack categories.
- Improved model performance.
- Automated security alerts.

## 👩‍💻 Author

**Aesha Sharma**

MCA Student

GitHub: https://github.com/aeshasharma

## 📜 License

This project is developed for academic and educational purposes.

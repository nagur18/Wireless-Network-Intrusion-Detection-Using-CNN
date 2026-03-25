# 🔐 Wireless Network Intrusion Detection System using ADASYN & Improved CNN

## 📌 Overview
This project presents a novel Intrusion Detection System (IDS) for wireless networks using **Adaptive Synthetic Sampling (ADASYN)** and an **Improved Convolutional Neural Network (SPC-CNN)**.

The system is designed to overcome two major challenges in network security:
- Data imbalance in intrusion datasets
- Feature redundancy in deep learning models

It achieves improved detection accuracy, better recognition of rare attacks, and reduced false alarm rates.

---

## 🎯 Problem Statement
Traditional intrusion detection systems suffer from:
- High false alarm rates (FAR)
- Low accuracy (ACC)
- Poor detection of rare attacks (U2R, R2L)
- Dependency on manual feature engineering

---

## 💡 Proposed Solution
We developed an **AS-CNN model** that combines:

### 1. ADASYN (Adaptive Synthetic Sampling)
- Balances dataset by generating synthetic samples
- Improves detection of rare attacks (U2R, R2L)

### 2. Improved CNN (SPC-CNN)
- Uses split convolution to reduce redundancy
- Extracts multiscale features efficiently
- Improves classification performance

---

## 🧠 Key Features
- ✔️ Handles imbalanced datasets effectively  
- ✔️ Detects multiple attack types (DoS, Probe, R2L, U2R)  
- ✔️ Reduces false alarms significantly  
- ✔️ Improves generalization for unknown attacks  
- ✔️ Supports real-time prediction (via Flask/Django integration)

---

## 🛠️ Tech Stack
- Python 3.7.0
- TensorFlow / Keras
- NumPy, Pandas
- Scikit-learn
- OpenCV
- Django / Flask
- Matplotlib / Seaborn

---

## 📊 Results (From Implementation)
- **Accuracy:** 84.08% (+4.6% over CNN) :contentReference[oaicite:0]{index=0}  
- **Detection Rate:** 80% (+11.34%) :contentReference[oaicite:1]{index=1}  
- **False Alarm Rate:** Reduced by 15.58% :contentReference[oaicite:2]{index=2}  
- **Better performance on rare attacks (U2R, R2L)**

---

## 📂 Project Modules
1. Dataset Upload (NSL-KDD)
2. Data Preprocessing & Encoding
3. ADASYN Data Augmentation
4. Train-Test Split
5. SPC-CNN Model Training
6. Performance Comparison (NB, SVM)
7. Real-time Attack Prediction

---

## ⚙️ Requirements

### 🔹 Python Version
- Python 3.7.0


### 🔹 Install Dependencies
Run the following commands:

```bash
pip install numpy==1.18.1
pip install matplotlib==3.1.3
pip install pandas==0.25.3
pip install opencv-python==4.2.0.32
pip install keras==2.3.1
pip install tensorflow==1.14.0
pip install h5py==2.10.0
pip install pillow==7.0.0
pip install sklearn-genetic==0.2
pip install SwarmPackagePy
pip install scikit-learn
pip install scikit-learn==0.22.2.post1
pip install sklearn-extensions==0.0.2
pip install pyswarms==1.1.0
pip install django==2.1.7
pip install pymysql==0.9.3
pip install protobuf==3.20.0
pip install seaborn
pip install imblearn
```

## ▶️ How to Run
```
git clone https://github.com/nagur18/Wireless-Network-Intrusion-Detection-Using-CNN.git
cd repo-name
python main.py
```
OR

- Run run.bat (for GUI execution)
- Upload dataset
- Click buttons step-by-step:
- Preprocess → ADASYN → Train → Predict

## 🧪 Dataset
- NSL-KDD Dataset
- Includes:
- DoS
- Probe
- R2L
- U2R
- Normal traffic
- 
## 🏗️ System Architecture

The system follows a pipeline:

1. Data preprocessing
2. ADASYN balancing
3. 2D transformation
4. SPC-CNN model training
5. Prediction & evaluation

## 📈 Comparison

| Model       | Accuracy    |
| ----------- | ----------- |
| Naive Bayes | 80%         |
| SVM         | 68%         |
| **SPC-CNN** | **Highest** |

## 🚀 Future Scope
- Real-time deployment with Wireshark/Snort
- Integration with cloud/edge systems
- Use of LSTM/Transformer for better detection
- Explainable AI (XAI) integration
## 👨‍💻 Team Members
- U. Nagur Vali(Team Leader)
- G. Deepak
- K. Sai Manoj Kumar
- M. Rakesh
## 🎓 Academic Details
- Developed as a Final Year B.Tech (CSE) Project with active contribution in design, development, and implementation of the system. 
- Rise Krishna Sai Gandhi Group of Institutions

## 📜 License

- This project is for academic and research purposes.

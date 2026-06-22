# 🛡️ DDoS SYN Flood Detection using LightGBM (DART Mode) & Optuna

*Read this in other language: [Bahasa Indonesia](#bahasa-indonesia)*

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![LightGBM](https://img.shields.io/badge/LightGBM-DART-brightgreen)
![Optuna](https://img.shields.io/badge/Optuna-Bayesian%20Optimization-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Cybersecurity-red)

This repository contains a **High-Performance Machine Learning Architecture** implementation for detecting **DDoS SYN Flood** network attacks. The project utilizes the public [CICDDoS2019](https://www.kaggle.com/datasets/dhoogla/cicddos2019) dataset and focuses primarily on **preventing Data Leakage** and **minimizing Overfitting**, which are common pitfalls in conventional cybersecurity AI models.

*(Note: The source code and comments inside the Jupyter Notebook are written in Indonesian).*

## 🚀 Key Features

1. **LightGBM with DART Mode**  
   Utilizes *Dropouts meet Multiple Additive Regression Trees* (DART) as an advanced regularization technique. DART randomly drops trees during the training process to prevent the model from over-relying on specific patterns (overfitting).
   
2. **Smart Pruning & Hyperparameter Optimization**  
   Performs a benchmark between **GridSearchCV** (traditional brute-force approach) and **Optuna** (Bayesian Optimization). Optuna intelligently finds the optimal parameter combinations, significantly reducing computational time while maintaining top-tier accuracy.

3. **Zero Data Leakage**  
   Explicit removal of identification features such as `Flow ID`, `Source IP`, `Destination IP`, and `Timestamp` prior to model training. This ensures the model learns to detect true traffic anomalies rather than memorizing IPs or attack timestamps.

4. **Rigorous Validation**  
   Implements **Stratified 5-Fold Cross Validation** for model evaluation. This guarantees that the ratio of normal (*Benign*) and attack (*SYN*) classes is equally distributed across every testing iteration.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Machine Learning Library:** LightGBM, Scikit-Learn
- **Hyperparameter Tuning:** Optuna
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Dataset:** CICDDoS2019 (Kaggle)

## 📊 Benchmark Results (GridSearchCV vs Optuna)

Based on the benchmark conducted on a data sample:
- **GridSearchCV:** Required much longer computational time as it literally evaluates every combination in the search space (brute-force).
- **Optuna:** Intelligently steers the search towards the best parameters based on previous history (Bayesian Optimization), saving an impressive amount of time with an equally strong **F1-Macro Score** (Accuracy > 99%).

## 💻 How to Use

### 1. Prerequisites
Ensure you have installed the required libraries via `pip`:
```bash
pip install pandas numpy lightgbm optuna scikit-learn matplotlib seaborn fastparquet
```
*(Note: You will also need a Kaggle account and the `kaggle.json` API Key to download the dataset automatically).*

### 2. Running the Project
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/repo-name.git
   cd repo-name
   ```
2. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook DDoS_SYN_Detection_LightGBM.ipynb
   ```

---

<a id="bahasa-indonesia"></a>
# 🇮🇩 Bahasa Indonesia

Repositori ini berisi implementasi **Arsitektur Machine Learning Berkinerja Tinggi** untuk mendeteksi serangan jaringan jenis **DDoS SYN Flood**. Proyek ini menggunakan dataset publik [CICDDoS2019](https://www.kaggle.com/datasets/dhoogla/cicddos2019) dan dibangun dengan fokus utama pada **pencegahan Data Leakage (Kebocoran Data)** dan **minimalisasi Overfitting**.

## 🚀 Fitur Utama

1. **LightGBM dengan Mode DART**  
   Menggunakan *Dropouts meet Multiple Additive Regression Trees* (DART) sebagai teknik regularisasi tingkat lanjut. DART secara acak menjatuhkan (drop) beberapa tree selama pelatihan untuk mencegah model terlalu bergantung pada pola tertentu (overfitting).
   
2. **Smart Pruning & Optimasi Hyperparameter**  
   Melakukan benchmarking antara **GridSearchCV** (pendekatan *brute-force* tradisional) dengan **Optuna** (Bayesian Optimization). Hasilnya, Optuna mampu menemukan kombinasi parameter optimal secara cerdas dan lebih efisien, memangkas waktu komputasi secara signifikan.

3. **Zero Data Leakage (Bebas Kebocoran Data)**  
   Penghapusan fitur-fitur identifikasi seperti `Flow ID`, `Source IP`, `Destination IP`, dan `Timestamp` sebelum proses pelatihan. Hal ini memastikan model benar-benar belajar mendeteksi pola anomali trafik, bukan menghafal IP atau waktu serangan.

4. **Validasi Super Ketat**  
   Mengimplementasikan **Stratified 5-Fold Cross Validation** untuk mengevaluasi model. Metode ini memastikan rasio kelas normal (*Benign*) dan serangan (*SYN*) terdistribusi secara seimbang di setiap iterasi pengujian.

## 🛠️ Tech Stack

- **Bahasa Pemrograman:** Python
- **Machine Learning Library:** LightGBM, Scikit-Learn
- **Hyperparameter Tuning:** Optuna
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Dataset:** CICDDoS2019 (Kaggle)

## 📊 Hasil Komparasi (GridSearchCV vs Optuna)

Berdasarkan *benchmarking* yang dilakukan pada sampel data:
- **GridSearchCV:** Membutuhkan waktu komputasi yang lebih lama karena mengevaluasi setiap kombinasi ruang pencarian secara harfiah (*brute-force*).
- **Optuna:** Secara cerdas mengarahkan pencarian ke parameter terbaik berdasarkan riwayat sebelumnya (*Bayesian Optimization*), menghemat waktu komputasi secara memukau dengan skor **F1-Macro** yang sama kuatnya (akurat > 99%).

## 💻 Cara Penggunaan

### 1. Prasyarat
Pastikan Anda telah menginstal pustaka yang dibutuhkan. Anda bisa menginstalnya menggunakan `pip`:
```bash
pip install pandas numpy lightgbm optuna scikit-learn matplotlib seaborn fastparquet
```
*(Catatan: pastikan juga Anda memiliki akun Kaggle dan API Key `kaggle.json` untuk mengunduh dataset secara otomatis).*

### 2. Menjalankan Proyek
1. Clone repositori ini:
   ```bash
   git clone https://github.com/username-anda/nama-repo.git
   cd nama-repo
   ```
2. Buka dan jalankan Jupyter Notebook:
   ```bash
   jupyter notebook DDoS_SYN_Detection_LightGBM.ipynb
   ```

## 🤝 Berkontribusi (Contributing)
Pull requests selalu terbuka! Untuk perubahan arsitektur atau penambahan algoritma komparasi baru, harap buka *issue* terlebih dahulu untuk mendiskusikan apa yang ingin Anda ubah.

## 📝 Lisensi
[MIT](https://choosealicense.com/licenses/mit/) - Silakan gunakan dan modifikasi untuk keperluan akademik maupun portofolio profesional.

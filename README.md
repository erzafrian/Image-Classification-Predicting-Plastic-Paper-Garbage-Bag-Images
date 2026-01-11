# 📸 Proyek Klasifikasi Gambar — *Predicting Plastic, Paper, Garbage Bag Images*

## 🧠 Deskripsi Singkat

Proyek ini membangun sebuah **model klasifikasi gambar berbasis deep learning** untuk mengidentifikasi tiga jenis objek utama:

* **Plastic Bag**
* **Paper Bag**
* **Garbage Bag**

Model ini menggunakan pendekatan **transfer learning** dengan arsitektur **MobileNetV1**, sehingga memiliki performa tinggi dan efisiensi komputasi yang baik untuk tugas klasifikasi visual dengan dataset sintetik. [Kaggle][1]

## 🎯 Tujuan Proyek

Proyek dikembangkan untuk:

1. **Mengenali jenis kantong berdasarkan gambar** secara otomatis.
2. **Mendukung aplikasi pemilahan sampah visual** di sistem smart waste management.
3. **Menjadi pondasi penelitian dan edukasi** dalam computer vision dan lingkungan.
4. **Dipakai di perangkat terkendali atau IoT** dengan sumber daya komputasi rendah.

## 🛠️ Teknologi & Metodologi

### 📌 Arsitektur & Algoritma

* **Model utama:** MobileNetV1 (Transfer Learning)
* **Framework:** TensorFlow / Keras
* **Bahasa:** Python
* **Metode:** Deep Learning → Transfer Learning dengan MobileNetV1
* **Input:** Gambar RGB ukuran yang sesuai
* **Output:** Prediksi kelas dari tiga kategori kantong

Model dipilih karena sifatnya yang **ringan, cepat, dan efisien**, cocok untuk deployment pada perangkat terbatas (mis. edge device / mobile). 

### 📊 Performa Model

* **Akurasi Training:** 99%
* **Akurasi Testing:** 96%
* **Dataset:** *Plastic, Paper & Garbage Bag Synthetic Images Dataset* (📦 ~15.000 gambar) dari Kaggle
  → Gambar dengan variasi latar belakang, sudut, warna, dll.
  → Link dataset:
  [https://www.kaggle.com/datasets/vencerlanz09/plastic-paper-garbage-bag-synthetic-images](https://www.kaggle.com/datasets/vencerlanz09/plastic-paper-garbage-bag-synthetic-images)

## 📁 Struktur Folder (Ringkasan)

```
Image-Classification-Predicting-Plastic-Paper-Garbage-Bag-Images/
│── saved_model/        # Model TensorFlow hasil training
│── tfjs_model/         # Model versi TensorFlow.js (untuk web)
│── tflite/             # Model versi TensorFlow Lite (untuk mobile/edge)
│── Erza_Afrian_Fadillah___Submission_Akhir.ipynb  # Notebook training
├── README.md
└── requirements.txt
```

## 🧩 Instalasi & Setup

1. **Clone repository**

   ```bash
   git clone https://github.com/erzafrian/Image-Classification-Predicting-Plastic-Paper-Garbage-Bag-Images.git
   cd Image-Classification-Predicting-Plastic-Paper-Garbage-Bag-Images
   ```
2. **Buat environment & install dependencies**

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Jalankan notebook training**

   * Buka `Erza_Afrian_Fadillah___Submission_Akhir.ipynb`
   * Jalankan sel train & evaluasi model

## 🚀 Cara Penggunaan Model

### 🧪 1. Evaluasi model hasil training

Gunakan model dalam bentuk `saved_model/` untuk prediksi langsung pada gambar baru.

### 🔄 2. Integrasi deploy

* **Web (tfjs_model):** Dapat di-deploy di frontend menggunakan TensorFlow.js
* **Mobile (tflite):** Bisa digunakan di aplikasi Android/iOS dengan TensorFlow Lite

## 📚 Referensi Dataset

Dataset sintetik yang dipakai menyediakan ragam gambar kantong plastik, kertas, dan sampah yang mendukung pelatihan model klasifikasi dengan performa tinggi. [Kaggle][1]

[1]: https://www.kaggle.com/datasets/vencerlanz09/plastic-paper-garbage-bag-synthetic-images 

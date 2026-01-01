# 🌄 Intel Image Classification: Nature & Scenery Analysis

![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

Repository ini berisi **Submission Akhir** untuk proyek Deep Learning (Klasifikasi Gambar). Proyek ini membangun model **Convolutional Neural Network (CNN)** untuk mengenali dan mengklasifikasikan 6 kategori pemandangan alam dan bangunan.

Selain pelatihan model, proyek ini juga mencakup konversi model ke format **TensorFlow Lite (TFLite)** dan **TensorFlow.js (TFJS)** untuk kebutuhan deployment.

---

## 📸 Tentang Dataset

Dataset yang digunakan adalah **Intel Image Classification**, yang terdiri dari ribuan gambar yang terbagi menjadi 6 kelas utama:

| Label | Kategori | Deskripsi |
| :--- | :--- | :--- |
| 🏢 | **Buildings** | Gedung dan arsitektur kota. |
| 🌲 | **Forest** | Hutan dan pepohonan lebat. |
| ❄️ | **Glacier** | Gletser dan pegunungan es. |
| ⛰️ | **Mountain** | Pegunungan berbatu. |
| 🌊 | **Sea** | Laut dan pantai. |
| 🛣️ | **Street** | Jalanan perkotaan. |

*Data dibagi dengan proporsi **Train:Validation:Test** (misal: 80:10:10 atau 80:20) untuk memastikan evaluasi model yang objektif.*

---

## 🛠️ Tahapan Pengerjaan

### 1. Data Preprocessing & Augmentation
Untuk mencegah *overfitting* dan meningkatkan generalisasi model, dilakukan teknik augmentasi gambar menggunakan `ImageDataGenerator`:
* `rescale`: Normalisasi nilai pixel (1./255).
* `rotation_range`, `shear_range`, `zoom_range`: Variasi geometri gambar.
* `horizontal_flip`: Pembalikan gambar horizontal.

### 2. Arsitektur Model (CNN)
Membangun model Sequential dengan lapisan:
* **Conv2D & MaxPooling2D:** Untuk ekstraksi fitur visual (tepi, tekstur, bentuk).
* **Flatten:** Mengubah matriks fitur menjadi vektor.
* **Dense (Fully Connected):** Lapisan neural network untuk klasifikasi.
* **Dropout:** Mematikan sebagian neuron secara acak untuk mencegah overfitting.

### 3. Callbacks
Menggunakan callbacks untuk efisiensi pelatihan:
* **EarlyStopping:** Menghentikan training jika akurasi validasi tidak bertambah (mencegah buang waktu).
* **ModelCheckpoint:** Menyimpan model terbaik selama proses training.

### 4. Deployment Ready 🚀
Model yang telah dilatih dikonversi ke format yang siap produksi:
* **SavedModel:** Format standar TensorFlow.
* **TF Lite (`.tflite`):** Untuk implementasi di perangkat mobile (Android/iOS) atau IoT.
* **TFJS (`model.json`):** Untuk implementasi langsung di browser web.

---

## 📊 Hasil Evaluasi

Model dievaluasi menggunakan metrik **Akurasi** dan **Loss**. Grafik pelatihan (Training vs Validation) menunjukkan bahwa model mampu mempelajari fitur dengan baik dan meminimalisir *loss* seiring bertambahnya *epoch*.

*(Anda bisa menambahkan screenshot grafik akurasi dari notebook di sini)*

---

## 🚀 Cara Menjalankan

1.  **Clone Repository**
    ```bash
    git clone [https://github.com/Rombon07/Repo-Name.git](https://github.com/Rombon07/Repo-Name.git)
    ```
2.  **Buka di Google Colab**
    Disarankan menggunakan Google Colab untuk akses GPU gratis agar proses training lebih cepat.
3.  **Install Dependencies**
    ```python
    pip install tensorflow numpy matplotlib split-folders
    ```
4.  **Run All Cells**
    Jalankan semua sel di notebook `Submission_Clasification_FDL_Yustianas_Rombon.ipynb`.

---

## 📂 Struktur File Output

Setelah notebook dijalankan, akan dihasilkan folder/file berikut:
* `saved_model/` : Folder model TensorFlow standar.
* `tflite/model.tflite` : File model versi ringan.
* `tfjs_model/` : Folder berisi `model.json` dan shard binary untuk web.

---

**Author:** Yustianas Rombon  
**Topic:** Computer Vision, Deep Learning, CNN

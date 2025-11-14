# Perbandingan Model Vision Transformer (ViT, Swin, DeiT)

Ini adalah repositori untuk submisi **Tugas Eksplorasi Mata Kuliah Deep Learning (Semester Ganjil 2025/2026)**.

Tujuan proyek ini adalah untuk mengimplementasikan dan membandingkan tiga arsitektur Vision Transformer yang berbeda pada dataset klasifikasi gambar "Indonesian Food". Perbandingan difokuskan pada tiga metrik utama: Jumlah Parameter, Metrik Performa, dan Waktu Inferensi[cite: 8].

## Model yang Dibandingkan
Eksperimen ini membandingkan tiga model *pre-trained* dari library `timm`:
1.  **Vision Transformer (ViT):** `vit_base_patch16_224`
2.  **Swin Transformer (Swin):** `swin_base_patch4_window7_224`
3.  **DeiT (Data-efficient Img Transformer):** `deit_base_patch16_224`

## Dataset
Dataset yang digunakan adalah dataset kustom "Indonesian Food" yang terdiri dari **1.108 gambar** yang terbagi dalam **5 kelas**:
* `bakso`
* `gado_gado`
* `nasi_goreng`
* `rendang`
* `soto_ayam`

Data dibagi menjadi 886 gambar latih dan 222 gambar validasi.

## Cara Menjalankan (Reproducibility)

Proyek ini dirancang untuk dijalankan di lingkungan **Google Colab** dengan akselerator **T4 GPU**.

### 1. Persiapan Lingkungan
* **Google Colab (Rekomendasi):**
    1.  Buka file `main.ipynb` di Google Colab.
    2.  Pastikan *runtime* diatur ke **T4 GPU** (`Runtime` -> `Change runtime type`).
    3.  Notebook akan otomatis menginstal dependensi yang diperlukan (`timm`, `torchinfo`) saat sel pertama dijalankan.

* **Lokal (Alternatif):**
    Jika menjalankan secara lokal, buat *environment* Python dan instal dependensi dari file `requirements.txt`:
    ```bash
    pip install -r requirements.txt
    ```

### 2. Persiapan Data (Langkah Krusial)
Kode ini bergantung pada struktur file spesifik di Google Drive untuk memuat data.

1.  Di Google Drive, buat folder `proyek-klasifikasi-makanan` di dalam `MyDrive`.
2.  Upload file `train.zip` dan `train.csv` ke dalam folder tersebut.
3.  Struktur file akhir di Google Drive **harus** seperti ini:
    ```
    /MyDrive/
        └── proyek-klasifikasi-makanan/
            ├── train.zip
            └── train.csv
    ```
4.  Jika menggunakan path yang berbeda, **wajib** mengubah variabel `project_path` di **Cell 3** pada notebook `main.ipynb`.

### 3. Menjalankan Eksperimen
Cukup jalankan semua sel di notebook `main.ipynb` secara berurutan dari atas ke bawah (**Runtime -> Run all**).

Notebook akan secara otomatis melakukan alur kerja berikut:
1.  Meng-unzip data dari Drive ke *runtime* Colab.
2.  Memuat dan melakukan preprocessing data.
3.  **Model 1:** Melatih, mengevaluasi, dan menyimpan `model_1_vit.pth`.
4.  **Model 2:** Melatih, mengevaluasi, dan menyimpan `model_2_swin.pth`.
5.  **Model 3:** Melatih, mengevaluasi, dan menyimpan `model_3_deit.pth`.
6.  **Analisis:** Menghasilkan semua tabel perbandingan dan visualisasi (kurva pembelajaran, laporan klasifikasi, dan waktu inferensi) di bagian akhir notebook.

## Hasil Eksperimen (Ringkasan)
Berikut adalah ringkasan performa terbaik dari 3 model setelah 5 epoch *fine-tuning*:

| Model | Val Acc (Best) | Waktu Inferensi (avg) | Throughput (img/s) |
| :--- | :--- | :--- | :--- |
| **ViT** | 99.1% | 13.60 ms | 73.55 |
| **Swin** | **100.0%** | 30.60 ms | 32.68 |
| **DeiT** | 98.2% | **12.81 ms** | **78.07** |

**Kesimpulan:**
* **Akurasi Terbaik:** Swin Transformer.
* **Inferensi Tercepat:** DeiT.

## Struktur Repositori
```
.
├── Figure/
│   └── learning_curves.png   (Hasil plot kurva pembelajaran)
├── main.ipynb                (Notebook utama berisi semua kode)
├── requirements.txt          (Daftar dependensi Python)
├── Laporan_Tugas_ViT.pdf     (Laporan PDF akhir)
└── README.md                 (File ini)
```

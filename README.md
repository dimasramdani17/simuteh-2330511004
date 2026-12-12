# 🍃 SIMUTEH
### Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra

<p align="center">
  <strong>Computer Vision Project | SIMUTEH v0.6</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv" />
  <img src="https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-yellow?logo=scikit-learn" />
  <img src="https://img.shields.io/badge/Dataset-300%20Images-purple" />
</p>

---

## 👨‍🎓 Identitas Pengembang

| Informasi | Keterangan |
|---|---|
| **Nama** | Dimas Ramdani |
| **NIM** | 2330511004 |
| **Kelas** | 7A |
| **Mata Kuliah** | Computer Vision |
| **SEED Dataset** | 1004 |
| **Program** | Teknik Informatika |

**Repository:** [github.com/dimasramdani17/simuteh-2330511004](https://github.com/dimasramdani17/simuteh-2330511004)

---

## 📌 1. Deskripsi Proyek

**SIMUTEH (Sistem Pemeriksaan Mutu Daun Teh)** merupakan sistem berbasis *Computer Vision* dan *Machine Learning* yang dirancang untuk membantu kelompok tani teh rakyat di Kabupaten Sukabumi dalam proses pemeriksaan dan pemilahan mutu daun teh.

Sistem ini berfokus pada deteksi penyakit cacar daun teh (*Blister Blight*), yang ditandai dengan bercak berwarna kuning pucat dengan bagian tepi kecokelatan. SIMUTEH menggunakan citra daun teh yang diambil di atas nampan sebagai masukan (*input*), lalu melakukan pengolahan citra hingga klasifikasi mutu.

### 🎯 Kategori Klasifikasi

| Kategori | Keterangan |
|---|---|
| 🟢 **Sehat** | Daun tanpa bercak yang terdeteksi. |
| 🟡 **Bercak Ringan** | Daun dengan tingkat serangan bercak ringan (< 2.0%). |
| 🔴 **Bercak Berat** | Daun dengan tingkat serangan bercak berat (≥ 2.0%). |

> **Catatan:** SIMUTEH merupakan alat bantu pemeriksaan mutu daun teh. Keputusan akhir proses penyortiran tetap berada di tangan petugas sortir (*Human-in-the-loop*).

---

## 📂 2. Struktur Repository

Berikut merupakan struktur direktori proyek SIMUTEH yang mencakup seluruh tahapan P1-P12:

```text
simuteh-2330511004/
│
├── data/
│   ├── sintetis/               # Dataset citra sintetis P1-P6 (SEED 1004)
│   └── sintetis_300/           # Dataset yang diperbanyak (P11-P12)
│
├── hasil/                      # Hasil evaluasi (CSV, JSON, Gambar)
│   ├── param_praproses.json
│   ├── param_bercak.json
│   ├── p9_skala_fitur_pilihan.joblib
│   └── p10_keputusan_normalisasi.csv
│
├── notebook/                   # Notebook praktikum
│   ├── B1..B5_*.ipynb          # Akuisisi & Praproses
│   ├── P5_tepi.ipynb           # Deteksi Tepi
│   ├── P6_morfologi.ipynb      # Morfologi & Komponen
│   ├── P7_segmentasi.ipynb     # Segmentasi Lanjutan (Otsu, Watershed)
│   ├── P9_fitur.ipynb          # Ekstraksi Fitur (GLCM, LBP, HOG)
│   ├── P10_geometri.ipynb      # Normalisasi Orientasi & Geometri
│   ├── P11_klasifikasi.ipynb   # Klasifikasi SVM & Data Leakage
│   └── P12_cnn.ipynb           # CNN & Transfer Learning
│
├── src/                        # Modul program utama
│   ├── praproses.py
│   ├── utils_tepi.py
│   ├── bercak.py
│   ├── segmentasi.py
│   ├── fitur.py
│   ├── geometri.py
│   ├── klasifikasi.py
│   └── simulasi.py
│
├── requirements.txt
└── README.md

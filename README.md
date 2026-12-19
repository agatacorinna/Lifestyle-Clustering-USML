# Segmentasi Pola Gaya Hidup Menggunakan Gower-PAM dan K-Prototypes

Final Project USML – Lifestyle Clustering

## 1. Tujuan proyek

Proyek ini bertujuan mengelompokkan individu berdasarkan kemiripan kebiasaan makan, aktivitas fisik, penggunaan perangkat teknologi, dan moda transportasi pada dataset *Obesity Levels*. Dua pendekatan clustering untuk data campuran, yaitu Gower-PAM dan K-Prototypes, dibandingkan berdasarkan kualitas pemisahan cluster, stabilitas, ukuran kelompok, serta kemudahan interpretasi hasil.

**Pertanyaan analisis:** Bagaimana mengelompokkan individu berdasarkan pola perilaku gaya hidup dan pendekatan clustering manakah yang lebih sesuai untuk menghasilkan segmentasi yang informatif?

Hasil segmentasi dapat menjadi informasi awal untuk menyusun edukasi gizi dan gaya hidup sesuai karakteristik kelompok. Proyek ini tidak bertujuan mendeteksi, mendiagnosis, atau memprediksi risiko obesitas.

## 2. Anggota dan kontribusi

| Nama | NRP | Kontribusi |
|---|---|---|
| Naomy Athaya Jovany | 5052241002 | Data understanding, EDA, data cleaning, feature selection, encoding, scaling, dan penyusunan dataset hasil preprocessing. |
| Shafa Agnia Ramadhani | 5052241029 | Implementasi K-Prototypes, tuning jumlah cluster dan gamma, evaluasi stabilitas, uji sensitivitas fitur, serta profiling dan interpretasi cluster K-Prototypes. |
| Agata Corinna Aulia Widyawati | 5052241036 | Implementasi Gower Distance dan PAM, tuning jumlah cluster, evaluasi stabilitas, uji sensitivitas fitur, serta profiling dan interpretasi cluster Gower-PAM. |

Dikerjakan bersama: perbandingan kedua algoritma, pemilihan representasi akhir, interpretasi, dan rekomendasi.

## 3. Sumber data

- **Sumber data yang digunakan:** [Obesity Levels](https://www.kaggle.com/datasets/fatemehmehrparvar/obesity-levels/data) di Kaggle (pengguna *fatemehmehrparvar*), diakses 19 Desember 2026.
- **Sumber asli dataset:** [Estimation of Obesity Levels Based on Eating Habits and Physical Condition](https://archive.ics.uci.edu/dataset/544/estimation), UCI Machine Learning Repository (2019). Dataset pada Kaggle memiliki jumlah record dan atribut yang sama dengan dataset asli ini (2.111 record dan 17 atribut).
- **Pembuat dataset asli:** Fabio Mendoza Palechor dan Alexis De la Hoz Manotas.
- **DOI dataset asli:** [10.24432/C5H31Z](https://doi.org/10.24432/C5H31Z)
- **Artikel dataset:** [Palechor & De la Hoz Manotas (2019), *Data in Brief*, 25, 104344](https://doi.org/10.1016/j.dib.2019.104344).
- **Lisensi dataset asli (UCI):** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **File data mentah:** [ObesityDataSet_raw_and_data_sinthetic.csv](./data/raw/ObesityDataSet_raw_and_data_sinthetic.csv).

Dataset berisi 2.111 record dan 17 kolom (16 fitur dan satu label) dari data terkait individu di Meksiko, Peru, dan Kolombia. Menurut artikel dataset asli (Palechor & De la Hoz Manotas, 2019), sekitar 23% record berasal dari survei langsung, sedangkan 77% dihasilkan secara sintetis dengan SMOTE (*Synthetic Minority Over-sampling Technique*). Setelah 24 baris duplikat penuh dihapus, terdapat 2.087 record yang digunakan dalam eksperimen utama.

## 4. Metodologi

Alur analisis:

```mermaid
flowchart LR
    A[Data Understanding dan EDA] --> B[Feature Selection dan Preprocessing]
    B --> C[Gower-PAM]
    B --> D[K-Prototypes]
    C --> E[Evaluasi dan Profiling]
    D --> E
    E --> F[Perbandingan dan Rekomendasi]
```

- **Preprocessing:** pemeriksaan missing value dan duplikat, penanganan kategori langka CALC, encoding variabel ordinal/biner, dan scaling numerik.
- **Feature selection:** 11 fitur digunakan sebagai baseline; hasil EDA dan uji sensitivitas mendukung pemilihan 9 fitur sebagai representasi akhir.
- **Gower-PAM:** Gower Distance untuk data campuran dan Partitioning Around Medoids (BUILD + SWAP), dengan tuning k = 2 hingga 8.
- **K-Prototypes:** kombinasi jarak numerik kuadrat dan ketidakcocokan kategorikal, dengan tuning k = 2 hingga 8 serta gamma.
- **Evaluasi:** silhouette pada ruang jarak yang sesuai, evaluasi silang pada ruang Gower dan K-Prototypes yang sama, ukuran cluster, dan stabilitas dengan Adjusted Rand Index (ARI) pada lima subsampel 80% yang identik. Kestabilan K-Prototypes terhadap perubahan seed juga diperiksa.
- **Profiling:** karakteristik tiap cluster diinterpretasikan pada skala data sebelum standardisasi; nama cluster dibuat berdasarkan pola yang ditemukan.

### Variabel model akhir

| Peran | Variabel |
|---|---|
| Pembentuk cluster (9 fitur) | FAVC, FCVC, NCP, CAEC, CH2O, CALC, FAF, TUE, MTRANS |
| Profiling tambahan | Age, Gender, family_history_with_overweight, SMOKE, SCC |
| Analisis tambahan (opsional; bukan ground truth clustering) | NObeyesdad |
| Dikeluarkan dari pembentukan cluster | Height, Weight |

SMOKE dan SCC dipindahkan ke profiling karena distribusinya sangat timpang serta penghapusan keduanya tidak mengubah partisi terbaik Gower-PAM. MTRANS dipertahankan karena moda transportasi merupakan bagian dari pertanyaan analisis.

## 5. Struktur folder dan tautan notebook

| Notebook | Isi |
|---|---|
| [Obesity_Data_Understanding_Preprocessing.ipynb](./Obesity_Data_Understanding_Preprocessing.ipynb) | Data Understanding, EDA, cleaning dan preprocessing (baseline 11 fitur). |
| [Gower_PAM_9_Fitur_Final.ipynb](./Gower_PAM_9_Fitur_Final.ipynb) | Gower Distance, PAM, tuning, evaluasi, stabilitas dan profil cluster final. |
| [K_Prototypes_9_Fitur_Final.ipynb](./K_Prototypes_9_Fitur_Final.ipynb) | K-Prototypes, tuning k dan gamma, evaluasi, stabilitas dan profil cluster final. |
| [Perbandingan_Gower_PAM_KPrototypes_9_Fitur.ipynb](./Perbandingan_Gower_PAM_KPrototypes_9_Fitur.ipynb) | Perbandingan kualitas kedua partisi, interpretasi dan rekomendasi algoritma. |

### Struktur proyek

```text
Lifestyle_Clustering_USML/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   │   └── ObesityDataSet_raw_and_data_sinthetic.csv
│   └── processed/
│       ├── obesity_cleaned.csv
│       ├── obesity_clustering.csv
│       ├── obesity_profiling.csv
│       ├── obesity_external_evaluation.csv
│       └── preprocessing_metadata.json
├── Obesity_Data_Understanding_Preprocessing.ipynb
├── Gower_PAM_9_Fitur_Final.ipynb
├── K_Prototypes_9_Fitur_Final.ipynb
├── Perbandingan_Gower_PAM_KPrototypes_9_Fitur.ipynb
└── outputs/
    ├── gower_pam/
    ├── k_prototypes/
    └── comparison/
```

### Data yang tersedia

- [Data mentah](data/raw/ObesityDataSet_raw_and_data_sinthetic.csv)
- [Data bersih](data/processed/obesity_cleaned.csv)
- [Data untuk clustering](data/processed/obesity_clustering.csv)
- [Data profiling](data/processed/obesity_profiling.csv)
- [Data analisis tambahan](data/processed/obesity_external_evaluation.csv)
- [Metadata preprocessing](data/processed/preprocessing_metadata.json)

### Hasil analisis (tanpa perlu menjalankan notebook)

| Hasil | Gower-PAM | K-Prototypes |
|---|---|---|
| Label setiap observasi | [labels.csv](outputs/gower_pam/labels.csv) | [labels.csv](outputs/k_prototypes/labels.csv) |
| Hyperparameter tuning | [tuning.csv](outputs/gower_pam/tuning.csv) | [tuning.csv](outputs/k_prototypes/tuning.csv) |
| Stabilitas model | [stability.csv](outputs/gower_pam/stability.csv) | [stability.csv](outputs/k_prototypes/stability.csv) |
| Nama dan ukuran cluster | [profile_names.csv](outputs/gower_pam/profile_names.csv) | [profile_names.csv](outputs/k_prototypes/profile_names.csv) |
| Profil numerik | [numeric_profile.csv](outputs/gower_pam/numeric_profile.csv) | [numeric_profile.csv](outputs/k_prototypes/numeric_profile.csv) |
| Konfigurasi model | [config.json](outputs/gower_pam/config.json) | [config.json](outputs/k_prototypes/config.json) |
| Seluruh tabel profil dan hasil lain | [Folder Gower-PAM](outputs/gower_pam/) | [Folder K-Prototypes](outputs/k_prototypes/) |

**Perbandingan algoritma:** [Tabel evaluasi](outputs/comparison/model_comparison.csv) · [Crosstab keanggotaan cluster](outputs/comparison/cluster_overlap.csv) · [Grafik perbandingan](outputs/comparison/perbandingan_evaluasi.png)

**Grafik model:** [Tuning Gower-PAM](outputs/gower_pam/tuning.png) · [Profil transportasi Gower-PAM](outputs/gower_pam/profile_transportasi.png) · [Tuning K-Prototypes](outputs/k_prototypes/tuning.png) · [Profil transportasi dan FAVC K-Prototypes](outputs/k_prototypes/profile_transportasi_favc.png)

## 6. Cara menjalankan analisis

### Melihat hasil tanpa menjalankan kode

Buka notebook di GitHub untuk melihat output sel yang telah tersimpan atau langsung buka file CSV dan grafik pada `outputs/`. Notebook perbandingan juga dapat dijalankan langsung dengan membaca hasil kedua model yang sudah tersedia; tidak perlu melatih ulang model.

### Menjalankan ulang secara lokal (Jupyter Notebook)

Buka terminal dari **folder root proyek** (folder yang berisi README), lalu instal dependensi:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Jalankan notebook sesuai urutan pada tabel notebook:

1. **Preprocessing** membaca `data/raw/` dan mengekspor ke `data/processed/`. Langkah ini boleh dilewati jika memakai hasil preprocessing yang disediakan.
2. **Gower-PAM** membaca `data/processed/` dan menyimpan hasil final ke `outputs/gower_pam/`.
3. **K-Prototypes** membaca `data/processed/` dan menyimpan hasil final ke `outputs/k_prototypes/`.
4. **Perbandingan** membaca hasil kedua model dari `outputs/` dan menyimpan perbandingan ke `outputs/comparison/`.

### Menjalankan ulang di Google Colab

1. Unduh atau clone repositori ke Colab, atau salin seluruh folder proyek ke Google Drive dan mount Drive.
2. Pastikan semua folder dan notebook berada dalam satu direktori proyek. Atur working directory ke root proyek menggunakan `%cd` dengan path sesuai lokasi proyek.
3. Instal dependensi dengan `%pip install -r requirements.txt`; buka notebook yang diinginkan.
4. Jalankan sel secara berurutan. File preprocessing dan output telah disediakan, sehingga cukup jalankan notebook yang akan diperbarui. Jika data diubah, jalankan ulang preprocessing dan **kedua model** agar tabel perbandingan tidak memakai hasil lama.

Tuning K-Prototypes dapat memerlukan beberapa menit. Random state 42 digunakan pada tahap pengacakan; hasil dapat sedikit berbeda pada versi dependensi yang berbeda.

## 7. Ringkasan hasil akhir

Kedua metode menggunakan 9 fitur serta 2.087 record yang sama.

| Indikator | Gower-PAM | K-Prototypes |
|---|---:|---:|
| Jumlah cluster | 2 | 3 |
| Gamma | – | 11,0 |
| Silhouette pada ruang Gower 9 (sama) | 0,3168 | 0,3373 |
| Silhouette pada ruang K-Prototypes (sama) | 0,3994 | 0,4271 |
| Rata-rata ARI subsampling (5 percobaan) | 0,9860 | 0,9944 |
| Ukuran cluster | 1.595, 492 | 221, 457, 1.409 |

K-Prototypes direkomendasikan untuk tujuan segmentasi proyek ini karena kualitas pemisahannya sedikit lebih tinggi pada kedua ruang jarak yang sama, stabilitas subsampling yang baik, dan menghasilkan kelompok tambahan yang membedakan kebiasaan konsumsi makanan tinggi kalori. Gower-PAM tetap merupakan alternatif yang stabil dan lebih sederhana. K-Prototypes masih sensitif terhadap inisialisasi (ARI seed terendah 0,4077), sehingga keunggulan tersebut bukan klaim superioritas universal atau bukti statistik kausal.

## 8. Keterbatasan Penelitian

1. **Komposisi Data:** Sekitar 77% data merupakan data sintetis, sedangkan sekitar 23% berasal dari responden melalui platform web.
2. **Cakupan Populasi:** Dataset mencakup individu dari Meksiko, Peru, dan Kolombia sehingga hasilnya tidak dapat langsung digeneralisasi ke seluruh populasi.
3. **Karakteristik Cluster:** Hasil pengelompokan menggambarkan kemiripan pola gaya hidup dalam dataset, bukan hubungan sebab-akibat atau diagnosis kesehatan.
4. **Stabilitas Model:** K-Prototypes menunjukkan sensitivitas terhadap inisialisasi (*random seed*), sehingga hasil pengelompokan perlu diinterpretasikan secara hati-hati.

## 9. Deklarasi penggunaan AI

Kelompok menggunakan ChatGPT sebagai alat bantu dalam memahami dataset dan metode clustering, menyusun serta merevisi kode Python, menelusuri kesalahan, menjalankan dan membandingkan eksperimen, menginterpretasikan profil cluster, dan menyusun dokumentasi proyek, termasuk README ini.

Bantuan AI juga digunakan untuk finalisasi notebook Gower-PAM, K-Prototypes, dan perbandingan model sembilan fitur. Nilai evaluasi dan karakteristik cluster berasal dari hasil komputasi terhadap dataset, bukan angka yang dibuat tanpa pengujian. Anggota kelompok bertanggung jawab atas pemeriksaan ulang kode dan output, pemahaman metode, interpretasi, serta keputusan dan laporan akhir sesuai ketentuan penggunaan AI pada mata kuliah.

## 10. Sumber
- World Health Organization. (2026, October 7). Obesity and overweight. https://www.who.int/news-room/fact-sheets/detail/obesity-and-overweight 

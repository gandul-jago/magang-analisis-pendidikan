# 📊 Analisis Distribusi Minat Program Studi di Indonesia (SNPMB/SNBT)

> Proyek magang — Kelompok 1 Data Analyst

---

## 📌 Deskripsi Proyek

Proyek ini menganalisis **distribusi dan pola minat program studi** di Indonesia berdasarkan data SNPMB (Seleksi Nasional Penerimaan Mahasiswa Baru), mencakup jumlah peminat, daya tampung, dan tingkat keketatan.

Analisis ini bertujuan untuk mendukung **pemerataan pendidikan tinggi** sesuai dengan tujuan **SDG 4 (Quality Education)** dan target Indonesia Maju 2045–2050.

---

## ❓ Rumusan Masalah

1. Beberapa program studi di SNBT memiliki tingkat keketatan sangat tinggi (peluang diterima hanya ~0,50%), menyebabkan penumpukan peminat di jurusan tertentu.
2. Ketimpangan ini berdampak pada ketidakseimbangan tenaga kerja dan kualitas pendidikan yang tidak merata.

**Pertanyaan utama:**
- Bagaimana distribusi dan pola minat program studi di Indonesia dapat diidentifikasi dan dianalisis?
- Bagaimana hasil analisis dapat digunakan untuk memberikan rekomendasi strategis dalam mendukung pemerataan pendidikan?

---

## 🗂️ Dataset

| Atribut | Keterangan |
|---------|------------|
| **Sumber** | [Kaggle — 2026 Study Program SNPMB across Indonesia](https://www.kaggle.com/datasets/dedieko/2026-study-program-snpmb-across-indonesia) |
| **Ukuran** | Ratusan hingga ribuan program studi dari berbagai PTN di Indonesia |
| **Kolom utama** | Nama PTN, Nama Program Studi, Jumlah Peminat, Daya Tampung, Rasio Keketatan |

---

## 📁 Struktur Repository

```
├── Analisis Minat Program Studi di Indonesia (SNPBUTBK).pptx   # power point penjelasan
├── Analisis_Pemerataan_Pendidikan_Tinggi_di_Indonesia.ipynb # ipynb
├── MAGANG.pbix    # Dashboard Power BI
├── README.md                                           
├── snbt_2026_prodi_complete.csv # dataset mentah kaggle
└── snpmb_clean.csv #dataset siap pakai dan ada FE
```

---

## 🔍 Tahapan Analisis

### 1. Data Cleaning
- Penanganan **missing values** pada kolom peminat (160 baris kosong diisi dengan nilai minimal)
- Pengecekan **duplikasi data** — tidak ditemukan duplikasi
- Validasi **format kolom** — semua kolom numerik sudah dalam format yang benar

### 2. Exploratory Data Analysis (EDA)
- Perbandingan jumlah peminat vs daya tampung per program studi
- Bubble chart hubungan peminat dan daya tampung
- KPI Card: total peminat, total daya tampung, rata-rata persaingan, rata-rata pemerataan

### 3. Temuan Utama

| Metrik | Nilai | Interpretasi |
|--------|-------|--------------|
| Total Peminat | 2.086.201 | Minat masyarakat sangat tinggi |
| Total Daya Tampung | 211.946 | Kapasitas masih sangat terbatas |
| Rata-rata Rasio Persaingan | 9,84 | **Sangat kompetitif** (1 kursi diperebutkan ~10 orang) |
| Rata-rata Pemerataan | 0,1 | **Sangat tidak seimbang** (jauh dari ideal 0,8–1,2) |

---

## 💡 Rekomendasi

| Target | Rekomendasi |
|--------|-------------|
| **Calon Mahasiswa** | Memilih prodi secara strategis dengan mempertimbangkan rasio persaingan |
| **Perguruan Tinggi** | Menyesuaikan daya tampung prodi dengan demand tinggi; meningkatkan promosi prodi yang kurang diminati |
| **Pemerintah/Kebijakan** | Mendorong pemerataan minat melalui sosialisasi, pengembangan kapasitas PTN daerah, dan distribusi daya tampung yang lebih seimbang |

---

## 👥 Anggota Tim

| Nama | Universitas | Program Studi |
|------|-------------|---------------|
| Ghaniya Syifa Talitha | Universitas Prima Indonesia | Teknik Informatika |
| Nailah Putri Rahmadani | Universitas Negeri Surabaya | Sastra Inggris |
| Peter Kent | Universitas Prima Indonesia | Sistem Informasi |
| Collin Febrian | Universitas Prima Indonesia | Sistem Informasi |

---

## 🛠️ Tools yang Digunakan

- **Python** (Jupyter Notebook) — analisis data & visualisasi
- **Power BI** — dashboard interaktif
- **Canva** — presentasi hasil analisis

---

## 📎 Referensi

- [Detik.com](https://www.detik.com)
- [Cikadu.id](https://www.cikadu.id)
- [Kaggle Dataset](https://www.kaggle.com/datasets/dedieko/2026-study-program-snpmb-across-indonesia)

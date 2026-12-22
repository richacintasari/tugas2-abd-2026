# Dokumen Arsitektur & Pitch Proposal Produk Data (Phase 1)

**Mata Kuliah:** Analisis Big Data  
**Target Check-in:** Pertemuan 10 (Diumumkan Pertemuan 8, repositori dibagikan Pertemuan 9)  
**Nama Tim:** [Tuliskan Nama Tim]  
**Topik / Judul Produk Data:** Dashboard Tren Pemberitaan Media Online Indonesia  

---

## 1. Problem Statement & Sasaran Pengguna (The Pitch)

### 1.1 Latar Belakang Masalah
*Portal berita daring menerbitkan banyak artikel dalam berbagai topik. Membacanya satu per satu untuk melihat tren tidak praktis. Dashboard interaktif memungkinkan pengguna menyaring berita menurut waktu, portal, dan kata kunci, lalu langsung melihat ringkasannya.*

### 1.2 Target Pengguna (Target Audience)
*Peneliti dan mahasiswa bidang media atau teks, jurnalis, tim hubungan masyarakat, dan masyarakat umum.*

### 1.3 Nilai Tambah & Wawasan Utama
*1. Kapan pemberitaan suatu topik meningkat.
2. Portal mana yang paling banyak memuat topik tersebut dalam dataset.
3. Perbedaan panjang artikel antarportal.*

---

## 2. Sumber Dataset & Skala Data

| Parameter | Keterangan |
|-----------|------------|
| **Nama Dataset** | indonesian_news_dataset |
| **Sumber Resmi** | https://www.kaggle.com/datasets/iqbalmaulana/indonesian-news-dataset |
| **Format Awal** | CSV |
| **Ukuran Data** | 702 MB; 39.498 baris mentah |
| **Dimensi Waktu / Temporal** | 10 Agustus 2018 – 12 April 2023 |
| **Fitur / Kolom Kunci** | source, title, content, summary, url, tanggal, jumlah_kata |

---

## 3. Diagram Arsitektur Data & Aliran Informasi

Gambarkan alur bagaimana data mengalir dari disk mentah hingga ke antarmuka pengguna:

```mermaid
flowchart TD
    A[data.csv 702 MB] --> B[DuckDB: baca, validasi, bersihkan]
    B --> C[Polars: bulan, jumlah kata, rata-rata 7 hari]
    C --> D[(berita.parquet dan agregat_harian.parquet)]
    D --> E[DuckDB: kueri filter dan agregasi]
    E --> F[Cache Streamlit st.cache_data]
    F --> G[Filter, KPI, grafik Plotly, tabel]
    G --> H[HuggingFace Spaces]
```

---

## 4. Rencana Pemrosesan Data & Strategi Caching

### 4.1 Peran DuckDB (SQL Engine)
- Membaca CSV, membuang baris dengan portal tidak valid, judul atau isi kosong, dan URL ganda, serta membaca format tanggal.
- Melayani kueri dashboard langsung dari Parquet: KPI, tren harian, perbandingan portal, pencarian kata kunci, dan berita terbaru.

### 4.2 Peran Polars (Transformasi Data)
- Menambah kolom bulan dan jumlah_kata.
- Membuat agregat harian per portal dengan rata-rata bergerak 7 hari.

### 4.3 Strategi Optimasi Memori & Caching Streamlit
- Hasil kueri disimpan dengan @st.cache_data, sehingga filter yang sama tidak dihitung ulang.
- Dashboard hanya memuat hasil agregasi dan maksimal 100 berita ke antarmuka.
- Kolom embedding dibuang dan data disimpan sebagai Parquet terkompresi ZSTD.

---

## 5. Rencana Tampilan Dashboard (Wireframe & Fitur UI)

1. **KPI:**
   - jumlah artikel, jumlah portal, rata-rata panjang artikel.
2. **Filter Sidebar:**
   - rentang tanggal, portal, kata kunci..
3. **Panel Visualisasi :**
    - Tab Tren: grafik jumlah berita per hari.
    - Tab Portal: jumlah artikel dan rata-rata panjang per portal.
    - Tab Daftar Berita: 100 berita terbaru beserta ringkasan dan tautan.

---

## 6. Pembagian Tugas & Tanggung Jawab Anggota Tim

| Anggota Tim | Tanggung Jawab Utama di Phase 1 - 4 |
|-------------|-------------------------------------|
| Richa Cinta Sari | Desain arsitektur, data pipeline, dan integrasi Dockerfile |
| Wulan Dharma Putri | Penyusunan kueri analitik DuckDB dan optimasi partisi Parquet |
| Selma Kadir Pelu | Desain antarmuka Streamlit, visualisasi Plotly, dan deployment ke HF Spaces |

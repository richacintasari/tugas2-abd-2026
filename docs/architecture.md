# Dokumen Arsitektur & Pitch Proposal Produk Data (Phase 1)

**Mata Kuliah:** Analisis Big Data  
**Target Check-in:** Pertemuan 10 (Diumumkan Pertemuan 8, repositori dibagikan Pertemuan 9)  
**Nama Tim:** [Tuliskan Nama Tim]  
**Topik / Judul Produk Data:** Dashboard Tren Pemberitaan Media Online Indonesia  

---

## 1. Problem Statement & Sasaran Pengguna (The Pitch)

### 1.1 Latar Belakang Masalah
*Volume artikel berita daring di Indonesia sangat tinggi dan tersebar di banyak portal dengan gaya penulisan serta jadwal tayang yang berbeda. Membaca ribuan artikel secara manual tidak memungkinkan untuk memahami pola publikasi, perbedaan kedalaman tulisan antar-media, maupun topik yang paling dominan dalam periode tertentu. Karena itu, diperlukan produk data interaktif berbasis mesin analitik ringan agar arsip berita berukuran ratusan megabyte (`702,8 MB` CSV mentah) dapat difilter, dibandingkan, dan ditelusuri dengan cepat.
*

### 1.2 Target Pengguna (Target Audience)
*- **Mahasiswa & peneliti komunikasi/ilmu data** yang mengamati ritme produksi berita, komposisi topik, dan variasi panjang artikel antar-portal.
- **Analis media & tim humas** yang memantau tren volume harian, kata kunci populer, serta jam tayang puncak media nasional.
- **Pembaca umum** yang ingin menelusuri arsip artikel lintas portal berdasarkan rentang tanggal dan kata kunci dengan cepat.
*

### 1.3 Nilai Tambah & Wawasan Utama
*- Menunjukkan **perbandingan ritme kerja redaksi** (hari kerja vs akhir pekan serta distribusi jam tayang harian).
- Memetakan **posisi editorial tiap portal** melalui perbandingan volume publikasi terhadap kedalaman artikel (median/rata-rata kata).
- Menyediakan **filter lintas-tab** (rentang tanggal, portal, kata kunci judul/isi) termasuk pemisahan pencilan temporal (1 artikel arsip tahun 2018).
- Menampilkan **transparansi kualitas data** dari pipeline mentah hingga Parquet terkompresi ZSTD beserta celah cakupan per portal (misalnya data Jawa Pos berakhir pada 29 Maret 2023).*

---

## 2. Sumber Dataset & Skala Data

| Parameter | Keterangan |
|-----------|------------|
| **Nama Dataset** | indonesian_news_dataset |
| **Sumber Resmi** | https://www.kaggle.com/datasets/iqbalmaulana/indonesian-news-dataset |
| **Format Awal** | CSV |
| **Ukuran Data** | 702 MB; 39.498 baris mentah |
| **Dimensi Waktu / Temporal** | 10 Agustus 2018 – 12 April 2023 |
| **Fitur / Kolom Kunci** | `id`, `source`, `title`, `url`, `content`, `summary`, `tanggal`, `tanggal_dari_created_at`, `panjang_artikel`, `bulan`, `jumlah_kata` |

---

## 3. Diagram Arsitektur Data & Aliran Informasi

Gambarkan alur bagaimana data mengalir dari disk mentah hingga ke antarmuka pengguna:

```mermaid
flowchart TD
    A["CSV Mentah: data/data.csv (702,8 MB / 39.498 baris)"] --> B["Pipeline src/queries.py: DuckDB (Ekstrak, Validasi, Bersihkan)"]
    B --> C["Polars Transformasi (bulan, jumlah_kata, agregat 7 hari)"]
    C --> D["data/berita.parquet ZSTD (28,5 MB / 32.293 baris)"]
    C --> E["data/agregat_harian.parquet & data/laporan_kualitas.json"]
    D --> F["Query Engine DuckDB Berparameter + @st.cache_data"]
    E --> F
    F --> G["UI Streamlit (app.py, src/theme.py, .streamlit/config.toml)"]
    G --> H["Visualisasi Plotly Interaktif & Indeks Arsip"]
    H --> I["Docker Container (port 8501) / HuggingFace Spaces"]
```

---

## 4. Rencana Pemrosesan Data & Strategi Caching

### 4.1 Peran DuckDB (SQL Engine)
- Membaca langsung berkas `data/berita.parquet` menggunakan `read_parquet(?)` dengan klausa `WHERE` berparameter (`_filter()`) sehingga aman dari injeksi string dan hemat memori.
- Pada tahap pipeline (`src/queries.py`):
  - Ekstraksi CSV besar (`max_line_size=20000000`) dan validasi kolom wajib.
  - Normalisasi multi-format tanggal melalui makro SQL `baca_tanggal(t)`.
  - Deduplikasi berdasarkan `coalesce(url, id)` memakai window function `QUALIFY row_number() OVER (PARTITION BY coalesce(url, id)) = 1`.
- Pada tahap kueri dashboard:
  - Agregasi KPI ringkas (`COUNT`, `AVG`, `MEDIAN`, `SUM`), tren harian per portal, puncak publikasi, serta pemetaan waktu (`isodow`, `hour`).
  - Perhitungan kuartil kedalaman artikel per portal (`QUANTILE_CONT` untuk `P5`, `Q1`, median, `Q3`, `P95`).
  - Audit kualitas data (`summary` kosong, fallback tanggal, dan pencilan pra-2023)

### 4.2 Peran Polars (Transformasi Data)
- Pembuatan kolom turunan pada pipeline: `bulan` (`dt.truncate("1mo")`) dan `jumlah_kata` (`str.count_matches(r"\S+")`).
- Pembuatan `data/agregat_harian.parquet` dan kalkulasi rata-rata bergerak 7 hari di dashboard memakai `rolling_mean_by("hari", window_size="7d")`.
- Penghitungan frekuensi kata kunci teratas pada judul berita terfilter dengan penyaringan kata umum Bahasa Indonesia.

### 4.3 Strategi Optimasi Memori & Caching Streamlit
- Seluruh fungsi kueri di `src/queries.py` didekorasi dengan `@st.cache_data` sehingga hasil agregasi langsung disajikan ulang saat pengguna berpindah tab atau mengulang filter yang sama.
- Data mentah `data.csv` dan keseluruhan kolom teks `content` tidak disimpan ke `st.session_state`; dashboard hanya mengambil hasil agregat dan maksimal `250` baris artikel saat pengguna membuka tab **Arsip Berita**.
- Dengan ukuran Parquet `28,5 MB`, aplikasi berjalan ringan di dalam batas memori standar container HuggingFace Spaces (`16 GB` RAM).
---

## 5. Rencana Tampilan Dashboard (Wireframe & Fitur UI)

1. **Masthead & Strip 4 KPI Utama:**
   - **Volume Artikel** (beserta rata-rata harian dan jumlah hari aktif)
   - **Puncak Publikasi** (jumlah tertinggi beserta tanggal kejadiannya)
   - **Portal Teraktif** (beserta jumlah artikel dan persentase pangsa)
   - **Median Panjang** (beserta rata-rata kata dan estimasi waktu baca)
2. **Filter Interaktif (Sidebar):**
   - Rentang tanggal (default difokuskan ke periode aktif `3 Mar – 12 Apr 2023`), toggle *Sertakan arsip pra-2023 (1 artikel)*, pilihan multi-portal, dan pencarian kata kunci judul & isi.
3. **Panel Visualisasi Utama (4 Tab):**
   - **Tab 1 — Ringkasan & Tren:** Catatan otomatis rasio hari kerja vs akhir pekan, grafik batang volume harian + garis rata-rata bergerak 7 hari dengan anotasi puncak, heatmap intensitas publikasi (`Hari × Jam`), dan grafik batang 12 kata kunci teratas pada judul.
   - **Tab 2 — Perbandingan Portal:** Scatter *Volume vs Kedalaman* berlabel langsung (dengan garis median), peringkat & pangsa portal, tren harian bertumpuk yang dapat diubah antara **Volume** dan **Pangsa (%)**, grafik rentang kuartil panjang artikel (`P5–P95`, `Q1–Q3`, median), serta tabel profil statistik.
   - **Tab 3 — Arsip Berita:** Mode *Tampilan Redaksi* (indeks headline dengan tautan sumber, ringkasan, dan estimasi waktu baca) atau *Tabel Data*, pilihan pengurutan (`Terbaru`, `Terlama`, `Terpanjang`, `Terpendek`), batas jumlah artikel (`25–250`), dan tombol **Unduh CSV**.
   - **Tab 4 — Kualitas Data:** Ringkasan baris mentah vs bersih, rasio kompresi CSV ke Parquet ZSTD, grafik penyaringan pipeline, tabel kelengkapan & cakupan per portal, serta daftar pencilan pra-2023.
---

## 6. Pembagian Tugas & Tanggung Jawab Anggota Tim

| Anggota Tim | Tanggung Jawab Utama di Phase 1 - 4 |
|-------------|-------------------------------------|
| Wulan Dharma Putri | Desain arsitektur, data pipeline, dan integrasi Dockerfile |
| Richa Cinta Sari | Penyusunan kueri analitik DuckDB dan optimasi partisi Parquet |
| Selma Kadir Pelu | Desain antarmuka Streamlit, visualisasi Plotly, dan deployment ke HF Spaces |

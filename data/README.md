# Panduan Dataset — Tugas 2 (Data Product)

Folder ini digunakan untuk menempatkan dataset yang dipakai dalam dashboard analitik.

> **PENTING:** Jangan pernah melakukan `git commit` atau `git push` file dataset besar (>100MB) langsung ke repository GitHub! File data besar harus diabaikan melalui `.gitignore`.

---

## Informasi Dataset Kelompok

- **Nama Dataset:** [indonesian_news_dataset]
- **Sumber Data:** [https://www.kaggle.com/datasets/iqbalmaulana/indonesian-news-dataset]
- **Ukuran File Mentah:** [702 MB]
- **Jumlah Baris:** [39.498 mentah]
- **Format File:** [CSV]

---

## Instruksi Pengunduhan & Penyiapan Data

Tuliskan perintah atau script untuk mengunduh dataset secara otomatis:

```bash
pip install -r requirements.txt
pip install kagglehub      # hanya diperlukan jika data/data.csv belum ada (belum tercantum di requirements.txt)
python -m src.queries      # mengunduh (bila belum ada), membersihkan, & menyimpan ke data/berita.parquet
```

---

## Skema Struktur Kolom Data

| Nama Kolom | Tipe Data | Deskripsi Makna Bisnis |
|------------|:---------:|------------------------|
| `id` | Utf8 | ID artikel |
| `source` | Utf8 | Portal berita |
| `title` | Utf8 | Judul artikel |
| `url` | Utf8 | Tautan artikel |
| `content` | Utf8 | Isi artikel |
| `summary` | Utf8 | Ringkasan artikel |
| `tanggal` | Datetime | Waktu artikel |
| `tanggal_dari_created_at` | Boolean | Benar jika kolom tanggal asli tidak terbaca |
| `panjang_artikel` | Int64 | Jumlah karakter isi |
| `bulan` | Date | Bulan artikel |
| `jumlah_kata` | UInt32 | Jumlah kata isi |

## Keluaran Lain
  - agregat_harian.parquet: jumlah artikel dan rata-rata kata per portal per hari, dengan rata-rata bergerak 7 hari.
  - laporan_kualitas.json: jumlah baris sebelum dan sesudah pembersihan serta ukuran file.

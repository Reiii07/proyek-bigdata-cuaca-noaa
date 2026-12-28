# Implementasi Batch ETL Pipeline Menggunakan PySpark dan Benchmarking Format CSV vs Parquet pada Data Cuaca Harian Global NOAA GHCN-Daily

Proyek akhir mata kuliah Big Data, Program Studi Ilmu Komputer, Institut Teknologi Bacharuddin Jusuf Habibie (2026).

## Dataset

[NOAA GHCN-Daily (by_year)](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/), tahun 1992–2024.

- 33 berkas `.csv.gz`, 1.225.710.763 baris, 8 kolom
- 5,63 GB terkompresi, 43,56 GB setelah diekstrak

Data tidak disimpan di repo karena ukurannya besar. Notebook mengunduhnya otomatis.

## Isi Repo

| Notebook | Kegiatan | Data |
|---|---|---|
| `01_ingestion_eda.ipynb` | Ingestion dan eksplorasi data | 1992–2024 |
| `02_cleaning_filter_ghcn.ipynb` | Cleaning dan filtering | 2024 |
| `03_etl_pivot_agregasi.ipynb` | Cleaning dasar, pivot, agregasi | 1992–2024 |
| `04_parquet_benchmark.ipynb` | Benchmark CSV vs Parquet dan uji partisi | 2024 |
| `05_visualisasi_insight.ipynb` | Visualisasi dan insight | Hasil agregasi |

## Cara Menjalankan

Notebook dijalankan di Google Colab dengan PySpark.

1. Jalankan `02` (menyimpan ke `MyDrive/ghcn/clean`). Untuk mengulang hasil di bawah, biarkan `TAHUN = [2024]`.
2. Jalankan `03`. Set `PAKAI_DRIVE = True` agar hasil tersimpan di `MyDrive/ghcn_output`.
3. Jalankan `04` setelah `02` selesai (menyimpan ke `MyDrive/ghcn_output/bench`).
4. Jalankan `05` setelah `03` dan `04` selesai.

`01` dapat dijalankan terpisah. Jika tiap notebook dijalankan dari akun berbeda, bagikan folder Drive terkait dan tambahkan pintasannya ke Drive Saya.

## Hasil Utama

Pivot data 1992–2024 menghasilkan 366.685.029 baris stasiun-hari.

Benchmark pada data bersih 2024 (29.241.440 baris):

| Metrik | CSV | Parquet |
|---|---|---|
| Ukuran (MB) | 1.027,69 | 80,00 |
| Waktu tulis (detik) | 154,42 | 103,13 |

Query pada Parquet 8,1 sampai 80,9 kali lebih cepat.

## Keterbatasan

- Benchmark hanya memakai satu tahun data di satu mesin Colab.
- Aturan cleaning pada `02` dan `03` belum seragam.
- Rata-rata suhu dihitung antar stasiun, bukan rata-rata iklim global.

## Anggota

| Nama | NIM | Tugas |
|---|---|---|
| Rhere Frendra Saputra | 241011072 | Ingestion dan EDA |
| Dzulkifly Rustam | 241011065 | Cleaning dan filtering |
| Syahrul Ramadhan | 241011125 | Pivot dan agregasi |
| Syailendra | 241011071 | Benchmark dan uji partisi |
| Imam Dzakwan Al Awwab | 241011019 | Visualisasi, insight, draf laporan |

# Dashboard Monitoring Harga Pangan Pokok Kota Bandar Lampung

Proyek analisis dan visualisasi data menggunakan **Microsoft Power BI** untuk memantau dan menganalisis perkembangan harga bahan pangan pokok di berbagai pasar tradisional Kota Bandar Lampung.

## 1. Gambaran Umum Proyek

Proyek ini bertujuan untuk mengolah dan memvisualisasikan data harga pangan pokok agar menjadi informasi yang lebih mudah dipahami. Melalui dashboard interaktif, pengguna dapat melihat perbandingan harga komoditas antar pasar, mengidentifikasi harga tertinggi dan terendah, serta mengetahui persebaran lokasi pasar di Kota Bandar Lampung.

Dashboard ini dikembangkan dengan memanfaatkan data yang diperoleh dari SIAGABAPOK (Sistem Informasi Harga Bahan Pokok) Bandar Lampung.

## 2. Konteks Pengerjaan Proyek

Proyek ini merupakan salah satu proyek yang dikerjakan selama mengikuti program **Merdeka Belajar Kampus Merdeka (MBKM) di Dinas Komunikasi, Informatika, dan Statistik (Diskominfotik) Provinsi Lampung**.

Dalam pengerjaannya, proyek ini berfokus pada penerapan keterampilan pengolahan, analisis, dan visualisasi data menggunakan Microsoft Power BI. Proses pengerjaan mencakup pengumpulan data, pembersihan dan transformasi data, pemodelan data, hingga pengembangan dashboard interaktif untuk menyajikan informasi harga pangan pokok di Kota Bandar Lampung.

## 3. Tujuan Proyek

- Memantau perkembangan harga bahan pangan pokok di berbagai pasar Kota Bandar Lampung.
- Membandingkan harga rata-rata komoditas antar pasar.
- Mengidentifikasi komoditas dengan harga tertinggi dan terendah.
- Menampilkan persebaran lokasi pasar berdasarkan koordinat geografis.
- Menyajikan informasi harga pangan melalui visualisasi dashboard yang interaktif dan informatif.

## 4. Sumber Data

Data yang digunakan dalam proyek ini diperoleh dari:

- **Sumber:** SIAGABAPOK Bandar Lampung
- **Website:** https://www.siagabapokbdl.id/
- **Periode Data:** Januari 2025
- **Wilayah Pengamatan:** Kota Bandar Lampung
- **Jumlah Pasar:** 8 pasar

### Komoditas yang Dianalisis

Terdapat delapan komoditas bahan pangan yang digunakan dalam analisis:

1. Bawang Merah
2. Beras
3. Cabai
4. Daging Ayam
5. Gula
6. Minyak Goreng
7. Telur
8. Tomat

## 5. Tools yang Digunakan

| Tools | Kegunaan |
|---|---|
| Microsoft Excel | Pengunduhan dan persiapan data awal |
| Power Query | Ekstraksi, pembersihan, dan transformasi data |
| Microsoft Power BI | Pemodelan data dan pembuatan visualisasi dashboard |

## 6. Tahapan Pengolahan Data

Proses pengolahan data dilakukan melalui beberapa tahapan berikut:

1. **Pengumpulan Data (Data Collection)**  
   Mengunduh dataset harga komoditas pangan dari website SIAGABAPOK Bandar Lampung dalam format Excel.

2. **Ekstraksi Data (Data Extraction)**  
   Memasukkan dataset Excel ke dalam Microsoft Power BI melalui fitur Get Data.

3. **Pembersihan Data (Data Cleaning)**  
   Memeriksa dan menyesuaikan format data, mengidentifikasi data kosong, serta memastikan data siap untuk diproses lebih lanjut.

4. **Transformasi Data (Data Transformation)**  
   Melakukan proses Unpivot Columns menggunakan Power Query untuk mengubah struktur dataset dari format lebar menjadi format tabel yang lebih terstruktur.

5. **Penggabungan Data (Data Integration)**  
   Menggabungkan dataset dari berbagai komoditas menjadi satu tabel fakta untuk memudahkan proses analisis.

6. **Pemodelan Data (Data Modeling)**  
   Membuat relasi antara tabel fakta dan tabel pendukung, seperti tabel pasar dan tabel komoditas.

7. **Visualisasi Data (Data Visualization)**  
   Mengembangkan dashboard interaktif menggunakan Microsoft Power BI untuk menyajikan informasi dan hasil analisis harga pangan.

## 7. Fitur Dashboard

Dashboard monitoring harga pangan memiliki beberapa komponen visualisasi, yaitu:

- **Filter Tanggal:** Memungkinkan pengguna memilih tanggal atau periode pengamatan.
- **Filter Komoditas:** Memudahkan pengguna memilih komoditas pangan yang ingin dianalisis.
- **Filter Nama Pasar:** Memungkinkan pengguna melihat informasi harga berdasarkan pasar tertentu.
- **Grafik Perbandingan Harga:** Menampilkan perbandingan harga komoditas antar pasar.
- **Indikator Harga Tertinggi:** Menampilkan harga tertinggi berdasarkan data dan filter yang dipilih.
- **Indikator Harga Terendah:** Menampilkan harga terendah berdasarkan data dan filter yang dipilih.
- **Peta Persebaran Pasar:** Menampilkan lokasi pasar di Kota Bandar Lampung berdasarkan koordinat geografis (latitude dan longitude).
- **Tabel Detail Harga:** Menyajikan informasi tanggal, komoditas, nama pasar, dan harga.

## 8. Hasil Visualisasi Dashboard

![Dashboard Monitoring Harga Pangan Kota Bandar Lampung](images/dashboard_preview.png.png)

Dashboard ini menyajikan informasi harga pangan dalam bentuk visualisasi yang saling terintegrasi. Pengguna dapat mengeksplorasi data berdasarkan tanggal, komoditas, dan lokasi pasar sehingga proses pemantauan dan perbandingan harga menjadi lebih mudah.

## 9. Insight yang Dihasilkan

Berdasarkan visualisasi yang dikembangkan, dashboard dapat digunakan untuk:

- Mengetahui perbedaan harga komoditas pangan antar pasar.
- Mengidentifikasi komoditas dengan harga tertinggi dan terendah.
- Mengamati variasi harga berbagai komoditas selama periode pengamatan.
- Mengetahui persebaran lokasi pasar di Kota Bandar Lampung.
- Mendukung pemantauan harga pangan melalui penyajian informasi berbasis data.

## 10. Struktur Repository

```text
powerbi-dashboard-harga-pangan-bandar-lampung/
│
├── dataset/
│   └── data_harga_pangan_januari_2025.xlsx
│
├── powerbi/
│   └── dashboard_harga_pangan.pbix
│
├── images/
│   └── dashboard_preview.png
│
├── documentation/
│   ├── data_dictionary.md
│   └── data_processing.md
│
└── README.md
```

## 11. Kompetensi yang Dikembangkan

Melalui proyek ini, beberapa kompetensi yang diterapkan dan dikembangkan meliputi:

- Pengumpulan Data (Data Collection)
- Pembersihan Data (Data Cleaning)
- Transformasi Data (Data Transformation)
- Pengolahan Data menggunakan Power Query
- Pemodelan Data (Data Modeling)
- Analisis Data (Data Analysis)
- Visualisasi Data (Data Visualization)
- Pengembangan Dashboard Interaktif (Dashboard Development)

## 12. Informasi Pembuat

**Ester Belen Wijaya**  
Mahasiswa Sistem Informasi | Aspiring Data Analyst

Proyek ini menjadi salah satu pengalaman dalam menerapkan keterampilan analisis data, khususnya dalam mengolah data mentah menjadi informasi yang lebih bermakna melalui visualisasi dashboard interaktif.

---

**Sumber Data:** [SIAGABAPOK Bandar Lampung](https://www.siagabapokbdl.id/)

**Tools Visualisasi:** Microsoft Power BI

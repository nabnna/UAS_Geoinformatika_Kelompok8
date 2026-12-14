# Dashboard WebGIS Pemetaan Ketersediaan dan Persebaran Bank Sampah di Kota Banjarmasin

Aplikasi **WebGIS interaktif** untuk memetakan ketersediaan, persebaran lokasi, serta perbandingan jumlah unit bank sampah di lima kecamatan **Kota Banjarmasin, Kalimantan Selatan** berdasarkan data aktif tahun 2025.

Proyek ini disusun untuk memenuhi tugas **Ujian Akhir Semester (UAS) Mata Kuliah Geoinformatika**, Program Studi Teknologi Informasi, Fakultas Teknik, Universitas Lambung Mangkurat (2026).

**Live WebGIS (GitHub Pages):** https://nabnna.github.io/WebGIS/

## Anggota Kelompok 8

| Nama | NIM |
| :--- | :--- |
| Nabilah Nur Azizah | 2510817120015 |
| Siti Nafisah | 2510817120009 |

---

## Fitur Utama WebGIS

- **Halaman Pembuka & Navigasi Terpadu:** Memuat identitas sistem, deskripsi cakupan data, tombol pintasan **Lihat Peta**, serta menu **Filter Statistik** per kecamatan.
- **Kartu Ringkasan Statistik (KPI Card):** Menampilkan ringkasan kuantitatif secara dinamis (Total Unit Bank Sampah, Total Nasabah Terdaftar, dan Rata-rata Nasabah per Unit) yang berubah otomatis sesuai kecamatan yang dipilih.
- **Tampilan Peta Ganda Interaktif (*Dual Webmap*):** Menyajikan **Peta Persebaran Lokasi Bank Sampah** dan **Peta Jumlah Bank Sampah per Kecamatan** secara berdampingan di atas peta dasar *ESRI Standard*, lengkap dengan legenda dan mode **Layar Penuh**.
- **Mode Layar Penuh & Panel Informasi:**
  - *Peta Sebaran Titik:* Dilengkapi *Control Layer*, legenda, serta panel samping **Informasi Bank Sampah** (nama, jumlah nasabah, *contact person*, jadwal operasional, alamat, dan foto lokasi).
  - *Peta Jumlah Unit per Kecamatan:* Menggunakan visualisasi tematik (*choropleth*) gradasi warna biru beserta panel **Informasi Wilayah** (nama kecamatan, jumlah unit, dan kategori sebaran).
- **Cari Lokasi Terdekat & Rute Google Maps:** Mendeteksi **5 bank sampah terdekat** dari posisi pengguna (**Lokasi Saya**) maupun titik pilihan pada peta (**Pilih Titik**) beserta estimasi jarak jalur jalan dan tombol **Buka Rute di Google Maps**.
- **Visualisasi Grafik & Tabel Direktori:** Menampilkan grafik batang **Top 5 Bank Sampah** dengan nasabah terbanyak, diagram donat **Proporsi Bank Sampah per Kecamatan (%)**, serta tabel direktori lengkap dengan fitur pencarian, pengurutan, dan pembagian halaman.

---

## Ringkasan Data & Hasil Analisis Spasial

Data utama bersumber dari dataset *Daftar Bank Sampah di Kota Banjarmasin Tahun 2025* (Dinas Lingkungan Hidup Kota Banjarmasin via Portal Satu Data Kota Banjarmasin) yang dilengkapi koordinat geografis melalui Google Maps serta batas administrasi melalui plugin QuickOSM pada QGIS:

| Kecamatan | Jumlah Bank Sampah | Persentase Proporsi (%) |
| :--- | :---: | :---: |
| Banjarmasin Utara | 28 | 25,0 |
| Banjarmasin Timur | 26 | 23,2 |
| Banjarmasin Tengah | 23 | 20,5 |
| Banjarmasin Barat | 18 | 16,1 |
| Banjarmasin Selatan | 17 | 15,2 |
| **Total** | **112** | **100** |

- **Total Nasabah Terdaftar:** 2.606 orang (rata-rata 23 nasabah per unit).
- **Sistem Referensi Koordinat:** WGS 84 (`EPSG:4326`) untuk penyimpanan data vektor dan Web Mercator (`EPSG:3857`) untuk tampilan peta dasar *ESRI Standard*.

---

## Struktur Repositori

- `index.html` — Halaman utama **Dashboard Persebaran Bank Sampah Kota Banjarmasin** yang ditayangkan melalui GitHub Pages.
- `Map Persebaran Bank Sampah/` & `Map Jumlah Bank Sampah/` — Berkas peta interaktif hasil ekspor `qgis2web` (HTML, CSS, JavaScript/GeoJSON berbasis Leaflet) untuk mode layar penuh masing-masing peta.
- `Gambar/` — Dokumentasi foto lokasi dari 112 unit bank sampah yang ditampilkan pada panel informasi.
- `Layer/` — Layer batas administrasi Kota Banjarmasin dan lima wilayah kecamatan hasil ekstraksi QuickOSM.
- `Titik Koordinat Bank Sampah 2025.csv` — Dataset tabular atribut dan koordinat geografis bank sampah.
- `Titik Koordinat.gpkg` — Layer vektor titik lokasi 112 bank sampah (GeoPackage).
- `jumlah_bank_sampah_per_kecamatan.gpkg` — Layer poligon hasil analisis spasial jumlah bank sampah per kecamatan (GeoPackage).
- `WebGIS Bank Sampah.qgz` — File proyek utama pemetaan di QGIS.

---

## Cara Menjalankan Proyek

### 1. Akses Langsung via Web Hosting (GitHub Pages)
Buka aplikasi secara langsung melalui peramban web tanpa perlu instalasi:
- https://nabnna.github.io/WebGIS/

### 2. Menjalankan WebGIS secara Lokal
1. *Clone* repositori ini ke komputer Anda:
   ```bash
   git clone [https://github.com/nabnna/WebGIS.git](https://github.com/nabnna/WebGIS.git)
   cd WebGIS

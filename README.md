# PemSpasial_GEE_V126241001

# Analisis Perubahan Tutupan Lahan dan Kerapatan Vegetasi Kawasan Pesisir Kota Makassar – Kabupaten Maros 2020–2025 Menggunakan GEE

## Informasi Mahasiswa
- **Nama**: Ariel Khan
- **NIM**: V126241001
- **Mata Kuliah**: Praktek Pemrograman Spasial (24V12632903)
- **Pengampu**: Tim Dosen (Agus Aris, Prof. Syamsu Arif, Ibu Dini, Zylsal)
- **Tahun**: 2026

## Deskripsi Proyek
Proyek ini membangun sistem analisis geospasial berbasis cloud menggunakan **Google Earth Engine (GEE)** dan **Google Colab** untuk memantau dinamika kerapatan vegetasi serta perubahan tutupan lahan di kawasan pesisir Kota Makassar hingga Kabupaten Maros, Sulawesi Selatan, pada periode 2020–2025. Alur kerja mencakup penyiapan *environment* GEE & Colab, definisi Area of Interest (AOI), *preprocessing* citra satelit multitemporal, analisis indeks spektral dan *time series*, klasifikasi tutupan lahan, hingga deteksi perubahan (*change detection*).

## Area of Interest (AOI)
- **Lokasi**: Kawasan Pesisir Kota Makassar – Kabupaten Maros, Sulawesi Selatan
- **Koordinat**: `119.35° BT, -5.22° LS — 119.60° BT, -4.95° LS` (`[119.35, -5.22, 119.60, -4.95]`)
- **Luas**: ± 830 km² *(sesuaikan dengan output pasti `aoi.area()` di GEE)*
- **Alasan pemilihan**: Kawasan pesisir Makassar–Maros memiliki dinamika alih fungsi lahan yang tinggi akibat ekspansi kawasan perkotaan, permukiman, infrastruktur pesisir, serta aktivitas pertambakan yang memengaruhi ekosistem vegetasi pantai dan mangrove.

## Platform dan Tools
- **Google Earth Engine (GEE)** — JavaScript API (Code Editor) & Python API
- **Google Colab** — Lingkungan notebook Python berbasis cloud
- **Library Python**: `earthengine-api`, `geemap`, `pandas`, `matplotlib`, `numpy`, `json`
- **Dataset Utama**: Sentinel-2 Surface Reflectance (`COPERNICUS/S2_SR_HARMONIZED`) dan Landsat 8/9 Surface Reflectance (`LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`)

## Struktur Folder
```text
PemSpasial_GEE_V126241001/
├── data_aoi/        ← File AOI (AOI_proyek.geojson, Shapefile)
├── data_raw/        ← Citra GeoTIFF mentah dari GEE
├── data_processed/  ← Citra hasil preprocessing dan indeks spektral
├── notebooks/       ← Jupyter notebooks per pertemuan (Prt01_Setup_GEE_Colab.ipynb, dst.)
├── gee_scripts/     ← Script JavaScript GEE (Prt01_HelloGEE.js, dst.)
├── outputs/         ← Peta hasil analisis, statistik CSV, dan grafik
├── report/          ← Laporan teknis final
└── README.md        ← Dokumentasi utama proyek

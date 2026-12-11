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


### 📊 Tugas A — Ringkasan Filter Cloud Cover
| Periode | Sensor | Cloud < 20% | Cloud < 30% | Filter Optimal Pilihan Anda |
| :--- | :--- | :--- | :--- | :--- |
| T1: 2015–2016 | Landsat 8 | [isi hasil] scene | [isi hasil] scene | [isi threshold], karena menjaga jumlah scene cukup untuk median composite |
| T2: 2023–2024 | Landsat 9 | [isi hasil] scene | [isi hasil] scene | < 20%, karena tutupan awan lebih rendah dan resolusi radiometrik konsisten |

### 📝 Tugas C — Laporan Eksplorasi Data
- **Jumlah scene T1 dan T2:** [isi angka dari output Cell 3]; mencukupi untuk membuat komposit median setelah *cloud masking*.
- **Cloud cover rata-rata T1 dan T2:** [isi rata-rata % dari Cell 3]; menunjukkan variasi tutupan awan musiman yang perlu dibersihkan dengan `QA_PIXEL`.
- **Rata-rata NDVI di AOI:** [isi nilai dari output Cell 3]; mencerminkan campuran badan air/tambak pesisir, area terbangun, serta vegetasi daratan/mangrove.
- **Dataset publik GEE paling relevan:** `FAO/GAUL/2015/level2` (batas administrasi kabupaten) dan `ESA/WorldCover/v200/2021` (referensi tutupan lahan 10 m).

---

## 📔 Jurnal Harian — Pertemuan 2
**Tanggal**: [isi tanggal]  |  **Nama**: Ariel Khan  |  **NIM**: V126241001  
**AOI Proyek**: Kawasan Pesisir Kota Makassar – Kabupaten Maros, Sulawesi Selatan

### 🗺 Status Proyek Hari Ini
| Komponen | Status | Catatan |
| :--- | :--- | :--- |
| AOI terdefinisi | ✅ | Polygon AOI Makassar–Maros dimuat dari GeoJSON/Asset |
| Composite T1 dibuat | ✅ | Landsat 8 (2015–2016), *median* + `QA_PIXEL` mask + `.clip(aoi)` |
| Composite T2 dibuat | ✅ | Landsat 9 (2023–2024), *median* + `QA_PIXEL` mask + `.clip(aoi)` |
| Titik training dibuat | ✅ | 4 kelas × 10 titik = 40 titik (`Prt02_TrainingSamples.js`) |
| Ekspor ke Drive | ✅ | Task `Composite_T2_AOI_Makassar_Maros` dijalankan ke `ProyekGEE_PemSpasial` |

### 📊 Data yang Ditemukan
- **Jumlah scene T1**: [isi] scene (Landsat 8, 2015–2016)
- **Jumlah scene T2**: [isi] scene (Landsat 9, 2023–2024)
- **Cloud cover terbaik T1**: [isi]% (tanggal: [isi])
- **Cloud cover terbaik T2**: [isi]% (tanggal: [isi])
- **Rata-rata NDVI AOI**: [isi] (interpretasi: [isi])

### ✅ Yang berhasil hari ini
Operasi `ee.Geometry` (`.buffer()`, `.centroid()`, `.bounds()`), perhitungan indeks spektral (`NDVI`, `NDWI`, `NDBI`) via `.normalizedDifference()`, pembuatan *composite* T1/T2 dengan `mask_l8sr` & `.median()`, serta pembuatan `ee.FeatureCollection` *training samples* dan ekspor ke Google Drive.

### ❌ Error yang ditemui
| Error | Penyebab | Solusi |
| :--- | :--- | :--- |
| [tulis jika ada] | [penyebabnya] | [solusinya] |

### 💡 Keputusan teknis yang diambil
- **Sensor yang dipilih**: Landsat 8 (T1) dan Landsat 9 (T2) karena konsistensi band `SR_B2–SR_B7` dan arsip multitemporal jangka panjang.
- **Threshold cloud cover**: Menyesuaikan batas persen awan agar jumlah *scene* tetap memadai untuk komposit median tanpa terlalu banyak piksel awan.
- **Periode T1**: 2015–2016 sebagai baseline awal.
- **Periode T2**: 2023–2024 sebagai kondisi terkini.
- **Kelas tutupan lahan**: Pemukiman, Vegetasi, Tambak/Air, dan Lahan Terbuka sesuai karakteristik pesisir Makassar–Maros.

### 🔭 Temuan awal tentang wilayah kajian Anda
Terlihat perbedaan kontras antara perairan/tambak, kawasan terbangun pesisir, dan vegetasi yang dapat dibantu pemisahannya melalui komposit *False Color NIR* serta indeks `NDVI` dan `NDWI`.

### ⭐ Hal paling menarik dari pertemuan ini
Melihat bagaimana lima objek dasar GEE (`Geometry`, `Image`, `ImageCollection`, `Feature`, `FeatureCollection`) terhubung dari pemotongan AOI hingga penyusunan data latih klasifikasi.
```[cite: 2, 3]

# Bahodopi Terrain & Hydrology Analysisi (QGIS)
Proyek ini bertujuan untuk menganalisis kontur topografi, kemiringan lereng, permodelan medan 3D, dan hidrologi wilayah **Kecamatan Bahodopi, Kabupaten Morowali, Sulawesi Tengah** menggunakan software pemetaan **QGIS**.

## Peta Hasil Analisis
### 1. Contour Map
Gambaran garis kontur dengan interval 50 meter untuk menggambarkan perbedaan ketinggian permukaan tanah di daerah tersebut.
![Contour Map](01_Bahodopi_Contour_Map.png)
### 2. Elevation Map
![Elevatio Map](02_Bahodopi_Elevation_Map.png)
Klasifikasi ketinggian wilayah dari area pesisir hingga dataran tinggi yang digolongkan berdasarkan perbedaan warna. Untuk daerah dataran rendah hingga pesisir berwarna biru, sedangkan daerah tinggi berwarna orange gelap.
### 3. Permodelan Medan 3D (3D Terran View)
Gambaran tiga dimensi dari kondisi morfologi permukaan tanah.
![3D View Map](04_Bahodopi_Slope_Map.png)
### 4. Slope Map
Analisis tingkat kecuraman lereng yang emnunjukkan sebagain besar area memiliki kemiringan lereng yang terjal.
![Slope Map](04_Bahodopi_Slope_Map.png)
### 5. River Catchment Map
Deliniasi batas daerah tangkapan air yang menunjukkan terdapat 7 (tujuh) jaringan alingan sungai utama.
[River Catchment Map](05_Bahodopi_River_Catchment_Map.png)

## Ringkasa Teknis
* **Lokasi Studi:** Kecamatan Bahodopi, Kabupaten Morowali, Sulawesi Tengah, Indonesia
* **Perangkat Lunak:** QGIS
* **Ruang Lingkup Analisis:**
  * Pengambilan data awal dengan mengunduh data dari DEMNAS (https://tanahair.indonesia.go.id/).
  * Pembuatan garis kontur dan elevasi menggunakan Raster > Extraction > Contour.
  * Analisis kemiringan lereng menggunakan fitur Raster > Analysis > Slope.
  * Pemodelan visual 3D menggunakan fitur View > New 3D Map View (Terrain berbasis layer DEM).
  * Analysis hidrologi dan deliniasi DAS menggunakan koreksi cekungan Fill Sink, penentuan order (Strahler Stream Order) level 3 keatas, penentuan titik otlet: 4 bermuara ke pantai di Timur Laut dan 3 titik ke Barat Daya serta batas daerah tangkapan air (upslope Area) menggunakan toolbox SAGA.
 
  * ---
  * > [!NOTE]
    > Proyek ini dibuat sebagai bahan latihan dan portofolio pembelajaran analisis spasial menggunakan QGIS.

# Bahodopi Terrain & Hydrology Analysisi (QGIS)
Proyek ini bertujuan untuk menganalisis kontur topografi, kemiringan lereng, permodelan medan 3D, dan hidrologi wilayah **Kecamatan Bahodopi, Kabupaten Morowali, Sulawesi Tengah** menggunakan software pemetaan **QGIS**.

## Peta Hasil Analisis
### 1. Contour Map
Gambaran garis-garis kontur dengan interval 50 meter untuk menggambarkan perbedaan ketinggian permukaan tanah beserta label angka ketinggian, serta kerapatan garis di daerah tersebut.
![Contour Map](01_Bahodopi_Contour_Map.jpeg)
### 2. Elevation Map
Klasifikasi ketinggian wilayah dari area pesisir hingga dataran tinggi yang digolongkan berdasarkan perbedaan warna. Untuk daerah dataran rendah hingga pesisir ditunjukkan dengan rwarna biru, sedangkan daerah tinggi berwarna orange hingga kecoklatan.
![Elevatio Map](02_Bahodopi_Elevation_Map.jpeg)
### 3. Permodelan Medan 3D (3D Terran View)
Gambaran tiga dimensi dari kondisi morfologi permukaan tanah.
![3D View Map](03_Bahodopi_3D_view_Map.jpeg)
### 4. Slope Map
Analisis tingkat kecuraman lereng yang dibagi menjadi 5 klasifikasi yang menunjukkan sebagian besar area memiliki kemiringan lereng yang terjal. Area yang berwarna hijau menunjukkan area landai serta orange gelap sangat curam.
![Slope Map](04_Bahodopi_Slope_Map.jpeg)
### 5. River Catchment Map
Deliniasi batas daerah tangkapan air yang menunjukkan terdapat 7 (tujuh) jaringan alingan sungai utama.
![River Catchment Map](05_Bahodopi_River_Catchment_Map.jpeg)

## Ringkasa Teknis
* **Lokasi Studi:** Kecamatan Bahodopi, Kabupaten Morowali, Sulawesi Tengah, Indonesia
* **Perangkat Lunak:** QGIS
* **Ruang Lingkup Analisis:**
  * Pengambilan data awal dengan mengunduh data dari DEMNAS (https://tanahair.indonesia.go.id/).
  * Pembuatan garis kontur dan elevasi menggunakan Raster > Extraction > Contour.
  * Analisis kemiringan lereng menggunakan fitur Raster > Analysis > Slope.
  * Pemodelan visual 3D menggunakan fitur View > New 3D Map View (Terrain berbasis layer DEM).
  * Analysis hidrologi dan deliniasi DAS menggunakan koreksi cekungan Fill Sink, penentuan order (Strahler Stream Order) level 3 keatas, penentuan titik otlet: 4 bermuara ke pantai di Timur Laut dan 3 titik ke Barat Daya serta batas daerah tangkapan air (upslope Area) menggunakan toolbox SAGA.
 
 ---
 > [!NOTE]
 > Proyek ini dibuat sebagai bahan latihan dan portofolio pembelajaran analisis spasial menggunakan QGIS.

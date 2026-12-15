# Prediksi Simultan Biaya Medis dan Lama Rawat Inap Pasien Gagal Jantung

## Data dan Variabel yang Digunakan
Data penelitian ini bersumber dari publikasi terbuka **Hospital Inpatient Discharges (SPARCS De-Identified)** yang disediakan oleh [New York State Department of Health (Health Data NY)](https://health.data.ny.gov/Health/Hospital-Inpatient-Discharges-SPARCS-De-Identified/sf4k-39ay).

> **Catatan Dataset (`data/SPARCS_2024.csv`):** File dataset yang disertakan di dalam repositori ini bukan merupakan data mentah keseluruhan, melainkan **subset data tahun 2024 yang telah disaring (*filtered*)** khusus untuk catatan rawat inap pasien dengan diagnosis **gagal jantung (*heart failure*)** serta telah melalui tahap pembersihan awal untuk kebutuhan pemodelan.

## Tentang Proyek
Gagal jantung merupakan salah satu penyebab utama rawat inap dengan beban biaya perawatan yang tinggi serta durasi rawat inap yang sangat bervariasi. Dalam praktik pemodelan data kesehatan, estimasi **biaya medis** dan **lama rawat inap** umumnya diprediksi secara terpisah, padahal keduanya saling berkaitan erat dalam proses perawatan pasien.

Proyek ini membangun dan membandingkan pendekatan **regresi statistik multivariat** dengan ***machine learning*** untuk memprediksi kedua indikator tersebut secara bersamaan (*simultan*), sehingga memberikan gambaran kebutuhan sumber daya rumah sakit yang lebih utuh.

---

## Data dan Variabel yang Digunakan
Data penelitian bersumber dari catatan rawat inap **New York State Statewide Planning and Research Cooperative System (SPARCS)** yang difokuskan khusus pada kasus pasien gagal jantung.

### Variabel Target (Yang Diprediksi)
* **Total Biaya Medis (*Total Charges*):** Estimasi keseluruhan tagihan perawatan selama pasien dirawat.
* **Lama Rawat Inap (*Length of Stay* / LoS):** Durasi hari perawatan pasien sejak masuk hingga keluar rumah sakit.

### Delapan Faktor Prediktor Utama
Model memanfaatkan delapan informasi klinis dan karakteristik fasilitas kesehatan:
1. **Fasilitas Rumah Sakit:** Identitas institusi rumah sakit tempat pasien dirawat.
2. **Wilayah Rumah Sakit:** Lokasi geografis fasilitas layanan kesehatan.
3. **Prosedur Medis Utama:** Tindakan klinis utama yang diberikan kepada pasien.
4. **Jenis Tindakan:** Klasifikasi perawatan medis non-bedah atau tindakan bedah.
5. **Kelompok Diagnosis (APR-DRG):** Kategori pengelompokan diagnosis klinis pasien.
6. **Tingkat Keparahan Penyakit:** Skala kondisi klinis pasien selama menjalani perawatan.
7. **Risiko Mortalitas:** Tingkat risiko kematian berdasarkan kondisi klinis pasien.
8. **Disposisi Pasien:** Status akhir pasien saat meninggalkan rumah sakit (misalnya pulang ke rumah atau dirujuk).

---

## Ringkasan Metodologi
1. **Penyesuaian Skala Data:** Nilai biaya medis dan lama rawat inap ditransformasikan secara logaritmik untuk meredam lonjakan nilai ekstrem agar pola data lebih stabil dan mudah dipelajari model.
2. **Validasi & Seleksi Faktor:** Dilakukan pengujian statistik multivariat untuk memastikan kedelapan faktor berpengaruh secara bersamaan dan seluruh kombinasinya memberikan informasi optimal.
3. **Perbandingan Dua Pendekatan Model:**
   * **Regresi Multivariat Ridge (dengan fitur interaksi):** Pendekatan statistik yang transparan dan mudah dijelaskan hubungan antar-variabelnya.
   * **XGBoost:** Algoritma *machine learning* berbasis *gradient boosting* yang populer untuk pemodelan data tabular kompleks.

---

## Temuan Utama
* **Keterkaitan Erat Antar-Target:** Biaya medis dan lama rawat inap memiliki hubungan yang kuat, sehingga memprediksi keduanya secara simultan sangat relevan dengan kondisi klinis di lapangan.
* **Kontribusi Menyeluruh:** Seluruh delapan faktor klinis dan fasilitas rumah sakit terbukti berperan penting dalam menentukan besaran biaya maupun durasi perawatan.
* **Model Interpretabel Mampu Bersaing dengan *Machine Learning*:** Hasil evaluasi menunjukkan bahwa **Regresi Multivariat Ridge memiliki performa prediksi yang setara dan tidak berbeda signifikan dibandingkan XGBoost**—baik untuk estimasi biaya medis maupun lama rawat inap. Hal ini membuktikan bahwa model statistik yang transparan dan mudah dipahami dapat menjadi alternatif yang andal untuk mendukung pengambilan keputusan di layanan kesehatan.

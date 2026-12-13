# Pipeline Praproses Citra — UAS Big Data (Computer Vision)

Repository ini berisi *notebook* dan artefak dokumentasi untuk tahap praproses citra pada tugas akhir/UAS mata kuliah **Big Data (Computer Vision)** menggunakan `obstacle-detection-dataset`. Fokus utama proyek ini adalah menyiapkan dataset yang bersih, konsisten, seimbang antar kelas, serta terverifikasi kelayakan pakainya sebelum masuk ke tahap pemodelan.

## Anggota Kelompok
- Amira Fatini Br Pasaribu
- Putroe Balqis
- Syakila Delina Hadisty
- [Nama Anggota 4]

## Ringkasan Dataset & Kelas
- **Dataset:** `obstacle-detection-dataset`
- **Kelas terpilih:** `Car`, `Person`, `Stairs`, `Dustbin`, `Fire hydrant`, `Bicycle Rack`
- **Format label:** Anotasi deteksi objek (pasangan citra dan file label `.txt`)

## Tahapan Praproses Citra
1. **Sinkronisasi Gambar & Label**
   - Memeriksa kesesuaian pasangan file gambar dan label `.txt`.
   - Mencatat anomali/ketidaksesuaian ke `log_anomali_label_gambar.csv` tanpa memecah gambar menjadi potongan crop terpisah.
2. **Standarisasi Ukuran, Tone Warna, & Ketajaman**
   - Ukuran piksel diseragamkan ke `608x608` menggunakan interpolasi `INTER_LANCZOS4`.
   - Penyesuaian *tone* warna dan kontras menggunakan `CLAHE` pada kanal pencahayaan (`L` di ruang warna `LAB`).
   - Penajaman tepi dan detail dengan *Unsharp Masking* agar citra tetap jelas dan tidak buram.
   - Dokumentasi perbandingan sebelum dan sesudah praproses disimpan pada `bukti_before_after.png`.
3. **Penanganan Class Imbalance**
   - Menyeimbangkan jumlah citra antar kelas secara terstratifikasi dan mendokumentasikan perubahannya ke `dokumentasi_imbalance_class.csv` serta `grafik_imbalance_class.png`.
4. **Pembagian Data (Split `70:15:15`)**
   - Dataset dibagi menjadi `train` (70%), `val` (15%), dan `test` (15%) secara terstratifikasi.
   - Rekap jumlah data per kelas dan per *split* disimpan pada `ringkasan_split_70_15_15.csv`.
5. **Uji Kelayakan Pakai (Smoke Test)**
   - Melakukan *smoke test* singkat menggunakan PyTorch untuk memastikan citra dan label hasil praproses dapat dimuat dan diproses *pipeline* tanpa *error*.

## Struktur File di Repository
- `*.ipynb` — *Notebook* Google Colab berisi alur praproses, *balancing*, *split* data, dan *smoke test*.
- `log_anomali_label_gambar.csv` — Catatan pengecekan pasangan gambar dan label.
- `bukti_before_after.png` — Visualisasi perbandingan citra sebelum dan sesudah praproses beserta label/kelasnya.
- `dokumentasi_imbalance_class.csv` — Tabel jumlah citra sebelum dan sesudah *class balancing*.
- `grafik_imbalance_class.png` — Grafik perbandingan distribusi jumlah citra per kelas.
- `ringkasan_split_70_15_15.csv` — Ringkasan distribusi data `train`, `val`, dan `test` per kelas.
- `.gitignore` — Aturan agar file citra/dataset berukuran besar tidak terunggah ke GitHub.

## Tools & Pustaka
- Python, NumPy, Pandas, Matplotlib
- OpenCV (`cv2`)
- PyTorch
- Scikit-learn (`train_test_split`)
- Google Colab & Google Drive
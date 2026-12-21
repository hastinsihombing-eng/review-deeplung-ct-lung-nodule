# review-deeplung-ct-lung-nodule
Review paper DeepLung untuk deteksi dan klasifikasi nodul paru pada citra CT

## Review DeepLung: Deteksi dan Klasifikasi Nodul Paru
**Nama:** Hastin Tian Rioky 
**NPM:** 1052600021
**Mata kuliah:** Implementasi AI – Pertemuan 11

## Permasalahan
Analisis CT paru secara manual memerlukan waktu. Review ini membahas pendekatan otomatis untuk mendeteksi kandidat nodul paru dan mengklasifikasikannya sebagai benign atau malignant.

## Jenis Data
Citra CT paru 3D.

## Referensi Utama
Zhu, W., Liu, C., Fan, W., & Xie, X. (2018).
"DeepLung: Deep 3D Dual Path Nets for Automated Pulmonary Nodule Detection and Classification."
IEEE WACV.

- Paper: https://arxiv.org/abs/1801.09555
- Implementasi: https://github.com/uci-cbcl/DeepLung

## Metode
- Deteksi nodul: 3D Faster R-CNN dengan 3D Dual Path Network (DPN).
- Klasifikasi nodul: Gradient Boosting Machine (GBM) dengan fitur dari jaringan DPN.

## Alur Proses
1. **Data:** DeepLung menggunakan LUNA16 untuk eksperimen deteksi nodul dan LIDC-IDRI untuk eksperimen klasifikasi.
2. **Pra-pemrosesan:** Citra CT diproses sebagai volume 3D. Untuk klasifikasi, area kandidat nodul dipotong dan dinormalisasi; paper juga menggunakan augmentasi data.
3. **Pemodelan:** 3D Faster R-CNN dengan 3D Dual Path Network mendeteksi kandidat nodul. Selanjutnya, fitur DPN, ukuran nodul, dan piksel CT digunakan oleh Gradient Boosting Machine untuk klasifikasi.
4. **Evaluasi:** Deteksi dievaluasi dengan metrik FROC pada LUNA16. Klasifikasi nodul menggunakan validasi silang tingkat pasien pada LIDC-IDRI. Hasil deteksi dan klasifikasi juga dievaluasi sebagai sistem diagnosis otomatis.

## Catatan Review
### Tujuan dan kontribusi paper
DeepLung menggabungkan dua tahap: mendeteksi kandidat nodul pada CT paru, lalu mengklasifikasikan nodul sebagai benign atau malignant. Kontribusi utamanya adalah penggunaan 3D Faster R-CNN dengan 3D Dual Path Network (DPN) untuk deteksi, serta klasifikasi yang menggabungkan fitur DPN, ukuran nodul, dan piksel CT menggunakan Gradient Boosting Machine (GBM).

### Dataset dan evaluasi
Paper menggunakan LUNA16 untuk evaluasi deteksi nodul dan LIDC-IDRI untuk klasifikasi. Evaluasi klasifikasi menggunakan pemisahan tingkat pasien (*patient-level split*) agar citra dari pasien yang sama tidak tercampur antara data latih dan uji. Anotasi LIDC-IDRI juga memiliki tingkat ketidakpastian karena dibuat oleh beberapa ahli radiologi.

### Hasil utama
Untuk klasifikasi nodul, kombinasi seluruh fitur dengan GBM menghasilkan akurasi 90,44% pada evaluasi yang dilaporkan paper. Pada diagnosis tingkat pasien dari sistem otomatis, akurasi yang dilaporkan adalah 81,41% pada CT yang dipilih untuk perbandingan. Kedua angka ini mengukur tugas dan subset evaluasi yang berbeda, jadi tidak dapat dibandingkan langsung.

### Kelebihan
- Memanfaatkan konteks volumetrik 3D pada citra CT.
- Memisahkan tahap deteksi dan klasifikasi sehingga alur sistem mudah dipahami.
- Menggabungkan fitur hasil deep learning dengan ukuran nodul dan piksel mentah.

### Keterbatasan
- Pemrosesan 3D membutuhkan komputasi dan memori besar.
- Hasil pada dataset publik belum membuktikan performa yang sama pada populasi dan alur klinis rumah sakit.
- Label benign/malignant dapat mengandung ketidakpastian; akurasi saja belum cukup untuk menilai kesiapan klinis.
- Repositori menggunakan dependensi lama, sehingga reproduksi eksperimen mungkin memerlukan penyesuaian lingkungan.

### Ide mini project
Buat eksperimen terbatas untuk membandingkan klasifikasi nodul menggunakan fitur 3D DPN saja dengan fitur gabungan (DPN, ukuran nodul, dan piksel) pada subset LIDC-IDRI. Gunakan pemisahan data berdasarkan pasien dan laporkan akurasi, sensitivitas, spesifisitas, serta F1-score. Hasil eksperimen diposisikan sebagai evaluasi akademik, bukan alat diagnosis.

Catatan penting: angka 90,44% merujuk pada klasifikasi nodul dengan fitur gabungan dalam eksperimen paper, bukan jaminan performa klinis umum.

## Uji Coba di Google Colab

**Notebook:** [Uji DeepLung di Google Colab](https://colab.research.google.com/drive/1nFTcVMAht0OA18GRH_U5Lflk0O1xXKji?usp=sharing)

**Langkah dan hasil uji:**
1. Berhasil meng-clone repositori DeepLung dari GitHub.
2. Membuka folder repositori dan memeriksa versi Python Colab: **Python 3.13.18**.
3. Memeriksa README repositori acuan. README menyebutkan dependensi lama, termasuk **Python 2.7** dan **PyTorch 0.1.10**.
4. Mencoba menjalankan `python detector/main.py --help`. Perintah gagal dengan `SyntaxError: Missing parentheses in call to 'print'` pada baris `print config_training['train_data_path']`.

**Kesimpulan:** Repositori berhasil diunduh, tetapi skrip DeepLung belum dapat dijalankan pada runtime Colab yang digunakan karena terdapat sintaks Python 2 yang tidak kompatibel dengan Python 3.13.18. Karena itu, saya belum memperoleh hasil prediksi model.

**Screenshot hasil uji:**  
<img width="3024" height="1312" alt="image" src="https://github.com/user-attachments/assets/c0908bd4-c77e-4b19-8b12-f076048bfb0f" />

## Insight
Dari membaca paper, saya memahami bahwa DeepLung menggunakan dua tahap: mendeteksi kandidat nodul terlebih dahulu, lalu mengklasifikasikannya. Artinya, hasil klasifikasi juga bergantung pada keberhasilan deteksi. Saya juga belajar bahwa angka evaluasi untuk klasifikasi nodul dan diagnosis tingkat pasien menggambarkan tugas yang berbeda, sehingga tidak tepat dibandingkan langsung.

Saya belum berhasil mereproduksi eksperimen tersebut di Google Colab. Kode repositori menggunakan sintaks dan dependensi lama yang tidak kompatibel dengan runtime Colab yang saya gunakan. Karena itu, pemahaman dan insight ini berdasarkan paper serta pemeriksaan kode, bukan hasil eksperimen saya sendiri.

## Batasan
Model dibahas sebagai alat bantu penelitian, bukan pengganti diagnosis atau keputusan klinis.

## Sumber
1. Zhu, W., Liu, C., Fan, W., & Xie, X. (2018). *DeepLung: Deep 3D Dual Path Nets for Automated Pulmonary Nodule Detection and Classification*. IEEE Winter Conference on Applications of Computer Vision (WACV).
   - DOI: https://doi.org/10.1109/WACV.2018.00079
   - Paper: https://arxiv.org/abs/1801.09555
2. Repositori implementasi DeepLung: https://github.com/uci-cbcl/DeepLung
3. Dataset LIDC-IDRI: https://wiki.cancerimagingarchive.net/display/Public/LIDC-IDRI
4. Dataset LUNA16: https://luna16.grand-challenge.org/

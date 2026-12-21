# review-deeplung-ct-lung-nodule
Review paper DeepLung untuk deteksi dan klasifikasi nodul paru pada citra CT

# Review DeepLung: Deteksi dan Klasifikasi Nodul Paru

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

## Catatan Review
- Tujuan dan kontribusi paper:
- Dataset dan cara evaluasi:
- Hasil utama:
- Kelebihan:
- Keterbatasan:
- Ide mini project:

## Batasan
Model dibahas sebagai alat bantu penelitian, bukan pengganti diagnosis atau keputusan klinis.

# Data Reduction: Prediksi Kelulusan Mahasiswa

Tugas mata kuliah Machine Learning (pertemuan ke-13) tentang Data Reduction.
Repository ini berisi laporan dan file proses yang dibuat dengan Altair AI Studio
pada data kelulusan mahasiswa.

## Ringkasan
Proyek ini membandingkan tiga algoritma klasifikasi, lalu menerapkan feature
selection untuk melihat pengaruhnya terhadap performa model.

- **Algoritma:** Decision Tree (DT), Naive Bayes (NB), K-Nearest Neighbors (K-NN)
- **Feature selection:** Weight by Information Gain, Forward Selection, Backward Elimination
- **Tools:** Altair AI Studio

## Hasil

### Perbandingan algoritma
| | DT | NB | K-NN |
|---|---|---|---|
| Accuracy | 86.50% | 82.34% | 86.27% |
| Precision | 90.45% | 84.29% | 87.51% |
| Recall | 85.52% | 85.17% | 89.33% |

Decision Tree unggul pada accuracy (86.50%) dibanding dua algoritma lainnya.

### Decision Tree dengan feature selection
| | DT | WBIG-DT | FS-DT | BE-DT |
|---|---|---|---|---|
| Accuracy | 86.50% | 89.69% | 89.19% | 89.44% |
| Precision | 90.45% | 91.11% | 86.02% | 91.22% |
| Recall | 85.52% | 91.62% | 97.21% | 90.71% |

Accuracy tertinggi dicapai Decision Tree dengan Weight by Information Gain
(WBIG-DT), yaitu **89.69%**.

## Isi repository
- `LAPORAN_TUGAS_DATA_REDUCTION.pdf`: laporan lengkap
- `data_reduction_datakelulusanmahasiswa.rmp`: file proses Altair AI Studio

## Cara membuka file proses
1. Buka Altair AI Studio.
2. Import file `.rmp` dari folder `process/`.
3. Arahkan operator *Read Excel* ke dataset kelulusan mahasiswa milikmu sendiri.

## Penulis
Andika Putra Susiawan
Rekayasa Perangkat Lunak

# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama:** Doni Wardana
- **NIM:** 241011402688
- **Kelas:** Reg C
- **random_state:** 88

## Ringkasan Hasil

**A. K-Means (pelanggan kedai kopi)**
- K terpilih: 4 (silhouette 0,633; inertia 23,69)
- Segmen: Harian Hemat, Reguler Setia, Pengunjung Santai, Jarang tapi Royal

**B. PCA + K-Means (smartphone)**
- Explained variance 2 komponen: 78,95% (3 komponen: 85,81%)
- K terpilih: 4 (silhouette 0,710)
- Segmen: Entry-level, Mid-range, Gaming / Performa, Flagship Kamera
- Berbeda dengan model 7 fitur: 2 dari 120 data

**C. Q-Learning (labirin)**
- Jalur dipelajari: 10 langkah, total reward 11, tidak melewati lumpur
- Jalur: (0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)
- Titik impas reward lumpur (total reward biasa): -3

**Bonus:** hasil hampir identik dengan scikit-learn (perbedaan: tanda loading PCA dan 1 data pada Bagian B).

## Cara Menjalankan
Buka `tugas_UAS.ipynb` lalu pilih *Run All*. Library: numpy, pandas, matplotlib (scikit-learn hanya untuk bonus).

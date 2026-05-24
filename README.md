# Genetic Algorithm - Knapsack Problem

Implementasi Algoritma Genetika untuk menyelesaikan **Knapsack Problem** menggunakan Python.

## Metode yang Digunakan

| Langkah | Metode |
|---|---|
| Seleksi | Tournament Selection (TS) |
| Crossover | One Point |
| Mutasi | Swap |

## Data Barang

| Barang | Keuntungan | Ukuran |
|---|---|---|
| Barang1 | 10 | 5 |
| Barang2 | 40 | 4 |
| Barang3 | 30 | 6 |
| Barang4 | 50 | 3 |
| Barang5 | 35 | 7 |

**Ukuran Maksimal Gudang:** 15

## Struktur File

| File | Deskripsi |
|---|---|
| `main.py` | Entry point utama, menjalankan GA dan menampilkan grafik |
| `InisiasiPopulasi.py` | Inisialisasi populasi awal secara acak |
| `EvaluasiFitness.py` | Evaluasi nilai fitness tiap kromosom |
| `selection.py` | Seleksi orang tua (RWS & Tournament) |
| `crossover.py` | Operasi crossover (One-Point, Two-Point, Uniform) |
| `mutation.py` | Operasi mutasi (Swap, Inversion, Uniform) |

## Cara Menjalankan

```bash
pip install matplotlib
python main.py
```

## Hasil

```
Keuntungan Maksimal : 125
Total Ukuran        : 14 / 15
Barang Terpilih     :
  - Barang2 | Keuntungan: 40 | Ukuran: 4
  - Barang4 | Keuntungan: 50 | Ukuran: 3
  - Barang5 | Keuntungan: 35 | Ukuran: 7
```

# Pertemuan 09 - List dan Pengolahan Data Numerik
**Nama:** Nayla Solahiyah  
**NIM:** 2225250045  
**Kelas:** 3A

## Tujuan
Mengolah kumpulan data numerik menggunakan list Python, melakukan manipulasi data, menghitung statistik, dan menentukan kelulusan berdasarkan batas nilai 60.

## Struktur Program
Program terdiri dari folder `latihan`, folder `praktik`, dan file `README.md`.

Folder `latihan` berisi enam program:
1. `01_buat_list.py` untuk membuat list dan menghitung jumlah elemen.
2. `02_indeks_slicing.py` untuk mengakses elemen menggunakan indeks dan slicing.
3. `03_manipulasi_list.py` untuk mengubah, menambah (`append`, `insert`), dan menghapus (`remove`) elemen list.
4. `04_agregasi_nilai.py` untuk menghitung total, rata-rata, nilai minimum, dan maksimum.
5. `05_filter_kelulusan.py` untuk menyaring nilai yang memenuhi batas kelulusan 60.
6. `06_fungsi_statistik.py` untuk menghitung rata-rata menggunakan fungsi.

Folder `praktik` berisi file `analisis_nilai_mahasiswa.py` yang menampilkan ringkasan statistik dan informasi kelulusan 10 mahasiswa. Program ini menggunakan fungsi `rata_rata()` dan `nilai_lulus()`.

## Operasi List yang Digunakan
| Operasi | File | Contoh |
|---|---|---|
| Akses indeks | `02_indeks_slicing.py` | `nilai[0]`, `nilai[-1]` |
| Slicing | `02_indeks_slicing.py` | `nilai[:3]`, `nilai[1:4]` |
| Mengubah elemen | `03_manipulasi_list.py` | `nilai[1] = 82` |
| Menambah elemen | `03_manipulasi_list.py`, praktik | `append(90)`, `insert(1, 70)`, `hasil.append(x)` |
| Menghapus elemen | `03_manipulasi_list.py` | `remove(65)` |
| Agregasi | `04_agregasi_nilai.py`, praktik | `len()`, `sum()`, `min()`, `max()` |

## Langkah-langkah Algoritma (Praktik)
1. Simpan 10 nilai mahasiswa dalam list `nilai`.
2. Hitung banyak data dengan `len(nilai)` dan total dengan `sum(nilai)`.
3. Hitung rata-rata dengan fungsi `rata_rata()`: jika list kosong kembalikan 0, jika tidak `sum(data) / len(data)`.
4. Cari nilai minimum dan maksimum dengan `min()` dan `max()`.
5. Saring nilai lulus dengan fungsi `nilai_lulus()`: buat list kosong `hasil`, periksa setiap nilai, jika `x >= 60` tambahkan ke `hasil` dengan `append()`.
6. Hitung jumlah lulus dengan `len(lulus)` dan jumlah belum lulus dengan `len(nilai) - len(lulus)`.
7. Tampilkan semua hasil.

## Cara Menjalankan
Jalankan perintah berikut melalui terminal pada folder utama repositori.
```bash
python latihan/01_buat_list.py
python latihan/02_indeks_slicing.py
python latihan/03_manipulasi_list.py
python latihan/04_agregasi_nilai.py
python latihan/05_filter_kelulusan.py
python latihan/06_fungsi_statistik.py
python praktik/analisis_nilai_mahasiswa.py
```

## Contoh Masukan dan Keluaran
**Masukan** (ditulis di dalam program praktik):
```
[78, 55, 90, 67, 60, 82, 45, 71, 88, 59], batas kelulusan 60
```
**Keluaran:**
```
Data          : [78, 55, 90, 67, 60, 82, 45, 71, 88, 59]
Banyak data   : 10
Total         : 695
Rata-rata     : 69.50
Minimum       : 45
Maksimum      : 90
Nilai lulus   : [78, 90, 67, 60, 82, 71, 88]
Jumlah lulus  : 7
Belum lulus   : 3
```

## Test Case
### A. Latihan

| Program | Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|
| Latihan 1 | Jumlah elemen list | 5 | 5 | Lulus |
| Latihan 2 | Elemen pertama dan terakhir | 75 dan 70 | 75 dan 70 | Lulus |
| Latihan 2 | Tiga elemen awal | [75, 80, 65] | [75, 80, 65] | Lulus |
| Latihan 2 | Indeks 1 sampai 3 | [80, 65, 90] | [80, 65, 90] | Lulus |
| Latihan 3 | Hasil manipulasi list | [75, 70, 82, 90] | [75, 70, 82, 90] | Lulus |
| Latihan 4 | Total nilai | 398 | 398 | Lulus |
| Latihan 4 | Rata-rata | 79.60 | 79.60 | Lulus |
| Latihan 4 | Minimum dan maksimum | 65 dan 90 | 65 dan 90 | Lulus |
| Latihan 5 | Nilai lulus | [75, 80, 60, 90] | [75, 80, 60, 90] | Lulus |
| Latihan 5 | Jumlah lulus | 4 | 4 | Lulus |
| Latihan 6 | Rata-rata | 79.60 | 79.60 | Lulus |

### B. Praktik Analisis Nilai Mahasiswa

| Data | Yang Diperiksa | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|
| [78, 55, 90, 67, 60, 82, 45, 71, 88, 59] | Rata-rata | 69.50 | 69.50 | Lulus |
| [60, 70, 80] | Rata-rata | 70.00 | 70.00 | Lulus |
| [60, 70, 80] | Jumlah lulus | 3 | 3 | Lulus |
| [59, 60, 61] | Batas kelulusan | 2 lulus | 2 lulus | Lulus |
| [] | Rata-rata list kosong | 0, tanpa error | 0 | Lulus |

## Refleksi
Saya menjadi tahu dan memahami bahwa list dapat menyimpan beberapa nilai dalam satu variabel dan setiap elemen dapat diakses menggunakan indeks. Saya juga belajar untuk memanipulasi list, menghitung statistik, menggunakan perulangan untuk menyaring nilai, dan membuat fungsi yang dapat digunakan kembali.

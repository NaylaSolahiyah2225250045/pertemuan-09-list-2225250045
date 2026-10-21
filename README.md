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
3. `03_manipulasi_list.py` untuk mengubah, menambah, menyisipkan, dan menghapus elemen list.
4. `04_agregasi_nilai.py` untuk menghitung total, rata-rata, nilai minimum, dan maksimum.
5. `05_filter_kelulusan.py` untuk menyaring nilai yang memenuhi batas kelulusan 60.
6. `06_fungsi_statistik.py` untuk menghitung rata-rata menggunakan fungsi.

Folder `praktik` berisi file `analisis_nilai_mahasiswa.py` yang menampilkan ringkasan statistik dan informasi kelulusan mahasiswa. Program ini menggunakan fungsi `rata_rata()` dan `nilai_lulus()`.

## Cara Menjalankan
Jalankan perintah berikut melalui terminal pada folder utama repositori.
Untuk menjalankan latihan, gunakan salah satu perintah berikut sesuai file yang ingin diuji.
```bash
python latihan/01_buat_list.py
python latihan/02_indeks_slicing.py
python latihan/03_manipulasi_list.py
python latihan/04_agregasi_nilai.py
python latihan/05_filter_kelulusan.py
python latihan/06_fungsi_statistik.py
```

Untuk menjalankan program praktik:
```bash
python praktik/analisis_nilai_mahasiswa.py
```

## Test Case
### A. Latihan

| Program | Pengujian | Hasil yang Diharapkan |
|---|---|---|
| Latihan 1 | Jumlah elemen list | 5 |
| Latihan 2 | Elemen pertama dan terakhir | 75 dan 70 |
| Latihan 2 | Tiga elemen awal | [75, 80, 65] |
| Latihan 2 | Indeks 1 sampai 3 | [80, 65, 90] |
| Latihan 3 | Hasil manipulasi list | [75, 70, 82, 90] |
| Latihan 4 | Total nilai | 398 |
| Latihan 4 | Rata-rata | 79.60 |
| Latihan 4 | Minimum dan maksimum | 65 dan 90 |
| Latihan 5 | Nilai lulus | [75, 80, 60, 90] |
| Latihan 5 | Jumlah lulus | 4 |
| Latihan 6 | Rata-rata | 79.60 |

### B. Praktik Analisis Nilai Mahasiswa

| Data | Yang Diperiksa | Hasil yang Diharapkan |
|---|---|---|
| [60, 70, 80] | Rata-rata | 70.00 |
| [60, 70, 80] | Minimum dan maksimum | 60 dan 80 |
| [60, 70, 80] | Jumlah lulus | 3 |
| [59, 60, 61] | Batas kelulusan | 2 lulus |
| [] | Rata-rata list kosong | 0, tanpa error |

Seluruh test case diperiksa dengan membandingkan hasil aktual program dengan hasil yang diharapkan. Status pengujian dicatat setelah setiap program dijalankan.

## Refleksi

Saya menjadi tau dan memahami bahwa list dapat menyimpan beberapa nilai dalam satu variabel dan setiap elemen dapat diakses menggunakan indeks. Saya juga belajar untuk memanipulasi list, menghitung statistik, menggunakan perulangan untuk menyaring nilai, dan membuat fungsi yang dapat digunakan kembali.
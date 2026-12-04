# Standar Penamaan

## Umum
1. Gunakan istilah yang sama untuk konsep yang sama di seluruh dokumen dan diagram.
2. Hindari singkatan pribadi; singkatan pertama kali muncul ditulis kepanjangannya dulu.
3. Nama berbahasa Indonesia untuk konsep bisnis; istilah teknis baku boleh tetap bahasa Inggris (primary key, use case).

## Kebutuhan & Pengujian
- Kebutuhan fungsional: `KF-01`, non-fungsional: `KNF-01`, user story: `US-01`, kasus uji: `KU-01`, use case: `UC-01`.

## Diagram & Gambar
- Gambar diberi nomor per bab: `Gambar 2.1`, `Gambar 3.1`, dan seterusnya; tabel: `Tabel 3.1`.

## Basis Data
- Nama tabel: kata benda, konsisten satu gaya (misalnya snake_case: `anggota`, `detail_peminjaman`).
- Primary key: `id_<tabel>` atau nama yang dinyatakan eksplisit di kamus data — pilih satu gaya dan konsisten.
- Foreign key memakai nama atribut acuan yang sama dengan primary key tabel induknya.

## Proses & Aktivitas
- Nama proses/aktivitas/use case: kata kerja + objek, misalnya `Mengelola Data Anggota`, `Memvalidasi Berkas`.

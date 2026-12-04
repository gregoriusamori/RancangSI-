# Perancangan ERD Skill

## Tujuan
Membantu merancang Entity Relationship Diagram dan basis data relasional: entitas, atribut, relasi, kardinalitas, normalisasi 1NF–3NF, dan kamus data.

## Kapan Digunakan
Pada tahap perancangan basis data, setelah kebutuhan dan use case jelas. Dipakai sebelum implementasi database dan sebelum menyusun kamus data final.

## Aturan Utama
1. Entitas adalah objek data yang disimpan, dinamai kata benda tunggal, misalnya `Anggota`, bukan `Data Anggota-Anggota`.
2. Setiap entitas wajib punya primary key yang unik dan stabil; jelaskan alasan pemilihannya.
3. Tentukan kardinalitas setiap relasi (1:1, 1:N, M:N) dan selesaikan relasi M:N menjadi entitas asosiatif/tabel penghubung.
4. Normalisasikan sampai minimal 3NF: 1NF atribut atomik, 2NF tidak ada dependensi parsial, 3NF tidak ada dependensi transitif.
5. Setiap atribut yang muncul di ERD wajib muncul di kamus data dengan tipe data, panjang, dan keterangan.
6. Jangan menyimpan data turunan yang bisa dihitung (misalnya total) tanpa alasan tertulis, misalnya kebutuhan kinerja.

## Struktur / Alur Kerja
1. Identifikasi entitas dari kebutuhan fungsional dan dokumen sumber (formulir, laporan, tabel berjalan).
2. Tentukan atribut, primary key, dan foreign key untuk setiap entitas.
3. Gambar relasi dan kardinalitas; selesaikan relasi M:N.
4. Lakukan normalisasi bertahap 1NF → 2NF → 3NF dan catat perubahan tiap tahap.
5. Susun kamus data memakai templates/kamus-data.md dan cek silang dengan ERD.

## Pemeriksaan Kualitas
- [ ] Setiap entitas punya primary key.
- [ ] Tidak ada relasi M:N yang belum diselesaikan.
- [ ] Tidak ada atribut bernilai ganda (multivalued) pada hasil 1NF.
- [ ] Semua atribut di ERD ada di kamus data, dan sebaliknya.
- [ ] Nama tabel/atribut mengikuti standards/standar-penamaan.md.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Entitas `Peminjaman` menyimpan `nama_anggota1, nama_anggota2` dalam satu baris.
- ✅ Atribut dibuat atomik dan relasi M:N Anggota–Buku diselesaikan lewat entitas `Detail_Peminjaman`.

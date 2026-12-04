# Diagram Use Case Skill

## Tujuan
Membantu menyusun diagram use case dan skenarionya yang menggambarkan interaksi aktor dengan sistem sesuai batas sistem yang disepakati.

## Kapan Digunakan
Setelah kebutuhan fungsional terkumpul dan sebelum perancangan rinci. Dipakai untuk proposal, skripsi, dan dokumen perancangan sistem.

## Aturan Utama
1. Tentukan batas sistem (system boundary) terlebih dahulu; semua use case berada di dalam batas, aktor di luar batas.
2. Aktor adalah peran, bukan nama orang dan bukan jabatan spesifik satu individu.
3. Nama use case selalu kata kerja + objek, misalnya 'Mengelola Data Anggota', bukan 'Data Anggota'.
4. Setiap use case wajib punya skenario: aktor, prakondisi, skenario utama, skenario alternatif, dan pascakondisi.
5. Gunakan include hanya untuk perilaku yang selalu dipakai ulang, dan extend hanya untuk perilaku opsional/kondisional — jangan tertukar.
6. Setiap use case harus tertelusur ke minimal satu kebutuhan fungsional berkode.

## Struktur / Alur Kerja
1. Daftar aktor dari daftar pemangku kepentingan pada skill pengumpulan-kebutuhan.
2. Tentukan batas sistem dan daftar fungsi di dalamnya dari kebutuhan fungsional.
3. Gambar aktor, use case, dan relasi asosiasi; tambahkan include/extend hanya bila syaratnya terpenuhi.
4. Tulis skenario untuk setiap use case memakai templates/skenario-use-case.md.
5. Cek silang: setiap kebutuhan fungsional muncul di minimal satu use case, dan sebaliknya.

## Pemeriksaan Kualitas
- [ ] Tidak ada aktor di dalam batas sistem dan tidak ada use case di luar batas sistem.
- [ ] Semua nama use case berbentuk kata kerja + objek.
- [ ] Include dan extend tidak tertukar dan masing-masing punya alasan tertulis.
- [ ] Setiap use case punya skenario utama dan minimal satu skenario alternatif bila ada jalur gagal.
- [ ] Jumlah use case konsisten dengan daftar kebutuhan fungsional.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Use case bernama "Login" berdiri sendiri tanpa skenario gagal.
- ✅ Use case "Mengelola Data Anggota" dengan skenario alternatif: data duplikat ditolak dan sistem menampilkan pesan kesalahan.

# Pengujian Black-Box Skill

## Tujuan
Membantu merancang pengujian black-box berdasarkan kebutuhan dan skenario — tanpa melihat kode — dengan equivalence partitioning dan boundary value analysis.

## Kapan Digunakan
Pada tahap pengujian sistem yang sudah dibangun, untuk membuktikan fungsi berjalan sesuai kebutuhan dan skenario use case.

## Aturan Utama
1. Uji berdasarkan kebutuhan/skenario, bukan berdasarkan tebakan isi kode program.
2. Setiap kebutuhan fungsional berkode harus punya minimal satu kasus uji berkode, misalnya KU-01.
3. Gunakan equivalence partitioning: bagi input menjadi kelas valid dan tidak valid, ambil wakil dari tiap kelas.
4. Gunakan boundary value analysis: uji tepat pada batas, satu di bawah batas, dan satu di atas batas untuk input numerik/rentang.
5. Setiap kasus uji wajib memuat: langkah, data uji, hasil yang diharapkan, hasil aktual, dan status (lulus/gagal) — kolom hasil yang diharapkan diisi sebelum pengujian dijalankan.
6. Kasus uji yang gagal tidak dihapus; catat sebagai temuan, perbaiki, lalu uji ulang dan dokumentasikan hasilnya.

## Struktur / Alur Kerja
1. Ambil daftar kebutuhan fungsional dan skenario use case sebagai dasar cakupan uji.
2. Tentukan kelas ekuivalensi dan nilai batas untuk setiap input penting.
3. Susun tabel kasus uji memakai templates/kasus-uji.md.
4. Jalankan pengujian, isi hasil aktual dan status apa adanya.
5. Hitung ringkasan: total kasus, lulus, gagal, dan daftar temuan beserta tindak lanjutnya.

## Pemeriksaan Kualitas
- [ ] Cakupan: semua kebutuhan fungsional terwakili minimal satu kasus uji.
- [ ] Ada kasus negatif (input tidak valid), bukan hanya kasus berhasil.
- [ ] Nilai batas diuji untuk input yang punya rentang.
- [ ] Hasil yang diharapkan ditulis sebelum, bukan sesudah, pengujian.
- [ ] Ringkasan hasil konsisten dengan isi tabel kasus uji.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Kasus uji hanya: "Klik tombol Simpan → data tersimpan."
- ✅ KU-04: masukkan NIM 16 digit (di atas batas 15) → sistem menolak dan menampilkan pesan kesalahan; hasil aktual dan status dicatat.

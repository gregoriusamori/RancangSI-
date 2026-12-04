# Gerbang Kualitas Sistem (Quality Gate)

Dokumen analisis/perancangan dinyatakan siap lanjut ke tahap berikutnya hanya bila semua gerbang berikut lolos. Bila satu gerbang gagal, catat sebagai temuan — jangan diloloskan diam-diam.

## Gerbang 1 — Kebutuhan
- [ ] Semua kebutuhan berkode, bersumber, dan terpisah fungsional/non-fungsional.
- [ ] Tidak ada penanda `[PERLU KONFIRMASI]` yang tidak terdaftar.

## Gerbang 2 — Konsistensi Diagram
- [ ] Use case, activity, sequence, class, DFD, ERD, dan BPMN memakai istilah yang sama untuk proses yang sama.
- [ ] Setiap kebutuhan fungsional tertelusur ke use case dan ke kasus uji.

## Gerbang 3 — Basis Data
- [ ] ERD minimal 3NF, semua relasi M:N selesai, kamus data lengkap dan cocok dengan ERD.

## Gerbang 4 — Pengujian & Evaluasi
- [ ] Kasus uji mencakup kasus valid, tidak valid, dan nilai batas; hasil diharapkan ditulis sebelum uji.
- [ ] Temuan evaluasi (PIECES/SUS) berbasis bukti dan interpretasinya tidak melebihi data.

## Gerbang 5 — Dokumentasi
- [ ] Semua gambar/tabel bernomor dan dirujuk; riwayat revisi terisi; tidak ada penanda `[ISI: ...]` tersisa.

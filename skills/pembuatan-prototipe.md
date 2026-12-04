# Pembuatan Prototipe Skill

## Tujuan
Membantu merancang prototipe low-fidelity dan high-fidelity secara iteratif, lalu memvalidasinya ke pengguna sebelum pembangunan penuh.

## Kapan Digunakan
Saat kebutuhan sudah terkumpul tetapi tampilan/alur belum pasti, atau saat metode pengembangan yang dipakai adalah prototyping.

## Aturan Utama
1. Bedakan low-fi (sketsa/wireframe, murah, untuk validasi alur) dari high-fi (mendekati tampilan final, untuk validasi rinci) — jangan langsung mulai dari high-fi.
2. Setiap iterasi harus punya tujuan validasi yang tertulis: alur apa, oleh siapa, dan kriteria diterimanya apa.
3. Prototipe bukan sistem final: jangan menjanjikan fungsi yang belum dibangun hanya karena tampilannya sudah ada.
4. Catat setiap masukan pengguna per iterasi dan keputusan tindak lanjutnya (diterima/diubah/ditolak beserta alasan).
5. Prototipe harus konsisten dengan use case dan kebutuhan fungsional; fitur di prototipe yang tidak ada di kebutuhan harus ditandai `[ASUMSI]` atau dihapus.
6. Berhenti beriterasi bila kriteria penerimaan terpenuhi atau batas iterasi yang disepakati tercapai — catat alasannya.

## Struktur / Alur Kerja
1. Pilih cakupan prototipe dari use case prioritas tertinggi.
2. Buat low-fi: wireframe tiap layar, alur navigasi, dan label yang memakai istilah pengguna.
3. Validasi low-fi ke pengguna, catat masukan, revisi.
4. Naikkan ke high-fi untuk layar yang alurnya sudah disetujui.
5. Validasi high-fi, susun daftar perubahan final, dan bekukan (freeze) versi yang disetujui sebagai dasar pembangunan.

## Pemeriksaan Kualitas
- [ ] Setiap layar prototipe tertelusur ke minimal satu use case.
- [ ] Masukan tiap iterasi tercatat beserta keputusan tindak lanjutnya.
- [ ] Tidak ada fitur prototipe yang bertentangan dengan kebutuhan fungsional.
- [ ] Versi prototipe yang disetujui teridentifikasi jelas (tanggal dan penanda versi).

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Langsung membuat tampilan berwarna lengkap sebelum alurnya divalidasi pengguna.
- ✅ Wireframe hitam-putih divalidasi dulu; setelah alur disetujui, baru dibuat versi high-fidelity.

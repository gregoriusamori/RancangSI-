# Evaluasi PIECES Skill

## Tujuan
Membantu mengevaluasi sistem berjalan dengan kerangka PIECES — Performance, Information, Economics, Control, Efficiency, Service — dari bukti wawancara, observasi, dan dokumen.

## Kapan Digunakan
Untuk evaluasi sistem informasi yang sudah berjalan, analisis masalah pada Bab I/Bab analisis, dan penyusunan rekomendasi perbaikan per dimensi.

## Aturan Utama
1. Nilai keenam dimensi secara terpisah; jangan membuat satu kesimpulan umum sebelum keenamnya dibahas.
2. Performance: waktu respons dan throughput. Information: akurasi, relevansi, ketepatan waktu informasi. Economics: biaya dan manfaat. Control: keamanan dan pengendalian. Efficiency: pemborosan sumber daya. Service: kualitas layanan ke pengguna.
3. Setiap temuan harus punya bukti: kutipan wawancara, hasil observasi, atau dokumen — bukan kesan analis semata.
4. Gunakan minimal dua teknik pengumpulan bukti (wawancara + observasi/dokumen) agar bisa ditriangulasi.
5. Tentukan informan secara purposive: pihak pengelola sistem dan pengguna langsung, bukan responden acak.
6. Rekomendasi harus menjawab temuan pada dimensi yang sama; jangan memberi rekomendasi teknologi untuk masalah yang temuannya soal prosedur.

## Struktur / Alur Kerja
1. Susun pedoman wawancara per dimensi PIECES sebelum turun ke lapangan.
2. Tentukan informan purposive dan jadwalkan wawancara; rekam/catatan dengan izin informan.
3. Lakukan observasi dan kumpulkan dokumen pendukung untuk triangulasi.
4. Kelompokkan temuan per dimensi dalam tabel: temuan, bukti, sumber/informan, tingkat masalah.
5. Lakukan member check ke informan kunci, lalu susun rekomendasi per dimensi memakai templates/laporan-evaluasi.md.

## Pemeriksaan Kualitas
- [ ] Keenam dimensi dibahas, termasuk dimensi yang tidak bermasalah (ditulis 'tidak ditemukan masalah berarti' beserta buktinya).
- [ ] Setiap temuan tertelusur ke minimal satu bukti bernama.
- [ ] Temuan yang hanya didukung satu sumber sudah ditandai untuk triangulasi lanjutan.
- [ ] Rekomendasi per dimensi menjawab temuan pada dimensi itu.
- [ ] Kesimpulan tidak lebih kuat daripada bukti yang tersedia.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ "Sistem ini kurang baik pada aspek PIECES." (satu kalimat untuk enam dimensi)
- ✅ Tabel per dimensi: misalnya Information — kamus data masih memakai 7 kelompok lama padahal grafik memakai 11 kelompok; bukti: observasi menu Kamus Data + wawancara pengelola.

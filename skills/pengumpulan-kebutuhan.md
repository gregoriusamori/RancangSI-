# Pengumpulan Kebutuhan Skill

## Tujuan
Membantu mengumpulkan dan merumuskan kebutuhan sistem secara sistematis dari sumber yang nyata, sehingga kebutuhan yang ditulis adalah kebutuhan pengguna — bukan karangan analis.

## Kapan Digunakan
Saat memulai analisis sistem baru, mengganti sistem berjalan, atau menyusun Bab III metodologi dan dokumen kebutuhan. Dipakai sebelum diagram use case, ERD, dan DFD dibuat.

## Aturan Utama
1. Jangan mengarang kebutuhan pengguna; setiap kebutuhan harus bisa ditelusuri ke sumbernya (wawancara, observasi, dokumen, atau kuesioner).
2. Bedakan kebutuhan fungsional (apa yang dilakukan sistem) dari kebutuhan non-fungsional (kinerja, keamanan, ketersediaan, kemudahan pakai).
3. Beri setiap kebutuhan kode unik, misalnya KF-01 untuk fungsional dan KNF-01 untuk non-fungsional.
4. Tulis kebutuhan dalam kalimat yang bisa diuji, bukan kata sifat umum seperti 'cepat', 'mudah', atau 'bagus' tanpa ukuran.
5. Catat siapa narasumber, kapan elisitasi dilakukan, dan teknik apa yang dipakai untuk setiap kelompok kebutuhan.
6. Tandai kebutuhan yang masih berupa dugaan dengan `[ASUMSI]` dan yang menunggu jawaban dengan `[PERLU KONFIRMASI]`.
7. Pisahkan kebutuhan yang disepakati, kebutuhan yang ditolak, dan kebutuhan di luar ruang lingkup (out of scope).

## Struktur / Alur Kerja
1. Tentukan ruang lingkup dan pemangku kepentingan: pemilik proses, pengguna langsung, dan pihak yang terkena dampak.
2. Pilih teknik elisitasi: wawancara (mendalam, terstruktur), observasi (melihat proses nyata), kuesioner (jangkauan luas), dan studi dokumen.
3. Susun pedoman wawancara/kuesioner sebelum turun ke lapangan; uji dulu ke satu responden.
4. Lakukan elisitasi dan catat jawaban apa adanya, jangan langsung ditafsirkan.
5. Kelompokkan hasil menjadi kebutuhan fungsional dan non-fungsional, beri kode, lalu susun user story bila perlu: 'Sebagai <peran>, saya ingin <tujuan>, agar <manfaat>'.
6. Validasi balik ke narasumber (member check) dan minta persetujuan atas daftar kebutuhan final.

## Pemeriksaan Kualitas
- [ ] Setiap kebutuhan punya kode, sumber, dan narasumber yang bisa ditelusuri.
- [ ] Kebutuhan fungsional dan non-fungsional tidak tercampur dalam satu daftar tanpa label.
- [ ] Tidak ada kebutuhan dengan kata sifat tanpa ukuran atau kriteria uji.
- [ ] User story menyebut peran, tujuan, dan manfaat — bukan hanya nama fitur.
- [ ] Penanda `[PERLU KONFIRMASI]` / `[ASUMSI]` yang tersisa sudah didaftar dan dijelaskan.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ "Sistem harus cepat dan mudah digunakan." (tidak bisa diuji, tanpa sumber)
- ✅ "KF-03 — Petugas dapat mencetak laporan bulanan maksimal dalam 2 menit untuk data ≤ 1.000 baris (wawancara Kepala Bagian, [PERLU KONFIRMASI: tanggal wawancara])."

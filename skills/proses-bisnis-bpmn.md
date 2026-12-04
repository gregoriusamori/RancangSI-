# Proses Bisnis BPMN Skill

## Tujuan
Membantu memetakan proses bisnis as-is dan to-be dengan BPMN dan swimlane, serta menemukan bottleneck yang menjadi dasar usulan perbaikan.

## Kapan Digunakan
Pada tahap analisis proses berjalan dan perancangan proses usulan. Dipakai untuk evaluasi sistem, usulan perbaikan, dan Bab analisis pada skripsi/tugas.

## Aturan Utama
1. Selalu buat dua versi bila tujuannya perbaikan: as-is (kondisi nyata saat ini) dan to-be (usulan) — jangan hanya menggambar yang ideal.
2. Gunakan swimlane/pool untuk memisahkan tanggung jawab per peran, tim, atau departemen; satu aktivitas hanya boleh berada di satu lane pemiliknya.
3. Setiap gateway (keputusan) harus punya kondisi yang tertulis pada setiap cabangnya.
4. Bottleneck harus ditunjukkan dengan bukti (waktu tunggu, penumpukan, pengulangan), bukan hanya kesan analis — tandai `[PERLU KONFIRMASI]` bila buktinya belum ada.
5. Nama aktivitas memakai kata kerja + objek dan konsisten dengan activity diagram serta use case untuk proses yang sama.
6. Bedakan event awal, event antara, dan event akhir; setiap pool minimal punya satu event awal dan satu event akhir.

## Struktur / Alur Kerja
1. Petakan as-is dari hasil observasi/wawancara: pool, lane per peran, aktivitas, gateway, dan aliran pesan antar pool.
2. Ukur atau catat titik tunggu, pengulangan, dan serah-terima antar lane sebagai kandidat bottleneck.
3. Susun analisis bottleneck: penyebab, dampak, dan bukti pendukungnya.
4. Rancang to-be: hilangkan/sederhanakan aktivitas yang tidak bernilai tambah, dan jelaskan perubahan per aktivitas.
5. Bandingkan as-is vs to-be dalam tabel perubahan agar pembaca tidak menebak perbedaannya.

## Pemeriksaan Kualitas
- [ ] Setiap aktivitas berada di lane pemilik yang benar.
- [ ] Semua cabang gateway berlabel kondisi.
- [ ] Perbedaan as-is dan to-be terdokumentasi dalam tabel perubahan.
- [ ] Klaim bottleneck punya bukti atau penanda konfirmasi.
- [ ] Istilah proses konsisten dengan diagram lain untuk proses yang sama.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Satu diagram campuran tanpa lane, semua aktivitas ditumpuk atas nama "Admin".
- ✅ Swimlane dengan lane Petugas, Kepala Bagian, dan Sistem; serah-terima antar lane terlihat dan titik tunggu ditandai.

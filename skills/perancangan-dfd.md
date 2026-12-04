# Perancangan DFD Skill

## Tujuan
Membantu menyusun Data Flow Diagram bertingkat — diagram konteks, DFD level 0, dan level 1 — yang seimbang (balanced) antar level.

## Kapan Digunakan
Pada tahap analisis sistem terstruktur, sebagai pasangan atau alternatif UML. Dipakai untuk menunjukkan aliran data, bukan aliran kontrol.

## Aturan Utama
1. DFD menggambarkan aliran data, bukan urutan waktu dan bukan flowchart — jangan gunakan simbol keputusan pada DFD.
2. Diagram konteks hanya punya satu proses (proses 0) yang mewakili seluruh sistem, plus entitas eksternal dan data store utama bila perlu.
3. Setiap proses dinamai kata kerja + objek dan diberi nomor yang konsisten antar level (0, 1.0, 1.1, dan seterusnya).
4. Aliran data yang masuk dan keluar proses induk harus sama dengan gabungan aliran pada diagram anaknya (balancing).
5. Data store hanya boleh diakses lewat proses; entitas eksternal tidak boleh berhubungan langsung dengan data store.
6. Setiap aliran data harus punya nama; panah tanpa label tidak diperbolehkan.

## Struktur / Alur Kerja
1. Susun diagram konteks: satu proses, entitas eksternal, aliran data utama.
2. Uraikan menjadi DFD level 0: proses-proses utama, data store, dan aliran antar proses.
3. Uraikan proses yang kompleks menjadi DFD level 1; berhenti bila proses sudah cukup rinci untuk dijelaskan dalam satu paragraf.
4. Cek balancing tiap level dan cek silang data store dengan entitas pada ERD.

## Pemeriksaan Kualitas
- [ ] Tidak ada panah tanpa label dan tidak ada proses tanpa input atau tanpa output (black hole / miracle).
- [ ] Entitas eksternal tidak terhubung langsung ke data store.
- [ ] Balancing antara level induk dan anak terpenuhi.
- [ ] Nama data store konsisten dengan nama entitas/tabel pada ERD.
- [ ] Nomor proses konsisten dan berurutan.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Entitas `Anggota` menggambar panah langsung ke data store `Buku`.
- ✅ Aliran melewati proses `1.0 Mengelola Peminjaman` terlebih dahulu.

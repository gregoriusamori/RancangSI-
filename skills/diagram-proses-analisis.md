# Diagram Proses & Analisis Skill

## Tujuan
Membantu memilih dan menyusun diagram proses, struktur, dan analisis yang tepat — flowchart, swimlane, SIPOC, Gantt, Venn, mind map/diagram pohon, bagan organisasi, dan fishbone — sesuai pertanyaan yang ingin dijawab.

## Kapan Digunakan
Saat memetakan alur kerja, jadwal proyek, hubungan antar konsep, struktur organisasi, atau akar penyebab masalah. Dipakai bersama, bukan menggantikan, diagram UML/ERD.

## Aturan Utama
1. Pilih diagram dari pertanyaannya: urutan langkah → flowchart; siapa mengerjakan apa → swimlane; batas proses dan pihak terkait → SIPOC; jadwal dan dependensi → Gantt; irisan/perbedaan → Venn; hierarki ide → mind map/pohon; jabatan dan komando → bagan organisasi; akar penyebab → fishbone.
2. Flowchart: gunakan simbol baku — terminator untuk awal/akhir, persegi untuk proses, belah ketupat untuk keputusan, jajar genjang untuk input/output — dan setiap keputusan punya cabang berlabel (Ya/Tidak).
3. Swimlane: satu lane untuk satu peran/tim/departemen; aktivitas yang berpindah lane harus terlihat serah-terimanya. Untuk notasi formal yang lebih kaya, perluas dengan skill proses-bisnis-bpmn.
4. SIPOC selalu lima kolom berurutan: Suppliers, Inputs, Process, Outputs, Customers; proses ditulis ringkas 4–7 langkah tingkat tinggi, bukan rincian flowchart.
5. Gantt: setiap pekerjaan punya durasi, tanggal mulai–selesai, dependensi, dan milestone ditandai khusus; jadwal yang belum disepakati ditandai `[PERLU KONFIRMASI]`.
6. Fishbone: kepala ikan adalah masalah yang terukur; tulang besar memakai kategori 6M (Man, Machine, Method, Material, Measurement, Milieu/Environment) untuk industri atau 4P (People, Process, Policy, Place) untuk layanan/sistem informasi; setiap cabang penyebab harus punya bukti atau penanda konfirmasi.
7. Diagram jaringan/topologi (lihat sub-bab di bawah) menggambarkan perangkat dan hubungan fisik/logis jaringan — bukan aliran data; untuk aliran data gunakan DFD, untuk interaksi objek gunakan UML.

## Struktur / Alur Kerja
1. Tentukan pertanyaan yang ingin dijawab dan pilih jenis diagram dari aturan pertama.
2. Kumpulkan bahan sumbernya (hasil wawancara/observasi untuk proses, jadwal disepakati untuk Gantt, bukti masalah untuk fishbone).
3. Susun diagram mengikuti aturan simbol/kolom jenis tersebut.
4. Beri nomor, judul, dan keterangan gambar, lalu rujuk di teks seperti diagram lainnya.
5. Cek silang dengan diagram terkait: swimlane ↔ BPMN, SIPOC ↔ diagram konteks DFD, fishbone ↔ temuan PIECES.

## Pemeriksaan Kualitas
- [ ] Jenis diagram sesuai dengan pertanyaan yang ingin dijawab.
- [ ] Simbol flowchart baku dan semua cabang keputusan berlabel.
- [ ] SIPOC lengkap lima kolom dan prosesnya tingkat tinggi (4–7 langkah).
- [ ] Gantt memuat durasi, dependensi, dan milestone — bukan hanya daftar tanggal.
- [ ] Kategori fishbone konsisten (6M atau 4P, tidak dicampur tanpa penjelasan) dan penyebabnya berbasis bukti/penanda.
- [ ] Venn hanya dipakai bila irisannya benar-benar bermakna; mind map/pohon punya satu ide utama di pusat/akar.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Fishbone berisi penyebab karangan seperti "kurang semangat" tanpa bukti dan tanpa kategori.
- ✅ Fishbone kategori 4P: Process — validasi ganda menyebabkan antrean; bukti: observasi waktu tunggu `[PERLU KONFIRMASI: hasil pengukuran]`.

## Sub-Bab Tambahan: Diagram Jaringan / Topologi

Diagram jaringan menggambarkan node (server, workstation, router, switch, printer) dan hubungan di antaranya, beserta keterangan media/IP bila relevan. Gunakan topologi yang sesuai fakta (star, bus, ring, mesh, tree), jangan menggambar topologi ideal bila kondisi nyata berbeda — gambar kondisi nyata untuk as-is dan gambar terpisah untuk usulan. Diagram ini melengkapi, bukan menggantikan: diagram UML (skill diagram-uml) untuk perilaku sistem, ERD (skill perancangan-erd) untuk data, dan DFD untuk aliran data.

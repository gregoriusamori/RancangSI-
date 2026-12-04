# Diagram UML Skill

## Tujuan
Membantu menyusun diagram UML — activity, sequence, dan class diagram — yang konsisten satu sama lain dan konsisten dengan use case serta ERD.

## Kapan Digunakan
Pada tahap perancangan sistem berorientasi objek, setelah use case selesai. Juga dipakai untuk memeriksa konsistensi antar diagram pada dokumen yang sudah ada.

## Aturan Utama
1. Satu proses bisnis yang sama harus digambarkan dengan nama aktivitas, pesan, dan kelas yang sama di semua diagram.
2. Activity diagram menggambarkan alur aktivitas dan keputusan; sequence diagram menggambarkan urutan pesan antar objek; class diagram menggambarkan struktur kelas — jangan campur fungsinya.
3. Setiap aktivitas pada activity diagram harus bisa ditelusuri ke satu skenario use case.
4. Setiap pesan pada sequence diagram harus sesuai dengan operasi/metode yang ada (atau akan ditambahkan) pada class diagram.
5. Atribut pada class diagram tidak menggantikan ERD; bila proyek memakai basis data relasional, samakan nama entitas/atribut kunci dengan ERD.
6. Untuk jaringan, lihat sub-bab Diagram Jaringan/Topologi pada skill diagram-proses-analisis — diagram UML tidak menggambarkan topologi jaringan.

## Struktur / Alur Kerja
1. Mulai dari activity diagram untuk setiap use case utama: start, aktivitas, decision, merge, end.
2. Susun sequence diagram untuk skenario utama: aktor, boundary, control, entity, dan pesan berurutan dari atas ke bawah.
3. Susun class diagram: kelas, atribut, metode, relasi (asosiasi, agregasi, komposisi, generalisasi), dan multiplisitas.
4. Lakukan cek konsistensi tiga arah: use case ↔ activity ↔ sequence ↔ class.
5. Catat setiap ketidakkonsistenan yang ditemukan sebagai daftar perbaikan, bukan diam-diam diubah di satu diagram saja.

## Pemeriksaan Kualitas
- [ ] Nama aktivitas, pesan, dan kelas konsisten di semua diagram.
- [ ] Setiap decision pada activity diagram punya minimal dua cabang berlabel.
- [ ] Sequence diagram tidak memanggil metode yang tidak ada pada class diagram.
- [ ] Multiplisitas terisi pada relasi class diagram yang penting.
- [ ] Diagram jaringan/topologi, bila dibutuhkan, dibuat terpisah dan dirujuk silang — bukan dicampur ke UML.

## Jika Informasi Tidak Tersedia
Jangan mengarang. Tandai bagian yang belum jelas dengan `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan ke pengguna/narasumber, dan `[ASUMSI]` untuk dugaan sementara yang ditulis secara eksplisit beserta alasannya. Jelaskan informasi apa yang kurang, siapa yang paling tepat mengonfirmasinya, dan jangan nyatakan bagian itu selesai sebelum penandanya dilepas atau diterima secara tertulis.

## Contoh
- ❌ Activity diagram menyebut "Verifikasi Berkas", sequence diagram menyebut "Cek Dokumen" untuk proses yang sama.
- ✅ Keduanya memakai istilah yang sama persis: "Verifikasi Berkas".

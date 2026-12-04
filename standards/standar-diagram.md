# Standar Diagram

Standar ini berlaku untuk semua diagram di RancangSI. Prinsip umum: satu diagram menjawab satu pertanyaan, setiap elemen bernama, dan diagram yang menggambarkan hal yang sama harus konsisten satu sama lain.

## Prinsip Umum
1. Setiap diagram punya nomor, judul, dan keterangan (misalnya Gambar 3.1) dan dirujuk di teks.
2. Gunakan simbol baku jenis diagramnya; jangan mencampur simbol antar jenis diagram.
3. Istilah pada diagram harus sama persis dengan istilah di teks, use case, ERD, dan kamus data.
4. Diagram as-is menggambarkan kondisi nyata, bukan kondisi ideal.

## UML
Activity: start/end, aktivitas kata kerja + objek, decision bercabang berlabel. Sequence: pesan sesuai metode pada class diagram. Class: atribut, metode, relasi, dan multiplisitas.

## DFD
Satu proses pada diagram konteks; balancing antar level; entitas eksternal tidak terhubung langsung ke data store; semua panah berlabel.

## ERD
Entitas kata benda tunggal, primary key wajib, kardinalitas tertulis, relasi M:N diselesaikan, hasil minimal 3NF.

## BPMN & Swimlane
Pool untuk organisasi/peserta, lane untuk peran/tim/departemen; satu aktivitas satu lane; gateway bercabang berlabel kondisi; bedakan as-is dan to-be.

## Flowchart
Terminator (awal/akhir), proses (persegi panjang), keputusan (belah ketupat, cabang Ya/Tidak), input/output (jajar genjang), dokumen, dan konektor. Alur utama dari atas ke bawah / kiri ke kanan secara konsisten.

## SIPOC
Lima kolom berurutan Suppliers–Inputs–Process–Outputs–Customers; proses tingkat tinggi 4–7 langkah; batas proses dicatat di bawah tabel.

## Bagan Gantt
Setiap pekerjaan: durasi, mulai, selesai, dependensi, penanggung jawab. Milestone berdurasi nol dan ditandai khusus. Jalur kritis disebutkan.

## Diagram Venn
Dua–tiga himpunan maksimal agar terbaca; label setiap daerah irisan; hanya dipakai bila irisan/perbedaan benar-benar dianalisis di teks.

## Mind Map & Diagram Pohon
Mind map: satu ide utama di pusat, cabang utama, lalu sub-cabang; kata kunci singkat, bukan kalimat panjang. Diagram pohon: hierarki tegas dari akar ke daun, satu induk per simpul (kecuali dinyatakan lain).

## Bagan Organisasi
Kotak jabatan (bukan nama orang sebagai struktur, nama boleh sebagai keterangan), garis komando tegas untuk atasan–bawahan, garis putus-putus untuk hubungan koordinasi/fungsional, dan keterangan garis dilampirkan.

## Fishbone (Ishikawa)
Kepala ikan = masalah terukur. Kategori konsisten: 6M (Man, Machine, Method, Material, Measurement, Milieu) untuk industri/manufaktur, atau 4P (People, Process, Policy, Place) untuk layanan dan sistem informasi. Setiap penyebab punya bukti atau penanda `[PERLU KONFIRMASI]`.

## Diagram Jaringan / Topologi
Node dan hubungan digambar sesuai kondisi nyata (star/bus/ring/mesh/tree), keterangan perangkat dan media dicantumkan; diagram usulan dibuat terpisah dari diagram kondisi berjalan.

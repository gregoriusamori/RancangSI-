# Contributing to RancangSI

Terima kasih sudah mau berkontribusi. RancangSI hidup dari aturan yang teruji di proyek dan tugas nyata.

## Cara Berkontribusi

1. Fork repository ini, buat branch dari `main`: `git checkout -b skill/nama-skill-baru`
2. Buat / ubah file Markdown.
3. Pastikan file lolos cek mandiri di bawah.
4. Buka Pull Request dengan penjelasan: masalah apa yang diselesaikan aturan ini?

## Standar Sebuah Skill

Setiap file di `skills/` WAJIB punya struktur ini, urut (8 bagian):

1. `# <Nama> Skill` — judul
2. `## Tujuan` — 1–3 kalimat, apa hasil yang dijanjikan skill ini
3. `## Kapan Digunakan` — pemicu / jenis tugasnya
4. `## Aturan Utama` — bernomor, imperatif, bisa diuji (bukan nasihat umum)
5. `## Struktur / Alur Kerja` — langkah atau kerangka kerja
6. `## Pemeriksaan Kualitas` — checklist `- [ ]` yang bisa dicentang
7. `## Jika Informasi Tidak Tersedia` — perilaku saat sumber kosong: tandai `[PERLU KONFIRMASI]` / `[ASUMSI]`, jangan mengarang
8. `## Contoh` — minimal satu contoh singkat baik vs buruk, atau tautan ke `examples/`

Saat ini RancangSI memiliki 12 skill yang mengikuti standar ini; skill baru menambah jumlah tersebut dan wajib didaftarkan di tabel skill pada `README.md`.

## Aturan Penulisan File

- Bahasa utama: Bahasa Indonesia baku. Istilah teknis boleh tetap Inggris jika itu istilah bakunya.
- Satu aturan = satu kalimat imperatif. Hindari aturan ganda dalam satu nomor.
- Jangan menulis aturan yang tidak bisa diverifikasi ("buatlah diagram yang bagus" ❌ → "setiap keputusan pada flowchart punya cabang berlabel Ya/Tidak" ✅).
- Contoh harus fiktif atau dari domain publik — jangan memasukkan data pribadi / dokumen rahasia.
- Diagram mengikuti `standards/standar-diagram.md` dan penamaan mengikuti `standards/standar-penamaan.md`.

## Yang Tidak Diterima

- Aturan yang mendorong mengarang kebutuhan, data, atau hasil evaluasi.
- Template yang berisi klaim faktual tanpa sumber (template hanya berisi kerangka + penanda).
- Salinan mentah dari buku / standar berhak cipta (parafrasekan prinsipnya, cantumkan sumbernya).

## Melaporkan Masalah

Buka Issue dengan: file yang bermasalah, aturan yang keliru/ambigu, dan contoh kasus nyatanya.

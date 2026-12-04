# RancangSI — Kumpulan Skill Analisis & Perancangan Sistem Informasi

> **RancangSI bukan aplikasi. RancangSI adalah kumpulan aturan, skill, dan template analisis & perancangan sistem informasi dalam format Markdown (`.md`) yang bisa dipakai oleh AI assistant, AI agent, maupun manusia — supaya kebutuhan tidak dikarang, diagram konsisten satu sama lain, dan hasil analisis bisa dipertanggungjawabkan.**

Pasangan dari [AntiWriter](https://github.com/gregoriusamori/antiwriter) (skill penulisan). Open source di bawah lisensi MIT.

---

## Kenapa RancangSI?

AI dan analis pemula sama-sama sering:

- mengarang kebutuhan pengguna yang tidak pernah diminta,
- mencampur kebutuhan fungsional dan non-fungsional,
- membuat diagram yang istilahnya berbeda-beda antar gambar,
- menyimpulkan evaluasi sistem tanpa bukti,
- menggambar proses ideal (to-be) tanpa pernah memetakan kondisi nyata (as-is).

RancangSI adalah lapisan instruksinya: **sumber dulu, baru analisis; satu istilah untuk satu konsep di semua diagram.**

## Tiga Lapisan RancangSI

| Lapisan | Isi | Folder |
|---|---|---|
| 1. Standards | Standar diagram, penamaan, dokumentasi, dan gerbang kualitas | `standards/` |
| 2. Skills | Instruksi khusus per tugas analisis/perancangan | `skills/` |
| 3. Templates | Kerangka dokumen siap pakai | `templates/` |

Ditambah `examples/` (contoh baik vs buruk) dan `adapters/` (cara memasang di tiap platform).

## Isi Repository

### Skills — `skills/` (12 skill)

| Skill | Fungsi |
|---|---|
| [pengumpulan-kebutuhan.md](skills/pengumpulan-kebutuhan.md) | Elisitasi kebutuhan: wawancara, observasi, kuesioner, fungsional/non-fungsional, user story |
| [diagram-use-case.md](skills/diagram-use-case.md) | Aktor, use case, skenario utama/alternatif, include/extend |
| [diagram-uml.md](skills/diagram-uml.md) | Activity, sequence, class diagram dan konsistensi antar diagram |
| [perancangan-erd.md](skills/perancangan-erd.md) | Entitas, relasi, kardinalitas, normalisasi 1NF–3NF, kamus data |
| [perancangan-dfd.md](skills/perancangan-dfd.md) | Diagram konteks, DFD level 0/1, balancing antar level |
| [proses-bisnis-bpmn.md](skills/proses-bisnis-bpmn.md) | Proses as-is vs to-be, swimlane, gateway, bottleneck |
| [evaluasi-pieces.md](skills/evaluasi-pieces.md) | Evaluasi Performance, Information, Economics, Control, Efficiency, Service |
| [pembuatan-prototipe.md](skills/pembuatan-prototipe.md) | Prototipe low-fi/high-fi, iterasi, validasi ke pengguna |
| [pengujian-blackbox.md](skills/pengujian-blackbox.md) | Equivalence partitioning, boundary value, tabel kasus uji |
| [evaluasi-sus.md](skills/evaluasi-sus.md) | Kuesioner SUS 10 butir, hitung skor 0–100, interpretasi dan batasnya |
| [perancangan-alur-kerangka.md](skills/perancangan-alur-kerangka.md) | Kerangka teori, alur penelitian, alur pembangunan sistem, penomoran gambar |
| [diagram-proses-analisis.md](skills/diagram-proses-analisis.md) | Flowchart, swimlane, SIPOC, Gantt, Venn, mind map/pohon, bagan organisasi, fishbone, jaringan |

### Templates — `templates/`

[dokumen-kebutuhan.md](templates/dokumen-kebutuhan.md) · [skenario-use-case.md](templates/skenario-use-case.md) · [kamus-data.md](templates/kamus-data.md) · [kasus-uji.md](templates/kasus-uji.md) · [laporan-evaluasi.md](templates/laporan-evaluasi.md) · [sipoc.md](templates/sipoc.md) · [gantt.md](templates/gantt.md)

### Standards — `standards/`

[standar-diagram.md](standards/standar-diagram.md) · [standar-penamaan.md](standards/standar-penamaan.md) · [standar-dokumentasi-sistem.md](standards/standar-dokumentasi-sistem.md) · [gerbang-kualitas-sistem.md](standards/gerbang-kualitas-sistem.md)

### Examples — `examples/`

[contoh-baik.md](examples/contoh-baik.md) · [contoh-buruk.md](examples/contoh-buruk.md)

## Cara Pakai Cepat (30 detik)

1. Pilih skill sesuai tugas, misalnya `skills/perancangan-erd.md`.
2. Berikan isi file itu ke AI assistant sebagai instruksi, bersama bahan sumbermu (hasil wawancara, dokumen, data).
3. Minta AI mengikuti **Aturan Utama**, **Alur Kerja**, dan **Pemeriksaan Kualitas** di file tersebut.
4. Sebelum selesai, minta AI menjalankan cek konsistensi terhadap diagram dan dokumen lain yang terkait.

Contoh prompt:

```text
Ikuti skills/pengumpulan-kebutuhan.md dan standards/standar-penamaan.md.
Susun kebutuhan fungsional dan non-fungsional dari transkrip wawancara berikut: [tempel transkrip].
Jangan mengarang kebutuhan. Tandai [PERLU KONFIRMASI] untuk hal yang belum jelas
dan [ASUMSI] untuk dugaan sementara beserta alasannya.
```

Contoh prompt lanjutan:

```text
Ikuti skills/diagram-proses-analisis.md.
Buat tabel SIPOC dan fishbone 4P untuk proses berikut: [jelaskan proses dan buktinya].
```

## Prinsip Inti (berlaku di semua skill)

1. **Jangan mengarang kebutuhan pengguna.** Kebutuhan yang tidak ada sumbernya = tidak ditulis sebagai kebutuhan.
2. **Bedakan kebutuhan fungsional dan non-fungsional** — dan tulis keduanya dalam kalimat yang bisa diuji.
3. **Setiap diagram harus konsisten satu sama lain:** istilah, nama proses, dan data yang sama di use case, UML, DFD, ERD, dan BPMN.
4. **Kondisi nyata (as-is) sebelum usulan (to-be).** Jangan menggambar yang ideal tanpa memetakan yang berjalan.
5. **Setiap temuan evaluasi butuh bukti** — wawancara, observasi, atau dokumen yang bisa ditelusuri.
6. **Jika informasi tidak tersedia: tandai, jangan tutupi.** Gunakan penanda `[PERLU KONFIRMASI]` untuk hal yang harus ditanyakan, dan `[ASUMSI]` untuk dugaan sementara yang ditulis eksplisit beserta alasannya.

## Kompatibilitas Platform

RancangSI adalah Markdown murni — format pemanggilan tiap platform berbeda, intinya sama: jadikan file skill sebagai instruksi konteks.

| Platform | Cara singkat | Panduan |
|---|---|---|
| Claude Code | Salin skill ke `.claude/skills/` atau rujuk dari `CLAUDE.md` | [adapters/claude-code.md](adapters/claude-code.md) |
| Cursor | Salin ke `.cursor/rules/` sebagai `.mdc` | [adapters/cursor.md](adapters/cursor.md) |
| GitHub Copilot | Rujuk dari `.github/copilot-instructions.md` | [adapters/github-copilot.md](adapters/github-copilot.md) |
| Agent lain | Lampirkan / salin isi skill ke custom instructions | [adapters/generic-agent.md](adapters/generic-agent.md) |

## Berkontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md). Kontribusi paling berharga: skill baru, perbaikan aturan, contoh nyata, dan adaptasi platform.

## Lisensi

MIT — lihat [LICENSE](LICENSE). Bebas dipakai, dimodifikasi, dan dibagikan, termasuk untuk keperluan komersial, dengan mencantumkan lisensi ini.

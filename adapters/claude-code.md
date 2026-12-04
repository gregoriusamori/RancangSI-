# Adapter: Claude Code

1. Salin skill yang dibutuhkan ke `.claude/skills/<nama-skill>/SKILL.md`, atau
2. Cara cepat: tambahkan ke `CLAUDE.md` proyek: "Untuk tugas analisis & perancangan sistem, ikuti aturan di `rancangsi/skills/` dan `rancangsi/standards/` yang relevan."
3. Panggil eksplisit di prompt: "Gunakan skill pengumpulan-kebutuhan + diagram-use-case."

Prinsipnya sama di semua platform: jadikan file skill RancangSI sebagai instruksi konteks, berikan bahan sumbernya (hasil wawancara, dokumen, data), dan minta pemeriksaan kualitas di akhir.

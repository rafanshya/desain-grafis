# Desain Grafis

Skill Codex berbahasa Indonesia untuk membuat poster, feed dan carousel Instagram, serta banner. Satu brief bisa digunakan untuk beberapa ukuran dengan komposisi yang disesuaikan untuk tiap media.

## Contoh penggunaan

> $desain-grafis Buat poster digital untuk pameran foto “Kota Selepas Hujan”. Gunakan foto terlampir, judul besar, dan warna biru gelap. Sisakan ruang untuk tanggal dan tempat yang belum dikonfirmasi.

> $desain-grafis Adaptasi poster tadi menjadi feed 1080 × 1350 px dan banner 1920 × 600 px. Pertahankan judul dan warna. Ekspor masing-masing sebagai PNG.

> $desain-grafis Buat carousel 5 slide tentang cara merawat tanaman indoor. Gunakan ilustrasi botani dengan latar krem. Satu tip per slide setelah sampul.

## Pemasangan

Di PowerShell, jalankan perintah berikut untuk memasang skill ke lokasi default Codex jika folder tujuan belum ada.

```powershell
git clone https://github.com/rafanshya/desain-grafis.git "$HOME/.codex/skills/desain-grafis"
```

Jika memakai CODEX_HOME khusus, gunakan folder skills di dalamnya. Buka sesi Codex baru dan panggil `$desain-grafis`. Kemampuan membuat dan mengekspor gambar bergantung pada alat yang tersedia dalam sesi tersebut.

## Pengembangan

Ubah [SKILL.md](SKILL.md) untuk memperbarui alur desain dan [agents/openai.yaml](agents/openai.yaml) untuk memperbarui tampilan skill di Codex. Uji dengan satu brief dalam dua rasio. Bandingkan keterbacaan judul, ketepatan teks, dan proporsi aset pada kedua hasil.

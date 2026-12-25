# Desain Grafis

Panduan berbahasa Indonesia untuk membuat poster, feed Instagram, carousel, dan banner bersama asisten AI. Pilih cara pakai sesuai fitur yang tersedia di aplikasi kamu.

**[Buka instruksi siap salin](https://raw.githubusercontent.com/rafanshya/desain-grafis/main/SKILL.md)** · **[Unduh ZIP](https://github.com/rafanshya/desain-grafis/archive/refs/heads/main.zip)**

## Coba langsung di chat

1. Buka instruksi di atas dan salin mulai dari judul **# Desain grafis** sampai akhir. Jika aplikasi bisa membaca lampiran, kamu juga bisa mengunggah [SKILL.md](SKILL.md).
2. Tempel instruksi di chat, lalu tambahkan permintaan seperti contoh ini.

> Ikuti panduan Desain Grafis. Buat poster es kopi susu aren untuk feed Instagram 4:5. Judulnya “Jeda Dulu.” dan ajakannya “Yuk, ngopi!”. Tampilkan gelas berembun dengan cahaya sore, tipografi retro, warna krem dan cokelat, serta aksen jingga. Jangan tambahkan harga atau diskon.

3. Untuk mencoba format lain, lanjutkan di percakapan yang sama.

> Adaptasi poster tadi menjadi banner 1920 × 600 px. Pindahkan gelas ke kanan dan susun tulisan di kiri. Pertahankan warna dan teks asli.

Jika aplikasi menyediakan instruksi proyek, simpan panduan di sana agar bisa digunakan kembali. Di chat biasa kamu tidak perlu mengetik perintah khusus.

## Hasil yang bisa kamu dapatkan

| Kemampuan asisten | Hasil |
| --- | --- |
| Membuat gambar | Poster atau visual sesuai brief dan format yang didukung |
| Menulis kode SVG | Desain vektor yang bisa disimpan sebagai file .svg untuk ilustrasi atau tipografi |
| Menjawab lewat teks | Naskah, tata letak, palet warna, arahan tipografi, dan prompt untuk generator gambar |

Kualitas dan format ekspor bergantung pada aplikasi. Periksa kembali ejaan, angka, logo, dan ukuran sebelum menerbitkan hasil.

## Pasang di aplikasi yang mendukung Agent Skills

Skill mengikuti [spesifikasi Agent Skills](https://agentskills.io/specification). Ekstrak ZIP, ubah nama folder desain-grafis-main menjadi `desain-grafis`, lalu tempatkan folder tersebut di direktori skill aplikasi. Pastikan struktur akhirnya `desain-grafis/SKILL.md`. Jika aplikasi memiliki menu impor, ikuti format impor aplikasi itu.

Untuk pengguna Git, jalankan perintah ini dari direktori skill aplikasi jika folder tujuan belum ada.

```sh
git clone https://github.com/rafanshya/desain-grafis.git desain-grafis
```

Di Codex, kamu juga bisa memanggil `$desain-grafis` setelah pemasangan. [agents/openai.yaml](agents/openai.yaml) hanya mengatur tampilan di Codex. Seluruh instruksi desain ada di [SKILL.md](SKILL.md).

## Mengembangkan panduan

Ubah SKILL.md lalu coba brief kopi di atas dalam kedua rasio. Periksa apakah gelas tetap proporsional, judul mudah dibaca, dan tidak ada promo tambahan. Untuk menguji mode teks, minta asisten memberikan arahan produksi saja dan periksa apakah prompt gambar memisahkan ruang visual dari teks poster.

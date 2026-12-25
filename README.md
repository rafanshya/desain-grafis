# Desain Grafis

Panduan berbahasa Indonesia untuk merancang poster, feed Instagram, carousel, banner, kemasan, infografik, serta UI/UX bersama asisten AI.

**[Buka instruksi siap salin](https://raw.githubusercontent.com/rafanshya/desain-grafis/main/SKILL.md)** · **[Unduh ZIP](https://github.com/rafanshya/desain-grafis/archive/refs/heads/main.zip)**

## Perpustakaan desain

Ada 53 pin Pinterest unik dalam 14 tema, 15 proyek Behance dari 11 negara, serta 5 contoh pilihan publik. Setiap bagian menghubungkan pengamatan dengan keputusan desain dan cara menguji hasilnya. Tautan mengarah ke sumber. Gambar pihak lain tidak disertakan.

| Panduan | Isi |
| --- | --- |
| [Poster dan ilustrasi](references/poster-ilustrasi.md) | Anime, festival, olahraga, fashion, wisata |
| [UI dan UX](references/ui-ux.md) | Landing page, situs anime, aplikasi, toko online |
| [Instagram dan promosi](references/instagram.md) | Feed, carousel dan sampul, promosi makanan dan minuman |
| [Kemasan dan infografik](references/kemasan-data.md) | Varian produk, grafik, materi edukasi |
| [Proyek internasional](references/internasional.md) | Amerika, Eropa, Asia dan penerapan lintas media |
| [Mengapa orang tertarik?](references/riset.md) | Pilihan publik, reaksi Pinterest, batas data, dan cara membandingkan desain |

## Coba langsung di chat

1. Buka instruksi di atas dan salin mulai dari judul **# Desain grafis** sampai akhir. Jika aplikasi bisa membaca lampiran, kamu juga bisa mengunggah [SKILL.md](SKILL.md).
2. Tempel instruksi di chat, lalu tambahkan permintaan seperti contoh ini.

> Ikuti panduan Desain Grafis. Buat poster es kopi susu aren untuk feed Instagram 4:5. Judulnya “Jeda Dulu.” dan ajakannya “Yuk, ngopi!”. Tampilkan gelas berembun dengan cahaya sore, tipografi retro, warna krem dan cokelat, serta aksen jingga. Jangan tambahkan harga atau diskon.

3. Untuk mencoba format lain, lanjutkan di percakapan yang sama.

> Adaptasi poster tadi menjadi banner 1920 × 600 px. Pindahkan gelas ke kanan dan susun tulisan di kiri. Pertahankan warna dan teks asli.

Jika aplikasi menyediakan instruksi proyek, simpan panduan di sana agar bisa digunakan kembali. Di chat biasa kamu tidak perlu mengetik perintah khusus.

Untuk memakai contoh lengkap di chat, lampirkan juga berkas tema pilihan dari folder `references`. Jika hanya menempelkan SKILL.md, panduan inti tetap bisa digunakan.

### Contoh lintas tema

> Rancang beranda katalog komik orisinal bertema anime. Tampilkan ilustrasi karakter tanpa menghalangi pencarian. Tunjukkan versi desktop dan ponsel, termasuk saat pencarian kosong.

> Buat seri festival film untuk tiga kota. Pertahankan posisi jadwal, variasikan ilustrasi tiap kota, lalu adaptasi edisi pertama menjadi carousel Instagram. Tandai detail acara yang belum tersedia.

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

Simpan keputusan inti di SKILL.md dan contoh tematik di references/. Saat menambah referensi, catat tautan, waktu tinjauan, apa yang terlihat dan cara mengujinya. Perbarui hitungan berdasarkan ID pin unik. Pisahkan angka reaksi dari dugaan alasan orang menyukai karya.

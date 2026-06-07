# Case Study - Besemah Coffee CMS

## Latar Belakang

Banyak UMKM kopi lokal membutuhkan website yang terlihat profesional, tetapi tetap mudah dikelola tanpa harus mengubah kode. Besemah Coffee CMS dibuat untuk menjawab kebutuhan tersebut dengan menggabungkan website publik dan admin panel sederhana.

Website ini menonjolkan produk kopi, cerita brand, testimoni, galeri, dan jalur pemesanan langsung melalui WhatsApp.

## Tujuan Project

- Membuat website UMKM kopi yang siap dipresentasikan secara online.
- Menyediakan CMS admin agar pemilik usaha bisa mengelola konten.
- Membuat katalog produk yang rapi dan mudah dibuka dari desktop maupun mobile.
- Menyediakan SEO dasar agar website lebih siap diindeks mesin pencari.
- Mengarahkan pemesanan ke WhatsApp agar alur bisnis tetap sederhana.

## Solusi

Project dibuat menggunakan CodeIgniter 4 dengan struktur MVC. Konten utama disimpan di database dan dapat dikelola melalui admin panel.

Pengunjung dapat melihat produk, membaca profil brand, melihat galeri/testimoni, lalu menghubungi pemilik usaha melalui tombol WhatsApp atau form kontak.

## Fitur Yang Dibangun

- Public website responsive
- Admin CMS
- Manajemen produk dan kategori
- Manajemen galeri dan testimoni
- Manajemen halaman informasi
- Form kontak
- SEO dasar
- Sitemap dinamis
- Audit log admin
- Backup database
- Health check

## Tantangan Teknis

### Deployment PHP di Vercel

CodeIgniter 4 adalah aplikasi PHP yang biasanya berjalan di hosting PHP/MySQL. Untuk kebutuhan demo, project dibuat bisa berjalan di Vercel menggunakan PHP runtime.

Karena Vercel bersifat serverless dan filesystem tidak permanen, project menyediakan fallback SQLite sementara agar demo tetap bisa dibuka tanpa database eksternal.

### Database Production

Database permanen idealnya memakai MySQL/MariaDB di hosting yang bisa diakses aplikasi. Untuk demo saat ini, koneksi MySQL cPanel dari Vercel belum dipakai karena remote MySQL hosting tidak terbuka untuk koneksi Vercel.

Solusi production yang disarankan:

- deploy langsung ke hosting cPanel/PHP-MySQL, atau
- gunakan database eksternal yang mendukung koneksi dari Vercel.

## Hasil

Website sudah berhasil berjalan live di Vercel:

```text
https://besemah-coffee-ci4.vercel.app
```

Halaman utama, katalog produk, kontak, login admin, dan sitemap sudah dapat diakses.

## Nilai Portfolio

Project ini menunjukkan kemampuan membangun:

- website bisnis kecil
- CMS custom
- backend PHP MVC
- database-driven content
- SEO dasar
- deployment demo
- dokumentasi project

Project ini cocok ditampilkan sebagai portfolio web developer untuk kategori website UMKM, CMS custom, dan katalog produk.

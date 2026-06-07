# Security and Public Repository Notes

Repository ini dibuat sebagai portfolio public, bukan distribusi source code lengkap.

## Jangan Masukkan File Ini ke Repo Public

- `.env`
- `.env.local`
- credential database
- password admin production
- token Vercel
- token hosting
- credential SMTP
- SQL import berisi data sensitif
- file backup database production
- source code lengkap template komersial

## Praktik Aman

- Simpan source code asli di repository private.
- Gunakan repo public hanya untuk dokumentasi, screenshot, dan link demo.
- Jangan menampilkan password admin demo di README public.
- Jika credential pernah dibagikan lewat chat atau screenshot, rotate/ganti credential tersebut.
- Jika ingin menjual template, berikan akses source hanya ke pembeli melalui private repository atau file ZIP terkontrol.

## Demo Admin

Akses admin CMS sebaiknya diberikan hanya berdasarkan permintaan. Jika demo admin dibuat public, gunakan akun khusus demo dengan data dummy dan reset berkala.

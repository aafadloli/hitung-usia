# Hitung Umur (PWA)

Tanpa login, langsung dibuka. Ringan: satu file HTML tanpa library.

## Struktur
```
public/      -> dipublikasikan Netlify (index.html, sw.js, manifest, ikon)
netlify.toml -> folder publish + header
```

## Deploy (sama seperti Cek Data Sukamaju)
1. Buat repo baru di GitHub, unggah isi folder ini.
2. Netlify > Add new site > Import from Git > pilih repo. Publish directory: `public` (sudah diatur di netlify.toml), build command kosong.
3. Setiap commit ke GitHub, Netlify deploy otomatis.

## Memperbarui aplikasi
Jika `index.html`, ikon, atau manifest berubah, naikkan `VERSI` di `public/sw.js` (v1 -> v2). Pengguna akan melihat tombol "Muat ulang".

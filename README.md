# BKE App

Halaman pembuka aplikasi web PT Bangun Karya Energi.

`index.html` menampilkan aplikasi Google Apps Script BKE memenuhi seluruh layar, sehingga banner Google dan celah kosong di bawah menu tidak muncul.

- Aplikasi (Apps Script): https://script.google.com/macros/s/AKfycbzPtV8hT5pqsh1KvE4rOlv_k-BGDVpT2HRdDIGY91MijMXO4ri5IURNovD5yhu9Z70P6Q/exec
- Alamat utama: **https://app.bke.co.id** (Cloudflare Worker `webapp-bke` mengambil file dari repo ini; adm-bke.my.id dialihkan ke sana).
- PWA: `manifest.webmanifest`, `sw.js`, dan ikon `icon-*.png` membuat aplikasi bisa dipasang di layar utama HP.
- Kode aplikasi dan database tidak disimpan di repo ini. Repo ini hanya berisi halaman pembuka.

## Memasang GitHub Pages

1. Unggah `index.html` dan `README.md` ke repo ini.
2. Buka **Settings → Pages**.
3. Di **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1–2 menit. Alamatnya muncul di bagian atas halaman Pages, misalnya `https://<akun>.github.io/bke-app/`.

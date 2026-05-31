# Dashboard Monitoring pH Tanah Berbasis IoT

Aplikasi web statis HTML dan CSS untuk menampilkan data monitoring pH tanah, suhu tanah, dan kelembaban tanah dari prototype IoT berbasis ESP32 NodeMCU.

## Fitur

- Dashboard ringkasan data monitoring tanah.
- Statistik pH, suhu, dan kelembaban tanah.
- Visualisasi sederhana menggunakan HTML dan CSS.
- Tabel data monitoring lengkap.
- Siap diunggah ke GitHub.
- Siap deploy ke Vercel sebagai static site.

## Struktur File

```text
monitoring-ph-tanah-vercel/
├── index.html
├── style.css
├── vercel.json
├── package.json
├── .gitignore
├── .nojekyll
└── README.md
```

## Cara Menjalankan Lokal

Cukup buka file `index.html` di browser.

Atau jalankan dengan server lokal:

```bash
npm install
npm run dev
```

## Cara Upload ke GitHub

```bash
git init
git add .
git commit -m "Initial commit dashboard monitoring pH tanah"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPOSITORY.git
git push -u origin main
```

Ganti `USERNAME` dan `NAMA-REPOSITORY` sesuai akun GitHub dan nama repository yang dibuat.

## Cara Deploy ke Vercel

1. Login ke https://vercel.com.
2. Pilih **Add New Project**.
3. Import repository GitHub yang berisi proyek ini.
4. Pada bagian framework, pilih **Other** atau biarkan otomatis.
5. Build command boleh dikosongkan.
6. Output directory biarkan kosong atau isi `.`.
7. Klik **Deploy**.

## Catatan

Karena proyek ini adalah HTML dan CSS murni, Vercel dapat langsung mempublikasikan file `index.html` dari root repository tanpa proses build khusus.

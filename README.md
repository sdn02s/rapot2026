# Aplikasi Rapot Sekolah Dasar (SD) — Website

Aplikasi rapot untuk Guru Kelas 1–6, Guru PJOK, Guru Bahasa Inggris, dan Guru Pendidikan Agama (Islam, Budha, Kristen).
Setiap guru login dengan **PIN 4 digit** sendiri, sehingga data tiap guru tidak tercampur walau dibuka dari satu link yang sama.

## Cara Deploy ke GitHub Pages

1. Buka **GitHub.com** → login → klik **New repository**.
2. Nama repository bebas, contoh: `rapot-sd`. Pilih **Public**. Klik **Create repository**.
3. Di halaman repository, klik **uploading an existing file** (atau menu **Add file → Upload files**).
4. **Upload SEMUA isi ZIP ini** (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, .nojekyll, README.md).
   Jangan upload file ZIP-nya — upload isinya.
5. Klik **Commit changes**.
6. Buka **Settings → Pages**. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
   Branch: **main**, Folder: **/ (root)**. Klik **Save**.
7. Tunggu 1–2 menit. Buka link: `https://NAMA-GITHUB-KAMU.github.io/rapot-sd/`

## Cara Pakai (untuk Guru)

1. Buka link website.
2. Klik **+ Tambah Guru Baru**, isi Nama Guru, Nama Sekolah, NIP, Kelas, Tahun Ajaran, Semester, dan buat **PIN 4 digit**. Klik **+ Tambah Guru & Jadikan Aktif**.
3. Guru PJOK / Bahasa Inggris / Agama: centang **"Buat untuk Kelas 1–6 sekaligus"** — sekali simpan langsung terbentuk 6 data kelas. Pindah kelas dengan tombol **Pindah Kelas** di bawah judul.
4. Setelah selesai, klik **Keluar**. Guru lain masuk dengan memilih namanya dan memasukkan PIN-nya sendiri.

## Penting

- Data tersimpan di **browser perangkat** yang membuka link (localStorage). Tiap HP/laptop punya data sendiri.
- Untuk pindah perangkat: di perangkat lama pakai **Export JSON**, di perangkat baru pakai **Import JSON**.
- Untuk update aplikasi: upload ulang `index.html` (timpa file lama), lalu refresh halaman.
- Jangan ganti nama file `index.html` — GitHub Pages membuka file itu sebagai halaman utama.

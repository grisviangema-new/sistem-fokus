# Sistem Fokus Harian: cara install di HP

Aplikasi ini adalah PWA (aplikasi web yang bisa di-install). Setelah di-install, aplikasinya punya ikon di layar utama, terbuka tanpa bilah browser, dan **bisa dipakai tanpa internet**. Internet hanya dibutuhkan sekali, saat pertama kali membukanya untuk di-install.

Supaya bisa di-install, file-file ini harus diunggah sekali ke hosting yang memakai HTTPS. Cara gratis yang paling mudah adalah GitHub Pages.

## 1. Unggah ke GitHub Pages (sekali saja, ± 10 menit)

1. Buka github.com, login, lalu klik **New repository**. Beri nama `sistem-fokus` dan pilih **Public**.
2. Klik **uploading an existing file**, lalu seret semua isi folder ini: `index.html`, `manifest.webmanifest`, `sw.js`, dan ketiga file `icon-*.png`. Klik **Commit changes**.
3. Buka **Settings → Pages**. Di bagian *Branch* pilih `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu 1–2 menit sampai alamatnya muncul, misalnya `https://namaanda.github.io/sistem-fokus/`.

Atau, lewat Git di laptop:

```bash
cd sistem-fokus-pwa
git init && git add . && git commit -m "Sistem Fokus"
git branch -M main
git remote add origin https://github.com/NAMAANDA/sistem-fokus.git
git push -u origin main
```

Setelah itu aktifkan Pages seperti langkah 3.

## 2. Install di HP

**Android (Chrome):**
1. Buka alamat tadi di Chrome.
2. Ketuk menu **⋮**, lalu pilih **Install aplikasi** atau **Tambahkan ke layar utama**.
3. Ikon "Sistem Fokus" akan muncul di layar utama. Coba matikan data dan Wi-Fi, lalu buka aplikasinya; seharusnya tetap jalan.

**iPhone (Safari):**
1. Buka alamat tadi di Safari.
2. Ketuk tombol **Bagikan**, lalu pilih **Tambah ke Layar Utama**.

## 3. Penting: data dan cadangan

- Data hanya tersimpan **di HP ini**. Tidak ada server dan tidak tersinkron ke perangkat lain.
- Buka tab **Tinjauan** lalu ketuk **Unduh cadangan** seminggu sekali, misalnya setelah tinjauan hari Minggu. Simpan file `.json`-nya di Google Drive atau laptop.
- Data akan hilang kalau Anda menghapus aplikasi, menghapus data Chrome, atau ganti HP. Untuk mengembalikannya, gunakan **Pulihkan dari file**.
- Repositori GitHub hanya berisi kode aplikasi. Data pribadi Anda tidak pernah diunggah ke sana.

## 4. Memperbarui aplikasi

Kalau nanti ada perubahan (jadwal, menu, dan sebagainya), unggah `index.html` yang baru ke repositori, lalu ubah `sistem-fokus-v1` di `sw.js` menjadi `v2`. HP akan mengambil versi baru saat membuka aplikasi sambil tersambung internet. Data Anda tidak terhapus.

## Memperbarui ke versi 2

1. Buka repositori di GitHub, klik **Add file → Upload files**.
2. Seret `index.html` dan `sw.js` versi baru, lalu klik **Commit changes**. File lama otomatis tertimpa.
3. Tunggu 1–3 menit, lalu buka aplikasi di HP sambil tersambung internet. Aplikasi akan memuat ulang sendiri ke versi baru. Teks di bagian bawah halaman berubah menjadi "Versi 2".
4. Data lama Anda (checklist, log harian, Parkir) tetap ada.

## Opsional: jadikan APK

Setelah aplikasinya online di GitHub Pages, masukkan alamatnya di pwabuilder.com dan pilih paket **Android**. Hasilnya file APK yang bisa di-install seperti aplikasi biasa. Langkah ini tidak wajib, karena hasil install dari Chrome sudah berfungsi offline.

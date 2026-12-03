# Muhammad Rizky Al-Ghifari — IT Support Portfolio

Portofolio bilingual (Indonesia/English) untuk siswa TJKT dengan fokus pada IT Support, Software Support, dan jaringan fiber optik. Situs ini menggunakan satu halaman gulir panjang dengan navigasi mengambang, mode gelap/terang, kartu profil interaktif, serta tab proyek, sertifikat, prestasi, dan tools.

Galeri proyek mendukung tombol geser dan swipe. Detail proyek ditampilkan dalam dialog dengan alur masalah, pekerjaan, dan hasil. Formulir kontak memvalidasi isian di browser lalu menyiapkan tautan email, tanpa menyimpan atau mengirim data ke server.

## Struktur

```text
index.html
assets/
  css/style.css
  js/script.js
  images/
    foto pribadi/
    debian/
    fiber optik/
    cisco/
    mikrotik/
    sertifikat/
    mentahan lainnya/
  documents/
README.md
```

## Mengedit Konten

- Teks antarmuka Indonesia dan Inggris berada di objek `translations` pada `assets/js/script.js`.
- Isi detail proyek untuk dialog berada di objek `projectDetails` pada file yang sama.
- Kartu, gambar, dan tab portofolio berada di `index.html`.
- Warna, tata letak, dan responsivitas berada di `assets/css/style.css`.

Tambahkan hanya informasi dan pencapaian yang sudah diverifikasi. Jangan menampilkan NIK, alamat rumah lengkap, nomor telepon pribadi, atau hasil pengukuran yang belum diverifikasi.

## Foto dan Bukti

Foto dokumentasi dan sertifikat yang digunakan situs berada di `assets/images/`. Gunakan foto yang sesuai dengan proyeknya, nama file yang jelas, serta teks `alt` yang menjelaskan isi gambar. Jangan memakai foto stok sebagai bukti proyek.

## CV dan PDF

Folder `assets/documents/` belum berisi file CV atau portofolio PDF. Tombol CV di bagian hero menyiapkan ringkasan untuk dicetak dalam bahasa Indonesia atau Inggris, sementara tombol PDF di footer mencetak portofolio sesuai bahasa yang sedang dipilih. Pada dialog cetak browser, pilih **Save as PDF / Simpan sebagai PDF**. File tidak dibuat atau diunduh otomatis; kontennya berasal dari halaman ini. Periksa hasil dan privasinya sebelum membagikan.

## Menjalankan Secara Lokal

Pada Windows, jalankan:

```powershell
py -m http.server 8000
```

Buka `http://localhost:8000`.

## Deploy

### GitHub Pages

1. Unggah file proyek ke repository.
2. Buka **Settings > Pages**.
3. Pilih branch utama dan folder root, lalu simpan.

### Netlify

1. Pilih **Add new site > Deploy manually** atau hubungkan repository.
2. Atur folder root sebagai publish directory.

## Checklist Pengujian

- Uji tautan navigasi dan tab proyek pada desktop serta ponsel.
- Pastikan pergantian bahasa memperbarui label antarmuka dan detail proyek.
- Pastikan mode terang dan gelap bekerja setelah halaman dimuat ulang.
- Pastikan tata letak tidak memiliki horizontal overflow pada layar kecil.
- Pastikan foto dan sertifikat terbuka dengan benar dan memiliki teks `alt`.
- Pastikan tidak ada kesalahan JavaScript di console browser.
- Periksa agar informasi pribadi sensitif tidak ikut dipublikasikan.

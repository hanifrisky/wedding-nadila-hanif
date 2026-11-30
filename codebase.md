# Project Brief & Dokumentasi Codebase: Wedding Nadila & Hanif

## 1. Gambaran Umum Project (Project Overview)
Project **`wedding-nadila-hanif`** adalah aplikasi web undangan pernikahan digital untuk **Nadila & Hanif**. Aplikasi ini merupakan hasil kloningan penuh (*100% self-hosted / local clone*) dari desain asli yang dibuat di Canva (`https://fernandaputraperdana.my.canva.site/wedding-nadila-hanif`), kemudian dimodifikasi dan ditingkatkan dengan berbagai fitur interaktif kustom seperti:
- **Sistem RSVP & Ucapan Doa Restu Real-time** (Backend PHP + penyimpanan berbasis JSON).
- **Injeksi Section Daftar Doa & Ucapan** langsung ke dalam *Single Page Application* (SPA) Canva beserta fitur statistik kehadiran dan paginasi.
- **Floating Music Player (Piringan Hitam Berputar)** yang otomatis memutar lagu latar (`lagu.m4a`) saat tamu menekan tombol *"Buka Undangan"*.
- **Penghapusan Watermark/Footer Canva** untuk tampilan undangan yang bersih dan profesional.

---

## 2. Struktur Direktori & File Utama

```text
wedding-nadila-hanif/
├── index.html                  # Entry point utama frontend (Canva SPA + Custom RSVP Section + Music Player)
├── undangan.html               # Salinan identik index.html untuk fallback akses langsung /undangan.html
├── undangan/
│   └── index.html              # Salinan identik index.html untuk akses direktori /undangan/
├── index.php                   # Front-controller & Router PHP (menangani API, widget, static file, & SPA fallback)
├── .htaccess                   # Konfigurasi Apache mod_rewrite untuk mengarahkan request ke index.php
├── api/
│   └── rsvp.php                # Endpoint REST API mandiri (GET & POST) untuk pengelolaan data RSVP & Doa
├── data/
│   └── rsvp.json               # Database flat-file berformat JSON tempat menyimpan daftar RSVP & ucapan
├── widget_1.html               # Custom form RSVP (Bahasa Indonesia) yang di-mount di dalam iframe Canva
├── widget_2.html               # Widget original Canva (Bahasa Inggris - fallback apabila pageIndex=2)
├── section_daftar_doa.html     # Source modular untuk komponen "Ucapan & Doa Restu" (di-embed juga di index.html)
├── server.py                   # Local development server berbasis Python (mendukung HTTP Range video/audio)
├── start_wedding.bat           # Script 1-klik untuk menjalankan server.py di Windows
├── _footer                     # File kosong untuk menggantikan request footer bawaan Canva
└── _assets/                    # Direktori seluruh aset statis lokal (100% offline-ready)
    ├── fonts/                  # File font WOFF/WOFF2 (Canva Sans, The Seasons, Libra Serif Modern, dll.)
    ├── images/                 # Aset gambar UI & thumbnail
    ├── media/                  # Foto mempelai resolusi penuh, elemen dekorasi, Logo.png, & disk.png
    ├── video/                  # Video background (.mp4), animasi stiker (.gif), & playlist HLS (.m3u)
    ├── widget/                 # Bundle JS & CSS untuk widget bawaan Canva
    ├── Backup/                 # Cadangan aset-aset media original
    ├── lagu.m4a / lagu.mp3     # Audio musik latar undangan pernikahan
    └── *.js / *.css            # Bundle runtime React/Canva SPA (`63f76297101976df.js`, `ca38acf5743dccf8.runtime.js`, dll.)
```

---

## 3. Arsitektur & Cara Kerja Codebase

Project ini menggabungkan **Canva Exported Client-Side SPA** dengan **Custom Vanilla JS Injector** di sisi frontend serta **PHP / Python Server** di sisi backend. Berikut adalah penjelasan detail bagaimana setiap bagian bekerja:

### A. Cara Kerja Frontend & Canva SPA (`index.html`)

1. **Dynamic Base Path & URL Normalization (Baris 1)**
   - Saat halaman dimuat, script inline di dalam `<head>` memeriksa `window.location.pathname`.
   - Jika pengguna mengakses `/undangan` atau `/undangan.html`, URL secara otomatis dinormalisasi kembali ke root base path (`/`) menggunakan `window.history.replaceState` agar *client-side router* Canva tidak mengalami *route mismatch* saat di-host di subdirektori maupun root domain.
   - Tag `<base href="/">` disesuaikan secara dinamis mengikuti base path aplikasi (`window.__APP_BASE_PATH__`).

2. **Canva Bootstrap & Rendering Engine (Baris 60)**
   - Canva merender seluruh halaman di dalam `<div id="root"></div>` menggunakan bundle JavaScript lokal di `_assets/`.
   - Seluruh struktur desain, posisi elemen, teks, font, dan transisi halaman disimpan dalam objek JSON besar bernama `window['bootstrap']`.
   - Desain terdiri dari 2 *view* utama di dalam struktur data Canva:
     - **Halaman Cover (`Cover`)**: Menampilkan judul *"The Wedding of Hanif & Nadila"* dan tombol **"Buka Undangan"** (diarahkan ke `#page-0`).
     - **Halaman Isi Undangan (`Undangan`)**: Terdiri dari beberapa slide/section (`section.rGeu6w`), mencakup ayat suci Al-Qur'an (Q.S. Ar-Rum: 21), profil kedua mempelai, detail waktu & lokasi akad/resepsi, galeri, hingga slide form RSVP.

3. **Penghapusan Footer & Proteksi Media (Baris 25–59)**
   - Klik kanan (*context menu*) pada elemen media (`img`, `video`, `svg`, `picture`) dinonaktifkan untuk mencegah pengunduhan aset secara langsung oleh pengunjung.
   - Fungsi `window.canva_loadFooterHtml` di-*override* agar mengembalikan string kosong dan CSS `#hide-canva-footer` menyembunyikan seluruh elemen atribusi/footer bawaan Canva.

---

### B. Sistem Formulir RSVP & Injeksi Daftar Doa

Di desain asli Canva, slide ke-6 memuat sebuah `iframe` widget eksternal. Codebase ini membelokkan request `iframe` tersebut ke file lokal **`widget_1.html`** dan menyuntikkan section baru tepat di bawahnya.

```mermaid
sequenceDiagram
    participant User as Tamu Undangan
    participant Iframe as widget_1.html (Iframe)
    participant API as api/rsvp.php (Backend)
    participant DB as data/rsvp.json
    participant Parent as index.html (Section Daftar Doa)

    User->>Iframe: Isi Nama, Kehadiran, & Doa lalu klik "Kirim"
    Iframe->>API: POST /api/rsvp.php (JSON payload)
    API->>DB: Validasi, sanitasi XSS, & simpan ke rsvp.json
    API-->>Iframe: Response JSON {success: true, data: newEntry}
    Iframe->>Parent: window.parent.postMessage({type: 'RSVP_SUBMITTED'})
    Parent->>API: GET /api/rsvp.php?t=timestamp
    API->>DB: Baca seluruh daftar ucapan & hitung statistik
    API-->>Parent: Response JSON {total, hadir, tidak_hadir, data: [...]}
    Parent->>User: Render ulang kartu ucapan, update statistik, & auto-scroll
```

1. **Komponen Form RSVP (`widget_1.html`)**
   - Merupakan form HTML/CSS/JS mandiri dengan tema warna biru elegan (`#dceaf8` & `#0a5980`) yang serasi dengan desain undangan.
   - Memiliki input **Nama**, pilihan radio **Kehadiran** (*"Ya, saya akan hadir"* / *"Tidak bisa Hadir"*), dan textarea **Pesan/Doa**.
   - Ketika dikirim (`submit`), form mengirim request `fetch('api/rsvp.php', { method: 'POST' })`.
   - Setelah sukses, `widget_1.html` mengirim pesan lintas-frame ke parent window (`index.html`) menggunakan:
     ```javascript
     window.parent.postMessage({ type: 'RSVP_SUBMITTED', data: resData.data, reset: !!resData.reset }, '*');
     ```

2. **Injeksi & Rendering Daftar Doa (`index.html` baris 61–525 & `section_daftar_doa.html`)**
   - Karena Canva merender DOM secara asinkron (React/SPA), script menggunakan `MutationObserver` dan *polling* ringan (`insertDoaSection()`) untuk mendeteksi kapan slide ke-6 (`section.rGeu6w` indeks ke-6 atau section yang memuat `iframe` widget) selesai di-render.
   - Begitu ditemukan, isi dari `<template id="section-daftar-doa-template">` dikloning dan disisipkan tepat setelah slide RSVP menggunakan `insertBefore(clone, targetSection.nextSibling)`.
   - **Fitur Komponen Daftar Doa**:
     - **Statistik Kehadiran**: Menampilkan pill badge *Total Ucapan*, jumlah *Hadir*, dan jumlah *Berhalangan*.
     - **Kartu Ucapan**: Menampilkan avatar inisial nama secara otomatis (`getInitials`), waktu pengiriman (WIB), badge status kehadiran, dan teks doa (dilengkapi proteksi `escapeHtml`).
     - **Paginasi Client-Side**: Membagi daftar doa menjadi `10` ucapan per halaman (`ITEMS_PER_PAGE = 10`) lengkap dengan navigasi tombol *Prev/Next* dan nomor halaman.
     - **Real-time Update**: Mendengarkan event `message` (`RSVP_SUBMITTED`) dari iframe `widget_1.html`, lalu otomatis memuat ulang data terbaru dari API dan melakukan *smooth scroll* ke daftar ucapan.

---

### C. Floating Music Player (`index.html` baris 527–780)

1. **Elemen Audio & Tombol Piringan Hitam**
   - Menggunakan elemen `<audio id="weddingAudio" src="_assets/lagu.m4a" loop preload="auto"></audio>`.
   - Tombol melayang (`#musicDiskBtn`) berada di pojok kiri bawah layar dengan gambar piringan hitam (`_assets/media/disk.png`) yang berputar menggunakan animasi CSS `@keyframes weddingDiskSpin` saat musik menyala (`.is-playing`).

2. **Deteksi Transisi Cover ke Undangan & Auto-Play**
   - Kebijakan browser modern memblokir *autoplay* audio sebelum ada interaksi pengguna (*user gesture*).
   - Script mengatasi ini dengan memasang *event listener* `click` pada fase *capture* (`window.addEventListener('click', ..., true)`).
   - Fungsi `isBukaUndanganTarget()` mendeteksi ketika pengunjung mengeklik tombol **"Buka Undangan"** di halaman Cover. Saat klik tersebut terjadi:
     1. Tombol musik langsung ditampilkan (`.is-visible`).
     2. Fungsi `audio.play()` dipanggil secara sinkron di dalam *click gesture* pengguna sehingga browser mengizinkan pemutaran audio tanpa blokir.
   - Кроме itu, `MutationObserver` memantau jumlah `<section class="rGeu6w">`. Ketika jumlah section lebih dari 1 (`isUndanganView() === true`), artinya pengunjung sudah masuk ke halaman isi undangan, sehingga tombol kontrol musik tetap ditampilkan.

---

### D. Cara Kerja Backend & Server

Project ini mendukung **2 mode server** tergantung lingkungan tempat dijalankannya:

#### 1. Lingkungan Production / PHP Hosting (`.htaccess` + `index.php` + `api/rsvp.php`)
Digunakan ketika website di-deploy ke hosting berbasis Apache/Nginx + PHP (seperti cPanel, Laragon, atau XAMPP):
- **`.htaccess`**: Mengaktifkan `mod_rewrite`. Jika file atau direktori fisik ada di disk (misalnya file gambar/JS di `_assets/` atau `api/rsvp.php`), Apache menyajikannya secara langsung. Jika tidak ditemukan, request diarahkan ke `index.php`.
- **`index.php` (Front Controller)**:
  1. Menangani routing `/api/rsvp` atau `/api/rsvp.php` untuk membaca (`GET`) dan menyimpan (`POST`) data RSVP ke `data/rsvp.json`.
  2. Menangani request iframe Canva yang mengandung URL `website-element-widget`: menyajikan `widget_1.html` (default) atau `widget_2.html` (jika `pageIndex=2`).
  3. Menangani request `/_footer` dengan response kosong.
  4. Menyajikan file statis beserta header MIME type yang sesuai, atau mengembalikan `404` jika file aset tidak ditemukan.
  5. **SPA Fallback**: Untuk route lainnya (seperti `/`, `/undangan`), `index.php` merender `index.html`.
- **`api/rsvp.php` (Endpoint API Mandiri)**:
  - **Method `GET`**: Membaca `data/rsvp.json`, menghitung total ucapan, total hadir, dan total tidak hadir, lalu mengembalikan JSON.
  - **Method `POST`**:
    - Menerima payload JSON (`nama`, `kehadiran`, `doa`).
    - Melakukan sanitasi input dengan `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` untuk mencegah celah XSS.
    - Menormalisasi nilai kehadiran menjadi `'hadir'` atau `'tidak_hadir'`.
    - Membuat ID unik (`rsvp_<timestamp>_<random_hex>`) dan format tanggal Bahasa Indonesia (`11 Nov 2026, 09:45 WIB`).
    - Menyimpan data terbaru di urutan paling atas (`array_unshift`) ke dalam `data/rsvp.json` dengan `LOCK_EX` (*exclusive file lock* agar aman dari *race condition*).
  - **Fitur Rahasia Reset Data oleh Admin**:
    - Jika seseorang mengirim form RSVP dengan **Nama**: `Admin` (case-insensitive) dan **Pesan/Doa**: `@reset-data-rsvp`, maka API akan mengosongkan isi `data/rsvp.json` menjadi `[]` dan mengembalikan flag `"reset": true`.

#### 2. Lingkungan Local Preview Tanpa PHP (`server.py` + `start_wedding.bat`)
Digunakan untuk menjalankan tampilan website secara cepat di komputer lokal hanya bermodalkan Python:
- **`server.py`**:
  - Menggunakan `ThreadingTCPServer` dan `SimpleHTTPRequestHandler`.
  - Otomatis mencari port yang kosong mulai dari port `8000` (`find_available_port`).
  - Mengatur redirect dari `/` ke `/wedding-nadila-hanif/`, memetakan request `website-element-widget` ke `widget_1.html`/`widget_2.html`, dan memetakan route SPA (`undangan`, `page-2`, `page-4`) ke `index.html`.
  - Mendukung **HTTP Range Requests (`206 Partial Content`)** pada fungsi `serve_file()`, yang sangat penting agar browser dapat melakukan *streaming* dan *seeking* pada file video `.mp4` maupun audio `.m4a` lokal tanpa error.
  - *Catatan*: Karena `server.py` adalah server HTTP statis Python dan tidak mengeksekusi script PHP, fitur pengiriman form RSVP (`POST api/rsvp.php`) membutuhkan web server dengan dukungan PHP (seperti `php -S localhost:8000 index.php`, Laragon, atau XAMPP) agar dapat menyimpan data ke `data/rsvp.json`.

---

## 4. Ringkasan Alur Pengguna (User Flow)

1. **Membuka Link Undangan**: Tamu membuka URL undangan dan melihat halaman **Cover** (*The Wedding of Hanif & Nadila*).
2. **Klik "Buka Undangan"**:
   - SPA Canva bertransisi secara halus tanpa reload halaman menuju tampilan utama undangan.
   - Tombol piringan hitam musik muncul di pojok kiri bawah dan otomatis memutar lagu latar (`_assets/lagu.m4a`).
3. **Membaca Informasi Undangan**: Tamu menelusuri halaman yang berisi kutipan ayat, profil kedua mempelai, waktu & tempat acara, serta galeri foto/video.
4. **Mengisi RSVP & Doa**:
   - Pada bagian RSVP, tamu mengisi form di dalam widget (`widget_1.html`) dan menekan tombol **Kirim**.
   - Data dikirim ke `api/rsvp.php` dan disimpan di `data/rsvp.json`.
5. **Melihat Daftar Ucapan**:
   - Halaman otomatis bergulir (*smooth scroll*) ke section **Ucapan & Doa Restu** tepat di bawah form RSVP.
   - Ucapan tamu yang baru saja dikirim langsung tampil di urutan teratas lengkap dengan pembaruan angka statistik kehadiran.

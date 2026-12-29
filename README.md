# 🏎️ Pit Stop Arcade

**Pit Stop Arcade** adalah portal hiburan dan multimedia berbasis web yang menggabungkan berbagai mini-game interaktif, fitur kecerdasan buatan (*Vision AI & Text-to-Speech*), serta pemutar musik bergaya klasik dalam satu platform. Proyek ini dibuat sebagai gabungan tugas mata kuliah **Jaringan Cerdas Multimedia (Semester 7)**.

🔗 **Live Demo:** [Mainkan Pit Stop Arcade di Wasmer](https://pit-stop-arcade.wasmer.app/)

---

## ✨ Fitur & Modul Utama

### 🎮 Koleksi Mini-Game Interaktif
* **Chess (`catur.html`)** – Permainan catur klasik berbasis browser.
* **Snake Neon Arcade (`snake_neon_arcade.html`)** – Game ular klasik dengan tampilan visual bergaya neon retro.
* **Tetris (`tetris.html`)** – Permainan menyusun balok klasik yang responsif.
* **Vision AI Game (`vision-ai.html`)** – Eksperimen game interaktif yang memanfaatkan deteksi visual/kamera berbasis AI.

### 🎵 Multimedia & Utilitas Cerdas
* **WebAmp Music Player (`WebAmp.html`)** – Pemutar musik web bergaya Winamp klasik tempat pengguna bisa memasukkan dan memutar lagu-lagu favorit mereka sendiri sambil bermain game.
* **Text-to-Speech (`tts.html`)** – Modul konversi teks menjadi suara langsung di browser.
* **Interactive Multimedia Practice (`latihan2.html`)** – Modul latihan dasar pengolahan elemen multimedia web.

## 🛠️ Teknologi yang Digunakan
* **HTML5 & Canvas** – Struktur halaman utama (`index.html`) dan area rendering game.
* **CSS3** – Styling antarmuka bertema *arcade* dan tata letak responsif.
* **JavaScript (ES6+)** – Logika permainan, pemrosesan audio WebAmp, Web Speech API (TTS), dan integrasi Vision AI.
* **Wasmer** – Hosting & deployment aplikasi web.

## 📁 Struktur Proyek
```text
pit-stop-arcade/
├── index.html               # Halaman utama portal arcade
├── catur.html               # Modul game Catur
├── snake_neon_arcade.html   # Modul game Snake Neon
├── tetris.html              # Modul game Tetris
├── vision-ai.html           # Modul game berbasis Vision AI
├── WebAmp.html              # Pemutar musik kustom ala Winamp
├── tts.html                 # Modul Text-to-Speech
└── latihan2.html            # Modul latihan multimedia
```

## 🚀 Cara Menjalankan Secara Lokal
1. *Clone* atau unduh repository ini ke komputer Anda:
   ```bash
   https://github.com/FaniaFalita/pit-stop-arcade.git
   ```
2. Buka folder `pit-stop-arcade`, lalu klik dua kali pada file **`index.html`** untuk membukanya langsung di browser (Chrome, Edge, atau Firefox).

---
*Dibuat oleh [Fania Falita](https://github.com/FaniaFalita) — Tugas Akhir Mata Kuliah Jaringan Cerdas Multimedia.*

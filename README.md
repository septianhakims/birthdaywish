# Website Ulang Tahun Mba Alma 🎂

Website satu halaman: Three.js (kue 3D, balon, bintang, confetti, kembang api) + GSAP (ScrollTrigger, SplitText, ScrollTo).

## Cara membuka

- **Langsung:** klik dua kali `index.html` (butuh internet untuk CDN dan font).
- **Lewat live server (disarankan):** di VS Code klik kanan `index.html` lalu pilih **Open with Live Server**, atau jalankan `npx serve .` di folder ini.

## Struktur

```
index.html            markup + semua JavaScript (CONFIG ada di bagian atas <script type="module">)
style.css             tampilan
assets/photos/        photo1.jpg (saat ini masih placeholder)
assets/music/         taruh birthday.mp3 di sini
```

## Kustomisasi

Semua pengaturan ada di objek `CONFIG` di awal `<script type="module">` dalam `index.html`.

### Mengganti foto
1. Timpa `assets/photos/photo1.jpg` dengan foto asli, pakai nama file yang sama (atau ubah `CONFIG.photo`).
2. Bingkai foto berbentuk persegi (1:1). Foto otomatis di-crop ke tengah.
3. Teks di bawah foto diatur lewat `CONFIG.caption`.
4. Kalau foto gagal dimuat, tampil placeholder "Photo".

### Mengganti musik
1. Taruh file MP3 di `assets/music/birthday.mp3`, atau ubah `CONFIG.music` ke path lain.
2. Musik mulai saat tombol "Open the Surprise 🎁" diklik. Tombol 🔊 di pojok kanan atas untuk mute.
3. Tanpa musik: isi `music: ""`. Tombol mute otomatis disembunyikan.

### Mengganti ucapan
Teks halaman berbahasa Inggris, tapi isi surat tetap bahasa Indonesia.
Edit `CONFIG.message`. Setiap baris baru (`\n`) muncul sebagai satu baris yang tampil bergantian saat di-scroll. Baris kosong menjadi jarak paragraf. Baris pertama tampil sebagai salam (huruf miring).

### Nama dan umur
- `name`: dipakai di judul, tab browser, dan teks penutup.
- `age`: isi angka (mis. `25`) untuk menampilkan badge "Turning 25 🎂". Biarkan `null` untuk menyembunyikannya.

## Catatan
- Di mobile, jumlah partikel dan balon dikurangi, dan bagian foto tidak di-pin.
- Jika perangkat memakai `prefers-reduced-motion`, animasi pin/scrub dimatikan dan gerakan diperlambat.
- Ketiga lilin harus diklik/di-tap untuk memunculkan confetti dan teks "Make a wish ✨".

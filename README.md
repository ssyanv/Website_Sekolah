# ASTRAVA ACADEMY — Landing Page

Website landing page resmi untuk **Astrava Academy**, dibangun menggunakan **HTML5, CSS3, dan JavaScript murni** tanpa framework.

## Struktur File
- `index.html` — Struktur semantik seluruh section (Navbar, Hero, Statistik, Profil, Program Unggulan, Fasilitas, Prestasi, Kegiatan Siswa, CTA Pendaftaran, Footer, dan Modal Admisi).
- `style.css` — Sistem desain dengan palet Navy, Ivory, dan Oranye, tipografi *Fraunces* & *Plus Jakarta Sans*, layout asimetris, serta animasi responsif.
- `script.js` — Interaktivitas: sticky navbar, hamburger menu mobile, scroll reveal, animasi angka statistik, filter fasilitas, dan modal pendaftaran.

## Cara Menjalankan Secara Lokal
1. Buka folder proyek ini.
2. Klik dua kali `index.html` untuk membukanya langsung di browser, atau gunakan ekstensi **Live Server** di VS Code.

## Panduan Deploy ke Vercel
1. Pastikan proyek sudah di-push ke repository GitHub/GitLab/Bitbucket, **atau** install Vercel CLI:
   ```bash
   npm i -g vercel
   ```
2. Jalankan perintah berikut di dalam folder proyek:
   ```bash
   vercel
   ```
3. Ikuti instruksi di terminal (pilih proyek baru, biarkan *Build Command* kosong karena ini situs statis, dan *Output Directory* `.`).
4. Untuk deploy ke produksi:
   ```bash
   vercel --prod
   ```


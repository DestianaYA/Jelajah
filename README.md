# Jelajah (Client)

Aplikasi web (frontend) untuk menjelajahi destinasi wisata dan memesan tiket perjalanan. Fitur utama meliputi pencarian destinasi, halaman detail destinasi, checkout, booking pass, riwayat pemesanan, serta registrasi, login, dan lupa password.

## Teknologi

- React (Create React App)
- Redux untuk state management
- React Router
- CSS

## Cara Menjalankan

1. Clone repository:
   ```bash
   git clone https://github.com/DestianaYA/Jelajah.git
   cd Jelajah
   ```
2. Install dependensi:
   ```bash
   npm install
   ```
3. Buat file `.env` di folder root proyek, lalu isi variabel yang dibutuhkan, misalnya alamat API backend:
   ```
   REACT_APP_API_URL=http://localhost:5000
   ```
4. Jalankan aplikasi:
   ```bash
   npm start
   ```
   Lalu buka http://localhost:3000 di browser.

## Script Lain

- `npm run build`: membuat versi produksi di folder `build`
- `npm test`: menjalankan test

## Catatan

Aplikasi ini adalah frontend dan membutuhkan backend/API agar fitur login, destinasi, dan pemesanan berjalan.
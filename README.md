# Jelajah Ilmu — PAI Kelas 5 Semester Ganjil

Website pembelajaran interaktif untuk Bab 1–5 Pendidikan Agama Islam kelas 5 SD.

## Fitur
- Dashboard progres, XP, dan pencapaian.
- Ringkasan materi dan tujuan pembelajaran per bab.
- Game mencocokkan konsep khusus untuk setiap bab.
- Latihan per bab dengan pembahasan.
- Simulasi 25 soal pilihan ganda, urutan dan opsi diacak, maksimal 3 percobaan pada perangkat/browser yang sama.
- Nilai terbaik untuk leaderboard Firebase (opsional).
- Responsive untuk ponsel dan komputer.

## Menjalankan secara lokal
Karena aplikasi menggunakan JavaScript module, jalankan melalui web server lokal. Cara sederhana:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Deploy ke Vercel
1. Buat repository GitHub baru.
2. Upload seluruh isi folder ini ke repository (termasuk `index.html`, `app.js`, `styles.css`, `firebase-config.example.js`, dan `firestore.rules`).
3. Import repository tersebut di https://vercel.com/new.
4. Pilih Framework Preset **Other**. Build Command dan Output Directory dikosongkan; Root Directory adalah folder project.
5. Klik Deploy. Ini adalah website statis, tidak memerlukan proses build.

## Mengaktifkan Firebase leaderboard
1. Buat project di https://console.firebase.google.com/.
2. Tambahkan aplikasi Web dan salin konfigurasi Firebase.
3. Aktifkan **Authentication → Sign-in method → Anonymous**.
4. Buat **Firestore Database**.
5. Buka `firebase-config.js` yang sudah disertakan, lalu isi nilai konfigurasi project (gantikan placeholder).
6. Deploy isi `firestore.rules` melalui tab Firestore → Rules.
7. Commit dan push perubahan `firebase-config.js`. Konfigurasi web Firebase bukan private key, tetapi tetap batasi Authorized domains di Firebase Authentication dan jangan pernah memasukkan service-account key.

Aplikasi memakai Firebase JS SDK dari CDN dan anonymous authentication. Jika file konfigurasi belum ada atau belum diisi, website tetap berjalan dalam mode lokal; leaderboard lintas perangkat tidak aktif.

## Batasan penting
- Batas 3 percobaan dan progres lokal tersimpan di `localStorage`, sehingga dapat dihapus dengan menghapus data browser atau berpindah perangkat. Untuk membatasi lintas perangkat secara kuat diperlukan backend/Cloud Functions dan aturan akun siswa.
- Firebase Security Rules yang disertakan membatasi setiap akun anonim hanya mengubah dokumen skornya sendiri. Namun, karena penilaian dilakukan di browser, aturan tersebut **tidak dapat menjamin skor bebas manipulasi**. Leaderboard ini cocok untuk motivasi kelas, bukan penilaian resmi atau kompetisi berhadiah.
- Untuk menjaga privasi anak, gunakan nama panggilan atau nama tampilan, bukan nama lengkap. Hindari mengumpulkan email, alamat, atau data pribadi lain.
- Materi dan soal merupakan adaptasi untuk latihan dari buku dan dokumen soal yang diunggah. Guru tetap perlu memeriksa kesesuaian akhir sebelum dipakai sebagai evaluasi resmi.

## Isi materi
Bab 1 Menyayangi Anak Yatim; Bab 2 Lebih Dekat dengan Nama-Nama Allah; Bab 3 Aku Anak Saleh; Bab 4 Hidup Lapang dengan Berbagi; Bab 5 Meneladani Perjuangan Rasulullah.

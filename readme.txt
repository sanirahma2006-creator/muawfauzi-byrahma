UNDANGAN DIGITAL MUAW & FAUZI

ISI FOLDER
- index.html   : struktur halaman undangan
- style.css    : warna, layout, dan desain
- script.js    : nama tamu, musik, tombol salin, dan ucapan demo
- images/      : tempat foto-foto
- music/       : tempat file musik MP3

CARA MENJALANKAN
1. Ekstrak ZIP.
2. Buka folder di Visual Studio Code.
3. Masukkan foto ke folder images dengan nama:
   cover.jpg, hero.jpg, bride.jpg, groom.jpg,
   gallery-1.jpg, gallery-2.jpg, gallery-3.jpg, gallery-4.jpg.
4. Buat folder music lalu masukkan lagu MP3 bernama lagu.mp3.
5. Edit teks tanggal, alamat, nama orang tua, rekening, kisah, dan lokasi di index.html.
6. Klik kanan index.html lalu Open with Live Server.

LINK NAMA TAMU
Setelah website dipublish, tambahkan parameter ?to=Nama%20Tamu
Contoh:
https://domain-kamu.com/?to=Keluarga%20Bapak%20Ahmad

DAFTAR TAMU DARI EXCEL
1. Buat kolom A dengan judul Nama Tamu.
2. Masukkan nama setiap tamu mulai A2.
3. Di B2 masukkan rumus:
   ="https://domain-kamu.com/?to="&ENCODEURL(A2)
4. Tarik rumus ke bawah untuk semua nama.
5. Salin link masing-masing dan kirim lewat WhatsApp.

PUBLISH GRATIS DENGAN GITHUB PAGES
1. Buat akun/login di github.com.
2. Buat repository baru, misalnya undangan-muaw-fauzi.
3. Upload seluruh isi folder (index.html, style.css, script.js, images, music).
4. Buka Settings > Pages.
5. Pada Build and deployment pilih Deploy from a branch.
6. Pilih branch main dan folder /(root), lalu Save.
7. Tunggu proses selesai. Link website muncul di halaman Pages.

CATATAN PENTING
- Ganti semua teks dalam tanda [ ... ] sebelum dibagikan.
- Ganti nomor rekening dan nomor DANA contoh dengan nomor yang benar.
- Browser biasanya meminta pengunjung menekan tombol Buka Undangan sebelum musik dapat diputar.
- Ucapan pada versi ini hanya demo lokal, belum tersimpan untuk semua pengunjung. Untuk penyimpanan bersama perlu database/backend atau layanan form.
- Website referensi tidak disalin kode aslinya; ini adalah source code baru yang bisa diedit.

TUGAS MANDIRI
Mata Kuliah : Pemrograman Web (Back-End)
Topik       : Pengenalan Server-Side Scripting & HTTP Request
Teknologi   : Node.js (Express)

==================================================

DESKRIPSI
Project ini merupakan aplikasi web sederhana berbasis Node.js
menggunakan framework Express. Aplikasi ini memisahkan logika
Front-End dan Back-End untuk memahami alur kerja HTTP Request
dan Response.

--------------------------------------------------

STRUKTUR FOLDER
tugas-backend-js-nim
│── readme.txt
│── server.js
└── public
    │── index.html
    │── style.css
    └── script.js

--------------------------------------------------

CARA MENJALANKAN APLIKASI
1. Pastikan Node.js sudah terinstal.
2. Buka terminal di folder project.
3. Jalankan perintah:
   npm install express
4. Jalankan server:
   node server.js
5. Buka browser dan akses:
   http://localhost:3000

--------------------------------------------------

FITUR APLIKASI
- Form input Nama dan Pesan (Front-End)
- Pengiriman data menggunakan method POST
- Validasi input di sisi server
- Respon teks dari server

--------------------------------------------------

VALIDASI
- Nama minimal 3 karakter
- Pesan minimal 10 karakter
- Jika tidak valid, server mengembalikan status error

--------------------------------------------------

KESIMPULAN
Dengan project ini, mahasiswa dapat memahami:
- Perbedaan Front-End dan Back-End
- Cara kerja HTTP Request & Response
- Penggunaan method GET dan POST
- Pentingnya validasi input di sisi server

==================================================

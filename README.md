SIPKAM — Sistem Informasi Pengelolaan Kegiatan Mahasiswa

1. Identitas Proyek

- Nama Aplikasi: SIPKAM
- Kepanjangan: Sistem Informasi Pengelolaan Kegiatan Mahasiswa
- Nama Pengembang: Maulidia
- NIM: 240631100043
- Program Studi: Pendidikan Informatika

2. Deskripsi Aplikasi

SIPKAM merupakan aplikasi berbasis website yang dibuat untuk membantu pengelolaan informasi kegiatan mahasiswa.

Aplikasi ini menyediakan informasi mengenai nama kegiatan, tanggal pelaksanaan, lokasi, kategori, deskripsi, dan status kegiatan.

SIPKAM memiliki dua jenis pengguna, yaitu admin dan mahasiswa. Admin dapat mengelola data kegiatan, sedangkan mahasiswa dapat melihat daftar kegiatan dan membaca informasi detail kegiatan.

3. Tujuan Pembuatan

Tujuan pembuatan aplikasi SIPKAM adalah:

- Memudahkan pengelolaan data kegiatan mahasiswa.
- Menyediakan informasi kegiatan dalam satu website.
- Memudahkan mahasiswa mencari informasi kegiatan.
- Menerapkan konsep pengembangan aplikasi berbasis web menggunakan CodeIgniter 3.
- Menerapkan pengelolaan database dan fitur CRUD.

4. Teknologi yang Digunakan

- PHP
- CodeIgniter 3
- MySQL
- HTML
- CSS
- Bootstrap 5.3.3
- Bootstrap Icons
- XAMPP
- Visual Studio Code
- phpMyAdmin

5. Fitur Aplikasi

Admin

- Login admin.
- Dashboard ringkasan kegiatan.
- Melihat daftar kegiatan.
- Menambahkan kegiatan.
- Mengedit kegiatan.
- Menghapus kegiatan dengan konfirmasi.
- Mencari data kegiatan.
- Validasi formulir.

Mahasiswa

- Melihat daftar kegiatan.
- Mencari kegiatan.
- Melihat detail kegiatan.
- Melihat status kegiatan.

6. Struktur Database

Nama database: "db_sipkam"

Tabel users

Digunakan untuk menyimpan data akun pengguna.

Kolom:

- id_user
- nama
- username
- password
- role

Tabel kegiatan

Digunakan untuk menyimpan informasi kegiatan mahasiswa.

Kolom:

- id_kegiatan
- nama_kegiatan
- tanggal
- lokasi
- kategori
- deskripsi
- status
- created_at

Status kegiatan:

- Akan Datang
- Berlangsung
- Selesai

7. Cara Menjalankan Aplikasi

1. Instal dan buka XAMPP.

2. Jalankan Apache dan MySQL.

3. Letakkan folder proyek "sipkam" di dalam "C:\xampp\htdocs\".

4. Buka phpMyAdmin melalui browser.

5. Buat database dengan nama "db_sipkam".

6. Impor file database "database.sql".

7. Periksa konfigurasi database pada "application/config/database.php".

8. Sesuaikan konfigurasi database dengan XAMPP yang digunakan.

9. Buka aplikasi melalui browser dengan alamat:
   
   "http://localhost/sipkam"

10. Login menggunakan akun yang sudah tersedia pada database.

8. Dokumentasi Aplikasi

Dokumentasi aplikasi meliputi:

- Halaman beranda.
- Halaman login.
- Dashboard admin.
- Halaman kelola kegiatan.
- Form tambah kegiatan.
- Form edit kegiatan.
- Konfirmasi hapus kegiatan.
- Halaman mahasiswa.
- Halaman detail kegiatan.

Screenshot aplikasi dapat disimpan di dalam folder "screenshots".

9. Penggunaan Bantuan AI

Dalam proses pengembangan aplikasi, ChatGPT (OpenAI) digunakan sebagai alat bantu untuk memahami konsep pemrograman, membantu penulisan dan perbaikan kode, serta menyusun dokumentasi proyek.

Pengembang tetap bertanggung jawab untuk memeriksa, menjalankan, memahami, dan menjelaskan kode yang digunakan dalam aplikasi.

10. Sumber Referensi

- CodeIgniter 3: https://codeigniter.com/userguide3/
- Bootstrap 5: https://getbootstrap.com/docs/5.3/
- Bootstrap Icons: https://icons.getbootstrap.com/
- PHP: https://www.php.net/docs.php
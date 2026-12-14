# Student Reminder App

## Tujuan Program
Program sederhana berbasis Python untuk membantu mahasiswa mengingat tugas kuliah. Program meminta nama mahasiswa, nama tugas, dan tanggal pengumpulan, lalu menampilkan pesan pengingat beserta sisa hari dan status urgensinya.

Proyek ini dibuat untuk Activity Lab Modul 13 Praktikum Algoritma (Pair Programming, Feedback, and GitHub Collaboration in Programming).

## Fitur
1. **Validasi input kosong**: nama dan tugas tidak boleh kosong.
2. **Tanggal pengumpulan**: input format `DD-MM-YYYY` dan dicek agar valid.
3. **Hitung sisa hari**: menampilkan berapa hari lagi menuju deadline.
4. **Status urgensi**: pesan berbeda untuk tugas yang terlewat, dikumpulkan hari ini, mendesak (1-2 hari), atau masih ada waktu.
5. **Banyak tugas dan simpan ke file**: bisa memasukkan beberapa tugas sekaligus, lalu hasilnya disimpan ke `pengingat.txt`.

## Cara Menjalankan
1. Pastikan Python 3 sudah terpasang:
   ```
   python --version
   ```
2. Clone repository ini, lalu masuk ke foldernya:
   ```
   git clone <link-repository>
   cd student-reminder-app
   ```
3. Jalankan program:
   ```
   python student_reminder.py
   ```
4. Ikuti instruksi di layar, lalu cek file `pengingat.txt` yang dihasilkan.

## Contoh Penggunaan
```
Nama mahasiswa: Andi
Nama tugas: Praktikum Algoritma
Tanggal pengumpulan (DD-MM-YYYY): 11-12-2026

Halo Andi, jangan lupa mengerjakan Praktikum Algoritma!
Deadline : 11-12-2026 (2 hari lagi)
Status   : Mendesak, segera kerjakan.

Tambah tugas lain? (y/n): n

Pengingat disimpan di pengingat.txt
```

## Struktur File
```
student-reminder-app/
├── student_reminder.py
├── README.md
└── pengingat.txt   (dibuat otomatis saat program dijalankan)
```

## Anggota Kelompok
1. Alikia (Driver awal)
2. Azni (Navigator awal)
3. Pingka (Reviewer)

Praktikum Algoritma, Horizon University Indonesia

Siapa yang menjadi Driver pertama dan kedua?	Driver pertama Alikia, Driver kedua Azni setelah bertukar peran. Pingka sebagai Reviewer yang meninjau hasil kerja keduanya.

Apa kontribusi Navigator saat pasangan mengetik kode?	Navigator (Azni, lalu Alikia setelah tukar peran) membaca instruksi, memeriksa logika, mengingatkan potensi kesalahan, dan memberi saran. Reviewer (Pingka) mengamati proses dan memberi masukan tambahan setelah kode selesai.

Apa satu masalah yang ditemukan atau dicegah oleh pasangan?Saat pengujian dengan tanggal yang sudah lewat, tampil "-8 hari lagi". Masalah ini ditemukan lalu diperbaiki menjadi "terlewat 8 hari". Reviewer (Pingka) juga menyarankan validasi jika nama tugas kosong, supaya program tidak menerima input kosong.

urutan 3 langkah create or edit code fungsi menulis atau mengubah kode program,misalnya menambah fitur deadline

urutan 1 langkah clone or create a repository fungsi membuat responsitory baru di github atau menyalin yang sudah ada ke laptop,sebagai tempat kerja bersama

urutan 4 langkah commoit changes fungsi menyimpan perubahan kode sebagai catatan riwayat,lengkap dengan pesan yang menjelaskan isi perubahan

ururtan 5 langkah push changes to github fungsi mengirim commit dari laptop ke github supaya anggota lain bisa melihatnya

urutan 2 langkah create a branch fungsi membuat cabang terpisah (misalnya feature/add deadline) agar perubahan tidak langsung mengubah brach main

urutan 6 langkah create a pull request fungsi mengajukan agar perubahan di barch di gabung ke main, sekaligus meminta pasangan atau dosen meninjau

# 1. Feedback mana yang lebih baik? Mengapa?

Feedback B lebih baik. Feedback B menyebut hal yang sudah berhasil (program sudah menampilkan pengingat), lalu menunjuk perbaikan yang jelas, yaitu menambahkan validasi jika nama tugas belum diisi. Bahasanya sopan dan memberi arah kerja. Feedback A hanya menilai ("jelek dan membingungkan") tanpa menjelaskan bagian mana yang bermasalah atau cara memperbaikinya, dan nadanya bisa menyinggung sehingga pasangan malah tidak termotivasi.

2. Satu feedback yang spesifik, sopan, dan membantu untuk program pasangan:

"Programnya sudah berjalan dengan baik dan pesan pengingatnya jelas. Agar lebih mudah dipahami, sebaiknya tampilan sisa hari dibuat lebih jelas untuk tanggal yang sudah lewat, misalnya 'terlewat 8 hari' dan bukan '-8 hari lagi'
Refleksi

Apa manfaat pergantian peran Driver dan Navigator dalam pair programming?
Pergantian peran membuat kedua anggota ikut mengetik dan ikut berpikir, sehingga keduanya memahami seluruh kode, bukan hanya bagian sendiri. Beban kerja jadi seimbang, ide lebih beragam, dan kesalahan lebih mudah ketahuan karena sudut pandang berganti. Selain itu, tidak ada anggota yang hanya menonton atau hanya mengetik terus.

Mengapa tim sebaiknya menggunakan branch daripada semua anggota langsung mengubah branch main?
Branch memisahkan pekerjaan setiap anggota atau fitur, jadi perubahan yang belum selesai atau masih salah tidak merusak kode utama di main. Anggota bisa mengerjakan fitur berbeda secara bersamaan tanpa saling menimpa, dan perubahan baru digabung ke main setelah diperiksa. Dengan begitu branch main tetap stabil dan siap dipakai.

Bagaimana Pull Request membantu proses review kode?
Pull Request menampilkan perubahan dari branch dengan jelas, sehingga reviewer bisa membaca baris yang diubah, memberi komentar, dan meminta perbaikan sebelum kode digabung ke main. Seluruh diskusi dan persetujuan tercatat di satu tempat, jadi kesalahan bisa ditemukan lebih awal dan kualitas kode terjaga.

Apa ciri feedback yang efektif dalam kerja tim pemrograman?
Feedback yang efektif bersifat spesifik (menunjuk bagian kode yang dimaksud), disampaikan dengan sopan dan fokus pada kode, bukan pada orangnya, serta membantu dengan memberi saran perbaikan yang jelas. Feedback juga sebaiknya menyebut hal yang sudah baik, supaya pasangan tetap termotivasi.


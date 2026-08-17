# Dasar-Dasar Perintah Linux dan Argumen di Bash

## Pentingnya Command Line untuk Security Analyst
Menguasai perintah Linux adalah keterampilan fundamental bagi semua profesional keamanan. Sebagai seorang *security analyst*, Anda akan sering bekerja dengan *server logs* dan harus tahu cara menavigasi, mengelola, serta menganalisis *file* dari jarak jauh tanpa bantuan *Graphical User Interface* (GUI).

Selain itu, Anda juga harus tahu cara memverifikasi dan mengonfigurasi *user* serta *group access*, memberikan otorisasi, dan mengatur *file permissions*. Oleh karena itu, mengembangkan keterampilan *command line* sangatlah krusial untuk pekerjaan Anda sehari-hari.

## Menggunakan Shell Bash
Seperti yang telah dipelajari pada arsitektur Linux, *shell* adalah salah satu komponen utama dari sistem operasi. Meskipun ada berbagai jenis *shell*, di bagian ini kita akan fokus menggunakan **Bash**. 

Bash adalah *shell default* di sebagian besar distribusi Linux. Untuk sebagian besar kasus, perintah Linux utama yang akan Anda pelajari akan berfungsi sama di berbagai *shell* lainnya.

## Struktur Perintah dan Argumen
Berkomunikasi dengan OS melalui *shell* Bash ibarat sebuah percakapan: Anda mengetik sebuah **perintah** (*command*), dan OS akan merespons dengan jawaban atau hasil dari perintah tersebut. Perintah itu sendiri adalah instruksi yang memberitahu komputer untuk melakukan sesuatu, seperti mencari *file* tertentu, meluncurkan program, atau menampilkan *string* teks.

### Prompt dan Perintah Dasar
Saat Anda membuka terminal, perhatikan **tanda dolar (`$`)** yang muncul sebelum kursor. Ini adalah **prompt** Anda, yang menandakan bahwa sistem siap dan menunggu Anda untuk memasukkan perintah baru.

### Apa itu Argumen?
Terkadang, sebuah perintah saja tidak cukup dan terasa tidak lengkap. Misalnya, jika Anda menggunakan perintah `echo` untuk menampilkan *string* teks tertentu, Anda harus memberi tahu sistem *teks apa* yang ingin ditampilkan. Di sinilah **argumen** (*argument*) berperan.

**Argumen** adalah informasi spesifik tambahan yang dibutuhkan oleh sebuah perintah untuk menjalankan tugasnya secara utuh. Beberapa perintah bahkan membutuhkan lebih dari satu argumen.

**Contoh Penggunaan:**
Jika kita ingin menampilkan teks "Kamu baik-baik saja!", kita akan menambahkan teks tersebut sebagai argumen setelah perintah `echo`, lalu menekan *enter* untuk mendapatkan *output*-nya. Dalam contoh ini, argumen kita berupa *string* teks, namun argumen juga bisa berupa jenis informasi lain seperti nama *file* atau *directory*.

## Aturan Case-Sensitive (Peka Huruf Besar/Kecil)
Satu hal yang **sangat penting** untuk selalu diingat saat bekerja di Linux: **semua perintah dan argumen bersifat case-sensitive** (peka terhadap huruf besar dan kecil). 

Aturan ini juga berlaku untuk penamaan *file* dan *directory*. Misalnya, sistem akan membaca `File.txt` dan `file.txt` sebagai dua *file* yang sama sekali berbeda. Selalu perhatikan penggunaan huruf kapital dan kecil saat Anda mengetik perintah atau menavigasi *file* dalam tugas sehari-hari Anda sebagai analis keamanan.

## Filesystem Hierarchy Standard (FHS)
Seperti yang sudah Anda pelajari sebelumnya, **Filesystem Hierarchy Standard (FHS)** adalah komponen Linux yang mengorganisir data. FHS sangat penting karena komponen inilah yang mendefinisikan bagaimana direktori (*directories*), isi direktori, dan penyimpanan lainnya diorganisir di dalam sistem operasi.

Lokasi sebuah file dapat dideskripsikan menggunakan **file path**. *File path* adalah lokasi dari sebuah file atau direktori. Di dalam *file path*, setiap level hierarki yang berbeda dipisahkan oleh garis miring (*forward slash*) `/`.

## Root Directory
**Root directory** adalah direktori tingkat tertinggi (*highest-level*) di Linux, dan selalu direpresentasikan dengan garis miring `/`. Semua subdirectory bercabang keluar dari *root directory* ini, dan subdirectory bisa terus bercabang hingga sebanyak level yang dibutuhkan.

## Direktori Standar FHS
Tepat di bawah *root directory*, Anda akan menemukan direktori-direktori standar FHS. Berikut beberapa contoh direktori standar beserta isinya:

* `/home`: Setiap pengguna (*user*) di dalam sistem mendapatkan *home directory*-nya masing-masing.
* `/bin`: Singkatan dari "*binary*", berisi file biner dan *executables* lainnya. *Executables* adalah file yang berisi serangkaian perintah yang harus diikuti komputer untuk menjalankan program dan fungsi lainnya.
* `/etc`: Menyimpan file konfigurasi sistem (*configuration files*).
* `/tmp`: Menyimpan banyak file sementara (*temporary files*). Direktori ini sering digunakan oleh penyerang (*attackers*) karena siapa pun di dalam sistem dapat memodifikasi data di file-file ini.
* `/mnt`: Singkatan dari "*mount*", menyimpan media seperti USB drive dan hard drive.

> **Pro Tip:** Anda bisa menggunakan perintah `man hier` untuk mempelajari lebih lanjut tentang FHS dan direktori standarnya.

## Subdirektori Spesifik Pengguna
Di bawah `/home` terdapat subdirectory untuk pengguna tertentu. Setiap pengguna memiliki subdirectory pribadinya sendiri, seperti `projects`, `logs`, atau `reports`.

> **Catatan:** Ketika *path* mengarah ke sebuah subdirectory di bawah *home directory* pengguna, *home directory* tersebut bisa direpresentasikan dengan tanda tilde (`~`). Sebagai contoh, `/home/analyst/logs` juga bisa ditulis sebagai `~/logs`.

## Absolute dan Relative File Path
Anda bisa menavigasi ke subdirectory tertentu menggunakan *file path* absolut maupun relatif.

* **Absolute file path** adalah *file path* lengkap yang dimulai dari *root*. Contohnya, `/home/analyst/projects` adalah sebuah *absolute file path*.
* **Relative file path** adalah *file path* yang dimulai dari direktori tempat Anda berada saat ini.

> **Catatan:** *Relative file path* bisa menggunakan titik (`.`) untuk merepresentasikan direktori saat ini, atau dua titik (`..`) untuk merepresentasikan induk (*parent*) dari direktori saat ini. Contoh *relative file path* adalah `../projects`.

## Perintah Utama untuk Navigasi File System
Perintah-perintah Linux berikut dapat digunakan untuk menavigasi *file system*: `pwd`, `ls`, dan `cd`.

### pwd
Perintah `pwd` mencetak (*prints*) *working directory* ke layar. Dengan kata lain, perintah ini mengembalikan direktori tempat Anda berada saat ini. Output-nya memberikan *absolute path* ke direktori tersebut. Misalnya, jika Anda berada di *home directory* dan username Anda adalah `analyst`, maka mengetik `pwd` akan mengembalikan `/home/analyst`.

> **Pro Tip:** Untuk mengetahui username Anda, gunakan perintah `whoami`. Perintah ini mengembalikan username dari pengguna saat ini. Misalnya, jika username Anda `analyst`, maka mengetik `whoami` akan mengembalikan `analyst`.

### ls
Perintah `ls` menampilkan nama-nama file dan direktori di *working directory* saat ini.

> **Catatan:** Jika Anda ingin mengembalikan isi dari direktori yang bukan *working directory* Anda saat ini, Anda bisa menambahkan argumen setelah `ls` berupa *absolute* atau *relative file path* ke direktori yang diinginkan. Misalnya, jika Anda berada di `/home/analyst` tetapi ingin melihat isi subdirectory `projects`, Anda bisa mengetik `ls /home/analyst/projects` atau cukup `ls projects`.

### cd
Perintah `cd` digunakan untuk berpindah antar direktori. Ketika Anda perlu mengganti direktori, gunakan perintah ini.

Untuk menavigasi ke subdirectory dari direktori saat ini, Anda bisa menambahkan argumen setelah `cd` dengan nama subdirectory-nya. Misalnya, jika Anda berada di `/home/analyst` dan ingin pindah ke subdirectory `projects`, Anda bisa mengetik `cd projects`.

Anda juga bisa menavigasi ke direktori tertentu dengan memasukkan *absolute file path*. Misalnya, jika Anda berada di `/home/analyst/projects`, mengetik `cd /home/analyst/logs` akan mengubah direktori saat ini menjadi `/home/analyst/logs`.

> **Pro Tip:** Anda bisa menggunakan *relative file path* dan mengetik `cd ..` untuk naik satu level dalam struktur file. Misalnya, jika direktori saat ini adalah `/home/analyst/projects`, mengetik `cd ..` akan mengubah *working directory* Anda menjadi `/home/analyst`.

## Perintah Umum untuk Membaca Isi File
Perintah-perintah Linux berikut berguna untuk membaca isi file: `cat`, `head`, `tail`, dan `less`.

### cat
Perintah `cat` menampilkan isi dari sebuah file. Misalnya, mengetik `cat updates.txt` akan mengembalikan seluruh isi dari file `updates.txt`.

### head
Perintah `head` hanya menampilkan bagian awal dari sebuah file, secara default 10 baris. Perintah ini berguna ketika Anda ingin mengetahui isi dasar sebuah file tanpa perlu melihat seluruh isinya. Mengetik `head updates.txt` hanya mengembalikan 10 baris pertama dari file `updates.txt`.

> **Pro Tip:** Jika Anda ingin mengubah jumlah baris yang dikembalikan oleh `head`, Anda bisa menentukan jumlah barisnya dengan menyertakan `-n`. Misalnya, jika Anda hanya ingin menampilkan 5 baris pertama dari `updates.txt`, ketik `head -n 5 updates.txt`.

### tail
Perintah `tail` melakukan kebalikan dari `head`. Perintah ini digunakan untuk menampilkan hanya bagian akhir dari sebuah file, secara default 10 baris. Mengetik `tail updates.txt` hanya mengembalikan 10 baris terakhir dari file `updates.txt`.

> **Pro Tip:** Anda bisa menggunakan `tail` untuk membaca informasi terbaru di dalam sebuah *log file*.

### less
Perintah `less` mengembalikan isi dari sebuah file satu halaman (*page*) dalam satu waktu. Misalnya, mengetik `less updates.txt` akan mengubah jendela terminal untuk menampilkan isi `updates.txt` satu halaman dalam satu waktu. Ini memungkinkan Anda untuk bergerak maju dan mundur melalui konten dengan mudah.

Setelah Anda mengakses konten dengan perintah `less`, Anda bisa menggunakan beberapa kontrol keyboard untuk bergerak melalui file:

* `Space bar`: Bergerak maju satu halaman
* `b`: Bergerak mundur satu halaman
* `Panah bawah`: Bergerak maju satu baris
* `Panah atas`: Bergerak mundur satu baris
* `q`: Keluar (*quit*) dan kembali ke jendela terminal sebelumnya


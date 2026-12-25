# Module 3 - Linux commands in the Bash shell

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

# Mengatur file konten di bash

## Konsep Filtering
Anda sebelumnya telah mengeksplorasi bagaimana *filtering* untuk informasi adalah keterampilan penting bagi seorang *security analyst*. **Filtering** adalah proses memilih data yang cocok dengan kondisi tertentu. Sebagai contoh, jika Anda memiliki virus di sistem yang hanya memengaruhi file `.txt`, Anda bisa menggunakan *filtering* untuk menemukan file-file ini dengan cepat. *Filtering* memungkinkan Anda untuk mencari berdasarkan kriteria spesifik, seperti ekstensi file (*file extension*) atau sebuah *string* teks.

## grep
Perintah `grep` mencari sebuah file yang ditentukan dan mengembalikan semua baris di dalam file yang berisi *string* atau teks tertentu. Perintah `grep` umumnya menerima dua argumen: sebuah *string* spesifik yang ingin dicari dan sebuah file spesifik yang akan ditelusuri.

Sebagai contoh, mengetik `grep OS updates.txt` akan mengembalikan semua baris yang berisi `OS` di dalam file `updates.txt`. Dalam contoh ini, `OS` adalah *string* spesifik yang dicari, dan `updates.txt` adalah file spesifik yang ditelusuri.

Mari kita lihat contoh lain: `grep error time_logs.txt`. Di sini `grep` digunakan untuk mencari pola teks. `error` adalah istilah yang Anda cari di dalam file `time_logs.txt`. Ketika Anda menjalankan perintah ini, `grep` akan memindai file `time_logs.txt` dan hanya mencetak baris-baris yang berisi kata `error`.

## Piping
Perintah *pipe* diakses menggunakan karakter *pipe* (`|`). **Piping** mengirimkan *standard output* dari satu perintah sebagai *standard input* ke perintah lain untuk pemrosesan lebih lanjut. Sebagai pengingat, *standard output* adalah informasi yang dikembalikan oleh OS melalui *shell*, dan *standard input* adalah informasi yang diterima oleh OS melalui *command line*.

Karakter *pipe* (`|`) terletak di berbagai tempat pada keyboard. Di banyak keyboard, karakter ini berada di tombol yang sama dengan karakter *backslash* (`\`). Pada beberapa keyboard, `|` bisa terlihat berbeda dan memiliki spasi kecil di tengah garis. Jika Anda tidak dapat menemukan `|`, cari secara online lokasinya pada keyboard spesifik Anda.

Ketika digunakan dengan `grep`, *pipe* dapat membantu Anda menemukan direktori dan file yang berisi kata tertentu di namanya. Sebagai contoh, `ls /home/analyst/reports | grep users` mengembalikan nama file dan direktori di dalam direktori `reports` yang berisi `users`. Sebelum *pipe*, `ls` menginstruksikan untuk mencantumkan nama file dan direktori di `reports`. Kemudian, perintah ini mengirimkan output-nya ke perintah setelah *pipe*. Dalam kasus ini, `grep users` mengembalikan semua nama file atau direktori yang berisi `users` dari input yang diterimanya.

> **Catatan:** *Piping* adalah bentuk umum dari pengalihan (*redirection*) di Linux dan dapat digunakan untuk berbagai tugas selain *filtering*. Anda bisa membayangkan *piping* sebagai alat umum yang dapat Anda gunakan kapan pun Anda ingin output dari satu perintah menjadi input untuk perintah lain.

## find
Perintah `find` mencari direktori dan file yang memenuhi kriteria yang ditentukan. Ada berbagai macam kriteria yang dapat ditentukan dengan `find`. Sebagai contoh, Anda bisa mencari file dan direktori yang:
* Berisi *string* tertentu di namanya,
* Memiliki ukuran file tertentu, atau
* Terakhir dimodifikasi dalam rentang waktu tertentu.

Ketika menggunakan `find`, argumen pertama setelah `find` menunjukkan dari mana pencarian dimulai. Sebagai contoh, mengetik `find /home/analyst/projects` akan mencari semuanya dimulai dari direktori `projects`.

Setelah argumen pertama ini, Anda perlu menunjukkan kriteria untuk pencarian. Jika Anda tidak menyertakan kriteria pencarian spesifik dengan argumen kedua Anda, pencarian Anda kemungkinan akan mengembalikan banyak direktori dan file.

Menentukan kriteria melibatkan **options**. *Options* memodifikasi perilaku dari sebuah perintah dan umumnya dimulai dengan tanda hubung (`-`).

### -name dan -iname
Salah satu kriteria utama yang mungkin digunakan analis dengan `find` adalah menemukan nama file atau direktori yang berisi *string* tertentu. *String* spesifik yang Anda cari harus dimasukkan dalam tanda kutip (*quotes*) setelah *options* `-name` atau `-iname`. Perbedaan antara kedua *options* ini adalah `-name` bersifat *case-sensitive*, sedangkan `-iname` tidak.

Sebagai contoh, Anda mungkin ingin menemukan semua file di direktori `projects` yang berisi kata "log" di nama file-nya. Untuk melakukan ini, Anda akan mengetik `find /home/analyst/projects -name "*log*"`. Anda juga bisa mengetik `find /home/analyst/projects -iname "*log*"`.

Dalam contoh ini, output-nya akan menjadi semua file di direktori `projects` yang berisi `log` yang dikelilingi oleh nol atau lebih karakter. Bagian `"*log*"` dari perintah adalah kriteria pencarian yang menunjukkan untuk mencari *string* "log". Ketika `-name` adalah *option*, file dengan nama yang menyertakan `Log` atau `LOG`, misalnya, tidak akan dikembalikan karena *option* ini bersifat *case-sensitive*. Namun, mereka akan dikembalikan ketika `-iname` adalah *option*.

> **Catatan:** Tanda bintang (`*`) digunakan sebagai *wildcard* untuk merepresentasikan nol atau lebih karakter yang tidak diketahui.

### -mtime
*Security analysts* mungkin juga menggunakan `find` untuk menemukan file atau direktori yang terakhir dimodifikasi dalam rentang waktu tertentu. *Option* `-mtime` dapat digunakan untuk pencarian ini. Sebagai contoh, mengetik `find /home/analyst/projects -mtime -3` mengembalikan semua file dan direktori di dalam direktori `projects` yang telah dimodifikasi dalam tiga hari terakhir.

Pencarian *option* `-mtime` didasarkan pada hari, jadi mengetik `-mtime +1` menunjukkan semua file atau direktori yang terakhir dimodifikasi lebih dari satu hari yang lalu, dan mengetik `-mtime -1` menunjukkan semua file atau direktori yang terakhir dimodifikasi kurang dari satu hari yang lalu.

> **Catatan:** *Option* `-mmin` dapat digunakan sebagai pengganti `-mtime` jika Anda ingin mendasarkan pencarian pada menit daripada hari.

## Membuat dan Memodifikasi Direktori
### mkdir
Perintah `mkdir` digunakan untuk membuat direktori baru. Sama seperti semua perintah yang disajikan dalam bacaan ini, Anda bisa memberikan direktori baru sebagai *absolute file path* (dimulai dari *root*) atau sebagai *relative file path* (dimulai dari direktori Anda saat ini).

Sebagai contoh, jika Anda ingin membuat direktori baru bernama `network` di dalam direktori `/home/analyst/logs`, Anda bisa mengetik `mkdir /home/analyst/logs/network` untuk membuat direktori baru ini. Jika Anda sudah berada di dalam direktori `/home/analyst/logs`, Anda juga bisa membuat direktori baru ini dengan mengetik `mkdir network`.

> **Pro Tip:** Anda bisa menggunakan perintah `ls` untuk mengonfirmasi bahwa direktori baru telah berhasil ditambahkan.

### rmdir
Perintah `rmdir` menghapus (*removes*) sebuah direktori. Sebagai contoh, mengetik `rmdir /home/analyst/logs/network` akan menghapus direktori kosong ini dari *file system*.

> **Catatan:** Perintah `rmdir` tidak dapat menghapus direktori yang memiliki file atau subdirectory di dalamnya. Sebagai contoh, mengetik `rmdir /home/analyst` akan mengembalikan pesan *error*.

## Membuat dan Memodifikasi File

### touch dan rm
Perintah `touch` membuat file baru. File ini tidak akan memiliki konten apa pun di dalamnya. Jika direktori Anda saat ini adalah `/home/analyst/reports`, mengetik `touch permissions.txt` akan membuat file baru di dalam subdirectory `reports` yang bernama `permissions.txt`.

Perintah `rm` menghapus (*removes*) sebuah file. Perintah ini harus digunakan dengan hati-hati karena tidak mudah untuk memulihkan file yang dihapus dengan `rm`. Untuk menghapus file `permissions` yang baru saja Anda buat, ketik `rm permissions.txt`.

> **Pro Tip:** Anda bisa memverifikasi bahwa `permissions.txt` berhasil dibuat atau dihapus dengan mengetik `ls`.

### mv dan cp
Anda juga bisa menggunakan `mv` dan `cp` saat bekerja dengan file. Perintah `mv` memindahkan sebuah file atau direktori ke lokasi baru, dan perintah `cp` menyalin sebuah file atau direktori ke lokasi baru. Argumen pertama setelah `mv` atau `cp` adalah file atau direktori yang ingin Anda pindahkan atau salin, dan argumen kedua adalah lokasi tujuan pemindahan atau penyalinan.

Untuk memindahkan `permissions.txt` ke dalam subdirectory `logs`, ketik `mv permissions.txt /home/analyst/logs`. Memindahkan file akan menghapus file tersebut dari lokasi aslinya. Namun, menyalin file tidak menghapusnya dari lokasi asli. Untuk menyalin `permissions.txt` ke dalam subdirectory `logs` sambil tetap menyimpannya di lokasi asli, ketik `cp permissions.txt /home/analyst/logs`.

> **Catatan:** Perintah `mv` juga bisa digunakan untuk mengubah nama file (*rename*). Untuk mengubah nama file, berikan nama baru sebagai argumen kedua alih-alih lokasi baru. Sebagai contoh, mengetik `mv permissions.txt perm.txt` akan mengubah nama file `permissions.txt` menjadi `perm.txt`.

## nano Text Editor
**nano** adalah editor file berbasis *command-line* yang tersedia secara default di banyak distribusi Linux. Banyak pemula merasa nano mudah digunakan, dan nano banyak digunakan dalam profesi keamanan. Anda bisa melakukan beberapa tugas dasar di nano, seperti membuat file baru dan memodifikasi isi file.

Untuk membuka file yang sudah ada di nano dari direktori yang berisi file tersebut, ketik `nano` diikuti dengan nama file. Sebagai contoh, mengetik `nano permissions.txt` dari direktori `/home/analyst/reports` akan membuka jendela pengeditan nano baru dengan file `permissions.txt` terbuka untuk diedit. Anda juga bisa memberikan *absolute file path* ke file tersebut jika Anda tidak berada di direktori yang berisi file itu.

Anda juga bisa membuat file baru di nano dengan mengetik `nano` diikuti dengan nama file baru. Sebagai contoh, mengetik `nano authorized_users.txt` dari direktori `/home/analyst/reports` akan membuat file `authorized_users.txt` di dalam direktori tersebut dan membukanya di jendela pengeditan nano baru.

Karena tidak ada fitur penyimpanan otomatis (*auto-saving*) di nano, penting untuk menyimpan pekerjaan Anda sebelum keluar. Untuk menyimpan file di nano, gunakan pintasan keyboard:
* `Ctrl + O`: Menyimpan file. Anda akan diminta untuk mengonfirmasi nama file sebelum menyimpan.
* `Ctrl + X`: Keluar dari nano.

> **Catatan:** Vim dan Emacs juga merupakan editor teks berbasis *command-line* yang populer.

## Standard Output Redirection
Ada cara tambahan untuk menulis ke file. Sebelumnya, Anda telah belajar tentang *standard input* dan *standard output*. *Standard input* adalah informasi yang diterima oleh OS melalui *command line*, dan *standard output* adalah informasi yang dikembalikan oleh OS melalui *shell*.

Anda juga telah belajar tentang *piping*. *Piping* mengirimkan *standard output* dari satu perintah sebagai *standard input* ke perintah lain untuk pemrosesan lebih lanjut. *Piping* menggunakan karakter *pipe* (`|`).

Selain *pipe* (`|`), Anda juga bisa menggunakan operator sudut kanan (`>`) dan operator sudut kanan ganda (`>>`) untuk mengarahkan kembali (*redirect*) *standard output*.

Ketika digunakan dengan `echo`, operator `>` dan `>>` bisa digunakan untuk mengirimkan output dari `echo` ke file tertentu alih-alih ke layar. Perbedaan antara keduanya adalah `>` menimpa (*overwrites*) file yang sudah ada, sedangkan `>>` menambahkan konten Anda ke akhir file yang sudah ada alih-alih menimpanya. Operator `>` harus digunakan dengan hati-hati, karena tidak mudah untuk memulihkan file yang sudah ditimpa.

Ketika Anda berada di dalam direktori yang berisi file `permissions.txt`, mengetik `echo "last updated date" >> permissions.txt` akan menambahkan *string* "last updated date" ke isi file. Mengetik `echo "time" > permissions.txt` setelah perintah ini akan menimpa seluruh isi file `permissions.txt` dengan *string* "time".

> **Catatan:** Kedua operator `>` dan `>>` akan membuat file baru jika belum ada file dengan nama yang Anda tentukan.

# Izin File dan Direktori di Linux

## Izin dan Otorisasi
**Izin** (*permissions*) adalah jenis akses yang diberikan untuk sebuah file atau direktori. Izin berkaitan erat dengan **otorisasi** (*authorization*), yaitu konsep pemberian akses ke sumber daya tertentu dalam suatu sistem. Otorisasi memungkinkan Anda untuk membatasi akses ke file atau direktori tertentu.

Sebuah aturan yang baik untuk diikuti adalah bahwa akses data harus didasarkan pada prinsip **kebutuhan untuk mengetahui** (*need to know*). Anda bisa membayangkan risiko keamanan yang akan terjadi jika siapa pun dapat mengakses atau memodifikasi apa pun yang mereka inginkan pada sebuah sistem.

## Tiga Jenis Izin
Ada tiga jenis izin di Linux yang dapat dimiliki oleh pengguna resmi. Perhatikan bahwa efek dari setiap izin bisa berbeda tergantung apakah izin tersebut diterapkan pada sebuah *file* atau pada sebuah *directory*.

### Read (Baca)
Pada *file*, izin baca berarti konten pada file tersebut dapat dibaca. Pada *directory*, izin ini berarti Anda dapat membaca semua file yang ada di dalam direktori tersebut.

### Write (Tulis)
Izin tulis pada *file* memungkinkan modifikasi konten file. Pada *directory*, izin tulis menunjukkan bahwa file baru dapat dibuat di dalam direktori tersebut.

### Execute (Eksekusi)
Izin eksekusi pada *file* berarti file tersebut dapat dieksekusi jika memang merupakan file yang dapat dieksekusi (*executable file*). Pada *directory*, izin eksekusi memungkinkan pengguna untuk masuk ke direktori tersebut dan mengakses file-file di dalamnya.

## Tiga Jenis Pemilik
Izin diberikan untuk tiga jenis pemilik yang berbeda.

### User (Pengguna)
**User** adalah pemilik file. Ketika Anda membuat sebuah file, Anda secara otomatis menjadi pemilik file tersebut, tetapi kepemilikannya dapat diubah.

### Group (Grup)
Setiap pengguna adalah bagian dari grup tertentu. **Group** terdiri dari beberapa pengguna, dan ini merupakan salah satu cara untuk mengelola lingkungan multi-pengguna (*multi-user*).

### Other (Lainnya)
**Other** dapat dianggap sebagai semua pengguna lain di dalam sistem. Pada dasarnya, siapa pun yang memiliki akses ke sistem termasuk dalam kategori ini.

## Representasi Izin: String 10 Karakter
Di Linux, izin file direpresentasikan dengan **string 10 karakter**. Sebagai contoh, untuk sebuah direktori dengan izin penuh untuk semua jenis pemilik, string-nya adalah `drwxrwxrwx`.

Mari kita urai apa artinya:

* **Karakter pertama** menunjukkan **jenis file**. Dalam contoh ini, `d` digunakan untuk menunjukkan bahwa itu adalah sebuah *directory*. Jika karakter ini berisi tanda hubung (`-`), maka itu adalah file biasa (*regular file*).
* **Karakter kedua, ketiga, dan keempat** menunjukkan izin untuk **user**. Dalam contoh ini, `r` menunjukkan izin baca, `w` menunjukkan izin tulis, dan `x` menunjukkan izin eksekusi. Jika salah satu izin ini hilang, akan ada tanda hubung (`-`) sebagai pengganti huruf tersebut.
* **Karakter kelima, keenam, dan ketujuh** menunjukkan izin untuk **group**. Dalam contoh ini, group juga memiliki izin baca, tulis, dan eksekusi, sehingga tidak ada tanda hubung.
* **Karakter kedelapan, kesembilan, dan kesepuluh** menunjukkan izin untuk **other**. Dalam contoh ini, other juga memiliki izin baca, tulis, dan eksekusi.

## Mengapa Izin Penting untuk Keamanan
Memastikan file dan direktori diatur dengan izin akses yang sesuai sangat penting untuk melindungi file sensitif dan menjaga keamanan keseluruhan sistem.

Sebagai contoh, departemen penggajian (*payroll*) menangani informasi yang sangat sensitif. Jika seseorang di luar grup penggajian dapat membaca file-file ini, hal tersebut akan menjadi masalah privasi.

Contoh lain adalah ketika **user**, **group**, dan **other** semuanya dapat menulis ke sebuah file. Jenis file seperti ini disebut sebagai **world-writable file** (file yang dapat ditulis oleh semua orang). *World-writable file* dapat menimbulkan risiko keamanan yang signifikan.

## Memeriksa Izin dengan Perintah ls
Untuk memeriksa izin, pertama-tama kita perlu memahami apa itu **options**. Options mengubah perilaku dari sebuah perintah, dan options dapat berupa satu huruf atau kata lengkap. Memeriksa izin melibatkan penambahan options ke perintah `ls`.

* `ls -l` menampilkan izin untuk file dan direktori.
* `ls -a` menampilkan file tersembunyi (*hidden files*). File tersembunyi adalah file yang namanya dimulai dengan titik (`.`) sebelum namanya, dan biasanya tidak muncul saat Anda menggunakan `ls` biasa.
* `ls -la` menggabungkan kedua options ini, sehingga menampilkan izin untuk file dan direktori **termasuk** file tersembunyi.

## Contoh Praktis di Bash
Mari kita lihat bagaimana ini bekerja dalam praktik. Misalnya, saat ini kita berada di subdirektori `projects`.

Ketika kita menggunakan perintah `ls` biasa, output menampilkan file-file di direktori tersebut, tetapi kita tidak mendapatkan informasi apa pun tentang izinnya.

Dengan menggunakan `ls -l`, kita mendapatkan informasi yang lebih lengkap. Nama file sekarang muncul di sisi kanan setiap baris. Potongan informasi pertama di setiap baris menunjukkan izin dalam format yang sudah kita bahas sebelumnya. Karena ini semua adalah file (bukan direktori), perhatikan bahwa karakter pertama adalah tanda hubung (`-`).

Mari kita fokus pada satu file tertentu, misalnya `project1.txt`:
* Karakter kedua hingga keempat dari izinnya menunjukkan bahwa **user** memiliki izin baca dan tulis, tetapi **tidak** memiliki izin eksekusi.
* Karakter kelima hingga ketujuh dan karakter kedelapan hingga kesepuluh menunjukkan urutan `r--`. Ini berarti **group** dan **other** hanya memiliki hak baca.

Setelah izin, `ls -l` juga menampilkan **nama pengguna** (misalnya `analyst`) dan kemudian **nama grup** (misalnya `security`).

Ketika kita menggunakan `ls -a`, output akan mencakup file-file tambahan yang merupakan file tersembunyi, misalnya `.hidden1.txt` dan `.hidden2.txt`.
Terakhir, kita juga dapat menggunakan `ls -la` untuk menunjukkan izin bagi semua file, termasuk file-file tersembunyi tersebut.
Memahami izin file dan kepemilikan akan sangat membantu saat Anda bekerja di bidang keamanan, karena memantau dan mengatur izin yang benar sangat penting untuk melindungi informasi.

## Mengapa Perlu Mengubah Izin?
Saat bekerja sebagai *security analyst*, ada banyak alasan mengapa Anda perlu mengubah izin bagi pengguna. Pengguna mungkin telah berpindah departemen atau ditugaskan ke kelompok kerja (*workgroup*) yang berbeda, atau mungkin tidak lagi mengerjakan proyek yang memerlukan izin tertentu.

Perubahan izin ini diperlukan untuk melindungi file sistem agar tidak diubah atau dihapus, baik secara tidak sengaja maupun secara sengaja.

## Apa itu chmod?
Perintah **chmod** digunakan untuk mengubah izin pada file dan direktori. Nama `chmod` sendiri merupakan singkatan dari **change mode** (ubah mode).

Sebenarnya ada dua mode untuk mengubah izin, tetapi di sini kita akan fokus pada **mode simbolis** (*symbolic mode*).

> **Catatan:** Seperti banyak perintah Linux lainnya, Anda tidak perlu menghafal semua informasi ini. Anda selalu bisa menemukan referensinya saat dibutuhkan.

## Struktur Perintah chmod
Dengan `chmod`, Anda perlu mengidentifikasi file atau direktori mana yang izinnya ingin Anda sesuaikan. File atau direktori ini dituliskan sebagai **argumen terakhir** dari perintah.

Sementara itu, argumen pertama (yang ditambahkan langsung setelah perintah `chmod`) menunjukkan **cara** mengubah izin. Argumen pertama ini mungkin tampak sulit diinterpretasikan pada awalnya, tetapi kita akan memecahnya menggunakan mode simbolis.

### Simbol Jenis Pemilik
Untuk mengidentifikasi jenis pemilik dengan `chmod`, kita menggunakan huruf berikut:
* **u**: mewakili *user* (pengguna)
* **g**: mewakili *group* (grup)
* **o**: mewakili *other* (yang lain)

Dalam contoh tertentu, jika kita menuliskan `g` dan `o`, ini berarti kita akan membuat perubahan pada izin untuk *group* dan *other*. Jenis pemilik ini dipisahkan oleh koma dalam argumen.

### Operator Menambah atau Menghapus Izin
Untuk menentukan apakah kita ingin menambah atau mengambil izin, kita menggunakan operator matematika:
* Tanda **plus** (`+`) berarti kita ingin **menambahkan** izin.
* Tanda **minus** (`-`) berarti kita ingin **mengambil** (menghapus) izin.

Jadi, tanda plus setelah `g` (misalnya `g+`) berarti kita ingin menambahkan izin untuk grup, dan tanda minus setelah `o` (misalnya `o-`) berarti kita ingin mengambil izin dari yang lain.

### Jenis Izin yang Diubah
Pertanyaan terakhir adalah: perubahan izin macam apa yang kita lakukan? Kita sudah belajar sebelumnya bahwa:
* **r** mewakili izin baca (*read*)
* **w** mewakili izin menulis (*write*)
* **x** mewakili izin eksekusi (*execute*)

Dengan demikian, jika kita menuliskan `g+w`, ini berarti kita menambahkan izin tulis ke grup. Dan jika kita menuliskan `o-r`, ini berarti kita mengambil izin baca dari yang lain.

## Contoh Praktik
Mari kita coba perintah ini secara langsung. Kita mulai di subdirektori `log`.

### Kondisi Awal
Jika kita menggunakan perintah `ls -l`, perintah ini akan menampilkan izin untuk satu-satunya file di direktori tersebut, yaitu `access.txt`.

Dari tampilan izin, kita dapat membaca kondisi awalnya:
* Karakter kedua hingga keempat menunjukkan bahwa *user* memiliki izin baca dan tulis.
* Karakter kelima hingga ketujuh menunjukkan bahwa *group* hanya memiliki izin baca.
* Karakter kedelapan hingga kesepuluh menunjukkan bahwa *other* hanya memiliki izin baca.

### Menyesuaikan Izin
Misalnya, kita ingin memastikan analis dalam grup keamanan memiliki izin menulis, tetapi kita juga ingin mengambil izin baca dari tipe pemilik lainnya. Maka kita akan:
* Menambahkan izin menulis untuk *group* (`g+w`), dan
* Menghapus izin baca untuk *other* (`o-r`).

### Memverifikasi Perubahan
Setelah menjalankan perintah `chmod`, kita jalankan `ls -l` lagi untuk melihat perubahannya:
* Di segmen tengah izin untuk *group*, huruf `w` telah ditambahkan untuk memberikan izin menulis.
* Di segmen terakhir, huruf `r` telah dihapus, yang menunjukkan bahwa izin baca untuk *other* telah dihapus. Tanda hubung menunjukkan kurangnya izin, sehingga sekarang *other* tidak memiliki izin apa pun.

## Penggunaan sudo yang Bertanggung Jawab
Untuk mengelola **otorisasi** (*authorization*) dan **autentikasi** (*authentication*), Anda perlu menjadi **root user**, yaitu pengguna dengan hak istimewa tinggi (*elevated privileges*) untuk memodifikasi sistem. Root user juga bisa disebut sebagai "**super user**". Anda menjadi root user dengan cara login sebagai root user.

Namun, menjalankan perintah sebagai root user **tidak direkomendasikan** di Linux karena beberapa alasan:
* Hal ini dapat menciptakan risiko keamanan jika aktor jahat (*malicious actors*) berhasil mengompromikan akun tersebut.
* Sangat mudah untuk membuat kesalahan yang tidak dapat dibalikkan (*irreversible mistakes*).
* Sistem tidak dapat melacak siapa yang menjalankan sebuah perintah.

Untuk alasan-alasan ini, alih-alih login sebagai root user, Anda direkomendasikan untuk menggunakan **sudo** di Linux ketika Anda membutuhkan hak istimewa tinggi.

Perintah `sudo` memberikan izin tinggi (*elevated permissions*) secara sementara kepada pengguna tertentu. Nama perintah ini berasal dari "**super user do**". Pengguna harus diberikan akses dalam sebuah file konfigurasi untuk dapat menggunakan `sudo`. File ini disebut sebagai "**sudoers file**".

Meskipun menggunakan `sudo` lebih baik daripada login sebagai root user, penting untuk menyadari bahwa pengguna dengan izin tinggi untuk menggunakan `sudo` mungkin lebih berisiko jika terjadi serangan.

### Analogi Master Key Hotel
Anda bisa membandingkan ini dengan sebuah hotel yang memiliki **master key** (kunci induk). Master key dapat digunakan untuk mengakses ruangan mana pun di hotel. Ada beberapa pekerja di hotel yang membutuhkan kunci ini untuk melakukan pekerjaan mereka. Misalnya, untuk membersihkan semua ruangan, petugas kebersihan (*janitor*) akan memindai ID badge mereka dan kemudian menggunakan master key ini.

Namun, jika seseorang di luar jaringan hotel berhasil mendapatkan akses ke ID badge dan master key milik petugas kebersihan tersebut, mereka bisa mengakses ruangan mana pun di hotel. Dalam contoh ini, petugas kebersihan dengan master key merepresentasikan pengguna yang menggunakan `sudo` untuk hak istimewa tinggi.

Karena bahaya dari `sudo`, hanya pengguna yang benar-benar membutuhkannya yang seharusnya memiliki izin ini. Selain itu, meskipun Anda membutuhkan akses ke `sudo`, Anda harus berhati-hati dan hanya menggunakannya untuk perintah yang Anda butuhkan saja, tidak lebih. Menjalankan perintah dengan `sudo` memungkinkan pengguna untuk melewati kontrol keamanan yang biasanya ada untuk mencegah akses tinggi dari penyerang.

> **Catatan:** Waspadalah terhadap `sudo` jika Anda menyalin perintah dari sumber online. Penting bagi Anda untuk tidak menggunakan `sudo` secara tidak sengaja.

## Autentikasi dan Otorisasi dengan sudo
Anda dapat menggunakan `sudo` dengan banyak tugas manajemen autentikasi dan otorisasi. Sebagai pengingat, **autentikasi** adalah proses memverifikasi siapa seseorang, dan **otorisasi** adalah konsep pemberian akses ke sumber daya tertentu dalam suatu sistem.

### useradd
Perintah `useradd` menambahkan pengguna ke dalam sistem. Untuk menambahkan pengguna dengan username `fgarcia` menggunakan sudo, ketik `sudo useradd fgarcia`.

Ada opsi tambahan yang dapat Anda gunakan dengan `useradd`:
* `-g`: Mengatur grup default pengguna, yang juga disebut sebagai **primary group** (grup utama).
* `-G`: Menambahkan pengguna ke grup tambahan, yang juga disebut sebagai **supplemental** atau **secondary groups** (grup tambahan).

Untuk menggunakan opsi `-g`, primary group harus ditentukan setelah `-g`. Sebagai contoh, mengetik `sudo useradd -g security fgarcia` akan menambahkan `fgarcia` sebagai pengguna baru dan menetapkan primary group-nya menjadi `security`.

Untuk menggunakan opsi `-G`, supplemental group harus dimasukkan ke dalam perintah setelah `-G`. Anda bisa menambahkan lebih dari satu supplemental group sekaligus dengan opsi `-G`. Mengetik `sudo useradd -G finance,admin fgarcia` akan menambahkan `fgarcia` sebagai pengguna baru dan menambahkannya ke grup `finance` dan `admin` yang sudah ada.

### usermod
Perintah `usermod` memodifikasi akun pengguna yang sudah ada. Opsi `-g` dan `-G` yang sama dari perintah `useradd` dapat digunakan dengan `usermod` jika pengguna sudah ada.

Untuk mengubah primary group dari pengguna yang sudah ada, Anda membutuhkan opsi `-g`. Sebagai contoh, mengetik `sudo usermod -g executive fgarcia` akan mengubah primary group `fgarcia` menjadi grup `executive`.

Untuk menambahkan supplemental group bagi pengguna yang sudah ada, Anda membutuhkan opsi `-G`. Anda juga membutuhkan opsi `-a`, yang menambahkan (*appends*) pengguna ke grup yang sudah ada dan hanya digunakan bersama opsi `-G`. Sebagai contoh, mengetik `sudo usermod -a -G marketing fgarcia` akan menambahkan pengguna `fgarcia` yang sudah ada ke supplemental group `marketing`.

> **Catatan:** Ketika mengubah supplemental group dari pengguna yang sudah ada, jika Anda tidak menyertakan opsi `-a`, maka `-G` akan **menggantikan** semua supplemental group yang sudah ada dengan grup yang ditentukan setelah `usermod`. Menggunakan `-a` bersama `-G` memastikan bahwa grup baru ditambahkan tanpa menggantikan grup yang sudah ada.

Ada opsi lain yang dapat Anda gunakan dengan `usermod` untuk menentukan bagaimana Anda ingin memodifikasi pengguna, antara lain:
* `-d`: Mengubah *home directory* pengguna.
* `-l`: Mengubah nama login pengguna.
* `-L`: Mengunci akun sehingga pengguna tidak dapat login.

Opsi selalu ditempatkan setelah perintah `usermod`. Sebagai contoh, untuk mengubah *home directory* `fgarcia` menjadi `/home/garcia_f`, ketik `sudo usermod -d /home/garcia_f fgarcia`. Opsi `-d` langsung mengikuti perintah `usermod` sebelum dua argumen lain yang dibutuhkan.

### userdel
Perintah `userdel` menghapus pengguna dari sistem. Sebagai contoh, mengetik `sudo userdel fgarcia` akan menghapus `fgarcia` sebagai pengguna. Berhati-hatilah sebelum Anda menghapus pengguna menggunakan perintah ini.

Perintah `userdel` tidak menghapus file di *home directory* pengguna kecuali Anda menggunakan opsi `-r`. Mengetik `sudo userdel -r fgarcia` akan menghapus `fgarcia` sebagai pengguna **dan** menghapus semua file di *home directory*-nya. Sebelum menghapus file pengguna mana pun, Anda harus memastikan bahwa Anda memiliki cadangan (*backups*) jika suatu saat membutuhkannya.

> **Catatan:** Alih-alih menghapus pengguna, Anda bisa mempertimbangkan untuk menonaktifkan akun mereka dengan `usermod -L`. Ini mencegah pengguna untuk login sambil tetap memberikan Anda akses ke akun dan izin yang terkait. Sebagai contoh, jika seorang pengguna meninggalkan organisasi, opsi ini memungkinkan Anda untuk mengidentifikasi file mana saja yang mereka miliki, sehingga Anda dapat memindahkan kepemilikan ini ke pengguna lain.

### chown
Perintah `chown` mengubah kepemilikan (*ownership*) dari sebuah file atau direktori. Anda dapat menggunakan `chown` untuk mengubah kepemilikan pengguna (*user*) atau kepemilikan grup.

Untuk mengubah pemilik pengguna (*user owner*) dari file `access.txt` menjadi `fgarcia`, ketik `sudo chown fgarcia access.txt`.

Untuk mengubah pemilik grup (*group owner*) dari `access.txt` menjadi `security`, ketik `sudo chown :security access.txt`. Anda harus memasukkan tanda titik dua (`:`) sebelum `security` untuk menunjuknya sebagai nama grup.

Mirip dengan `useradd`, `usermod`, dan `userdel`, ada opsi tambahan yang dapat digunakan dengan `chown`.

#  Komunitas Linux dan Dukungan Terintegrasi (Integrated Support)

## Komunitas Linux (Linux Community)
Linux memiliki komunitas online yang sangat besar dan menjadi sumber daya luar biasa bagi pengguna dari semua tingkat keahlian. Anda hampir selalu bisa menemukan jawaban atas pertanyaan Anda hanya dengan pencarian online sederhana. 

Melakukan *troubleshooting* dengan mencari dan membaca diskusi online adalah cara yang sangat efektif untuk melihat bagaimana orang lain menyelesaikan masalah yang sama dengan Anda. Ini juga merupakan cara yang bagus bagi pemula untuk belajar lebih banyak tentang Linux.

Salah satu sumber daya tepercaya untuk *troubleshooting* masalah Linux adalah **UNIX and Linux Stack Exchange**. Ini adalah situs web tanya jawab di mana anggota komunitas dapat saling bertanya dan menjawab pertanyaan seputar Linux. Jawaban dari komunitas ini menggunakan sistem *voting*, sehingga jawaban dengan kualitas tertinggi akan otomatis ditampilkan di bagian atas. Banyak pertanyaan di sana berkaitan dengan topik spesifik dari pengguna tingkat lanjut, yang bisa sangat membantu Anda saat terus mendalami penggunaan Linux.

## Dukungan Linux Terintegrasi (Integrated Linux Support)
Selain mengandalkan komunitas online, Linux juga memiliki beberapa perintah (*commands*) bawaan yang bisa Anda gunakan langsung di terminal untuk mendapatkan bantuan.

### man
Perintah `man` (singkatan dari "manual") menampilkan informasi detail tentang perintah lain dan cara kerjanya. Untuk mencari informasi, cukup ketik `man` diikuti dengan nama perintahnya. Sebagai contoh, mengetik `man chown` akan mengembalikan informasi rinci tentang `chown`, termasuk berbagai *options* yang bisa Anda gunakan bersamanya. Output dari perintah ini sering disebut sebagai "**man page**".

### apropos
Terkadang *man page* bisa sangat panjang dan sulit dibaca jika Anda hanya mencari kata kunci tertentu. Di sinilah perintah `apropos` berperan. Perintah ini mencari deskripsi *man page* untuk *string* atau kata kunci yang Anda tentukan. 

Anda juga bisa menyertakan *option* `-a` untuk mencari beberapa kata sekaligus. Sebagai contoh, mengetik `apropos -a graph editor` akan menampilkan *man page* yang mengandung kata "graph" **dan** "editor" di dalam deskripsinya.

### whatis
Jika Anda tidak membutuhkan deskripsi yang panjang dan detail, gunakan perintah `whatis`. Perintah ini menampilkan deskripsi dari sebuah perintah hanya dalam satu baris. Sebagai contoh, mengetik `whatis nano` akan langsung memberikan gambaran umum tentang fungsi `nano`. 

Perintah ini sangat berguna sebagai pengingat cepat, atau ketika Anda mendengar perintah baru dari rekan kerja atau sumber online dan hanya ingin tahu fungsi dasarnya secara sekilas tanpa harus membaca seluruh manual.

# Glosarium Modul 3

* **Absolute file path**: *File path* lengkap yang dimulai dari *root*.
* **Argument (Linux)**: Informasi spesifik yang dibutuhkan oleh sebuah perintah (*command*) untuk menjalankan tugasnya.
* **Authentication**: Proses memverifikasi identitas seseorang.
* **Authorization**: Konsep pemberian akses ke sumber daya tertentu dalam sebuah sistem.
* **Bash**: *Shell* default pada sebagian besar distribusi Linux.
* **Command**: Instruksi yang memberitahu komputer untuk melakukan sesuatu.
* **File path**: Lokasi dari sebuah *file* atau direktori.
* **Filesystem Hierarchy Standard (FHS)**: Komponen dari OS Linux yang bertugas mengorganisir data dan struktur direktori.
* **Filtering**: Proses memilih data yang cocok dengan kondisi tertentu.
* **nano**: Editor *file* berbasis *command-line* yang tersedia secara default di banyak distribusi Linux.
* **Options**: Input yang memodifikasi perilaku dari sebuah perintah.
* **Permissions**: Jenis akses yang diberikan untuk sebuah *file* atau direktori.
* **Principle of least privilege**: Konsep hanya memberikan akses dan otorisasi minimal yang mutlak diperlukan untuk menyelesaikan suatu tugas atau fungsi.
* **Relative file path**: *File path* yang dimulai dari direktori tempat pengguna berada saat ini (*current directory*).
* **Root directory**: Direktori tingkat tertinggi di Linux.
* **Root user (atau superuser)**: Pengguna dengan hak istimewa tinggi (*elevated privileges*) untuk memodifikasi sistem.
* **Standard input**: Informasi yang diterima oleh OS melalui *command line*.
* **Standard output**: Informasi yang dikembalikan oleh OS melalui *shell*.

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20The%20Linux%20operating%20system/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Databases%20and%20SQL/README.md)

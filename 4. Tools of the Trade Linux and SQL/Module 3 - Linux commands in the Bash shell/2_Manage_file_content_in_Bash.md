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
>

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


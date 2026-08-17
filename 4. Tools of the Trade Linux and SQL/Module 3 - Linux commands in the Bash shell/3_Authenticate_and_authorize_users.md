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
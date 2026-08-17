# Memahami Database Relasional

## Mengapa Kita Membutuhkan Database?
Dunia modern dipenuhi dengan data yang hampir selalu membimbing kita dalam membuat keputusan penting. Ketika bekerja dengan data dalam jumlah besar, kita membutuhkan cara untuk menyimpannya agar tetap terorganisir dan dapat diakses serta diproses dengan cepat. Solusinya adalah menggunakan **database** (basis data).

Secara definisi, database adalah kumpulan informasi atau data yang terorganisir. Database sering dibandingkan dengan *spreadsheet* (seperti Google Sheets). Meskipun *spreadsheet* adalah cara yang mudah untuk menyimpan data, mereka biasanya dirancang untuk satu pengguna atau tim kecil dan tidak cocok untuk menyimpan data dalam jumlah masif. Sebaliknya, **database** dapat diakses oleh banyak orang secara bersamaan dan mampu menyimpan data dalam jumlah yang sangat besar. Database juga dapat melakukan tugas-tugas yang lebih kompleks saat mengakses data tersebut.

Sebagai seorang *security analyst*, Anda akan sering perlu mengakses database yang berisi informasi penting, seperti log upaya login (*login attempts*), daftar pembaruan perangkat lunak, atau daftar mesin dan pemiliknya.

## Struktur Database Relasional
Ada banyak cara untuk menyusun database, tetapi dalam dunia keamanan, kita akan sering bekerja dengan **database relasional** (*relational database*). Database relasional adalah database terstruktur yang berisi tabel-tabel yang saling terhubung satu sama lain.

Mari kita bedah struktur dasarnya:
* **Kolom (*Columns*)**: Setiap tabel memiliki bidang-bidang informasi. Misalnya, dalam tabel karyawan, kita akan menemukan kolom seperti `employee_id`, `device_id`, dan `username`.
* **Baris (*Rows* atau *Records*)**: Tabel juga berisi baris yang disebut sebagai catatan (*records*). Baris ini berisi data spesifik yang berkaitan dengan kolom-kolom di atasnya. Sebagai contoh, satu baris bisa berisi catatan untuk karyawan dengan ID 1000 yang bekerja di departemen pemasaran.

## Menghubungkan Tabel dengan Kunci (*Keys*)
Database relasional biasanya memiliki banyak tabel. Bayangkan kita memiliki dua tabel dalam satu database organisasi: satu tabel berisi data karyawan, dan satu tabel lagi berisi data mesin yang diberikan kepada karyawan tersebut.

Kita dapat menghubungkan kedua tabel ini jika mereka berbagi kolom yang sama. Dalam contoh ini, kita bisa menggunakan kolom `Employee_id` yang sama di kedua tabel untuk membangun hubungan. Kolom yang menghubungkan dua tabel satu sama lain ini disebut sebagai **kunci** (*keys*).

Ada dua jenis kunci yang perlu Anda ketahui:

### 1. Kunci Utama (*Primary Key*)
Kunci utama adalah kolom di mana setiap baris memiliki entri yang benar-benar unik. Aturan untuk kunci utama sangat ketat:
* Tidak boleh ada nilai duplikat.
* Tidak boleh ada nilai nol atau kosong (*null*).

Kunci utama memungkinkan kita untuk mengidentifikasi setiap baris dalam tabel secara unik. Sebagai contoh, dalam tabel karyawan, `Employee_id` adalah kunci utamanya karena setiap ID karyawan pasti unik dan tidak ada yang kosong.

### 2. Kunci Asing (*Foreign Key*)
Kunci asing adalah kolom dalam sebuah tabel yang berfungsi sebagai kunci utama di tabel lain. Berbeda dengan kunci utama, kunci asing diperbolehkan memiliki nilai kosong dan nilai duplikat. Fungsi utamanya adalah untuk menghubungkan dua tabel bersama-sama.

Dalam contoh kita, kolom `Employee_id` yang ada di tabel mesin bertindak sebagai kunci asing, karena ia merujuk pada kunci utama di tabel karyawan. Dengan cara ini, kita bisa menghubungkan setiap mesin ke karyawan yang tepat.

Hal penting lain yang perlu diingat adalah sebuah tabel **hanya boleh memiliki satu kunci utama**, tetapi bisa memiliki **beberapa kunci asing**.

Memahami konsep-konsep dasar ini akan sangat membantu Anda ketika kita mulai masuk ke **SQL** (*Structured Query Language*), yaitu bahasa yang digunakan untuk bekerja dan berinteraksi dengan database.


## Apa itu SQL?
**SQL** (dibaca sebagai *S-Q-L* atau *sequel*) adalah singkatan dari **Structured Query Language**. SQL adalah bahasa pemrograman yang digunakan untuk membuat, berinteraksi dengan, dan meminta informasi dari sebuah *database*.

Sebelum masuk lebih dalam, kita perlu memahami apa itu **query**. *Query* adalah permintaan data dari tabel *database* atau kombinasi dari beberapa tabel. Hampir semua *relational database* (database relasional) mengandalkan beberapa versi SQL untuk melakukan *query* data. Versi SQL yang berbeda mungkin hanya memiliki sedikit perbedaan dalam strukturnya, seperti penempatan tanda kutip. Namun, apa pun jenis SQL yang Anda gunakan, Anda akan menemukan bahwa ini adalah alat yang sangat krusial dalam pekerjaan Anda sebagai seorang *security analyst*.

## Mengapa SQL Penting untuk Mengambil Log?
**Log** adalah catatan peristiwa (*events*) yang terjadi dalam sistem organisasi. Sebagai analis keamanan, Anda mungkin ditugaskan untuk meninjau *log* karena berbagai alasan:
* Beberapa *log* mungkin berisi detail tentang mesin yang digunakan di perusahaan, dan Anda perlu menemukan mesin mana yang tidak dikonfigurasi dengan benar (*misconfigured*).
* *Log* lain mungkin mendeskripsikan pengunjung ke situs web atau aplikasi web Anda beserta tugas yang mereka lakukan. Dalam kasus ini, Anda akan mencari pola yang tidak biasa yang mungkin mengarah pada aktivitas berbahaya (*malicious activity*).

Masalah utamanya, *log* keamanan seringkali berukuran sangat besar dan sulit diproses secara manual. Bisa ada jutaan titik data (*data points*), dan akan sangat memakan waktu jika Anda harus mencari apa yang Anda butuhkan satu per satu. Di sinilah SQL berperan! SQL dapat mencari melalui jutaan titik data untuk mengekstrak baris data yang relevan hanya dengan menggunakan satu *query* yang membutuhkan waktu beberapa detik untuk dijalankan.

## SQL untuk Analitik Data Dasar
SQL juga merupakan bahasa yang sangat umum digunakan untuk **basic data analytics** (analitik data dasar), yang merupakan *skill set* lain yang akan membuat Anda menonjol sebagai *security analyst*.

Anda dapat menggunakan *filtering* (pemfilteran) SQL untuk menemukan data yang mendukung keputusan terkait keamanan dan menganalisis kapan suatu kesalahan terjadi. Contoh penerapannya di dunia kerja meliputi:
* **Mengidentifikasi mesin yang rentan**: Anda dapat dengan cepat menemukan mesin mana saja yang belum menerima *patch* (pembaruan) terbaru. Ini sangat penting karena *patch* adalah pembaruan yang membantu mengamankan sistem dari serangan.
* **Menentukan jadwal maintenance**: Anda dapat menggunakan SQL untuk menentukan waktu terbaik untuk memperbarui mesin berdasarkan kapan mesin tersebut paling sedikit digunakan, sehingga proses *update* tidak mengganggu operasional bisnis.


## Mengakses SQL
Ada banyak antarmuka (*interfaces*) untuk mengakses SQL dan banyak versi SQL yang berbeda. Salah satu cara untuk mengakses SQL adalah melalui *command line* Linux.

Untuk mengakses SQL dari Linux, Anda perlu mengetikkan perintah untuk versi SQL yang ingin Anda gunakan. Sebagai contoh, jika Anda ingin mengakses SQLite, Anda dapat memasukkan perintah `sqlite3` di *command line*.

Setelah ini, setiap perintah yang diketik di *command line* akan diarahkan ke SQL alih-alih perintah Linux.

## Perbedaan Filtering antara Linux dan SQL
Meskipun Linux dan SQL sama-sama memungkinkan Anda untuk memfilter data, ada beberapa perbedaan yang memengaruhi mana yang harus Anda pilih.

### Tujuan (Purpose)
Linux memfilter data dalam konteks file dan direktori pada sistem komputer. Ini digunakan untuk tugas-tugas seperti mencari file tertentu, memanipulasi izin file (*file permissions*), atau mengelola proses.

SQL digunakan untuk memfilter data di dalam sistem manajemen database (*database management system*). SQL digunakan untuk melakukan *query* dan memanipulasi data yang disimpan dalam tabel, serta mengambil informasi spesifik berdasarkan kriteria yang ditentukan.

### Sintaksis (Syntax)
Linux menggunakan berbagai perintah dan opsi *command-line* yang spesifik untuk setiap alat filtering. Sintaksisnya bervariasi tergantung pada alat dan tujuannya. Beberapa contoh perintah Linux adalah `find`, `sed`, `cut`, dan `egrep`.

SQL menggunakan Structured Query Language (SQL), sebuah bahasa terstandarisasi dengan kata kunci (*keywords*) dan klausa (*clauses*) spesifik untuk memfilter data di berbagai database SQL. Beberapa contoh kata kunci dan klausa SQL adalah `WHERE`, `SELECT`, dan `JOIN`.

### Struktur (Structure)
SQL menawarkan jauh lebih banyak struktur dibandingkan Linux, yang lebih bebas (*free-form*) dan tidak serapi SQL.

Sebagai contoh, jika Anda ingin mengakses log upaya login karyawan, SQL akan memisahkan setiap catatan (*record*) ke dalam kolom-kolom. Linux akan mencetak data sebagai satu baris teks tanpa organisasi seperti ini. Akibatnya, memilih kolom tertentu untuk dianalisis akan lebih mudah dan lebih efisien di SQL.

Dari segi struktur, SQL memberikan hasil yang lebih mudah dibaca dan dapat disesuaikan lebih cepat dibandingkan saat menggunakan Linux.

### Menggabungkan Tabel (Joining Tables)
Beberapa keputusan terkait keamanan membutuhkan informasi dari tabel yang berbeda. SQL memungkinkan analis untuk menggabungkan (*join*) beberapa tabel bersama-sama saat mengembalikan data. Linux tidak memiliki fungsionalitas yang sama; Linux tidak memungkinkan data dihubungkan ke informasi lain di komputer Anda. Ini lebih membatasi bagi seorang analis yang sedang menelusuri log keamanan.

### Penggunaan Terbaik (Best Uses)
Sebagai analis keamanan, penting untuk memahami kapan Anda dapat menggunakan alat yang mana. Meskipun SQL memiliki struktur yang lebih terorganisir dan memungkinkan Anda untuk menggabungkan tabel, ini bukan berarti tidak ada situasi yang mengharuskan Anda memfilter data di Linux.

Sebagian besar data yang digunakan dalam cybersecurity akan disimpan dalam format database yang bekerja dengan SQL. Namun, log lain mungkin dalam format yang tidak kompatibel dengan SQL. Misalnya, jika data disimpan dalam file teks, Anda tidak dapat mencarinya dengan SQL. Dalam kasus seperti itu, berguna untuk mengetahui cara memfilter di Linux.
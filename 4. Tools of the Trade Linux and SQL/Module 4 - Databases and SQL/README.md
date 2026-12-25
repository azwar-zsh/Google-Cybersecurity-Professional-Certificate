# Module 4 - Databases and SQL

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

# Menjalankan Query SQL Dasar (SELECT dan FROM)

## Menulis Query SQL Pertama
Dalam tugas kerja sebagai *security analyst*, Anda mungkin perlu menentukan komputer mana yang telah ditugaskan untuk karyawan tertentu. Misalnya, kita memiliki akses ke tabel karyawan (*employees table*) yang memiliki lima kolom. Dua di antaranya, `employee_id` dan `device_id`, berisi informasi yang kita butuhkan. Kita akan menulis *query* ke tabel ini yang mengembalikan hanya dua kolom tersebut.

Dua kata kunci (*keywords*) SQL yang dibutuhkan untuk *query* SQL dasar adalah `SELECT` dan `FROM`:
* `SELECT` menunjukkan kolom mana yang akan dikembalikan.
* `FROM` menunjukkan tabel mana yang akan ditanyakan (*queried*).

Penggunaan kata kunci ini dalam SQL sangat mirip dengan bagaimana kita menggunakannya dalam bahasa sehari-hari. Misalnya, kita bisa meminta teman untuk "memilih apel dan pisang dari kotak besar" ketika pergi membeli buah. Logika ini sudah sangat mirip dengan cara kerja SQL.

## Menyusun Pernyataan SQL
Kita mulai dengan mengetik pernyataan SQL. Setelah `FROM`, kita mengidentifikasi bahwa informasi akan ditarik dari tabel karyawan. Setelah `SELECT`, kita menuliskan `employee_id` dan `device_id` untuk menunjukkan dua kolom yang ingin kita kembalikan dari tabel ini. Perhatikan bagaimana tanda koma digunakan untuk memisahkan dua kolom yang ingin kita kembalikan.

## Aturan Sintaksis SQL
Sintaksis (*syntax*) mengacu pada aturan yang menentukan apa yang terstruktur dengan benar dalam bahasa pemrograman. Ada beberapa aspek kunci sintaksis SQL yang perlu diperhatikan:
* **Case-insensitive**: Kata kunci SQL tidak peka huruf besar-kecil. Anda bisa menulis `select` dan `from` dalam huruf kecil, tetapi menempatkannya dalam huruf kapital membuat *query* lebih mudah dipahami.
* **Titik koma**: Titik koma (`;`) ditempatkan di akhir pernyataan SQL.

Setelah *query* selesai ditulis, kita menjalankannya dengan menekan Enter. Output-nya akan memberikan informasi yang kita butuhkan untuk mencocokkan karyawan dengan komputer mereka.

## Memilih Semua Kolom (SELECT *)
Misalkan Anda ingin tahu dari departemen mana karyawan yang menggunakan komputer berasal, atau nama pengguna mereka, atau kantor tempat mereka bekerja. Untuk melakukan itu, kita dapat menggunakan SQL untuk mencetak semua kolom dari tabel. Kita dapat melakukan ini dengan menempatkan tanda bintang (`*`) setelah `SELECT`. Ini biasanya disebut sebagai "*select all*" (pilih semua). Ketika kita menjalankan *query* ini ke tabel karyawan, kita akan mendapatkan tabel lengkap di output-nya.


## Struktur Dasar SQL Query
Ada dua kata kunci (*keywords*) esensial dalam setiap SQL query: **SELECT** dan **FROM**. Anda akan menggunakan kedua kata kunci ini setiap kali ingin melakukan query ke database SQL. Menggunakan keduanya secara bersamaan membantu SQL mengidentifikasi data apa yang Anda butuhkan dari database dan tabel mana Anda mengembalikannya.

Berikut adalah contoh SQL query:

```sql
SELECT employee_id, device_id
FROM employees;
```

Dalam bacaan dan kuis kursus ini, digunakan database sampel bernama **Chinook database** untuk menjalankan query. Chinook database berisi data yang mungkin dibuat di sebuah perusahaan media digital. Seorang *security analyst* yang bekerja di perusahaan ini mungkin perlu melakukan query terhadap data tersebut. Sebagai contoh, database ini berisi sebelas tabel, termasuk tabel `employees`, tabel `customers`, dan tabel `invoices`. Tabel-tabel ini berisi data seperti nama dan alamat.

Sebagai contoh, Anda dapat menjalankan query ini untuk mengembalikan data dari tabel `customers` di Chinook database:

```sql
SELECT customerid, city, country
FROM customers;
```

## SELECT
Kata kunci **SELECT** menunjukkan kolom mana yang akan dikembalikan. Sebagai contoh, Anda bisa mengembalikan kolom `customerid` dari Chinook database dengan:

```sql
SELECT customerid
```

Anda juga bisa memilih beberapa kolom dengan memisahkannya menggunakan koma. Sebagai contoh, jika Anda ingin mengembalikan kolom `customerid` dan `city`, Anda harus menulis `SELECT customerid, city`.

Jika Anda ingin mengembalikan semua kolom dalam sebuah tabel, Anda bisa mengikuti kata kunci SELECT dengan tanda bintang (`*`). Baris pertama dalam query akan menjadi `SELECT *`.

> **Catatan:** Meskipun tabel yang Anda query di kursus ini relatif kecil, menggunakan `SELECT *` mungkin tidak disarankan ketika bekerja dengan database dan tabel yang besar; dalam kasus tersebut, output akhir mungkin sulit dipahami dan mungkin lambat untuk dijalankan.

## FROM
Kata kunci SELECT selalu disertai dengan kata kunci **FROM**. FROM menunjukkan tabel mana yang akan di-query. Untuk menggunakan kata kunci FROM, Anda harus menulisnya setelah kata kunci SELECT, sering kali di baris baru, dan mengikutinya dengan nama tabel yang Anda query. Jika Anda ingin mengembalikan semua kolom dari tabel `customers`, Anda bisa menulis:

```sql
SELECT *
FROM customers;
```

Ketika Anda ingin mengakhiri query di sini, Anda meletakkan titik koma (`;`) di akhir untuk memberi tahu SQL bahwa ini adalah keseluruhan query.

> **Catatan:** Pemecahan baris (*line breaks*) tidak diperlukan dalam SQL query, tetapi sering digunakan untuk membuat query lebih mudah dipahami. Jika Anda mau, Anda juga bisa menulis query sebelumnya dalam satu baris sebagai `SELECT * FROM customers;`.

## ORDER BY
Tabel database sering kali sangat rumit, dan di sinilah kata kunci SQL lainnya menjadi berguna. **ORDER BY** adalah kata kunci penting untuk mengorganisir data yang Anda ekstrak dari sebuah tabel.

ORDER BY mengurutkan (*sequences*) catatan (*records*) yang dikembalikan oleh sebuah query berdasarkan kolom tertentu. Ini bisa dalam urutan menaik (*ascending*) maupun menurun (*descending*).

### Sorting dalam Urutan Ascending
Untuk menggunakan kata kunci ORDER BY, tulis di akhir query dan tentukan kolom yang akan menjadi dasar pengurutan. Dalam contoh ini, SQL akan mengembalikan kolom `customerid`, `city`, dan `country` dari tabel `customers`, dan catatan akan diurutkan berdasarkan kolom `city`:

```sql
SELECT customerid, city, country
FROM customers
ORDER BY city;
```

Kata kunci ORDER BY mengurutkan catatan berdasarkan kolom yang ditentukan setelah kata kunci ini. Secara default, seperti yang ditunjukkan dalam contoh ini, urutannya adalah ascending (menaik). Ini berarti:
* Jika Anda memilih kolom yang berisi data numerik, output diurutkan dari terkecil ke terbesar. Sebagai contoh, jika mengurutkan berdasarkan `customerid`, nomor ID diurutkan dari terkecil ke terbesar.
* Jika kolom berisi karakter alfabet, seperti dalam contoh dengan kolom `city`, maka catatan diurutkan dari awal alfabet hingga akhir.

### Sorting dalam Urutan Descending
Anda juga bisa menggunakan ORDER BY dengan kata kunci **DESC** untuk mengurutkan dalam urutan menurun (*descending*). Kata kunci DESC adalah singkatan dari "descending" dan memberi tahu SQL untuk mengurutkan angka dari terbesar ke terkecil, atau secara alfabetis dari Z ke A. Ini bisa dilakukan dengan mengikuti ORDER BY dengan kata kunci DESC. Sebagai contoh, Anda bisa menjalankan query ini untuk memeriksa bagaimana hasilnya berbeda ketika DESC diterapkan:

```sql
SELECT customerid, city, country
FROM customers
ORDER BY city DESC;
```

Sekarang, kota-kota di akhir alfabet dicantumkan terlebih dahulu.

### Sorting Berdasarkan Beberapa Kolom
Anda juga bisa memilih beberapa kolom untuk diurutkan. Sebagai contoh, Anda mungkin pertama memilih `country` dan kemudian kolom `city`. SQL kemudian akan mengurutkan output berdasarkan `country`, dan untuk baris dengan `country` yang sama, SQL akan mengurutkannya berdasarkan `city`. Anda bisa menjalankan ini untuk mengeksplorasi bagaimana SQL menampilkan hasil ini:

```sql
SELECT customerid, city, country
FROM customers
ORDER BY country, city;
```

## Konsep Filtering
Salah satu fitur SQL yang paling kuat adalah kemampuannya untuk menyaring (*filtering*). **Filtering** adalah memilih data yang cocok dengan kondisi tertentu. Pikirkan filtering sebagai cara untuk hanya memilih data yang kita inginkan.

Sebagai analogi, katakanlah kita ingin memilih apel dari sebuah gerobak buah. Filtering memungkinkan kita untuk menentukan jenis apel apa yang ingin kita pilih. Ketika pergi membeli apel, kita mungkin secara eksplisit mengatakan, "Pilih hanya apel yang segar." Ini akan menghilangkan apel yang tidak segar dari pilihan. Itulah yang dimaksud dengan filter!

Sebagai *security analyst*, Anda dapat memfilter tabel upaya login (*login attempts*) untuk menemukan semua upaya dari negara tertentu. Ini bisa dilakukan dengan menerapkan filter pada kolom negara. Misalnya, Anda dapat memfilter untuk hanya mengembalikan catatan (*records*) yang berisi Kanada.

## Operator
Sebelum menulis filter, kita perlu memahami **operator**. Operator adalah simbol atau kata kunci yang mewakili sebuah operasi. Contoh operator adalah operator sama dengan (*equals*). Misalnya, jika kita ingin menemukan semua catatan yang memiliki `USA` di kolom negara, kita menggunakan `country = 'USA'`.

## Mencari Pola dengan Wildcard dan LIKE
Dalam contoh sebelumnya, kondisi filter hanya didasarkan pada pengembalian catatan yang sama persis dengan nilai tertentu. Kita juga dapat membuat kondisi yang lebih kompleks dengan mencari **pola** (*pattern*) alih-alih kata yang tepat.

Misalnya, di tabel karyawan, kita memiliki kolom untuk kantor (*office*). Kita bisa mencari catatan di kolom ini yang cocok dengan pola tertentu. Mungkin kita ingin semua kantor di gedung Timur (*East*). Untuk mencari pola, kita menggunakan **tanda persentase** (`%`) yang bertindak sebagai *wildcard* untuk karakter yang tidak ditentukan. Jika kita menjalankan filter untuk `'East%'`, ini akan mengembalikan semua catatan yang dimulai dengan East, misalnya kantor East-120, East-290, dan East-435.

Saat mencari pola dengan tanda persentase, kita tidak dapat menggunakan operator sama dengan (`=`). Sebagai gantinya, kita menggunakan operator lain, yaitu **LIKE**. `LIKE` adalah operator yang digunakan dengan `WHERE` untuk mencari pola dalam sebuah kolom. Karena `LIKE` adalah operator (mirip dengan tanda sama dengan), kita menggunakannya sebagai pengganti tanda sama dengan. Jadi, ketika tujuan kita adalah mengembalikan semua nilai di kolom kantor yang dimulai dengan kata East, `LIKE` akan muncul dalam klausa `WHERE`.


## Bagaimana Filtering Membantu Analis Keamanan
Sebagai *security analyst*, Anda akan sering bertanggung jawab untuk bekerja dengan log keamanan yang sangat besar dan rumit. Untuk menemukan informasi yang Anda butuhkan, Anda akan sering perlu menggunakan SQL untuk memfilter log tersebut.

Dalam konteks cybersecurity, Anda mungkin menggunakan filter untuk menemukan upaya login dari pengguna tertentu, atau semua upaya login yang dilakukan pada saat terjadi masalah keamanan. Sebagai contoh lain, Anda mungkin memfilter untuk menemukan perangkat yang menjalankan versi tertentu dari sebuah aplikasi.

## WHERE
Untuk membuat filter di SQL, Anda perlu menggunakan kata kunci **WHERE**. WHERE menunjukkan kondisi untuk filter.

Jika Anda perlu mengirim email kepada karyawan dengan jabatan *IT Staff*, Anda mungkin menggunakan query seperti contoh berikut:

```sql
SELECT firstname, lastname, title, email
FROM employees
WHERE title = 'IT Staff';
```

Alih-alih mengembalikan semua catatan (*records*) dalam tabel `employees`, klausa WHERE ini menginstruksikan SQL untuk hanya mengembalikan catatan yang berisi `'IT Staff'` di kolom `title`. Query ini menggunakan operator tanda sama dengan (`=`) untuk menetapkan kondisi tersebut.

> **Catatan:** Anda harus menempatkan titik koma (`;`) di tempat query berakhir. Ketika Anda menambahkan filter ke query dasar, titik koma ditempatkan setelah filter.

## Filtering untuk Pola
Anda juga bisa memfilter berdasarkan sebuah **pola** (*pattern*). Sebagai contoh, Anda dapat mengidentifikasi entri yang dimulai atau diakhiri dengan karakter tertentu. Filtering untuk pola membutuhkan penggabungan dua elemen tambahan ke dalam klausa WHERE Anda:
* Sebuah **wildcard**
* Operator **LIKE**

### Wildcards
**Wildcard** adalah karakter khusus yang dapat digantikan dengan karakter lain apa pun. Dua wildcard yang paling berguna adalah tanda persentase (`%`) dan garis bawah (`_`):
* **Tanda persentase** (`%`) menggantikan sejumlah karakter lain apa pun.
* **Simbol garis bawah** (`_`) hanya menggantikan satu karakter lain.

Wildcard ini dapat ditempatkan setelah sebuah string, sebelum sebuah string, atau di kedua lokasi tergantung pada pola yang Anda filter.

Tabel berikut menyertakan wildcard ini yang diterapkan pada string `'a'` dan contoh hasil yang akan dikembalikan oleh setiap pola:

| Pattern | Hasil yang mungkin dikembalikan |
|---------|--------------------------------|
| `'a%'` | apple123, art, a |
| `'a_'` | as, an, a7 |
| `'a__'` | ant, add, a1c |
| `'%a'` | pizza, Z6ra, a |
| `'_a'` | ma, 1a, Ha |
| `'%a%'` | Again, back, a |
| `'_a_'` | Car, ban, ea7 |

### LIKE
Untuk menerapkan wildcard ke filter, Anda perlu menggunakan operator **LIKE** alih-alih tanda sama dengan (`=`). LIKE digunakan dengan WHERE untuk mencari pola dalam sebuah kolom.

Misalnya, jika Anda ingin mengirim email kepada karyawan dengan jabatan `'IT Staff'` atau `'IT Manager'`, Anda dapat menggunakan operator LIKE yang dikombinasikan dengan wildcard `%`:

```sql
SELECT lastname, firstname, title, email
FROM employees
WHERE title LIKE 'IT%';
```

Query ini mengembalikan semua catatan dengan nilai di kolom `title` yang dimulai dengan pola `'IT'`. Ini berarti baik `'IT Staff'` maupun `'IT Manager'` akan dikembalikan.

Sebagai contoh lain, jika Anda ingin mencari melalui tabel `invoices` untuk menemukan semua pelanggan yang berlokasi di negara bagian dengan singkatan `'NY'`, `'NV'`, `'NS'`, atau `'NT'`, Anda dapat menggunakan pola `'N_'` pada kolom `state`:

```sql
SELECT firstname, lastname, state, country
FROM customers
WHERE state LIKE 'N_';
```

Query ini mengembalikan semua catatan dengan singkatan negara bagian yang mengikuti pola tersebut.

# Operator SQL untuk Filtering Angka, Tanggal, dan Waktu

## Tipe Data yang Digunakan Analis Keamanan
Sebagai *security analyst*, Anda tidak hanya bekerja dengan **data string** (data yang terdiri dari urutan karakter yang berurutan, seperti nama pengguna `analist10`). Anda juga sering bekerja dengan dua tipe data lainnya:

**Data numerik** adalah data yang terdiri dari angka. Tidak seperti string, operasi matematika seperti perkalian atau penambahan dapat digunakan pada data numerik. Beberapa contoh data numerik yang mungkin Anda temui meliputi:
* Jumlah upaya login (*login attempts*)
* Jumlah dari jenis entri log tertentu
* Volume data yang dikirim dari sebuah sumber
* Volume data yang dikirim ke sebuah tujuan

**Data tanggal dan waktu** mengacu pada data yang mewakili tanggal dan/atau waktu. Log biasanya akan memberikan stempel waktu (*timestamp*) pada setiap catatan. Contoh data tanggal dan waktu lainnya meliputi:
* Tanggal login
* Waktu login
* Tanggal untuk patch
* Durasi sebuah koneksi

## Operator Perbandingan
Dalam SQL, filtering data numerik serta tanggal dan waktu sering kali melibatkan operator. Anda dapat menggunakan operator berikut dalam filter Anda untuk memastikan hanya baris yang Anda butuhkan yang dikembalikan:

| Operator | Penggunaan |
|----------|-----------|
| `<` | Kurang dari (*less than*) |
| `>` | Lebih besar dari (*greater than*) |
| `=` | Sama dengan (*equal to*) |
| `<=` | Kurang dari atau sama dengan (*less than or equal to*) |
| `>=` | Lebih besar dari atau sama dengan (*greater than or equal to*) |
| `<>` | Tidak sama dengan (*not equal to*) |

> **Catatan:** Anda juga dapat menggunakan `!=` sebagai operator alternatif untuk "tidak sama dengan".

## Menggunakan Operator dalam Klausa WHERE
Operator perbandingan ini digunakan dalam klausa `WHERE` di akhir sebuah query.

Sebagai contoh konteks keamanan, katakanlah Anda ingin menemukan upaya login yang dilakukan setelah jam 6 sore. Karena ini sudah melewati jam kerja normal, Anda ingin mencari pola yang mencurigakan. Anda dapat mengidentifikasi upaya ini dengan menggunakan operator lebih besar dari (`>`) dalam filter Anda:

```sql
SELECT *
FROM log_in_attempts
WHERE time > '18:00';
```

Query ini mengembalikan daftar upaya login yang dilakukan setelah jam 6 sore.

Sebagai contoh lain, query berikut menggunakan operator `>` untuk memfilter kolom `birthdate`:

```sql
SELECT firstname, lastname, birthdate
FROM employees
WHERE birthdate > '1970-01-01';
```

Query ini mengembalikan nama depan dan nama belakang karyawan yang lahir setelah, tetapi tidak tepat pada, `'1970-01-01'` (1 Januari 1970). Jika Anda menggunakan operator `>=` sebagai gantinya, hasilnya juga akan menyertakan catatan yang tepat pada `'1970-01-01'`.

Dengan kata lain, operator `>` bersifat **eksklusif** (*exclusive*) dan operator `>=` bersifat **inklusif** (*inclusive*). Operator eksklusif adalah operator yang tidak menyertakan nilai perbandingan, sedangkan operator inklusif adalah operator yang menyertakan nilai perbandingan.

## Operator BETWEEN
Operator lain yang digunakan untuk data numerik serta tanggal dan waktu adalah operator **BETWEEN**. BETWEEN memfilter angka atau tanggal dalam sebuah rentang (*range*).

Misalnya, jika Anda ingin menemukan semua patch yang diinstal antara 1 Maret 2021 dan 1 September 2021, Anda dapat menggunakan BETWEEN:

```sql
SELECT *
FROM machines
WHERE OS_patch_date BETWEEN '2021-03-01' AND '2021-09-01';
```

Mari kita uraikan pernyataan ini. Setelah `WHERE`, kita menunjukkan kolom mana yang akan difilter (dalam kasus ini `OS_patch_date`). Selanjutnya datang operator `BETWEEN`. Kita kemudian menambahkan awal rentang, mengetik `AND`, lalu menyelesaikan dengan menambahkan akhir rentang dan titik koma.

Sebagai contoh lain, jika Anda ingin menemukan nama depan dan belakang semua karyawan yang direkrut antara 1 Januari 2002 dan 1 Januari 2003, Anda dapat menggunakan BETWEEN sebagai berikut:

```sql
SELECT firstname, lastname, hiredate
FROM employees
WHERE hiredate BETWEEN '2002-01-01' AND '2003-01-01';
```

> **Catatan:** Operator BETWEEN bersifat **inklusif**. Ini berarti catatan dengan `hiredate` 1 Januari 2002 atau 1 Januari 2003 juga disertakan dalam hasil query di atas.

## Aturan Tanda Kutip
Hal penting yang perlu diperhatikan adalah bahwa ketika kita memfilter **string**, **tanggal**, dan **waktu**, kita menggunakan tanda kutip (`' '`) untuk menentukan apa yang kita cari. Namun, untuk **angka** (numerik), kita tidak menggunakan tanda kutip.

## Logical Operators
**AND**, **OR**, dan **NOT** memungkinkan Anda untuk memfilter query agar mengembalikan informasi spesifik yang membantu pekerjaan Anda sebagai *security analyst*. Ketiganya dikategorikan sebagai **logical operators** (operator logika).

## AND
Operator **AND** digunakan untuk memfilter berdasarkan dua kondisi. AND menentukan bahwa **kedua kondisi harus terpenuhi secara bersamaan**.

Sebagai contoh, sebuah masalah cybersecurity mungkin hanya memengaruhi akun pelanggan yang memenuhi dua kondisi sekaligus: ditangani oleh *support representative* dengan ID 5 **dan** berlokasi di USA. Untuk menemukan nama dan email pelanggan tersebut, Anda menempatkan kedua kondisi di kedua sisi operator AND dalam klausa `WHERE`:

```sql
SELECT firstname, lastname, email, country, supportrepid
FROM customers
WHERE supportrepid = 5 AND country = 'USA';
```

Menjalankan query ini akan mengembalikan empat baris informasi tentang pelanggan. Anda dapat menggunakan informasi ini untuk menghubungi mereka terkait masalah keamanan tersebut.

## OR
Operator **OR** juga menghubungkan dua kondisi, tetapi OR menentukan bahwa **salah satu kondisi boleh terpenuhi**. OR mengembalikan hasil di mana kondisi pertama, kondisi kedua, atau keduanya terpenuhi.

Sebagai contoh, jika Anda bertanggung jawab menemukan semua pelanggan yang berada di USA atau Kanada agar Anda dapat mengomunikasikan informasi tentang pembaruan keamanan, Anda bisa menggunakan operator OR untuk menemukan semua catatan yang dibutuhkan. Anda menempatkan kedua kondisi di kedua sisi operator OR dalam klausa `WHERE`:

```sql
SELECT firstname, lastname, email, country
FROM customers
WHERE country = 'Canada' OR country = 'USA';
```

Query ini mengembalikan semua pelanggan yang berada di US atau Kanada.

> **Catatan:** Meskipun kedua kondisi didasarkan pada kolom yang sama, Anda tetap perlu menuliskan kedua kondisi secara lengkap. Misalnya, query pada contoh sebelumnya berisi filter `WHERE country = 'Canada' OR country = 'USA'`.

## NOT
Berbeda dengan dua operator sebelumnya, operator **NOT** hanya bekerja pada **satu kondisi**, bukan beberapa kondisi. Operator NOT menegasikan (*negates*) sebuah kondisi. Ini berarti SQL mengembalikan semua catatan yang **tidak cocok** dengan kondisi yang ditentukan dalam query.

Sebagai contoh, jika sebuah masalah cybersecurity tidak memengaruhi pelanggan di USA tetapi mungkin memengaruhi pelanggan di negara lain, Anda dapat mengembalikan semua pelanggan yang **bukan** di USA. Ini lebih efisien daripada membuat kondisi individual untuk semua negara lainnya. Untuk menggunakan operator NOT untuk tugas ini, tuliskan query berikut dan tempatkan NOT tepat setelah `WHERE`:

```sql
SELECT firstname, lastname, email, country
FROM customers
WHERE NOT country = 'USA';
```

SQL akan mengembalikan setiap entri di mana pelanggan tidak berasal dari USA.

> **Pro tip:** Cara lain untuk menemukan nilai yang tidak sama dengan nilai tertentu adalah dengan menggunakan operator `<>` atau operator `!=`. Sebagai contoh, `WHERE country <> 'USA'` dan `WHERE country != 'USA'` adalah filter yang sama dengan `WHERE NOT country = 'USA'`.

## Menggabungkan Logical Operators
Logical operators dapat digabungkan dalam filter. Sebagai contoh, jika Anda mengetahui bahwa baik USA maupun Kanada tidak terpengaruh oleh sebuah masalah cybersecurity, Anda dapat menggabungkan operator untuk mengembalikan pelanggan di semua negara selain dua negara tersebut.

Dalam query berikut, NOT ditempatkan sebelum kondisi pertama, kemudian digabungkan ke kondisi kedua dengan AND, dan NOT juga ditempatkan sebelum kondisi kedua tersebut:

```sql
SELECT firstname, lastname, email, country
FROM customers
WHERE NOT country = 'Canada' AND NOT country = 'USA';
```

# Menggabungkan Tabel di SQL dengan INNER JOIN

## Mengapa Perlu Menggabungkan Tabel?
Menggabungkan tabel saat melakukan query ke database sangat membantu ketika Anda memerlukan informasi dari dua tabel yang berbeda. Sebagai contoh, katakanlah kita memiliki dua tabel: satu yang berisi informasi tentang kerentanan keamanan sistem operasi (*OS security vulnerabilities*), dan satu lagi berisi daftar mesin di perusahaan beserta sistem operasinya. Dengan menggabungkan keduanya, kita bisa mendapatkan daftar mesin yang rentan (*vulnerable machines*).

## Sintaks Mengidentifikasi Kolom dari Tabel Tertentu
Ketika bekerja dengan dua tabel, kita perlu memberi tahu SQL dari tabel mana sebuah kolom berasal. Misalnya, jika kolom `Employee_id` ada di tabel `employees` dan juga di tabel `machines`, SQL perlu tahu kolom mana yang kita maksud.

Cara mengatasinya adalah dengan menulis **nama tabel terlebih dahulu, lalu titik (`.`), dan kemudian nama kolom**. Contoh:
* `employees.Employee_id` merujuk pada kolom `Employee_id` di tabel `employees`.
* `machines.Employee_id` merujuk pada kolom `Employee_id` di tabel `machines`.

## Mengidentifikasi Kolom Bersama untuk JOIN
Sebelum melakukan JOIN, kita perlu mengidentifikasi **kolom bersama** (*shared column*) yang akan digunakan untuk menghubungkan dua tabel. Kolom ini biasanya berupa **primary key** di satu tabel yang juga menjadi **foreign key** di tabel lain.

Dalam contoh kita, `Employee_id` adalah primary key di tabel `employees` (karena setiap baris memiliki nilai unik dan tidak ada nilai kosong), dan sekaligus menjadi foreign key di tabel `machines`. Kita akan menggunakan kolom ini untuk menghubungkan kedua tabel.

## INNER JOIN
**INNER JOIN** adalah jenis JOIN yang mengembalikan baris-baris yang cocok (*matching*) pada kolom tertentu yang ada di lebih dari satu tabel.

Sebagai ilustrasi, jika kita melakukan INNER JOIN berdasarkan `Employee_id` di kedua tabel, dan kedua tabel memiliki nilai `1188` dan `1189` di kolom `Employee_id` masing-masing, maka kedua baris tersebut dianggap cocok. Hasil gabungannya adalah dua baris dengan nilai `1188` dan `1189` beserta semua kolom dari kedua tabel.

## Nilai NULL dalam Tabel
Sebelum menulis query, penting untuk memahami **NULL**. Dalam SQL, NULL mewakili nilai yang hilang (*missing value*) karena alasan apa pun. Dalam konteks kita, NULL bisa berarti sebuah mesin yang belum ditugaskan ke karyawan mana pun. Baris dengan NULL tidak akan muncul di hasil INNER JOIN karena tidak ada kecocokan.

## Contoh Query INNER JOIN Lengkap
Misalkan kita ingin mendapatkan daftar pengguna beserta lokasi kantor mereka, sekaligus menunjukkan sistem operasi yang mereka gunakan di mesinnya. `Employee_id` adalah kolom bersama yang bisa kita gunakan untuk JOIN, tetapi kita tidak perlu menampilkan kolom ini di hasil akhir.

Query-nya akan terlihat seperti ini:

```sql
SELECT username, office, operating_system
FROM employees
INNER JOIN machines ON employees.Employee_id = machines.Employee_id;
```

Mari kita uraikan:
* `SELECT username, office, operating_system` menentukan kolom-kolom yang ingin kita tampilkan di hasil.
* `FROM employees` menetapkan `employees` sebagai tabel pertama (atau tabel kiri / *left table*).
* `INNER JOIN machines` memberitahu SQL untuk melakukan INNER JOIN dan menyebutkan tabel kedua yang ingin digabungkan (tabel kanan / *right table*).
* `ON employees.Employee_id = machines.Employee_id` menentukan kolom apa yang menjadi dasar penggabungan. Karena kita menggunakan dua tabel, kita harus mengidentifikasi nama tabel diikuti nama kolom.

Hasil query ini akan menampilkan catatan yang cocok pada kolom `Employee_id`. Setiap catatan berisi kolom dari kedua tabel, tetapi hanya kolom yang sudah kita tentukan di pernyataan `SELECT` yang akan ditampilkan.

## INNER JOIN
Jenis JOIN pertama yang mungkin Anda gunakan adalah **INNER JOIN**. INNER JOIN mengembalikan baris-baris yang cocok (*matching*) pada kolom tertentu yang ada di lebih dari satu tabel.

INNER JOIN hanya mengembalikan baris yang memiliki kecocokan. Namun, seperti jenis JOIN lainnya, INNER JOIN mengembalikan semua kolom yang ditentukan dari semua tabel yang digabungkan. Misalnya, jika query menggabungkan dua tabel dengan `SELECT *`, maka semua kolom di kedua tabel akan dikembalikan.

> **Catatan:** Jika sebuah kolom ada di kedua tabel, kolom tersebut akan dikembalikan dua kali ketika `SELECT *` digunakan.

### Sintaks INNER JOIN
Untuk menulis query menggunakan INNER JOIN, Anda bisa menggunakan sintaks berikut:

```sql
SELECT *
FROM employees
INNER JOIN machines ON employees.device_id = machines.device_id;
```

Anda harus menentukan dua tabel yang akan digabungkan dengan menyertakan tabel pertama atau tabel **kiri** (*left table*) setelah `FROM`, dan tabel kedua atau tabel **kanan** (*right table*) setelah `INNER JOIN`.

Setelah nama tabel kanan, gunakan kata kunci `ON` dan operator `=` untuk menunjukkan kolom yang menjadi dasar penggabungan tabel. Penting untuk menentukan nama tabel **dan** nama kolom di bagian ini dengan menempatkan titik (`.`) di antara tabel dan kolom.

Selain memilih semua kolom, Anda juga bisa memilih hanya kolom tertentu. Misalnya, jika Anda hanya ingin JOIN mengembalikan kolom `username`, `operating_system`, dan `device_id`, Anda dapat menulis query ini:

```sql
SELECT username, operating_system, employees.device_id
FROM employees
INNER JOIN machines ON employees.device_id = machines.device_id;
```

> **Catatan:** Dalam contoh query di atas, `username` dan `operating_system` hanya muncul di salah satu dari dua tabel, sehingga cukup ditulis dengan nama kolomnya saja. Di sisi lain, karena `device_id` muncul di kedua tabel, Anda perlu menentukan yang mana yang akan dikembalikan dengan menyebutkan nama tabel dan nama kolom (`employees.device_id`).

## OUTER JOIN
Outer JOIN memperluas apa yang dikembalikan dari sebuah JOIN. Setiap jenis outer JOIN mengembalikan semua baris dari salah satu tabel atau dari kedua tabel.

### LEFT JOIN
Ketika menggabungkan dua tabel, **LEFT JOIN** mengembalikan **semua catatan dari tabel pertama**, tetapi hanya mengembalikan baris dari tabel kedua yang cocok pada kolom yang ditentukan.

Sintaks untuk menggunakan LEFT JOIN ditunjukkan dalam query berikut:

```sql
SELECT *
FROM employees
LEFT JOIN machines ON employees.device_id = machines.device_id;
```

Seperti semua JOIN, Anda harus menentukan tabel pertama atau tabel kiri sebagai tabel yang muncul setelah `FROM`, dan tabel kedua atau tabel kanan sebagai tabel yang muncul setelah `LEFT JOIN`. Dalam contoh query di atas, karena `employees` adalah tabel kiri, maka semua catatan dari tabel ini dikembalikan. Hanya catatan yang cocok pada kolom `device_id` yang dikembalikan dari tabel kanan, yaitu `machines`.

### RIGHT JOIN
Ketika menggabungkan dua tabel, **RIGHT JOIN** mengembalikan **semua catatan dari tabel kedua**, tetapi hanya mengembalikan baris dari tabel pertama yang cocok pada kolom yang ditentukan.

Query berikut mendemonstrasikan sintaks untuk RIGHT JOIN:

```sql
SELECT *
FROM employees
RIGHT JOIN machines ON employees.device_id = machines.device_id;
```

RIGHT JOIN memiliki sintaks yang sama dengan LEFT JOIN, dengan satu-satunya perbedaan adalah kata kunci `RIGHT JOIN` menginstruksikan SQL untuk menghasilkan output yang berbeda. Query ini mengembalikan semua catatan dari `machines`, yang merupakan tabel kedua atau tabel kanan. Hanya catatan yang cocok yang dikembalikan dari `employees`, yang merupakan tabel pertama atau tabel kiri.

> **Catatan:** Anda dapat menggunakan LEFT JOIN dan RIGHT JOIN dan mendapatkan hasil yang sama persis jika Anda menggunakan tabel dalam urutan terbalik. Query RIGHT JOIN berikut mengembalikan hasil yang sama persis dengan query LEFT JOIN yang ditunjukkan di bagian sebelumnya:

```sql
SELECT *
FROM machines
RIGHT JOIN employees ON employees.device_id = machines.device_id;
```

Yang perlu Anda lakukan hanyalah menukar urutan tabel yang muncul sebelum dan sesudah kata kunci yang digunakan untuk JOIN, dan Anda akan telah menukar tabel kiri dan kanan.

### FULL OUTER JOIN
**FULL OUTER JOIN** mengembalikan **semua catatan dari kedua tabel**. Anda bisa memandangnya sebagai cara untuk menggabungkan dua tabel secara sepenuhnya.

Anda dapat meninjau sintaks untuk menggunakan FULL OUTER JOIN dalam query berikut:

```sql
SELECT *
FROM employees
FULL OUTER JOIN machines ON employees.device_id = machines.device_id;
```

Hasil dari query FULL OUTER JOIN mencakup semua catatan dari kedua tabel. Mirip dengan INNER JOIN, urutan tabel tidak mengubah hasil dari query ini.


# Glosarium Modul 4

* **Database**: Kumpulan informasi atau data yang terorganisir.
* **Date and time data**: Data yang mewakili sebuah tanggal dan/atau waktu.
* **Exclusive operator**: Operator yang tidak menyertakan nilai perbandingan (contoh: `<` atau `>`).
* **Filtering**: Proses memilih data yang cocok dengan kondisi tertentu.
* **Foreign key**: Kolom dalam sebuah tabel yang berfungsi sebagai *primary key* (kunci utama) di tabel lain, digunakan untuk menghubungkan kedua tabel.
* **Inclusive operator**: Operator yang menyertakan nilai perbandingan (contoh: `<=`, `>=`, atau `BETWEEN`).
* **Log**: Catatan peristiwa (*events*) yang terjadi di dalam sistem sebuah organisasi.
* **Numeric data**: Data yang terdiri dari angka dan dapat dioperasikan secara matematika.
* **Operator**: Simbol atau kata kunci yang mewakili sebuah operasi tertentu dalam *query*.
* **Primary key**: Kolom di mana setiap barisnya memiliki entri yang benar-benar unik dan tidak boleh kosong (*null*).
* **Query**: Permintaan data dari sebuah tabel *database* atau kombinasi dari beberapa tabel.
* **Relational database**: *Database* terstruktur yang berisi tabel-tabel yang saling berhubungan (*related*) satu sama lain.
* **String data**: Data yang terdiri dari urutan karakter yang berurutan (bisa berupa huruf, angka, atau simbol).
* **SQL (Structured Query Language)**: Bahasa pemrograman yang digunakan untuk membuat, berinteraksi dengan, dan meminta informasi dari sebuah *database*.
* **Syntax**: Aturan-aturan yang menentukan struktur yang benar dalam sebuah bahasa pemrograman atau komputasi.
* **Wildcard**: Karakter khusus (seperti `%` atau `_`) yang dapat digunakan sebagai pengganti karakter lain yang tidak ditentukan saat mencari pola data.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Linux%20commands%20in%20the%20Bash%20shell/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 5 - Module 1 ➡️](../../5.%20Assets%2C%20Threats%2C%20and%20Vulnerabilities/Module%201%20-%20Introduction%20to%20asset%20security/README.md)

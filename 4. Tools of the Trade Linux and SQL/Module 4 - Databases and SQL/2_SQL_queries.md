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
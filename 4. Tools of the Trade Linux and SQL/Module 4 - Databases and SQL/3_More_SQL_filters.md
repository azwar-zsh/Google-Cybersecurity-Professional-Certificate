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


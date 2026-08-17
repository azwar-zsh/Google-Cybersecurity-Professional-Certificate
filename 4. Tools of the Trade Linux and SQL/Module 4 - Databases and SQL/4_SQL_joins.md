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

```
1
```


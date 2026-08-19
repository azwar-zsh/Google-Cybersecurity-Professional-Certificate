# Ekspresi Reguler (Regular Expressions/Regex) di Python

## Apa itu Regular Expression (Regex)?
Regular expression, atau sering disingkat sebagai **regex**, adalah urutan karakter yang membentuk sebuah pola pencarian. Dalam konteks keamanan siber, regex sangat berguna untuk mencari pola kompleks seperti alamat IP, email, atau ID perangkat di dalam file log yang memiliki ribuan baris. 

Sebagai analis keamanan, kita jarang mengetahui string persis yang kita cari. Dengan regex, kita tidak perlu mengetahui email atau IP spesifik untuk mengekstraknya. Kita cukup memberi tahu Python bagaimana struktur data tersebut, dan Python akan mengekstrak semua string yang cocok dengan pola tersebut secara efisien.

## Menggunakan Regex di Python
Untuk menggunakan regex di Python, Anda harus mengimpor modul `re` terlebih dahulu dengan perintah `import re`. Pola regex disimpan dalam Python sebagai string. 

Salah satu fungsi yang paling sering digunakan adalah **`re.findall()`**, yang mengembalikan daftar (*list*) dari semua kecocokan pola regex yang ditemukan. Fungsi ini membutuhkan dua parameter:
1. String yang berisi pola regex.
2. String teks (atau log) yang ingin Anda cari.

## Simbol Regex untuk Tipe Karakter
Pola regex terdiri dari karakter alfanumerik dan simbol khusus. Jika Anda hanya menggunakan karakter alfanumerik biasa (seperti `"ts"`), Python hanya akan mencari teks persis tersebut. Untuk pencarian yang lebih fleksibel, Anda dapat menggunakan simbol-simbol berikut:

* **`\w`** : Mencocokkan karakter alfanumerik apa pun (A-z, 0-9) serta garis bawah (*underscore* `_`).
* **`\d`** : Mencocokkan satu digit angka (0-9).
* **`\s`** : Mencocokkan karakter spasi kosong (*whitespace* seperti spasi, tab, atau baris baru).
* **`.`** : Mencocokkan karakter apa pun (huruf, angka, simbol, spasi), kecuali baris baru (*newline*).
* **`\.`** : Mencocokkan karakter titik (`.`) secara harfiah. Garis miring terbalik (`\`) diperlukan untuk "meloloskan" (*escape*) makna khusus dari simbol titik agar Python membacanya sebagai tanda baca titik, bukan sebagai "karakter apa pun".

## Simbol Regex untuk Kuantitas (Quantifiers)
Simbol-simbol ini diletakkan setelah sebuah karakter atau simbol tipe karakter untuk menentukan berapa kali pola tersebut boleh muncul secara berurutan:

* **`+`** : Mencocokkan **satu atau lebih** kemunculan. (Contoh: `\d+` akan mencocokkan `1`, `12`, atau `12345` sebagai satu kesatuan).
* **`*`** : Mencocokkan **nol, satu, atau lebih** kemunculan.
* **`{n}`** : Mencocokkan **tepat *n*** kemunculan. (Contoh: `\d{4}` mencari tepat 4 digit angka berurutan).
* **`{m,n}`** : Mencocokkan antara ***m* (minimum) dan *n* (maksimum)** kemunculan. (Contoh: `\d{1,3}` mencari 1, 2, atau 3 digit angka).

> **Catatan Pemindaian:** Python memindai string dari kiri ke kanan. Jika Anda menggunakan `\d{2}` pada string `"123"`, Python akan mencocokkan `"12"`, lalu memulai proses pencarian ulang dari digit ketiga (`"3"`).

## Membangun Pola Regex (Studi Kasus)
Membangun regex membutuhkan kemampuan untuk memecah pola yang Anda cari menjadi bagian-bagian kecil dan mewakilinya dengan simbol yang tepat.

### Studi Kasus 1: Mengekstrak Alamat Email
Alamat email memiliki struktur umum: teks alfanumerik, simbol `@`, teks alfanumerik (nama domain), titik `.`, dan ekstensi domain (seperti `com` atau `net`). Kita bisa menyusun polanya seperti ini:
1. `\w+` untuk *username* (satu atau lebih karakter alfanumerik).
2. `@` untuk simbol *at* (ditulis langsung).
3. `\w+` untuk nama domain.
4. `\.` untuk titik (harus di-*escape*).
5. `\w+` untuk ekstensi domain.

Pola lengkapnya menjadi: `"\w+@\w+\.\w+"`. Ketika dimasukkan ke dalam `re.findall()`, Python akan mengekstrak semua alamat email dari log dan mengabaikan teks lainnya.

### Studi Kasus 2: Mengekstrak Username dan Jumlah Login
Bayangkan Anda memiliki string log: `"1001 bmoreno: 12 Marketing 1002 tshah: 7 Human Resources"`. Anda ingin mengekstrak *username* dan jumlah percobaan loginnya saja (misal: `bmoreno: 12`), tanpa ID karyawan atau departemennya. Anda bisa memecahnya menjadi:
1. `\w+` untuk *username*.
2. `:` untuk simbol titik dua.
3. `\s` untuk spasi setelah titik dua.
4. `\d+` untuk angka jumlah login.

Pola lengkapnya: `"\w+:\s\d+"`.

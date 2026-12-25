# Module 3 - Work with strings and lists

## Mengapa String Penting bagi Analis Keamanan?
Kemampuan bekerja dengan data string sangat penting dalam profesi keamanan siber. Sebagai analis, string adalah salah satu tipe data yang paling sering Anda temui. Data string digunakan untuk menyimpan informasi yang tidak perlu dimanipulasi secara matematis, seperti:

* **Alamat IP** (IP addresses)
* **Nama pengguna** (usernames)
* **URL**
* **ID karyawan** (employee IDs)

Anda mungkin perlu mencari nama pengguna untuk menemukan pola dalam informasi login, mengekstrak bagian tertentu dari alamat IP, atau memverifikasi apakah nama pengguna memenuhi kriteria yang dipersyaratkan. Jika Anda mengetahui bahwa alamat IP tertentu dikaitkan dengan *malware*, Anda bisa mencari alamat ini di log jaringan.

## Dasar-Dasar String
String adalah data yang terdiri dari urutan karakter yang berurutan. Dalam Python, string ditulis di antara tanda kutip. Anda bisa menggunakan tanda kutip ganda (`""`) atau tunggal (`''`), tetapi dalam kursus ini kita menggunakan tanda kutip ganda secara konsisten.

**Contoh string yang valid:**
* `"Hello"`
* `"123"`
* `"Number 1!"`

Anda juga dapat menyimpan string dalam variabel:

```python
my_string = "keamanan"
```

## Fungsi `str()`: Mengkonversi ke String
Fungsi **`str()`** adalah fungsi bawaan yang mengubah objek input menjadi string. Mengkonversi objek ke string memungkinkan kita melakukan tugas-tugas yang hanya mungkin dilakukan pada string, seperti mencari atau mengekstrak irisan.

Sebagai analis, Anda mungkin menggunakan ini saat bekerja dengan ID numerik dalam log keamanan yang tidak akan digunakan dalam proses matematis. Misalnya, mengkonversi employee ID `19329302` menjadi string:

```python
new_string = str(123)        # Mengkonversi integer 123 menjadi string "123"
string_id = str(19329302)    # Mengkonversi employee ID menjadi string
```

Setelah dikonversi, variabel tersebut berisi string tiga karakter: `"1"`, `"2"`, dan `"3"`. Anda bisa memverifikasi tipe datanya dengan `print(type(new_string))`.

## Fungsi `len()`: Menghitung Panjang String
Fungsi **`len()`** mengembalikan jumlah elemen dalam suatu objek. Ketika digunakan pada string, fungsi ini memberi tahu kita berapa banyak karakter yang dimiliki string tersebut.

### Contoh Keamanan: Validasi Alamat IPv4
Alamat IPv4 memiliki maksimal 15 karakter. Seorang profesional keamanan dapat menggunakan `len()` untuk memeriksa apakah alamat IPv4 valid. Jika panjangnya lebih dari 15 karakter, maka itu adalah alamat IPv4 yang tidak valid.

### Contoh Keamanan: Validasi Device ID
Jika sebuah device ID harus memenuhi standar berisi tepat tujuh karakter, Anda bisa menggabungkan `len()` dengan pernyataan kondisional:

```python
device_id_length = len("h32rb17")
if device_id_length == 7:
    print("The device ID has 7 characters.")
```

Contoh sederhana lainnya, mencetak panjang string `"Hello"`:

```python
print(len("Hello"))   # Output: 5
```

Fungsi `len()` dimasukkan ke dalam fungsi `print()` karena kita ingin menghitung panjangnya terlebih dahulu, lalu mencetak hasilnya ke layar.

## Concatenation: Menggabungkan String
**Concatenation string** adalah proses menggabungkan dua string bersama-sama menggunakan operator penambahan `+`.

```python
print("Hello" + "world")   # Output: Helloworld
```

Perhatikan bahwa hasilnya adalah `"Helloworld"` **tanpa spasi** di antara dua string. Jika Anda membutuhkan spasi, Anda harus menambahkannya secara eksplisit.

> **Catatan Penting:** Beberapa operator tidak berfungsi untuk string. Misalnya, Anda **tidak dapat** menggunakan tanda minus (`-`) untuk mengurangi dua string.

## Metode String: `.upper()` dan `.lower()`
**Metode** (*method*) adalah fungsi yang termasuk dalam tipe data tertentu. Menggunakan metode string pada tipe data lain, seperti integer, akan menyebabkan *error*. Berbeda dengan fungsi biasa, metode ditulis **setelah** string dengan tanda titik (`.`).

### Metode `.upper()`
Mengembalikan salinan string dalam semua huruf besar:

```python
print("Hello".upper())   # Output: HELLO
print("Information Technology".upper())   # Output: INFORMATION TECHNOLOGY
```

### Metode `.lower()`
Mengembalikan salinan string dalam semua huruf kecil:

```python
print("Hello".lower())   # Output: hello
print("Information Technology".lower())   # Output: information technology
```

## Indeks dalam String
**Indeks** adalah angka yang ditetapkan untuk setiap elemen dalam urutan yang menunjukkan posisinya. Dalam string, setiap karakter memiliki indeksnya sendiri. Di Python, **indeks dimulai dari 0**.

Contoh dengan device ID `"h32rb17"`:

| Karakter | Indeks Positif | Indeks Negatif |
|:--------:|:--------------:|:--------------:|
| h | 0 | -7 |
| 3 | 1 | -6 |
| 2 | 2 | -5 |
| r | 3 | -4 |
| b | 4 | -3 |
| 1 | 5 | -2 |
| 7 | 6 | -1 |

Anda juga dapat menggunakan **indeks negatif**, yang dihitung berdasarkan posisi relatif terhadap karakter terakhir dalam string. Indeks `-1` selalu merujuk pada karakter terakhir.

## Bracket Notation: Mengekstrak Karakter
**Bracket notation** merujuk pada indeks yang ditempatkan dalam kurung siku. Anda dapat menggunakannya untuk mengekstrak bagian dari string.

Misalnya, karakter pertama dari device ID mungkin mewakili karakteristik tertentu dari perangkat:

```python
device_id = "h32rb17"
print("h32rb17"[0])    # Output: h
print(device_id[0])    # Output: h
```

Perhatikan bahwa indeks 1 bukanlah karakter pertama dalam string, karena indeks dimulai dari 0.

## Slicing: Mengambil Bagian dari String
**Irisan** (*slice*) memungkinkan kita mengekstrak lebih dari satu karakter dari string. Ini sering digunakan dalam konteks keamanan ketika Anda hanya tertarik pada bagian tertentu, misalnya angka tertentu dalam alamat IP atau bagian tertentu dari URL.

Saat mengambil irisan, kita menentukan dua indeks:
* **Indeks pertama (start)**: Termasuk dalam output.
* **Indeks kedua (end)**: **Tidak termasuk** dalam output. Python menghentikan irisan pada elemen sebelum indeks kedua.

**Contoh:** Mengekstrak tiga karakter pertama dari device ID:

```python
print("h32rb17"[0:3])   # Output: h32
```

Irisan dimulai dari indeks 0, tetapi indeks kedua (3) dikecualikan, sehingga irisan berakhir pada indeks 2.

**Contoh lain:** Mengambil huruf "ELL" dari "HELLO":

```python
print("HELLO"[1:4])   # Output: ELL
```

Kita mulai dari indeks 1 (huruf E) dan berakhir sebelum indeks 4.

## Metode `.index()`: Mencari dalam String
Metode **`.index()`** menemukan kejadian pertama dari input dalam string dan mengembalikan lokasinya. Ini sangat berguna bagi analis keamanan, misalnya untuk menemukan lokasi simbol `@` dalam email dengan satu baris kode.

### Cara Penggunaan
Karakter yang ingin ditemukan diteruskan sebagai argumen ke metode `.index()`:

```python
print("HELLO".index("E"))   # Output: 1
print("h32rb17".index("r")) # Output: 3
```

### Tiga Hal Penting tentang `.index()`

**1. Hanya mengembalikan kejadian pertama**

Jika karakter muncul beberapa kali, hanya indeks kejadian pertama yang dikembalikan:

```python
print("HELLO".index("L"))   # Output: 2 (bukan 3)
print("r45rt46".index("r")) # Output: 0 (kejadian pertama di indeks 0, bukan 3)
```

**2. Peka huruf besar/kecil (case-sensitive)**

Pastikan Anda menggunakan *case* yang sesuai. String di Python bersifat case-sensitive.

**3. Menghasilkan error jika tidak ditemukan**

Jika input tidak ada dalam string, Python mengembalikan *error*:

```python
print("h32rb17".index("a"))   # Error! "a" tidak ada dalam string
```

## Mencari Substring dengan `.index()`
**Substring** adalah urutan karakter kontinu dalam sebuah string. Misalnya, `"llo"` adalah substring dari `"hello"`.

Metode `.index()` juga dapat digunakan untuk menemukan indeks kejadian pertama dari sebuah substring. Ia mengembalikan indeks dari **karakter pertama** dalam substring tersebut.

```python
tshah_index = "tsnow, tshah, bmoreno - updated".index("tshah")
print(tshah_index)   # Output: 7
```

Substring `"tshah"` dimulai di indeks 7.

> **Peringatan:** Berhati-hatilah saat mencari substring. Jika Anda mencari `"ts"` alih-alih `"tshah"` pada contoh di atas, Python akan mengembalikan `0` karena `"ts"` juga merupakan substring dari `"tsnow"`. Pastikan Anda mencari string yang cukup spesifik.

## Immutability: String Tidak Dapat Diubah
Pernahkah Anda mendengar ungkapan "beberapa hal tidak pernah berubah"? Di Python, string memiliki sifat yang sama. String bersifat **immutable**, artinya tidak dapat diubah setelah dibuat dan diberi nilai.

Contoh:

```python
my_string = "HELLO"
my_string[1] = "A"   # Error! String tidak dapat diubah
```

Meskipun kita mungkin ingin mengubah karakter "E" menjadi "A" agar menjadi "HALLO", kita **tidak bisa** menggunakan notasi indeks untuk melakukan perubahan ini. Anda tidak dapat menetapkan kembali karakter individual setelah string ditentukan.

# Bekerja dengan List dan Algoritma di Python

## List dalam Konteks Keamanan
**List** (*daftar*) adalah struktur data yang terdiri dari kumpulan data dalam bentuk berurutan. List berguna karena memungkinkan Anda menyimpan beberapa bagian data dalam satu variabel, dan satu list dapat berisi beberapa tipe data sekaligus.

Dalam profesi keamanan, Anda akan sering bekerja dengan list, misalnya untuk menyimpan:
* Nama pengguna (*usernames*)
* Alamat IP yang telah mengakses jaringan
* URL dan ID perangkat
* Daftar aplikasi yang diblokir agar tidak berjalan di sistem

Menempatkan data dalam list memungkinkan Anda mengolahnya dengan berbagai cara. Misalnya, Anda dapat menggunakan `for` loop untuk melakukan tindakan yang sama pada semua item dalam list, lalu menggabungkannya dengan pernyataan kondisional agar tindakan tersebut hanya dijalankan jika kondisi tertentu terpenuhi.

## Membuat List dan Mengakses Elemen
Item dalam list dipisahkan dengan koma dan dikelilingi oleh tanda kurung siku `[]`. Anda juga dapat menetapkan list ke sebuah variabel agar lebih mudah digunakan.

```python
my_list = ["a", "b", "c", "d", "e"]
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
```

Sama seperti string, kita mengakses elemen list menggunakan **bracket notation**, yaitu menempatkan nilai indeks di dalam kurung siku setelah variabel list. Ingat, di Python indeks dimulai dari **0**, bukan 1.

| Elemen | Indeks |
|:------:|:------:|
| `"elarson"` | 0 |
| `"fgarcia"` | 1 |
| `"tshah"` | 2 |
| `"sgilmore"` | 3 |

```python
print(my_list[1])          # Output: b (elemen kedua)
print(username_list[2])    # Output: tshah
```

## Slicing: Mengambil Sublist
Sama seperti string, Anda dapat mengambil irisan (*slice*) dari list untuk mengekstrak lebih dari satu elemen. Hasil dari irisan list adalah list baru yang disebut **sublist**.

Saat mengambil sublist, Anda perlu menyertakan dua indeks: indeks awal (termasuk) dan indeks akhir (dikecualikan).

```python
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
print(username_list[0:2])   # Output: ["elarson", "fgarcia"]
```

Elemen pada indeks 0 (`"elarson"`) disertakan, tetapi elemen pada indeks 2 (`"tshah"`) dikecualikan, sehingga irisan berakhir satu elemen sebelum indeks tersebut.

## Concatenation List
Anda dapat menggabungkan dua list menjadi satu menggunakan tanda plus (`+`). Elemen dari list kedua akan ditempatkan langsung setelah elemen list pertama.

```python
my_list = ["a", "b", "c", "d", "e"]
numbers_list = [1, 2, 3, 4]
combined_list = my_list + numbers_list
print(combined_list)   # Output: ["a", "b", "c", "d", "e", 1, 2, 3, 4]
```

## Perbedaan List dan String: Mutability
Meskipun list dan string memiliki banyak kesamaan dalam hal indeks dan slicing, ada satu perbedaan penting:

* **String bersifat *immutable***: Setelah didefinisikan, string tidak dapat diubah.
* **List bersifat *mutable***: Kita dapat dengan bebas mengubah, menambah, dan menghapus nilai dalam list.

Sifat ini sangat berguna dalam keamanan. Misalnya, jika Anda memiliki list alamat IP berbahaya, setiap kali alamat IP berbahaya baru teridentifikasi, Anda dapat dengan mudah menambahkannya ke dalam list.

## Mengubah Elemen dalam List
Untuk mengubah elemen tertentu, kita menggabungkan bracket notation dengan sintaks penetapan variabel. Tempatkan elemen yang ingin diubah di sisi kiri tanda sama dengan (`=`), lalu berikan nilai barunya di sisi kanan.

```python
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
username_list[1] = "bmoreno"   # Mengubah elemen di indeks 1
print(username_list)           # Output: ["elarson", "bmoreno", "tshah", "sgilmore"]
```

## Metode-Metode List
Metode list adalah fungsi yang spesifik untuk tipe data list. Empat metode penting yang perlu Anda ketahui adalah `.insert()`, `.remove()`, `.append()`, dan `.index()`.

### Metode `.insert()`: Menyisipkan Elemen
Metode `.insert()` menambahkan elemen pada **posisi tertentu** di dalam list. Metode ini menerima dua argumen:
1. Indeks tempat elemen baru akan disisipkan.
2. Elemen yang ingin ditambahkan.

```python
username_list = ["elarson", "bmoreno", "tshah", "sgilmore"]
username_list.insert(2, "wjaffrey")
print(username_list)
# Output: ["elarson", "bmoreno", "wjaffrey", "tshah", "sgilmore"]
```

Perhatikan bahwa elemen yang sudah ada **tidak diganti**. Elemen di indeks 2 dan seterusnya hanya **digeser** satu posisi ke kanan. `"tshah"` yang awalnya di indeks 2 kini berpindah ke indeks 3.

### Metode `.remove()`: Menghapus Elemen
Metode `.remove()` menghapus **kejadian pertama** dari elemen tertentu dalam list. Berbeda dengan `.insert()`, argumen dari `.remove()` bukanlah nilai indeks, melainkan langsung elemen yang ingin dihapus.

```python
username_list = ["elarson", "bmoreno", "wjaffrey", "tshah", "sgilmore"]
username_list.remove("elarson")
print(username_list)
# Output: ["bmoreno", "wjaffrey", "tshah", "sgilmore"]
```

Setelah dihapus, elemen-elemen setelahnya akan bergeser satu posisi lebih dekat ke awal list.

> **Catatan:** Jika ada dua elemen yang sama dalam list, `.remove()` hanya menghapus **kemunculan pertamanya**, bukan semua kemunculannya.

### Metode `.append()`: Menambahkan ke Akhir List
Metode `.append()` menambahkan elemen ke **akhir** list. Argumennya adalah elemen yang ingin ditambahkan.

```python
username_list = ["bmoreno", "wjaffrey", "tshah", "sgilmore"]
username_list.append("btang")
print(username_list)
# Output: ["bmoreno", "wjaffrey", "tshah", "sgilmore", "btang"]
```

Metode `.append()` sering digunakan bersama `for` loop untuk mengisi list kosong dengan elemen-elemen baru:

```python
numbers_list = []
for i in range(10):
    numbers_list.append(i)
print(numbers_list)   # Output: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### Metode `.index()`: Mencari Elemen
Metode `.index()` menemukan **kemunculan pertama** dari sebuah elemen dalam list dan mengembalikan indeksnya.

```python
username_list = ["bmoreno", "wjaffrey", "tshah", "sgilmore", "btang"]
username_index = username_list.index("tshah")
print(username_index)   # Output: 2
```

Jika elemen tersebut muncul lebih dari sekali, metode ini hanya mengembalikan indeks kemunculan pertama.

> **Catatan:** Meskipun memiliki nama dan kegunaan yang sama, metode `.index()` untuk list dan `.index()` untuk string adalah **dua metode yang berbeda**, karena metode didefinisikan saat tipe datanya dibuat, dan string serta list adalah tipe data yang berbeda.

## Algoritma: Memecahkan Masalah dengan Python
Dalam kehidupan sehari-hari, kita sering mengikuti aturan untuk memecahkan masalah. Misalnya, proses membuat kopi: ambil cangkir, isi air, tambahkan bubuk kopi, tekan tombol, lalu tunggu. Ketika Anda menyelesaikan tugas rutin seperti ini dengan mengikuti seperangkat aturan, Anda sebenarnya sedang menjalankan sebuah **algoritma**.

**Algoritma** adalah seperangkat aturan yang memecahkan masalah. Secara lebih rinci, algoritma adalah serangkaian langkah yang mengambil input dari masalah, menggunakan input tersebut untuk melakukan tugas, dan mengembalikan solusi sebagai output.

Merancang algoritma bisa menjadi tantangan. Strategi terbaik adalah **memecah masalah besar menjadi masalah-masalah kecil** sebelum mulai menulis kode.

## Contoh Praktis: Mengekstrak Tiga Digit Pertama dari Alamat IP
Bayangkan Anda sebagai analis keamanan memiliki daftar alamat IP dan ingin mengekstrak tiga digit pertama dari setiap alamat IP untuk mengetahui informasi tentang jaringan tempat alamat tersebut berada.

### Langkah 1: Selesaikan untuk Satu Alamat IP Terlebih Dahulu
Sebelum menangani seluruh list, kita selesaikan masalah untuk satu alamat IP menggunakan **string slicing**.

```python
ip_address = "198.567.123.456"
print(ip_address[0:3])   # Output: 198
```

Ingat, Python mulai menghitung dari indeks 0, dan indeks akhir (3) dikecualikan, sehingga kita mendapatkan karakter pada indeks 0, 1, dan 2.

### Langkah 2: Terapkan ke Seluruh List dengan Loop
Setelah solusi untuk satu IP berhasil, kita masukkan logika tersebut ke dalam `for` loop dan gunakan `.append()` untuk menyimpan hasilnya ke list baru.

```python
ip_list = ["198.567.123.456", "203.104.82.17", "172.16.254.1"]
network_list = []   # List kosong untuk menyimpan hasil

for address in ip_list:
    network_list.append(address[0:3])

print(network_list)   # Output: ["198", "203", "172"]
```

**Penjelasan kode:**
1. Kita membuat list kosong bernama `network_list` untuk menyimpan tiga digit pertama.
2. Kata kunci `for` memulai loop, dengan `address` sebagai variabel loop dan `ip_list` sebagai iterable.
3. Saat loop berjalan, setiap elemen dari `ip_list` disimpan sementara dalam variabel `address`.
4. Di dalam loop, kita mengiris tiga karakter pertama dari `address` dan menggunakan `.append()` untuk menambahkannya ke `network_list`.
5. Setelah loop selesai, `network_list` berisi tiga digit pertama dari setiap alamat IP.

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

# Glosarium Modul 3

* **Algorithm (Algoritma)**: Seperangkat aturan atau langkah-langkah logis yang dirancang untuk memecahkan suatu masalah atau menyelesaikan tugas tertentu dalam pemrograman.
* **Bracket notation**: Penempatan indeks di dalam kurung siku `[]`. Notasi ini digunakan untuk mengakses, mengekstrak, atau mengubah elemen tertentu dari sebuah urutan (seperti *string* atau *list*).
* **Debugging**: Praktik mengidentifikasi, melacak, dan memperbaiki kesalahan (*error* atau *bug*) di dalam kode agar program dapat berjalan sesuai harapan.
* **Immutable**: Sifat dari sebuah objek yang **tidak dapat diubah** setelah dibuat dan diberi nilai. Di Python, *string* adalah contoh tipe data yang bersifat *immutable*.
* **Index (Indeks)**: Angka yang ditetapkan untuk setiap elemen dalam suatu urutan (seperti *string* atau *list*) yang menunjukkan posisi elemen tersebut. Ingat bahwa di Python, perhitungan indeks selalu dimulai dari `0`.
* **List concatenation**: Konsep menggabungkan dua *list* menjadi satu *list* baru dengan cara menempatkan elemen-elemen dari *list* kedua tepat setelah elemen-elemen dari *list* pertama (biasanya menggunakan operator `+`).
* **List data**: Struktur data yang terdiri dari kumpulan data dalam bentuk berurutan (*sequential*). *List* dapat menampung berbagai tipe data sekaligus dan elemennya diapit oleh kurung siku `[]`.
* **Method (Metode)**: Fungsi yang secara khusus terikat atau menjadi milik dari tipe data tertentu. Cara pemanggilannya berbeda dengan fungsi biasa, yaitu dengan menambahkan tanda titik (`.`) setelah objek (contoh: `.upper()` pada *string* atau `.append()` pada *list*).
* **Regular expression (regex)**: Urutan karakter khusus yang membentuk sebuah pola pencarian. Regex sangat *powerful* dan sering digunakan oleh analis keamanan untuk mencari pola kompleks (seperti alamat IP atau email) di dalam *string* atau file *log*.
* **String concatenation**: Proses menggabungkan dua *string* atau lebih menjadi satu *string* utuh (biasanya menggunakan operator penambahan `+`).
* **String data**: Tipe data yang terdiri dari urutan karakter yang berurutan. Karakter ini bisa berupa huruf, angka, simbol, maupun spasi, dan harus selalu diapit oleh tanda kutip (tunggal atau ganda).
* **Substring**: Urutan karakter yang kontinu atau berkesinambungan yang berada di dalam sebuah *string* yang lebih besar (misalnya, `"llo"` adalah *substring* dari `"hello"`).

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20Write%20effective%20Python%20code/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Python%20in%20practice/README.md)

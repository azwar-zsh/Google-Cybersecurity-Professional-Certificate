# Bekerja dengan String di Python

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


# Tipe Data dalam Python

## Pengantar Tipe Data
Tipe data (*data types*) adalah kategori untuk jenis item data tertentu. Untuk memahaminya, bayangkan Anda sedang bekerja di dapur. Saat memasak, Anda secara alami mengkategorikan bahan-bahan yang digunakan; misalnya, wortel dan paprika masuk ke kategori sayuran, sedangkan ayam dan sapi masuk ke kategori daging. Kategori ini penting karena memengaruhi cara kita menangani dan memproses bahan-bahan tersebut. 

Dalam Python, tipe data mencapai tujuan yang sama. Memahami tipe data sangat penting karena memengaruhi bagaimana Python memproses, menyimpan, dan memanipulasi informasi. Berikut adalah rincian tipe data utama dan tambahan yang akan Anda gunakan.

## 1. String
Data *string* adalah data yang terdiri dari urutan karakter yang berurutan. Karakter ini bisa berupa huruf, angka, simbol, dan spasi. 
* **Aturan Penulisan**: Semua karakter dalam *string* harus ditempatkan di dalam tanda kutip, baik kutip ganda (`""`) maupun kutip tunggal (`''`). Menggunakan satu jenis tanda kutip secara konsisten akan membuat kode lebih mudah dibaca.
* **Karakteristik**: Angka yang berada di dalam *string* tidak dapat digunakan untuk perhitungan matematika. Jika Anda lupa menambahkan tanda kutip, Python akan memberikan pesan *error*.
* **Empty String**: *String* yang tidak berisi karakter apa pun di dalam tanda kutip (`""`) disebut sebagai *empty string*.
* **Contoh**: `"updates needed"`, `"20%"`, `"5.0"`, `"35"`, `"**/**/**"`, `""`.

Anda dapat menggunakan fungsi `print()` untuk menampilkan *string*, misalnya: `print("updates needed")`.

## 2. Integer dan Float (Data Numerik)
Saat bekerja dengan data numerik, kita **tidak** menempatkan tanda kutip di sekitar data. Python mendukung dua jenis data numerik utama:

### Integer
* **Definisi**: Data yang terdiri dari angka bulat dan **tidak** menyertakan titik desimal.
* **Contoh**: `-100`, `-12`, `0`, `1`, `500`.
* **Penggunaan**: Dapat ditampilkan dengan `print()` atau digunakan untuk operasi matematika dasar (penambahan, pengurangan, perkalian, pembagian). Contoh: `print(5 + 2)` akan menghasilkan `7`.

### Float
* **Definisi**: Data yang terdiri dari angka yang **memiliki** titik desimal (pecahan).
* **Contoh**: `-2.2`, `0.0`, `0.34`, `2.1`, `10.5`.
* **Catatan Pembagian**: 
  * Menggunakan simbol `/` akan selalu menghasilkan output *float* (contoh: `print(1/4)` atau `print(1.0/4.0)` sama-sama menghasilkan `0.25`).
  * Jika Anda ingin membulatkan ke bawah ke angka bulat terdekat, gunakan simbol `//`. Contoh: `print(1//4)` menghasilkan integer `0`, sedangkan `print(1.0//4.0)` menghasilkan *float* `0.0` (mempertahankan tipe data *float* namun membulatkan nilainya).

## 3. Boolean
Data *Boolean* adalah data yang hanya dapat memiliki satu dari dua nilai: **`True`** (Benar) atau **`False`** (Salah). Nilai *Boolean* tidak ditempatkan di dalam tanda kutip.
* **Penggunaan**: Sangat berguna untuk logika, evaluasi, dan percabangan kondisi dalam program.
* **Evaluasi Perbandingan**: Anda bisa mendapatkan nilai *Boolean* dengan membandingkan angka. 
  * `print(10 < 5)` akan menghasilkan `False`.
  * `print(9 < 12)` akan menghasilkan `True`.

## 4. List (Daftar)
*List* adalah struktur data yang terdiri dari kumpulan data dalam bentuk berurutan (*sequential*).
* **Aturan Penulisan**: Elemen *list* ditempatkan di dalam **kurung siku** `[]` dan setiap elemen dipisahkan dengan koma.
* **Fleksibilitas**: Elemen di dalam *list* dapat berupa tipe data apa pun (string, integer, boolean, atau bahkan *list* lain di dalamnya).
* **Empty List**: *List* yang tidak berisi apa pun (`[]`) disebut *empty list*.
* **Contoh**: 
  * `[12, 36, 54, 1, 7]`
  * `["eraab", "arusso", "drosas"]`
  * `[15, "approved", True, 45.5, False]`

Berbeda dengan *string*, elemen di dalam *list* bersifat dinamis; Anda dapat mengakses, menambah, atau mengedit item individual di dalam *list* tersebut seiring berjalannya program.

## 5. Tipe Data Tambahan
Selain lima tipe data utama di atas, Python juga memiliki beberapa struktur data lain yang sangat berguna, terutama dalam konteks keamanan siber:

### Tuple
* **Definisi**: Struktur data yang mirip dengan *list*, namun elemennya **tidak dapat diubah** (*immutable*) setelah dibuat.
* **Aturan Penulisan**: Menggunakan **tanda kurung** `()`.
* **Konteks Keamanan**: Sangat berguna untuk menyimpan data yang tidak boleh diubah, seperti *software identifiers* pada *access control list*. Ini memberikan jaminan bahwa daftar blokir tidak akan dimodifikasi secara tidak sengaja oleh program atau pengguna.
* **Keunggulan**: Lebih efisien dalam penggunaan memori dibandingkan *list*, sehingga cocok untuk memproses data dalam jumlah besar.
* **Contoh**: `("wjaffrey", "arutley", "dkot")`, `(46, 2, 13, 2)`.

### Dictionary (Kamus)
* **Definisi**: Data yang terdiri dari satu atau lebih pasangan kunci-nilai (*key-value pairs*). Setiap *key* dipetakan ke sebuah *value* menggunakan tanda titik dua (`:`).
* **Aturan Penulisan**: Pasangan kunci-nilai dipisahkan dengan koma dan seluruhnya diapit oleh **kurung kurawal** `{}`.
* **Penggunaan**: Berguna untuk menyimpan dan mengambil data dengan cara yang terstruktur dan dapat diprediksi.
* **Contoh**: `{1: "East", 2: "West", 3: "North", 4: "South"}`.

### Set
* **Definisi**: Kumpulan data yang **tidak berurutan** (*unordered*) dan hanya berisi nilai-nilai yang **unik** (tidak boleh ada duplikat di dalamnya).
* **Aturan Penulisan**: Sama seperti *dictionary*, elemen *set* ditempatkan di dalam **kurung kurawal** `{}` dan dipisahkan dengan koma, namun tidak memiliki *key-value pairs*.
* **Contoh**: `{"jlanksy", "drosas", "nmason"}`.

## Apa itu Variabel?
Jika pada pelajaran sebelumnya kita membandingkan tipe data dengan kategori bahan masakan (seperti sayuran atau daging), maka **variabel** (*variables*) bisa diibaratkan sebagai **wadah penyimpanan** di dapur. Sebuah wadah yang sama bisa digunakan untuk menyimpan nasi setelah satu kali makan, lalu diisi pasta setelah makan berikutnya. 

Dalam Python, variabel adalah wadah yang menyimpan data. Secara teknis, variabel adalah lokasi penyimpanan bernama (*named storage location*) di dalam memori komputer yang dapat menampung sebuah nilai dengan tipe data tertentu, seperti *integer*, *string*, atau *Boolean*. Nilai yang tersimpan di dalam variabel dapat berubah-ubah seiring berjalannya program, namun **nama variabelnya akan tetap sama**. 

Sebagai seorang analis keamanan yang bekerja dengan Python, Anda akan menggunakan berbagai macam variabel, misalnya untuk menyimpan jumlah percobaan *login* (*login attempts*), daftar izin akses (*allow lists*), atau alamat IP.

## Membuat dan Menetapkan Variabel (Assignment)
Untuk membuat variabel, Anda memerlukan sebuah nama untuk variabel tersebut, lalu menambahkan tanda sama dengan (`=`), dan diakhiri dengan objek atau nilai yang ingin disimpan. Proses ini sering disebut sebagai **assignment** (penugasan).

Praktik terbaik dalam penamaan variabel adalah membuat nama yang **relevan** dengan data yang disimpannya. Sebagai contoh, mari kita buat variabel untuk menyimpan ID sebuah perangkat:

```python
# Menetapkan variabel device_id dengan nilai string
device_id = "h32rb17"
```

Karena tipe data untuk nilai `"h32rb17"` adalah *string*, maka nilai tersebut harus ditempatkan di dalam tanda kutip. Python akan secara otomatis menetapkan tipe data pada variabel tersebut saat kode dijalankan.

## Memanggil Variabel (Calling Variables)
Tujuan utama membuat variabel adalah untuk menggunakannya kembali di baris kode selanjutnya. Menggunakan variabel juga sering disebut sebagai "memanggil" (*calling*) variabel tersebut. Untuk memanggilnya, Anda cukup mengetikkan nama variabelnya, dan Python akan menggunakan objek yang tersimpan di dalamnya.

```python
# Memanggil variabel device_id dan mencetaknya
print(device_id)
```

Perhatikan bahwa saat kita memanggil variabel di dalam fungsi `print()`, kita **tidak menggunakan tanda kutip**. Jika Anda menambahkan tanda kutip, Python akan menganggapnya sebagai teks *string* biasa, bukan sebagai variabel. 

Untuk melihat perbedaannya secara langsung, coba jalankan dua baris kode berikut:

```python
print(device_id)      # Output: h32rb17 (membaca nilai dari variabel)
print("m50pi31")      # Output: m50pi31 (mencetak teks string secara langsung)
```

## Mengapa Kita Membutuhkan Variabel?
Anda mungkin bertanya, jika kita bisa menggunakan *string* atau angka secara langsung, mengapa kita membutuhkan variabel? Ada beberapa alasan utamanya:
* **Menyederhanakan dan membersihkan kode**: Kode menjadi lebih rapi dan mudah dibaca.
* **Efisiensi**: Jika Anda memiliki *string* atau angka yang sangat panjang, menyimpannya dalam variabel memungkinkan Anda menggunakannya di seluruh bagian kode tanpa harus mengetik ulang semuanya secara manual setiap saat.

## Mengecek Tipe Data dengan Fungsi `type()`
Variabel memiliki tipe data yang menyesuaikan dengan objek yang sedang disimpannya saat ini. Jika Anda tidak yakin tentang tipe data yang tersimpan di dalam sebuah variabel, Anda dapat menggunakan fungsi bawaan Python yaitu `type()`. Fungsi ini akan mengembalikan informasi tipe data dari *input* yang diberikan kepadanya.

```python
device_id = "h32rb17"
data_type = type(device_id)
print(data_type)
```

Ketika kode di atas dijalankan, Python akan memberi tahu Anda bahwa nilai di dalam `device_id` berisi tipe data `str` (*string*).

## Memahami Type Error
Saat bekerja dengan variabel, sangat penting untuk selalu melacak tipe data mereka. Jika Anda ceroboh, Anda bisa memicu **Type Error** (kesalahan tipe), yaitu *error* yang dihasilkan dari upaya penggunaan atau penggabungan tipe data yang tidak kompatibel.

Sebagai contoh, jika Anda mencoba menambahkan sebuah *string* dan sebuah *integer*, Python akan menghasilkan *Type Error* karena ia tidak dapat menggabungkan kedua tipe data tersebut. Python hanya bisa menjumlahkan dua *string* (penggabungan teks) atau dua angka (perhitungan matematika).

```python
device_id = "h32rb17"   # Tipe data: String
number = 5              # Tipe data: Integer

# Kode di bawah ini akan menghasilkan Type Error!
print(device_id + number)
```

## Penugasan Ulang (Reassignment)
Seperti wadah penyimpanan di dapur, isi dari sebuah variabel bisa diubah kapan saja. Setelah kita mendefinisikan variabel, kita selalu dapat mengubah objek di dalamnya. Proses ini disebut **reassignment** (penugasan ulang), dan caranya sangat mirip dengan penetapan awal.

```python
# Penetapan awal
device_id = "h32rb17"
print(device_id)        # Output: h32rb17

# Penugasan ulang (Reassignment)
device_id = "n73ab07"
print(device_id)        # Output: n73ab07
```

Ketika kode dijalankan, Python akan mencetak dua baris *output*. Pernyataan `print` pertama mengeksekusi nilai lama (`h32rb17`), sedangkan pernyataan `print` kedua mengeksekusi nilai yang sudah diperbarui (`n73ab07`). 

Selain mengubah nilai *string* ke *string* lain, Anda juga bisa menugaskan ulang sebuah variabel ke tipe data yang sama sekali berbeda. Misalnya, variabel yang awalnya menyimpan *string* bisa diubah menjadi *integer*.

## Menetapkan Variabel ke Variabel Lain
Anda juga dapat menetapkan nilai dari satu variabel ke variabel lainnya. Ini sangat berguna ketika Anda ingin menyimpan "riwayat" atau nilai lama sebelum sebuah variabel diperbarui.

```python
username = "nzhao"
old_username = username     # old_username sekarang bernilai "nzhao"
username = "zhao2"          # username diperbarui

print("Previous username:", old_username)   # Output: Previous username: nzhao
print("Current username:", username)        # Output: Current username: zhao2
```

## Praktik Terbaik dalam Penamaan Variabel (Best Practices)
Anda bisa menamai variabel hampir dengan nama apa saja, namun ada aturan sintaks dan panduan gaya (*style*) yang harus diikuti agar kode bebas dari *error* dan mudah dipahami oleh analis keamanan lainnya:

**Aturan Sintaks (Wajib):**
* Hanya gunakan huruf, angka, dan garis bawah (`_`) dalam nama variabel. (Contoh valid: `date_3`, `username`, `interval2`).
* Nama variabel di Python bersifat **case-sensitive** (peka huruf besar-kecil). Artinya, `time`, `Time`, `TIME`, dan `timE` adalah empat variabel yang sama sekali berbeda.
* Jangan gunakan kata kunci (*keywords*) atau fungsi bawaan Python sebagai nama variabel. Misalnya, jangan menamai variabel dengan `True`, `False`, atau `if`.

**Panduan Gaya (Sangat Disarankan):**
* Pisahkan dua kata atau lebih dengan garis bawah (`_`). (Contoh: `login_attempts`, `invalid_user`, `status_update`).
* Hindari membuat variabel dengan nama yang terlalu mirip karena akan membingungkan. (Contoh yang buruk: `start_time`, `starting_time`, `time_starting`).
* Hindari nama variabel yang terlalu panjang dan tidak perlu. (Contoh yang buruk: `variable_that_equals_3`).
* Nama harus mendeskripsikan data yang disimpan, bukan kata-kata acak. (Contoh yang baik: `num_login_attempts`, `device_id`, `invalid_usernames`).

> **Catatan Tambahan:** Meskipun memisahkan kata dengan garis bawah (*snake_case*) adalah konvensi yang paling direkomendasikan di Python, Anda mungkin juga akan menemui konvensi lain yang disebut *camelCase*, di mana huruf pertama dari setiap kata (kecuali kata pertama) menggunakan huruf kapital. Contoh: `loginAttempt`.


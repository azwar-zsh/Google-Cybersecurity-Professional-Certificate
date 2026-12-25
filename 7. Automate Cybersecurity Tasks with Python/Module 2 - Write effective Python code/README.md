# Module 2 - Write effective Python code

## Mengapa Kita Membutuhkan Fungsi?
Seiring dengan meningkatnya kompleksitas program, kemungkinan besar kita akan menggunakan kembali baris kode yang sama berulang kali. Menulis kode tersebut secara manual berkali-kali tentu akan memakan waktu dan tidak efisien.

Untuk mengatasi hal ini, Python menyediakan **Fungsi** (*Functions*). Fungsi adalah bagian dari kode yang dapat digunakan kembali dalam suatu program. Kita sebenarnya sudah pernah menggunakan satu fungsi sebelumnya, yaitu saat bekerja dengan `print()` untuk menampilkan data ke layar.

## Analogi Fungsi: Mesin Pencuci Piring
Untuk memahami konsep fungsi, mari kita gunakan analogi dapur. Sebelumnya, kita membandingkan tipe data dengan kategori makanan dan variabel dengan wadah penyimpanan. Sekarang, fungsi bisa diibaratkan sebagai **mesin pencuci piring**.

Jika Anda tidak menggunakan mesin pencuci piring, Anda harus menghabiskan banyak waktu untuk mencuci setiap piring secara terpisah (manual). Namun, mesin pencuci piring mengotomatiskan proses tersebut dan memungkinkan Anda mencuci semuanya sekaligus.

Demikian pula, fungsi meningkatkan efisiensi dalam pemrograman. Fungsi melakukan aktivitas berulang dalam suatu program dan memungkinkannya bekerja secara lebih efektif.

## Manfaat Utama Fungsi
Fungsi dibuat agar dapat digunakan kembali dalam program. Mereka terdiri dari instruksi kecil dan dapat dipanggil berkali-kali serta dari mana saja dalam program kita.

Selain efisiensi, ada manfaat besar lain dari fungsi: **Kemudahan Perbaikan (*Maintainability*)**.
Jika kita harus membuat perubahan pada suatu fungsi, kita dapat membuat perubahan itu langsung di dalam fungsinya. Perubahan tersebut akan otomatis diterapkan di mana pun kita menggunakan fungsi itu. Ini jauh lebih baik daripada harus membuat perubahan yang sama di banyak tempat berbeda dalam sebuah program.

## Jenis-Jenis Fungsi
Ada dua jenis fungsi yang akan kita temui:

1.  **Fungsi Bawaan (*Built-in Functions*)**: Fungsi yang sudah ada di dalam Python dan dapat dipanggil secara langsung. Mereka tersedia untuk kita secara default. Contoh yang paling umum adalah `print()`.
2.  **Fungsi Buatan Pengguna (*User-defined Functions*)**: Fungsi yang dirancang sendiri oleh programmer untuk kebutuhan spesifik mereka.

Kedua jenis fungsi ini seperti program mini di dalam program yang lebih besar. Mereka membuat pekerjaan di Python menjadi jauh lebih efektif dan efisien.

## Mendefinisikan Fungsi
Langkah pertama dalam membuat fungsi buatan pengguna adalah **mendefinisikannya**. Ketika kita mendefinisikan fungsi, pada dasarnya kita memberi tahu Python bahwa fungsi tersebut ada.

Kata kunci yang wajib digunakan adalah **`def`**. Kata kunci ini ditempatkan sebelum nama fungsi.

Sebagai contoh, mari kita buat fungsi sederhana yang menyapa karyawan setelah mereka berhasil *login*:

```python
# Mendefinisikan fungsi untuk menyapa karyawan
def Greet_Employee():
    print("Selamat datang, karyawan!")
```

## Memahami Sintaks Pendefinisian Fungsi
Ada beberapa aturan sintaks penting yang harus diperhatikan saat mendefinisikan fungsi:

1. **Kata kunci `def`**: Ditulis di awal untuk menandakan bahwa kita sedang membuat fungsi.
2. **Nama fungsi**: Ditulis setelah `def`. Pilih nama yang mendeskripsikan tugas fungsi tersebut.
3. **Tanda kurung `()`**: Ditempatkan setelah nama fungsi. Untuk fungsi sederhana, tanda kurung bisa dibiarkan kosong. Nantinya, kita bisa menambahkan informasi di dalam tanda kurung ini (disebut sebagai parameter).
4. **Titik dua `:`**: Ditambahkan di akhir *header* fungsi, sama seperti pada pernyataan kondisional (`if`) dan iteratif (*loop*).
5. **Indentasi**: Baris kode setelah titik dua harus di-indentasi karena merupakan bagian dari tubuh (*body*) fungsi. Inilah yang menentukan tindakan apa yang akan dilakukan fungsi.

## Memanggil Fungsi (Calling Functions)
Apa yang terjadi jika kita hanya mendefinisikan fungsi lalu menjalankan kodenya? **Pesan tidak akan dicetak.** 

Definisi fungsi hanya memberi tahu Python bahwa fungsi itu ada, tetapi tidak memerintahkan Python untuk menjalankannya. Agar fungsi bekerja, kita harus **memanggilnya**.

Sebenarnya, kita sudah sering memanggil fungsi tanpa menyadarinya. `print()` adalah fungsi bawaan (*built-in function*) yang telah kita panggil berkali-kali. Cara memanggil fungsi buatan pengguna juga sama:

```python
# Memanggil fungsi yang sudah didefinisikan
Greet_Employee()
```

Ketika kode dijalankan dengan pemanggilan ini, barulah pesan sambutan karyawan akan muncul di layar.

## Kesimpulan Proses
Untuk membuat fungsi bekerja, ada dua langkah wajib:
1. **Define (Definisikan)**: Gunakan `def` untuk membuat fungsi.
2. **Call (Panggil)**: Jalankan fungsi dengan menulis nama fungsinya diikuti tanda kurung.

Kita kini telah berhasil mendefinisikan dan memanggil fungsi sederhana. Selanjutnya, kita akan mempelajari cara menambah kompleksitas fungsi dengan menambahkan informasi di dalam tanda kurung.

# Parameter, Argumen, dan Return dalam Fungsi Python

## Parameter dalam Fungsi
Pada materi sebelumnya, kita membuat fungsi sederhana yang tidak memerlukan informasi dari luar. Namun, banyak fungsi membutuhkan data untuk bisa menjalankan tugasnya dengan lebih spesifik. Untuk itu, kita perlu memahami **parameter**.

**Parameter** adalah objek yang disertakan dalam definisi fungsi untuk digunakan di dalam fungsi tersebut. Parameter ditempatkan di dalam tanda kurung setelah nama fungsi.

Salah satu contoh fungsi yang menggunakan parameter adalah `range()`. Fungsi ini menghasilkan urutan angka dari titik awal hingga nilai sebelum titik berhenti, sehingga ia memerlukan parameter untuk indeks *start* dan *stop* yang masing-masing menerima nilai *integer*.

**Contoh:** `range(3, 7)` akan menghasilkan urutan dari 3 hingga 6.

## Menambahkan Parameter ke Fungsi Buatan Pengguna
Mari kita kembangkan fungsi `greet_Employee()` yang sebelumnya hanya mencetak pesan sambutan umum. Akan lebih ramah jika pesan tersebut menyertakan nama karyawan.

```python
# Mendefinisikan fungsi dengan parameter 'name'
def greet_Employee(name):
    print("Selamat datang, Anda telah login.", name)

# Memanggil fungsi dengan argumen
greet_Employee("Charley Patel")
```

Beberapa hal penting yang perlu diperhatikan:

1. **Parameter dalam definisi fungsi**: Kita menambahkan variabel `name` di dalam tanda kurung saat mendefinisikan fungsi. Sisa sintaks tetap sama dengan penulisan fungsi biasa.
2. **Menggabungkan string dengan variabel**: Dalam pernyataan `print()`, kita tidak menghentikan pesan setelah teks tetap. Kita menambahkan koma setelah string `"Selamat datang, Anda telah login."`, lalu menambahkan variabel `name`.
3. **Variabel tanpa tanda kutip**: Karena `name` adalah variabel (bukan *string* tetap), kita tidak menempatkannya dalam tanda kutip.

Hasilnya, karyawan bernama Charley Patel akan mendapatkan pesan sambutan yang dipersonalisasi!

## Perbedaan Parameter dan Argumen
Penting untuk memahami perbedaan antara dua istilah yang sering tertukar ini:

| Istilah | Definisi |
|---------|----------|
| **Parameter** | Objek yang disertakan dalam **definisi fungsi**. |
| **Argumen** | Data yang **dibawa ke fungsi ketika dipanggil**. |

**Contoh:** Ketika kita meneruskan angka 3 dan 7 ke dalam fungsi `range(3, 7)`, angka 3 dan 7 tersebut disebut sebagai **argumen**.

## Menggunakan Lebih dari Satu Parameter
Fungsi tidak terbatas hanya pada satu parameter. Kita bisa memiliki lebih banyak parameter sesuai kebutuhan. Misalnya, alih-alih satu parameter nama lengkap, kita bisa memisahkan nama depan dan nama belakang menjadi dua parameter berbeda.

```python
# Definisi fungsi dengan dua parameter
def greet_Employee(first_name, last_name):
    print("Selamat datang, Anda telah login.", first_name, last_name)

# Memanggil fungsi dengan dua argumen
greet_Employee("Kiara", "Carter")
```

Langkah-langkahnya:
1. **Saat mendefinisikan fungsi**: Sertakan kedua parameter di dalam tanda kurung dan pisahkan dengan koma.
2. **Saat memanggil fungsi**: Masukkan dua argumen yang juga dipisahkan oleh koma.

Hasilnya, Kiara Carter akan disambut dengan pesan yang sesuai!

## Pernyataan Return: Mengirimkan Informasi Keluar dari Fungsi
Selain memasukkan informasi *ke dalam* fungsi, kita juga bisa mengambil informasi *keluar* dari fungsi. Untuk melakukan ini, kita menggunakan **pernyataan return** (*return statement*).

**Pernyataan return** adalah pernyataan Python yang dieksekusi di dalam fungsi dan mengirimkan informasi kembali ke pemanggil fungsi.

### Manfaat Return untuk Analis Keamanan
Kemampuan mengembalikan informasi dari fungsi sangat berguna bagi analis keamanan dalam berbagai skenario, antara lain:

* **Verifikasi Akses File**: Sebuah fungsi dapat memeriksa apakah seseorang diizinkan mengakses file tertentu, lalu mengembalikan nilai Boolean `True` atau `False` ke program yang lebih besar.
* **Analisis Upaya Login**: Sebuah fungsi dapat menghitung persentase upaya login yang gagal dan mengembalikannya. Nilai ini kemudian bisa digunakan oleh program untuk menentukan apakah akun perlu dikunci atau tidak.

## Contoh Praktis: Menghitung Persentase Upaya Login Gagal
Mari kita buat fungsi yang menganalisis upaya login pengguna. Fungsi ini akan menghitung persentase upaya yang gagal dan mengembalikannya ke program utama.

```python
# Mendefinisikan fungsi dengan dua parameter
def calculate_failed(total, failed):
    # Menghitung persentase upaya yang gagal
    fail_percent = failed / total
    # Mengembalikan nilai persentase ke pemanggil fungsi
    return fail_percent

# Memanggil fungsi dan menyimpan hasilnya ke variabel baru
percentage = calculate_failed(4, 2)

# Menggunakan nilai return dengan pernyataan kondisional
if percentage >= 0.5:
    print("Akun terkunci")
```

### Penjelasan Langkah demi Langkah

1. **Mendefinisikan fungsi**: Kita menamai fungsi `calculate_failed()` dan memberikan dua parameter: `total` (total upaya login) dan `failed` (jumlah upaya gagal).
2. **Menghitung persentase**: Di dalam fungsi, kita membagi `failed` dengan `total` dan menyimpannya dalam variabel `fail_percent`.
3. **Kata kunci `return`**: Setelah kata kunci `return`, kita ketik nama variabel `fail_percent` yang berisi informasi yang ingin dikirim keluar dari fungsi.
4. **Menyimpan nilai return**: Ketika kita memanggil `calculate_failed(4, 2)`, hasilnya (0.5 atau 50%) **tidak otomatis tercetak** di layar. Agar bisa digunakan di bagian lain program, kita harus menetapkan nilai return tersebut ke variabel baru, yaitu `percentage`.
5. **Menggunakan nilai dengan kondisional**: Kita bisa menulis pernyataan `if` yang memeriksa apakah `percentage` lebih besar atau sama dengan 0.5 (50%). Jika kondisi terpenuhi, Python akan mencetak pesan `"Akun terkunci"`.

## Review: Fungsi Bawaan yang Sudah Dipelajari
Selain membuat fungsi sendiri (*user-defined functions*), Python juga menyediakan banyak **fungsi bawaan** (*built-in functions*) yang dapat dipanggil secara langsung hanya dengan menyebutkan namanya. Kita sudah pernah menggunakan dua fungsi bawaan sebelumnya:

* **`print()`**: Mengeluarkan objek tertentu ke layar.
* **`type()`**: Mengembalikan tipe data dari *input* yang diberikan.

## Menggunakan Fungsi Secara Bersama-sama
Sebelumnya, kita menggunakan fungsi secara independen satu sama lain. Namun, dalam praktiknya, kita sering perlu menggunakan beberapa fungsi bersama-sama dengan cara **meneruskan satu fungsi ke fungsi lain sebagai argumen**.

```python
print(type("Hello"))
```

Pada contoh di atas, Python memproses fungsi dari dalam ke luar:
1. Pertama, fungsi `type()` mengevaluasi *string* `"Hello"` dan mengembalikan nilai `str`.
2. Kemudian, nilai yang dikembalikan tersebut diteruskan ke fungsi `print()` sebagai argumen.
3. Hasilnya, tipe data `str` dicetak ke layar.

Prinsip ini berlaku untuk semua kasus penggabungan fungsi: **fungsi di dalam diproses terlebih dahulu**, lalu nilai yang dikembalikan diteruskan ke fungsi di luar.

## Memahami Input dan Output Fungsi
Saat bekerja dengan fungsi bawaan, kita harus memahami apa *input* dan *output* yang diharapkan karena:

* Beberapa fungsi hanya menerima tipe data tertentu dan akan menghasilkan **type error** jika kita menggunakan tipe data yang salah.
* Beberapa fungsi memerlukan jumlah parameter tertentu atau mengembalikan tipe data yang berbeda.

### Karakteristik `print()` dan `type()`

| Fungsi | Input yang Diterima | Jumlah Parameter |
|--------|-------------------|------------------|
| `print()` | Semua tipe data | Bisa lebih dari satu (bahkan dengan tipe data berbeda) |
| `type()` | Semua tipe data | Hanya satu parameter |

**Contoh `print()` dengan beberapa argumen berbeda tipe:**

```python
print("Selamat datang", 2024, "di dunia keamanan siber")
```

Kode di atas akan mencetak semua argumen karena `print()` dapat menerima *string* dan *integer* sekaligus, dipisahkan oleh koma.

**Contoh `type()` dengan tipe data berbeda:**

```python
print(type("keamanan"))   # Output: <class 'str'>
print(type(73.2))          # Output: <class 'float'>
```

Baris pertama mengembalikan tipe data *string*, sedangkan baris kedua mengembalikan tipe data *float*.

## Fungsi Bawaan Baru: `max()`
Fungsi **`max()`** mengembalikan nilai numerik terbesar dari *input* yang diteruskan ke dalamnya. Fungsi ini tidak memiliki jumlah parameter yang tetap, artinya kita bisa meneruskan sebanyak apa pun argumen numerik.

```python
# Mendefinisikan variabel
a = 3
b = 9
c = 6

# Menggunakan max() untuk mencari nilai terbesar
print(max(a, b, c))   # Output: 9
```

Dari ketiga nilai 3, 9, dan 6, fungsi `max()` mengidentifikasi bahwa **9** adalah nilai tertinggi.

## Fungsi Bawaan Baru: `sorted()`
Fungsi **`sorted()`** mengurutkan komponen sebuah *list*. Fungsi ini sangat berguna dalam konteks keamanan siber karena saat bekerja dengan *list*, kita sering perlu mengurutkan datanya, misalnya:

* Mengurutkan daftar angka dari terkecil ke terbesar (atau sebaliknya).
* Mengurutkan daftar nama pengguna secara alfabetis.

**Contoh: Mengurutkan nama pengguna secara alfabetis**

```python
# Mendefinisikan daftar nama pengguna
usernames = ["nzhao", "dkot", "arutley", "wjaffrey"]

# Mengurutkan dan mencetak hasilnya
print(sorted(usernames))
```

Ketika kode dijalankan, nama-nama pengguna akan ditampilkan dalam urutan alfabetis secara rapi!

# Pustaka (Libraries) dan Modul (Modules) di Python

## Dari Fungsi Bawaan ke Pustaka
Pada materi sebelumnya, kita telah mempelajari **fungsi bawaan** (*built-in functions*) seperti `print()`, `type()`, dan `max()`. Fungsi-fungsi ini sudah tersedia secara otomatis di setiap instalasi Python.

Namun, untuk mengakses fungsi tambahan yang sudah diprogram sebelumnya, kita dapat **mengimpor pustaka** (*import libraries*). Ini memungkinkan kita menggunakan kode orang lain tanpa harus menulisnya dari awal.

## Memahami Pustaka dan Modul
Ada dua konsep penting yang perlu dipahami:

* **Pustaka (*Library*)**: Kumpulan modul yang menyediakan kode yang dapat diakses pengguna dalam program mereka.
* **Modul (*Module*)**: File Python yang berisi fungsi tambahan, variabel, kelas, dan segala jenis kode yang dapat dijalankan.

Bayangkan modul sebagai **file Python tersimpan** yang berisi fungsionalitas berguna. Modul bisa berukuran kecil dan sederhana, atau sangat kompleks dan panjang. Apa pun ukurannya, modul membantu **menghemat waktu programmer** dan membuat kode lebih mudah dibaca.

## Python Standard Library
**Python Standard Library** adalah koleksi ekstensif kode Python yang umumnya sudah dikemas bersama instalasi Python. Pustaka ini berisi banyak modul yang masing-masing berfokus pada jenis tugas tertentu.

### Modul-Modul Penting untuk Analis Keamanan

| Modul | Fungsi Utama |
|-------|--------------|
| `re` | Mencari pola dalam file log (*regular expressions*) |
| `csv` | Bekerja secara efisien dengan file CSV |
| `glob` dan `os` | Berinteraksi dengan command line |
| `time` dan `datetime` | Bekerja dengan stempel waktu (*timestamps*) |
| `statistics` | Menghitung statistik dari data numerik |

Modul **`statistics`** sangat berguna untuk analisis data keamanan. Beberapa fungsi di dalamnya meliputi:
* **`mean()`**: Menghitung rata-rata dari data numerik.
* **`median()`**: Menghitung nilai tengah dari data numerik.

## Cara Mengimpor Modul dari Python Standard Library
Untuk menggunakan modul dari Python Standard Library, kita perlu **mengimpornya** terlebih dahulu. Ada dua cara yang bisa digunakan:

### Cara 1: Mengimpor Seluruh Modul dengan `import`
Kata kunci **`import`** mencari sebuah modul atau pustaka dalam sistem dan menambahkannya ke lingkungan Python lokal. Setelah kata kunci `import`, kita tuliskan nama modul yang ingin diimpor.

**Contoh: Menghitung rata-rata upaya login gagal per bulan**

```python
import statistics

monthly_failed_attempts = [20, 17, 178, 33, 15, 21, 19, 29, 32, 15, 25, 19]
mean_failed_attempts = statistics.mean(monthly_failed_attempts)
print("mean:", mean_failed_attempts)
```

**Output:** `mean: 35.25`

Jika kita juga ingin mencari nilai tengahnya (karena ada nilai outlier 178), kita bisa menggunakan fungsi `median()`:

```python
import statistics

monthly_failed_attempts = [20, 17, 178, 33, 15, 21, 19, 29, 32, 15, 25, 19]
median_failed_attempts = statistics.median(monthly_failed_attempts)
print("median:", median_failed_attempts)
```

**Output:** `median: 20.5`

> **Catatan Penting:** Ketika mengimpor seluruh modul, kita **harus menyertakan nama modul** sebelum nama fungsi saat memanggilnya. Caranya adalah menuliskan nama modul diikuti tanda titik (`.`) sebelum nama fungsi. Contoh: `statistics.mean()` dan `statistics.median()`.

### Cara 2: Mengimpor Fungsi Tertentu dengan `from`
Jika kita hanya membutuhkan beberapa fungsi tertentu dari sebuah modul, kita bisa menggunakan kata kunci **`from`**.

**Contoh: Mengimpor hanya fungsi `median()`**

```python
from statistics import median
```

**Contoh: Mengimpor beberapa fungsi sekaligus**

Untuk mengimpor lebih dari satu fungsi, pisahkan nama fungsi dengan koma:

```python
from statistics import mean, median
```

**Perbedaan Utama:** Ketika kita mengimpor fungsi tertentu, kita **tidak perlu lagi menuliskan nama modul** sebelum fungsi tersebut.

```python
from statistics import mean, median

monthly_failed_attempts = [20, 17, 178, 33, 15, 21, 19, 29, 32, 15, 25, 19]

mean_failed_attempts = mean(monthly_failed_attempts)
print("mean:", mean_failed_attempts)

median_failed_attempts = median(monthly_failed_attempts)
print("median:", median_failed_attempts)
```

Perhatikan bahwa kita cukup menulis `mean()` dan `median()` tanpa awalan `statistics.` di depannya.

## Pustaka Eksternal (External Libraries)
Selain Python Standard Library, kita juga dapat **mengunduh pustaka eksternal** dan memasukkannya ke dalam kode Python kita.

### Contoh Pustaka Eksternal yang Berguna untuk Keamanan

| Pustaka | Kegunaan |
|---------|----------|
| **Beautiful Soup** (`bs4`) | Mengurai (*parsing*) file HTML dari situs web |
| **NumPy** (`numpy`) | Bekerja dengan array dan perhitungan matematika kompleks |

Pustaka-pustaka ini dapat membantu analis keamanan dalam **analisis lalu lintas jaringan**, **penguraian file log**, dan **perhitungan matematika kompleks**.

### Cara Menginstal dan Mengimpor Pustaka Eksternal
Sebelum menggunakan pustaka eksternal di lingkungan seperti Jupyter Notebook atau Google Colab, kita perlu **menginstalnya terlebih dahulu** dengan perintah berikut:

```python
% pip install numpy
```

Setelah pustaka terinstal, kita dapat mengimpornya menggunakan kata kunci `import`, sama seperti cara mengimpor modul dari Python Standard Library:

```python
import numpy
```

## Mengapa Keterbacaan Kode Penting?
Salah satu keuntungan utama pemrograman dalam Python adalah bahasanya yang sangat mudah dibaca. Hal ini semakin diperkuat oleh adanya komunitas Python yang berbagi seperangkat pedoman untuk mempromosikan kode yang bersih dan rapi, yang dikenal sebagai **panduan gaya** (*style guide*).

Panduan gaya adalah manual yang menginformasikan penulisan, pemformatan, dan desain kode. Dalam konteks pemrograman, panduan gaya membantu programmer mengikuti konvensi serupa agar kode dapat dipahami dengan mudah oleh orang lain. Prinsip dasarnya adalah: **kode dibaca jauh lebih sering daripada ditulis**.

## PEP 8: Panduan Gaya Standar Python
**PEP 8** adalah panduan gaya resmi yang menyediakan pedoman untuk programmer yang bekerja di Python. PEP merupakan singkatan dari **Python Enhancement Proposals**. PEP 8 memberikan saran terkait sintaks dan pemformatan kode. Meskipun tidak wajib diikuti secara ketat, PEP 8 membantu menciptakan konsistensi di antara programmer sehingga kode siapa pun dapat dengan mudah dipahami oleh programmer lain.

### Pentingnya Panduan Gaya dalam Praktik Nyata
Bayangkan sebuah skenario: Seorang engineer menulis skrip untuk membantu memvalidasi dan meluncurkan aturan *firewall*. Awalnya skrip tersebut bekerja dengan baik. Namun, setahun kemudian ketika tim mencoba memperluas fungsinya, kode tersebut menjadi sangat sulit dibaca. Tanpa panduan gaya yang konsisten, kode setiap anggota tim terlihat berbeda, sulit dipahami, dan tidak berskala dengan baik. Hal ini menyebabkan banyak tantangan dan membutuhkan pekerjaan tambahan untuk diperbaiki.

Inilah mengapa profesional keamanan harus mematuhi panduan gaya pengkodean. Kode yang dapat dibaca dan dimodifikasi dari waktu ke waktu adalah investasi jangka panjang untuk organisasi.

## Komentar: Mendokumentasikan Niat di Balik Kode
**Komentar** (*comments*) adalah catatan yang dibuat programmer tentang niat di balik kode mereka. Komentar dimasukkan dalam program untuk menunjukkan apa yang dilakukan kode dan mengapa. Tanpa komentar, orang yang menulis kode mungkin tahu apa yang sedang terjadi, tetapi pembaca lain (termasuk penulis asli di masa depan saat melakukan *debugging*) akan kesulitan memahami konteks di balik variabel dan logika tertentu.

PEP 8 memberikan rekomendasi khusus untuk komentar: buat komentar Anda jelas, singkat, langsung ke intinya, dan selalu perbarui saat kode berubah.

### Komentar Satu Baris (*Single-line Comments*)
Komentar satu baris di Python dimulai dengan simbol **`#`**. Menurut PEP 8, sebaiknya semua baris di Python tidak melebihi **79 karakter** untuk menjaga keterbacaan, termasuk komentar.

Komentar satu baris sering digunakan di seluruh program untuk menjelaskan niat di balik bagian kode tertentu, misalnya menjelaskan komponen sederhana seperti *loop*:

```python
# Mencetak setiap elemen dari list 'computer_assets'
computer_assets = ["laptop1", "desktop20", "smartphone03"]
for asset in computer_assets:
    print(asset)
```

> **Catatan:** Komentar sangat penting saat menulis kode yang kompleks seperti fungsi, *loop* berlapis, atau pernyataan kondisional. Namun, komentar bersifat opsional untuk kode sederhana seperti menugaskan ulang sebuah variabel.

### Komentar Multi-baris (*Multi-line Comments*)
Komentar multi-baris digunakan ketika penjelasan memerlukan lebih dari 79 karakter. Misalnya, saat mendefinisikan fungsi dan perlu mendeskripsikan *input*, tipe datanya, serta *output* yang dihasilkan.

Ada dua cara umum menulis komentar multi-baris:

**Cara 1: Menggunakan simbol `#` di setiap baris**

```python
# Fungsi remaining_login_attempts() menerima dua parameter integer,
# yaitu jumlah maksimum percobaan login yang diizinkan dan total percobaan yang sudah dilakukan,
# lalu mengembalikan integer yang mewakili sisa percobaan login
def remaining_login_attempts(maximum_attempts, total_attempts):
    return maximum_attempts - total_attempts
```

**Cara 2: Menggunakan *Documentation String* (Docstring)**

Docstring adalah string yang ditulis dalam beberapa baris dan digunakan untuk mendokumentasikan kode. Docstring dibuat menggunakan tanda kutip tiga (`"""`).

```python
"""
Fungsi remaining_login_attempts() menerima dua parameter integer,
yaitu jumlah maksimum percobaan login yang diizinkan dan total percobaan yang sudah dilakukan,
lalu mengembalikan integer yang mewakili sisa percobaan login
"""
def remaining_login_attempts(maximum_attempts, total_attempts):
    return maximum_attempts - total_attempts
```

## Indentasi: Struktur Visual yang Menentukan Eksekusi
**Indentasi** (*indentation*) adalah spasi yang ditambahkan di awal baris kode. Di Python, indentasi bukan sekadar estetika; ia **menentukan bagaimana kode dieksekusi** dan memastikan kode berjalan dengan benar.

Anda harus mengindentasi *body* dari pernyataan kondisional, pernyataan iteratif, dan definisi fungsi. Indentasi mengelompokkan baris kode bersama-sama dan membuat koneksi dengan baris kode sebelumnya yang tidak diindentasi.

### Mengapa Indentasi Krusial?
Bayangkan sebuah pernyataan kondisional: kita ingin pesan "pembaruan diperlukan" hanya dicetak ketika kondisi tertentu terpenuhi. Jika pernyataan `print` tidak diindentasi, Python akan mengeksekusinya di luar kondisional, sehingga pesan akan selalu dicetak terlepas dari apakah kondisi terpenuhi atau tidak. Ini bisa menjadi masalah serius dalam logika keamanan.

### Rekomendasi PEP 8 untuk Indentasi
PEP 8 merekomendasikan **4 spasi** untuk setiap tingkat indentasi. Jika Anda memiliki pernyataan kondisional di dalam *loop*, maka *body* loop diindentasi 4 spasi, dan *body* kondisional diindentasi 4 spasi lagi dari itu (total 8 spasi).

```python
count = 0
login_status = True

while login_status == True:
    print("Try again.")
    count = count + 1
    if count == 4:
        login_status = False
```

## Menjaga Sintaks yang Benar
Kesalahan sintaks (*syntax errors*) melibatkan penggunaan bahasa Python yang tidak valid. Kesalahan ini sangat umum terjadi, sehingga kesadaran akan kesalahan yang sering muncul akan membantu Anda memperbaikinya dengan lebih mudah. Kesalahan sintaks sering terjadi karena kekeliruan pada tipe data atau pada header pernyataan kondisional/iteratif/fungsi.

### Aturan Sintaks Berdasarkan Tipe Data
Penulisan sintaks yang benar bervariasi tergantung tipe datanya:

* **String**: Harus ditempatkan dalam tanda kutip.
  * Contoh: `username = "bmoreno"`
* **Integer, Float, Boolean**: Tidak perlu tanda kutip.
  * Contoh: `login_attempts = 5`, `percentage_successful = .8`, `login_status = True`
* **List**: Ditempatkan dalam kurung siku dan setiap elemen dipisahkan dengan koma.
  * Contoh: `username_list = ["bmoreno", "tshah"]`

### Titik Dua pada Header
Header dari pernyataan kondisional, iteratif, atau definisi fungsi **harus diakhiri dengan titik dua (`:`)**. Tanpa titik dua, Python tidak akan dapat menginterpretasikan kode dengan benar dan akan menghasilkan *error*.

```python
# Perhatikan titik dua di akhir header fungsi
def remaining_login_attempts(maximum_attempts, total_attempts):
    return maximum_attempts - total_attempts
```

# Glsarium Modul 2

* **Argument (Python)**: Data yang dibawa ke dalam sebuah fungsi ketika fungsi tersebut dipanggil. Argumen adalah nilai aktual yang dikirimkan saat pemanggilan fungsi.
* **Built-in function (Fungsi bawaan)**: Fungsi yang sudah tersedia di dalam Python dan dapat dipanggil secara langsung tanpa perlu mendefinisikannya terlebih dahulu. Contoh: `print()`, `type()`, `max()`.
* **Comment (Komentar)**: Catatan yang ditulis oleh programmer untuk menjelaskan niat atau tujuan di balik kode mereka. Komentar tidak dieksekusi oleh komputer dan dimulai dengan simbol `#`.
* **Function (Fungsi)**: Bagian dari kode yang dapat digunakan kembali dalam suatu program. Fungsi membantu mengotomatiskan tugas yang berulang dan membuat kode lebih efisien.
* **Global variable (Variabel global)**: Variabel yang tersedia dan dapat diakses di seluruh bagian program, tidak terbatas pada satu fungsi atau blok kode tertentu.
* **Indentation (Indentasi)**: Spasi yang ditambahkan di awal baris kode. Di Python, indentasi menentukan struktur blok kode dan memastikan kode dieksekusi dengan benar.
* **Library (Pustaka)**: Kumpulan modul yang menyediakan kode yang dapat diakses dan digunakan pengguna dalam program mereka.
* **Local variable (Variabel lokal)**: Variabel yang ditetapkan di dalam sebuah fungsi dan hanya dapat diakses di dalam fungsi tersebut, tidak di bagian lain program.
* **Module (Modul)**: File Python yang berisi fungsi tambahan, variabel, kelas, dan segala jenis kode yang dapat dijalankan. Modul adalah unit terkecil dari pustaka.
* **Parameter (Python)**: Objek yang disertakan dalam definisi fungsi untuk digunakan di dalam fungsi tersebut. Parameter ditulis di dalam tanda kurung setelah nama fungsi.
* **PEP 8 style guide**: Panduan gaya resmi yang menyediakan pedoman pemformatan dan penulisan kode untuk programmer yang bekerja di Python, seperti rekomendasi 4 spasi untuk indentasi dan batas 79 karakter per baris.
* **Python Standard Library**: Koleksi ekstensif kode Python yang umumnya sudah dikemas bersama instalasi Python. Berisi banyak modul siap pakai seperti `re`, `csv`, `statistics`, `os`, dan `datetime`.
* **Return statement (Pernyataan return)**: Pernyataan Python yang dieksekusi di dalam fungsi dan mengirimkan informasi kembali ke pemanggil fungsi. Ditandai dengan kata kunci `return`.
* **Style guide (Panduan gaya)**: Manual yang menginformasikan penulisan, pemformatan, dan desain dokumen atau kode. Tujuannya adalah menciptakan konsistensi agar mudah dipahami oleh orang lain.
* **User-defined function (Fungsi buatan pengguna)**: Fungsi yang dirancang sendiri oleh programmer untuk memenuhi kebutuhan spesifik mereka, menggunakan kata kunci `def`.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Introduction%20to%20Python/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Work%20with%20strings%20and%20lists/README.md)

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

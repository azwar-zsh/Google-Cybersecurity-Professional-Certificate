# Membaca dan Parsing File Log dengan Python

## Membaca File Teks ke dalam Python
Profesional keamanan sering kali ditugaskan untuk meninjau file *log* yang bisa berisi ribuan entri. Membacanya secara manual sangat tidak efisien, sehingga otomatisasi menggunakan Python menjadi solusi yang sangat membantu. Langkah pertama dalam otomatisasi ini adalah mengimpor file teks dan membacanya sebagai *string* di dalam Python.

Untuk membuka dan membaca file, kita membutuhkan kombinasi dari kata kunci `with`, fungsi `open()`, dan metode `.read()`.

### 1. Menggunakan Kata Kunci `with`
Pernyataan **`with`** sangat penting dalam penanganan file karena ia mengelola sumber daya eksternal dan menangani *error* secara otomatis. Ketika menggunakan `with`, Python tahu bahwa ia harus secara otomatis menutup file setelah proses pembacaan selesai, sehingga file tidak terus-menerus membebani memori sistem.

### 2. Fungsi `open()`
Di dalam pernyataan `with`, kita menggunakan fungsi **`open()`** yang menerima dua parameter utama:
* **Parameter pertama (Nama/Path File)**: Nama file teks di komputer Anda atau tautan *path* menuju file tersebut. Jangan lupa untuk selalu menyertakan ekstensi filenya (misalnya `.txt`).
* **Parameter kedua (Mode Operasi)**: Memberi tahu Python apa yang ingin kita lakukan dengan file tersebut. Gunakan **`"r"`** (*read*) untuk membaca file, atau **`"w"`** (*write*) jika Anda ingin menulis ke dalam file.

### 3. Metode `.read()`
Setelah file terbuka, kita menggunakan metode bawaan **`.read()`** untuk mengubah seluruh isi file menjadi satu *string* besar. Hasil ini kemudian disimpan ke dalam variabel baru. 

Sama seperti *loop* atau pernyataan kondisional, baris kode yang berada di dalam blok `with` **harus di-indentasi**. Variabel yang menyimpan hasil `.read()` ini nantinya dapat dicetak atau digunakan lebih lanjut di luar blok `with`.

---

## Parsing File Log: Memberi Struktur pada Data
Setelah file dibaca sebagai satu blok *string* besar, kita perlu memberinya struktur agar lebih mudah dianalisis. Proses mengubah data mentah menjadi format yang lebih terstruktur dan mudah dibaca ini disebut sebagai **parsing**.

Untuk melakukan *parsing* pada file *log*, kita akan memanfaatkan metode *string* lainnya, yaitu **`.split()`**.

### Metode `.split()`
Metode **`.split()`** berfungsi untuk mengubah *string* menjadi sebuah **`list`** (daftar). Cara kerjanya adalah dengan memisahkan *string* berdasarkan karakter tertentu. 
* Jika Anda memberikan argumen karakter spesifik, ia akan memisahkan *string* berdasarkan karakter tersebut.
* Jika **tidak ada argumen** yang diteruskan, `.split()` secara otomatis akan memisahkan *string* setiap kali menemukan spasi atau *whitespace* (termasuk baris baru / *newline*).

### Aplikasi pada Log Keamanan
Dalam konteks *log* keamanan, setiap baris baru biasanya mewakili satu titik data atau peristiwa yang berbeda (misalnya, satu baris berisi satu nama pengguna atau satu percobaan *login*). 

Karena Python menganggap baris baru (*newline*) sebagai jenis *whitespace*, kita cukup menggunakan metode `.split()` **tanpa argumen** pada *string* hasil bacaan file kita. 

**Alur Kerja Parsing Log:**
1. Buka dan baca file `.txt` menggunakan `with`, `open("r")`, dan `.read()` sehingga menjadi satu *string* panjang.
2. Terapkan `.split()` pada *string* tersebut.
3. Python akan memotong *string* besar tersebut di setiap baris baru dan memasukkannya ke dalam sebuah `list`.
4. Simpan `list` hasil *parsing* ini ke dalam variabel baru (misalnya: `usernames_list`).

Dengan begini, alih-alih berurusan dengan satu blok teks raksasa, Anda sekarang memiliki `list` berisi titik-titik data individu yang siap untuk diiterasi menggunakan *loop*, difilter, atau dianalisis lebih lanjut untuk keperluan investigasi keamanan!


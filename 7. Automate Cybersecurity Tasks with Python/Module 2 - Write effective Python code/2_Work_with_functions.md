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


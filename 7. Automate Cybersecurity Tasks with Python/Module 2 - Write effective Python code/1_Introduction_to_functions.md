# Fungsi (Functions) di Python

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

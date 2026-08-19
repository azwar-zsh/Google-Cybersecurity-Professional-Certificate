# Debugging Kode Python

## Mengapa Debugging Itu Penting?
Sebagai analis keamanan, Anda mungkin akan diminta untuk membaca atau menulis kode. Salah satu tantangan terbesar dalam pemrograman adalah membuat kode berjalan dengan baik. Faktanya, memperbaiki kesalahan kompleks dalam kode terkadang bisa memakan waktu yang sama—jika tidak lebih—daripada menulis kode itu sendiri.

**Debugging** adalah praktik mengidentifikasi dan memperbaiki kesalahan dalam kode. Keterampilan ini sangat penting untuk dikembangkan karena kesalahan dan pengecualian adalah hal yang wajar saat bekerja di Python. Yang terpenting bukan menghindari kesalahan sepenuhnya, melainkan mengetahui bagaimana cara menghadapinya.

## Tiga Jenis Kesalahan dalam Python
Ada tiga jenis kesalahan yang akan Anda temui saat bekerja dengan Python:

### 1. Syntax Error (Kesalahan Sintaks)
Syntax error melibatkan penggunaan bahasa Python yang tidak valid. Kesalahan ini terjadi ketika ada kesalahan pada sintaks Python itu sendiri. Contoh yang umum meliputi:
* Lupa menambahkan titik dua (`:`) setelah header fungsi atau pernyataan kondisional.
* Menghilangkan tanda kurung setelah pemanggilan fungsi.
* Salah mengeja kata kunci Python.
* Tidak menutup tanda kutip dengan benar untuk *string*.
* Lupa menambahkan tanda kurung penutup pada *list*.

Ketika Anda menjalankan kode yang memiliki syntax error, output akan menunjukkan lokasi kesalahan beserta nomor baris dan bagian kode yang terdampak. Pesan kesalahan biasanya diawali dengan label `"SyntaxError:"` diikuti deskripsi masalahnya. Misalnya, jika Anda lupa menutup tanda kutip pada *string*, Anda akan melihat pesan `"SyntaxError: EOL while scanning string literal"` (EOL singkatan dari *end of line*). Jika Anda lupa tanda kurung penutup pada fungsi, pesannya bisa berupa `"unexpected EOF while parsing"` (EOF singkatan dari *end of file*).

Syntax error umumnya mudah diperbaiki karena pesan *error* memberi tahu Anda dengan tepat di mana kesalahan terjadi—mirip seperti memperbaiki kesalahan tata bahasa sederhana dalam sebuah email.

> **Catatan:** Terkadang Anda akan menemui label `"IndentationError"` alih-alih `"SyntaxError"`. *IndentationError* adalah subkelas dari *SyntaxError* yang terjadi ketika indentasi pada baris kode tidak benar secara sintaksis.

### 2. Logic Error (Kesalahan Logika)
Logic error terjadi ketika logika yang digunakan dalam kode menghasilkan output yang tidak diinginkan. Berbeda dengan syntax error, **logic error mungkin tidak memunculkan pesan kesalahan sama sekali**. Kode tetap berjalan karena sintaksnya valid, tetapi hasilnya tidak sesuai harapan.

Kesalahan logika bisa sesederhana menulis teks yang salah dalam pernyataan `print`, atau melibatkan penggunaan operator yang keliru. Misalnya, menulis simbol kurang dari (`<`) padahal seharusnya kurang dari atau sama dengan (`<=`). Perubahan operator kecil seperti ini bisa berdampak besar. Bayangkan Anda membuat kode untuk menghubungi tim respons ketika tingkat prioritas masalah **kurang dari atau sama dengan tiga**, tetapi Anda menulisnya sebagai **kurang dari tiga**. Akibatnya, semua peristiwa dengan prioritas tingkat 3 akan luput dari perhatian dan tidak terselesaikan.

Contoh lain:

```python
login_attempts = 5
if login_attempts >= 5:
    print("User has not reached maximum number of login attempts.")
else:
    print("User has reached maximum number of login attempts.")
```

Kondisi seharusnya adalah `login_attempts < 5`, tetapi tertulis `login_attempts >= 5`. Hasilnya, pesan yang dicetak justru kebalikan dari yang diharapkan. Ini adalah logic error—kode berjalan tanpa pesan *error*, tetapi logikanya salah.

Logic error juga bisa terjadi karena salah memberikan nilai dalam kondisi, atau kesalahan indentasi yang menyebabkan baris kode dieksekusi di luar blok yang seharusnya.

### 3. Exception (Pengecualian)
Exception terjadi ketika program tidak tahu cara mengeksekusi kode meskipun tidak ada masalah dengan sintaksnya. Pengecualian bisa terjadi karena berbagai alasan:

* **NameError**: Terjadi ketika Python tidak mengenali nama variabel atau fungsi karena belum didefinisikan atau salah eja.
* **IndexError**: Terjadi ketika Anda mencoba mengakses indeks yang tidak ada dalam suatu urutan. Misalnya, jika *string* `"keamanan"` memiliki 8 karakter (indeks 0-7), mencoba mengakses indeks 100 akan menghasilkan pesan `"string index out of range"`.
* **TypeError**: Terjadi ketika Anda menggunakan tipe data yang salah, misalnya mencoba menambahkan *string* ke *integer* dalam perhitungan matematika.
* **FileNotFound**: Terjadi ketika Anda mencoba membuka file yang tidak ada di lokasi yang ditentukan.
* Operasi matematis yang tidak mungkin, seperti membagi sesuatu dengan nol.

Untuk exception, Anda juga dapat menggunakan strategi debugging yang sama seperti untuk logic error, yaitu menggunakan pernyataan `print` dan *debugger*.

## Strategi Debugging
Perlu diingat bahwa jika Anda memiliki beberapa kesalahan, interpreter Python akan mengeluarkan pesan *error* satu per satu, dimulai dari kesalahan pertama yang ditemui. Setelah Anda memperbaiki kesalahan tersebut dan menjalankan kode lagi, interpreter akan menampilkan pesan untuk kesalahan berikutnya.

### Menggunakan Pernyataan `print`
Salah satu strategi paling efektif untuk mendiagnosis logic error yang sulit ditemukan adalah dengan **menambahkan pernyataan `print` sementara** di berbagai lokasi dalam kode. Pernyataan `print` ini harus menyertakan nomor baris dan deskripsi lokasi, misalnya:

```python
print("line 20 - sebelum kondisional")
print("line 55 - di dalam for loop")
```

Idenya adalah menggunakan pernyataan `print` ini untuk mengidentifikasi bagian kode mana yang berfungsi dengan baik dan mana yang tidak. Ketika sebuah pernyataan `print` tidak muncul di output seperti yang diharapkan, itu membantu Anda mengisolasi bagian kode yang bermasalah.

**Contoh Praktis:**
Bayangkan Anda memiliki kode yang seharusnya menambahkan pengguna baru ke daftar pengguna yang disetujui, tetapi tidak menambahkan pengguna yang sudah ada di daftar tersebut.

```python
new_users = ["sgilmore", "bmoreno"]
approved_users = ["bmoreno", "tshah", "elarson"]

def add_users():
    for user in new_users:
        print("line 5 - inside for loop")
        if user in approved_users:
            print("line 7 - inside if statement")
            print(user, "already in list")
        print("line 9 - before .append method")
        approved_users.append(user)

add_users()
print(approved_users)
```

Dari output, Anda bisa melihat bahwa `"line 5 - inside for loop"` tercetak dua kali (sesuai harapan karena ada dua pengguna baru). `"line 7 - inside if statement"` hanya tercetak sekali (juga sesuai harapan karena hanya satu pengguna yang sudah ada di daftar). Namun, `"line 9 - before .append method"` tercetak **dua kali**, yang berarti metode `.append()` dipanggil untuk kedua pengguna meskipun salah satunya sudah ada di daftar. Ini membantu Anda menyadari bahwa baris `approved_users.append(user)` seharusnya berada di dalam blok `else`, sehingga hanya dieksekusi ketika pengguna belum ada di daftar.

Setelah masalah teridentifikasi, **hapus pernyataan `print` sementara** tersebut agar program lebih efisien dan tidak menjalankan baris kode yang tidak diperlukan.

### Menggunakan Debugger dan Breakpoint
Jika Anda menulis kode di **Integrated Development Environment (IDE)**—yaitu aplikasi perangkat lunak untuk menulis kode yang menyediakan bantuan pengeditan dan alat koreksi kesalahan—banyak IDE menawarkan alat deteksi *error* dalam bentuk **debugger**. Debugger adalah alat perangkat lunak yang membantu menemukan sumber kesalahan dan menilai penyebabnya.

Debugger bekerja dengan **breakpoint**, yaitu penanda yang ditempatkan pada baris kode tertentu yang dapat dieksekusi. Breakpoint memungkinkan Anda mengelompokkan kode menjadi beberapa bagian dan menjalankan hanya satu bagian pada satu waktu. Sama seperti pernyataan `print`, menjalankan bagian kode secara independen dapat membantu mengisolasi masalah.

Beberapa debugger juga memiliki fitur untuk memeriksa nilai yang tersimpan dalam variabel saat nilainya berubah sepanjang kode. Ini sangat membantu untuk logic error karena Anda bisa melacak di mana nilai variabel berubah secara tidak sengaja.

> **Catatan tentang AI Coding Assistant:** Perkembangan AI telah membuka peluang untuk meningkatkan IDE dengan bantuan pengkodean yang sadar konteks, seperti Gemini Code Assist yang terintegrasi dengan Visual Studio Code dan JetBrains. Alat ini dapat membantu menganalisis kode, menemukan kesalahan, dan menyarankan modifikasi. Namun, teknologi ini masih berkembang. Saran, kode, atau penjelasan yang diberikan mungkin tidak selalu akurat, optimal, atau aman. Selalu tinjau dan validasi output yang dihasilkan AI sebelum mengeksekusi program. Perlakukan AI sebagai *co-pilot* yang membantu, tetapi tetap pertahankan pengawasan dan tanggung jawab atas kode akhir Anda.

## Studi Kasus: Debugging Kode Parsing Log
Mari kita terapkan semua strategi debugging ini pada contoh nyata. Katakanlah rekan kerja Anda membutuhkan bantuan untuk memperbaiki kode mereka. Tujuan kode tersebut adalah mengurai satu baris dari file log yang melacak potensi masalah dengan aplikasi perangkat lunak. Setiap baris log berisi kode status respons HTTP, tanggal, waktu, dan nama aplikasi. Karena kode status 200 menandakan peristiwa berhasil, baris dengan status ini tidak perlu diurai—Python cukup mengembalikan pesan bahwa penguraian tidak diperlukan.

### Langkah 1: Jalankan Kode dan Identifikasi Kesalahan Pertama
Ketika dijalankan, muncul **syntax error** pada baris yang mendefinisikan fungsi. Seperti yang kita tahu, header fungsi harus diakhiri dengan titik dua. Tambahkan titik dua tersebut, lalu jalankan ulang.

### Langkah 2: Perbaiki Kesalahan Berikutnya
Syntax error hilang, tetapi sekarang muncul **NameError**. Pesan kesalahan menunjukkan bahwa interpreter tidak memahami variabel `application_name` saat variabel itu ditambahkan ke *list* `parsed_line`. Setelah diselidiki, ternyata ada kesalahan eja—seharusnya ada dua huruf "p" pada `application_name`, bukan satu. Perbaiki ejaannya dan jalankan ulang.

### Langkah 3: Periksa Logika Program
Sekarang tidak ada lagi pesan kesalahan, tetapi ini **bukan berarti debugging selesai**. Kita perlu memastikan logika program bekerja sebagaimana dimaksud dengan memeriksa output. Ketika fungsi dipanggil dengan kode status 200, seharusnya muncul pesan "penguraian tidak diperlukan", tetapi pesan ini tidak ditampilkan. Ini adalah **logic error**.

Untuk menemukan sumber masalah, tambahkan pernyataan `print` di beberapa lokasi: satu sebelum `return parsed_list`, satu di atas pernyataan `if` yang memeriksa kode status 200, dan satu di dalam pernyataan `if` tersebut. Ketika dijalankan, hanya pernyataan `print` pertama yang muncul. Ini berarti program bahkan tidak memasuki pernyataan `if`.

Masalahnya adalah ketika Python menemukan pernyataan `return` pertama, ia langsung keluar dari fungsi—mengembalikan daftar bahkan sebelum memeriksa nilai kode status 200. Solusinya adalah **memindahkan pernyataan `if`** yang memeriksa kode status ke tempat sebelum `return`. Setelah dipindahkan dan dijalankan ulang, kode berhasil mencetak "Acara sukses - tidak perlu penguraian." Logic error berhasil diperbaiki!

# Module 4 - Python in practice

## Mengapa Otomatisasi Sangat Penting dalam Keamanan?
Dalam profesi keamanan siber, memantau setiap upaya akses atau aktivitas secara manual adalah hal yang hampir mustahil. Otomatisasi membantu kita menerapkan kontrol keamanan dan memindai aktivitas tidak biasa secara konsisten tanpa kelelahan (*alert fatigue*). Python adalah bahasa yang sangat ideal untuk otomatisasi karena fleksibilitasnya.

Berikut adalah tiga studi kasus penerapan Python untuk otomatisasi keamanan di berbagai industri:

1. **Sektor Kesehatan (Healthcare)**: Rumah sakit menyimpan catatan pasien yang sangat sensitif. Untuk mencegah penyerang menebak kata sandi (*password guessing*), kita bisa membuat skrip Python yang melacak waktu antara saat pengguna memasukkan *username* dan *password*. Jika proses ini memakan waktu lebih dari 3 menit, sistem akan otomatis mengunci (*lockout*) pengguna tersebut.
2. **Firma Hukum**: Untuk mendeteksi akun karyawan yang diretas, Python dapat digunakan untuk memonitor *log login* berdasarkan *timestamp*, alamat IP, dan lokasi. Skrip dapat secara otomatis menandai (*flag*) akun jika *login* dilakukan di dini hari, di luar dua zona kerja yang diizinkan, atau jika ada *login* bersamaan dari dua alamat IP yang berbeda.
3. **Organisasi Besar**: Untuk mendeteksi aktivitas mencurigakan seperti *brute-force*, Python dapat mengurai (*parse*) file *log* `.txt` statis yang berisi *username*, IP, *timestamp*, dan status *login*. Dengan menggunakan pernyataan kondisional, skrip dapat otomatis menandai pengguna yang mengalami lebih dari 3 kali kegagalan *login* dalam rentang waktu 30 menit.


## DevSecOps: Mengotomatiskan Keamanan dalam CI/CD Pipeline
Dalam pengembangan perangkat lunak modern, keamanan tidak boleh lagi menjadi pemikiran di akhir proses. Konsep **DevSecOps** (*Development, Security, and Operations*) menekankan bahwa keamanan adalah tanggung jawab bersama dan harus diotomatisasi di setiap tahap *CI/CD pipeline* (Continuous Integration and Continuous Delivery/Deployment).

### Keuntungan Menggunakan Python di CI/CD Pipeline
Mengintegrasikan skrip Python langsung ke dalam *pipeline* memberikan beberapa manfaat strategis:
* **Kecepatan dan Efisiensi**: Pengecekan keamanan berjalan cepat dan tidak menghambat rilis perangkat lunak.
* **Deteksi Dini**: Masalah keamanan ditemukan saat kode masih dalam tahap pengembangan, sehingga lebih murah dan mudah untuk diperbaiki.
* **Konsistensi**: Menghilangkan *human error* karena pengecekan dilakukan dengan cara yang sama setiap kali *build* dilakukan.
* **Membangun Budaya Keamanan**: Keamanan menjadi bagian alami dari alur kerja (*workflow*) pengembang, bukan sekadar hambatan birokrasi.

### Tugas Keamanan yang Dapat Diotomatisasi
Python dapat berinteraksi dengan berbagai alat keamanan untuk mengotomatisasi tugas-tugas berikut:
* **SAST (Static Application Security Testing)**: Memindai *source code* untuk mencari kelemahan sebelum kode di-*compile*. Python dapat membaca hasil SAST dan otomatis menghentikan *pipeline* jika ditemukan kerentanan kritis.
* **DAST (Dynamic Application Security Testing)**: Menguji perangkat lunak yang sedang berjalan di lingkungan *staging* (uji coba).
* **SCA (Software Composition Analysis)**: Memeriksa *dependencies* (seperti *library open-source*) dari kerentanan yang sudah diketahui.
* **Vulnerability Scanning**: Menjadwalkan pemindaian pada *container images* dan konfigurasi infrastruktur.
* **Secrets Management**: Mencegah kredensial privat ter-*hardcode* di dalam kode dan berintegrasi dengan alat seperti HashiCorp Vault untuk menyuntikkan *secrets* secara aman saat *deploy*.
* **Policy as Code**: Menerapkan kebijakan keamanan secara otomatis. Jika kode melanggar kebijakan (misalnya, terlalu banyak kerentanan), Python dapat membatalkan rilis.

### Integrasi dengan Alat CI/CD
Python sangat mudah diintegrasikan dengan alat CI/CD populer seperti **Jenkins, GitLab CI, dan CircleCI**. Integrasi ini biasanya dilakukan melalui:
* **Run Scripts**: Menjalankan skrip Python langsung sebagai salah satu tahap (*step*) dalam *pipeline*.
* **API Connections**: Menggunakan Python untuk memanggil API dari alat CI/CD atau alat keamanan untuk memicu *scan* dan mengambil hasilnya.
* **Add-ons/Extensions**: Memanfaatkan *plugin* yang mendukung eksekusi Python.


## Komponen Esensial Python untuk Otomatisasi
Untuk membangun skrip otomatisasi yang kuat, Anda perlu menggabungkan beberapa komponen dasar Python yang telah dipelajari:

* **Variables (Variabel)**: Wadah untuk menyimpan data. Tanpa variabel, kita harus menulis ulang nilai secara manual untuk setiap tindakan.
* **Conditional Statements (Pernyataan Kondisional)**: Memungkinkan skrip mengambil keputusan (misalnya: `if` status login == "gagal", maka tambahkan nilai *counter*).
* **Iterative Statements (Loop)**: `for` loop dan `while` loop memungkinkan kita mengeksekusi instruksi yang sama berulang kali pada banyak data tanpa harus mengetik kode yang sama berkali-kali.
* **Functions (Fungsi)**: Blok kode yang dapat digunakan kembali. Sangat berguna untuk membungkus logika pengecekan agar bisa dipanggil kapan saja.
* **Strings & Lists Techniques**: Menggunakan *bracket notation*, *slicing*, dan metode seperti `.append()`, `.remove()`, atau `.index()` untuk memanipulasi data teks dan kumpulan data.

### Contoh Penggabungan Komponen: Menghitung Login Pengguna yang Di-flag
Bayangkan Anda perlu menghitung berapa kali seorang pengguna yang mencurigakan (*flagged user*) melakukan *login* hari ini dari sebuah daftar *log*.
1. Anda membuat sebuah **Function** yang menerima parameter *username* target dan *list* berisi semua *username* yang login hari ini.
2. Di dalam fungsi, Anda menggunakan **for loop** untuk menelusuri setiap *username* di dalam *list*.
3. Anda menggunakan **Conditional statement** (`if`) untuk mengecek apakah *username* saat ini cocok dengan target.
4. Jika cocok, Anda menambah nilai pada **Variable** penghitung (*counter*).
5. Fungsi kemudian me-**return** total angka *login* dari pengguna tersebut.


## Bekerja dengan File Log
Data keamanan pada awalnya hampir selalu ditemukan di dalam file *log*, yang mencatat peristiwa (*events*) di dalam sistem organisasi. Seiring berjalannya waktu, baris-baris baru akan terus ditambahkan ke dalam file ini.

Dua format file *log* yang paling umum dalam keamanan adalah:
* **File `.txt`**: File teks biasa (*plain text*) yang tidak memiliki format pemisah yang baku (bisa dipisahkan oleh spasi, tab, atau karakter lain).
* **File `.csv` (Comma-Separated Values)**: File teks biasa di mana setiap nilai data dipisahkan secara spesifik menggunakan tanda koma.

Kedua file ini tidak berisi gambar atau pemformatan visual (seperti warna atau *font*). Sebagai analis keamanan, kemampuan untuk mengimpor, membaca, menulis, dan mengekstrak data dari file `.txt` dan `.csv` menggunakan Python adalah langkah pertama yang krusial untuk memulai investigasi dan otomatisasi analisis *log*.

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

# Debugging Kode Python

## Mengapa Debugging Itu Penting?
Sebagai analis keamanan, Anda mungkin akan diminta untuk membaca atau menulis kode. Salah satu tantangan terbesar dalam pemrograman adalah membuat kode berjalan dengan baik. Faktanya, memperbaiki kesalahan kompleks dalam kode terkadang bisa memakan waktu yang sama jika tidak lebih daripada menulis kode itu sendiri.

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

Syntax error umumnya mudah diperbaiki karena pesan *error* memberi tahu Anda dengan tepat di mana kesalahan terjadi mirip seperti memperbaiki kesalahan tata bahasa sederhana dalam sebuah email.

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

Kondisi seharusnya adalah `login_attempts < 5`, tetapi tertulis `login_attempts >= 5`. Hasilnya, pesan yang dicetak justru kebalikan dari yang diharapkan. Ini adalah logic error kode berjalan tanpa pesan *error*, tetapi logikanya salah.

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
Jika Anda menulis kode di **Integrated Development Environment (IDE)** yaitu aplikasi perangkat lunak untuk menulis kode yang menyediakan bantuan pengeditan dan alat koreksi kesalahan banyak IDE menawarkan alat deteksi *error* dalam bentuk **debugger**. Debugger adalah alat perangkat lunak yang membantu menemukan sumber kesalahan dan menilai penyebabnya.

Debugger bekerja dengan **breakpoint**, yaitu penanda yang ditempatkan pada baris kode tertentu yang dapat dieksekusi. Breakpoint memungkinkan Anda mengelompokkan kode menjadi beberapa bagian dan menjalankan hanya satu bagian pada satu waktu. Sama seperti pernyataan `print`, menjalankan bagian kode secara independen dapat membantu mengisolasi masalah.

Beberapa debugger juga memiliki fitur untuk memeriksa nilai yang tersimpan dalam variabel saat nilainya berubah sepanjang kode. Ini sangat membantu untuk logic error karena Anda bisa melacak di mana nilai variabel berubah secara tidak sengaja.

> **Catatan tentang AI Coding Assistant:** Perkembangan AI telah membuka peluang untuk meningkatkan IDE dengan bantuan pengkodean yang sadar konteks, seperti Gemini Code Assist yang terintegrasi dengan Visual Studio Code dan JetBrains. Alat ini dapat membantu menganalisis kode, menemukan kesalahan, dan menyarankan modifikasi. Namun, teknologi ini masih berkembang. Saran, kode, atau penjelasan yang diberikan mungkin tidak selalu akurat, optimal, atau aman. Selalu tinjau dan validasi output yang dihasilkan AI sebelum mengeksekusi program. Perlakukan AI sebagai *co-pilot* yang membantu, tetapi tetap pertahankan pengawasan dan tanggung jawab atas kode akhir Anda.

## Studi Kasus: Debugging Kode Parsing Log
Mari kita terapkan semua strategi debugging ini pada contoh nyata. Katakanlah rekan kerja Anda membutuhkan bantuan untuk memperbaiki kode mereka. Tujuan kode tersebut adalah mengurai satu baris dari file log yang melacak potensi masalah dengan aplikasi perangkat lunak. Setiap baris log berisi kode status respons HTTP, tanggal, waktu, dan nama aplikasi. Karena kode status 200 menandakan peristiwa berhasil, baris dengan status ini tidak perlu diurai Python cukup mengembalikan pesan bahwa penguraian tidak diperlukan.

### Langkah 1: Jalankan Kode dan Identifikasi Kesalahan Pertama
Ketika dijalankan, muncul **syntax error** pada baris yang mendefinisikan fungsi. Seperti yang kita tahu, header fungsi harus diakhiri dengan titik dua. Tambahkan titik dua tersebut, lalu jalankan ulang.

### Langkah 2: Perbaiki Kesalahan Berikutnya
Syntax error hilang, tetapi sekarang muncul **NameError**. Pesan kesalahan menunjukkan bahwa interpreter tidak memahami variabel `application_name` saat variabel itu ditambahkan ke *list* `parsed_line`. Setelah diselidiki, ternyata ada kesalahan eja seharusnya ada dua huruf "p" pada `application_name`, bukan satu. Perbaiki ejaannya dan jalankan ulang.

### Langkah 3: Periksa Logika Program
Sekarang tidak ada lagi pesan kesalahan, tetapi ini **bukan berarti debugging selesai**. Kita perlu memastikan logika program bekerja sebagaimana dimaksud dengan memeriksa output. Ketika fungsi dipanggil dengan kode status 200, seharusnya muncul pesan "penguraian tidak diperlukan", tetapi pesan ini tidak ditampilkan. Ini adalah **logic error**.

Untuk menemukan sumber masalah, tambahkan pernyataan `print` di beberapa lokasi: satu sebelum `return parsed_list`, satu di atas pernyataan `if` yang memeriksa kode status 200, dan satu di dalam pernyataan `if` tersebut. Ketika dijalankan, hanya pernyataan `print` pertama yang muncul. Ini berarti program bahkan tidak memasuki pernyataan `if`.

Masalahnya adalah ketika Python menemukan pernyataan `return` pertama, ia langsung keluar dari fungsi mengembalikan daftar bahkan sebelum memeriksa nilai kode status 200. Solusinya adalah **memindahkan pernyataan `if`** yang memeriksa kode status ke tempat sebelum `return`. Setelah dipindahkan dan dijalankan ulang, kode berhasil mencetak "Acara sukses - tidak perlu penguraian." Logic error berhasil diperbaiki!

# Glosarium Modul 4

* **Automation (Otomatisasi)**: Penggunaan teknologi untuk mengurangi upaya manusia dan pekerjaan manual dalam menyelesaikan tugas-tugas yang umum dan berulang.
* **Conditional statement (Pernyataan kondisional)**: Pernyataan yang mengevaluasi kode untuk menentukan apakah serangkaian kondisi tertentu terpenuhi (contoh: penggunaan `if`, `elif`, `else`).
* **Debugger**: Alat atau perangkat lunak yang membantu melacak sumber kesalahan (*error*) dalam kode serta menilai penyebabnya.
* **Debugging**: Praktik mengidentifikasi dan memperbaiki kesalahan di dalam kode agar program dapat berjalan sesuai harapan.
* **Exception (Pengecualian)**: Kesalahan yang terjadi ketika kode tidak dapat dieksekusi meskipun secara sintaksis sudah ditulis dengan benar (contoh: `NameError`, `IndexError`, `TypeError`).
* **File path**: Lokasi spesifik dari sebuah file atau direktori di dalam sistem komputer atau jaringan.
* **Function (Fungsi)**: Bagian dari kode yang dapat digunakan kembali (*reusable*) dalam suatu program untuk membuat kode lebih efisien dan modular.
* **Integrated development environment (IDE)**: Aplikasi perangkat lunak yang digunakan untuk menulis kode, lengkap dengan fitur bantuan pengeditan dan alat koreksi kesalahan.
* **Iterative statement (Pernyataan iteratif)**: Kode yang mengeksekusi serangkaian instruksi secara berulang-ulang, atau sering disebut sebagai *loop* (contoh: `for` loop dan `while` loop).
* **Log**: Catatan dari peristiwa atau aktivitas yang terjadi di dalam sistem suatu organisasi. Log sangat penting bagi analis keamanan untuk investigasi dan pemantauan.
* **Logic error (Kesalahan logika)**: Kesalahan yang terjadi ketika logika yang digunakan dalam kode menghasilkan output atau perilaku yang tidak diinginkan. Kode biasanya tetap berjalan tanpa memunculkan pesan *error*, sehingga perlu diselidiki lebih lanjut.
* **Parsing**: Proses mengubah data mentah menjadi format yang lebih terstruktur dan mudah dibaca agar lebih mudah dianalisis (misalnya, mengubah string dari file log menjadi sebuah list).
* **Syntax error (Kesalahan sintaks)**: Kesalahan yang terjadi akibat penggunaan aturan atau struktur bahasa pemrograman yang tidak valid, seperti lupa menambahkan titik dua (`:`) atau tanda kutip.
* **Variable (Variabel)**: Wadah atau lokasi penyimpanan bernama di dalam memori yang digunakan untuk menyimpan data.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Work%20with%20strings%20and%20lists/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 8 - Module 1 ➡️](../../8.%20Put%20It%20to%20Work%20Prepare%20for%20Cybersecurity%20Jobs/Module%201%20-%20Protect%20data%20and%20communicate%20incidents/README.md)

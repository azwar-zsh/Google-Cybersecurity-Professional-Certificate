# Module 1 - Introduction to Python

## Apa itu Pemrograman Komputer?
Pemrograman komputer adalah proses membuat serangkaian instruksi khusus agar komputer dapat menjalankan tugas tertentu. 

Untuk memahaminya, bayangkan sebuah mesin penjual otomatis (*vending machine*). Mesin ini pada dasarnya adalah komputer yang diprogram untuk memasok makanan atau minuman. Ketika Anda memasukkan uang (misalnya $5) dan memilih *candy bar* seharga $2, mesin menerima **input** (instruksi) Anda, memprosesnya, lalu mengeluarkan barang yang Anda minta beserta uang kembalian sebesar $3. Dalam keamanan siber, kita menggunakan konsep yang sama untuk memberikan instruksi kepada komputer agar memproses data dan menjalankan tugas-tugas keamanan secara otomatis.

## Python: Bahasa Tujuan Umum (*General-Purpose Language*)
Ada banyak bahasa pemrograman di luar sana, namun dalam konteks kursus ini, fokus utama kita adalah **Python**. 

Python dikategorikan sebagai bahasa tujuan umum (*general-purpose language*). Artinya, Python sangat fleksibel dan tidak hanya terbatas pada satu bidang spesifik seperti pengembangan web atau kecerdasan buatan (AI) saja. Python secara luas digunakan untuk membangun situs web, melakukan analisis data, dan yang paling penting bagi kita: mengotomatiskan tugas-tugas keamanan.

## Otomatisasi dalam Keamanan Siber
Alasan utama profesional keamanan menggunakan Python adalah untuk **otomatisasi** (*automation*). Otomatisasi adalah penggunaan teknologi untuk mengurangi upaya manual dan campur tangan manusia dalam melakukan tugas-tugas yang umum, repetitif, dan memakan waktu. Python sangat unggul untuk mengotomatiskan tugas-tugas pendek hingga menengah.

Beberapa contoh penerapan otomatisasi menggunakan Python dalam keamanan:
* **Analisis Log Keamanan**: Seorang analis yang menangani insiden mungkin harus berhadapan dengan ribuan baris *log*. Membacanya secara manual akan sangat membuang waktu. Python dapat ditulis untuk memilah (*parse*) dan menyaring *log* tersebut dalam hitungan detik sehingga analis dapat langsung menemukan informasi yang dibutuhkan.
* **Manajemen *Access Control Lists* (ACL)**: Daftar kontrol akses mengatur siapa yang berhak masuk ke sistem dan sumber daya perusahaan. Akan sangat rawan kesalahan (*error-prone*) dan tidak konsisten jika analis harus menghapus akses karyawan secara manual satu per satu setiap kali ada yang *resign*. Program Python dapat dijadwalkan untuk memantau dan mencabut akses tersebut secara otomatis dan berkala.
* **Analisis Lalu Lintas Jaringan**: Meskipun ada aplikasi pihak ketiga yang bisa melakukan ini, Python juga dapat diprogram untuk menangkap dan menganalisis paket lalu lintas jaringan secara otomatis.

### Menggabungkan Tugas ke dalam Satu Alur Kerja (*Workflow*)
Selain mengotomatiskan tugas tunggal, Python dapat menggabungkan beberapa tugas terpisah menjadi satu alur kerja yang mulus. Misalnya, jika sebuah *playbook* mengharuskan analis untuk mengekstrak file tertentu dari sistem yang terinfeksi dan kemudian segera memberi tahu tim terkait, Python dapat merangkai kedua proses tersebut menjadi satu skrip otomatis.

## Mengapa Memilih Python?
Ada beberapa keunggulan utama yang membuat Python sangat diminati di berbagai industri, termasuk keamanan siber:

1. **Ramah Pengguna dan Mudah Dibaca**: Sintaks Python sangat menyerupai bahasa manusia (bahasa Inggris). Hal ini membuat kode lebih mudah dibaca, dipahami, dan membutuhkan lebih sedikit baris kode dibandingkan bahasa pemrograman lain untuk melakukan tugas yang sama.
2. **Pedoman Standar (*Standard Guidelines*)**: Komunitas Python memiliki pedoman penulisan kode yang baku. Ini memastikan konsistensi desain dan keterbacaan kode, sehingga sangat mudah bagi analis lain untuk memahami atau melanjutkan skrip yang Anda buat.
3. **Dukungan Komunitas yang Masif**: Karena sangat populer, ada jumlah dukungan *online*, forum, dan dokumentasi yang sangat besar. Jika Anda mengalami *error* atau kebuntuan, hampir pasti sudah ada orang lain yang pernah menghadapi dan memecahkan masalah yang sama di internet.
4. **Koleksi Kode Bawaan (*Built-in Libraries*)**: Python memiliki pustaka (*libraries*) dan modul bawaan yang sangat luas. Anda dapat dengan mudah meng-*import* kode yang sudah ditulis sebelumnya untuk melakukan berbagai tugas kompleks tanpa harus menulisnya dari nol.

Dengan semua keunggulan ini, Python adalah *skill* yang sangat berharga dan hampir pasti akan Anda gunakan sepanjang karir Anda sebagai profesional keamanan siber!

## Skrip vs Program: Analogi Pertunjukan Teater
Ketika bekerja dengan Python, kode yang kita tulis sering disebut sebagai **skrip** (*script*) atau **program**. Meskipun terdengar mirip, ada perbedaan halus di antara keduanya.

Bayangkan sebuah pertunjukan teater:
* **Skrip** adalah naskah tertulis yang dipelajari dan dihafal oleh para aktor untuk diucapkan kepada penonton. Dalam Python, proses *scripting* mirip seperti menulis kata-kata spesifik yang akan dikatakan aktor instruksi baris demi baris yang harus dijalankan komputer.
* **Program** adalah keseluruhan pertunjukan. Seorang sutradara membuat banyak keputusan desain seperti pencahayaan, kostum, dan tata panggung. Begitu pula dengan pemrograman (*programming*) prosesnya melibatkan banyak keputusan desain yang lebih besar, bukan sekadar menulis baris kode.

## Menulis Kode Python Pertama Anda
Sebelum mulai menulis kode, ada satu praktik terbaik yang harus selalu dilakukan: **menulis komentar** (*comments*). 

**Komentar** adalah catatan yang dibuat oleh programmer untuk menjelaskan niat di balik kode mereka. Komentar ini tidak akan dieksekusi oleh komputer; fungsinya hanya sebagai dokumentasi agar kode lebih mudah dipahami oleh Anda sendiri maupun orang lain. Di Python, komentar dimulai dengan simbol hash (`#`).

Berikut adalah contoh kode Python pertama Anda:

```python
# Mencetak pesan Hello Python ke layar
print("Hello Python!")
```

Mari kita bedah setiap bagiannya:
* `# Mencetak pesan Hello Python ke layar`: Ini adalah komentar yang menjelaskan niat dari kode di bawahnya.
* `print()`: Ini adalah fungsi bawaan Python yang digunakan untuk mengeluarkan atau menampilkan objek tertentu ke layar.
* `("Hello Python!")`: Apa pun yang ingin Anda tampilkan harus ditempatkan di dalam tanda kurung milik fungsi `print`.
* `"Hello Python!"`: Teks yang diapit oleh tanda kutip disebut sebagai **string**. String adalah tipe data yang merepresentasikan teks.

## Memahami Sintaks (Syntax)
Perhatikan bahwa string harus selalu ditulis di dalam tanda kutip, dan argumen fungsi harus berada di dalam tanda kurung. Aturan-aturan penulisan seperti ini disebut sebagai **sintaks** (*syntax*). 

Sintaks mengacu pada aturan yang menentukan bagaimana struktur kode yang benar dalam sebuah bahasa pemrograman. Jika sintaks Anda salah (misalnya lupa menutup tanda kutip atau tanda kurung), Python tidak akan bisa memahami perintah Anda dan akan mengeluarkan pesan *error*.

## Menjalankan Kode
Langkah terakhir adalah menjalankan kode tersebut. Ketika Anda mengeksekusi skrip di atas, komputer akan membaca instruksi `print` dan menampilkan teks `Hello Python!` ke layar. 

Jika sintaks Anda benar, output akan muncul sesuai harapan. Selamat! Anda baru saja berhasil menulis dan menjalankan baris kode Python pertama Anda. Dengan pemahaman dasar ini, Anda sudah siap untuk mengeksplorasi komponen-komponen Python yang lebih kompleks di pelajaran selanjutnya.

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

# Otomatisasi dengan Pernyataan Kondisional (Conditionals) di Python

## Konsep Dasar Conditional Statements
Otomatisasi adalah penggunaan teknologi untuk mengurangi upaya manual pada tugas-tugas yang umum dan berulang. Dalam Python, salah satu kunci utama untuk membuat otomatisasi bekerja adalah dengan menggunakan **conditional statements** (pernyataan kondisional). Pernyataan ini mengevaluasi kode untuk menentukan apakah serangkaian kondisi tertentu terpenuhi. 

Kita sebenarnya menggunakan logika ini setiap hari. Misalnya, "jika di luar dingin, maka pakai jaket" atau "jika upaya login gagal lebih dari 5 kali, maka kunci akun". Di dalam Python, kondisi ini akan dievaluasi menjadi nilai **Boolean**: **True** (Benar) atau **False** (Salah). Jika kondisinya True, Python akan menjalankan tindakan yang telah ditentukan.

## Struktur Dasar: `if`, Header, dan Body
Kata kunci `if` adalah komponen wajib yang memulai sebuah pernyataan kondisional. Struktur dasarnya terdiri dari dua bagian:
1. **Header**: Baris pertama yang berisi kata kunci `if`, diikuti oleh kondisi yang ingin diperiksa, dan **wajib** diakhiri dengan tanda titik dua (`:`). Terkadang, kondisi bisa dibungkus dengan tanda kurung `()` untuk keterbacaan, meskipun ini bersifat opsional untuk kondisi dasar.
2. **Body**: Baris-baris kode berikutnya yang berisi tindakan yang akan dilakukan jika kondisi bernilai True. Di Python, body **harus diberi indentasi** (spasi menjorok ke dalam). Jika tidak di-indentasi, kode akan menghasilkan *error* atau tidak dieksekusi sesuai keinginan.

## Operator Perbandingan (Comparison Operators)
Kondisi dalam pernyataan `if` sering kali didasarkan pada perbandingan dua nilai. Berikut adalah operator yang digunakan:

| Operator | Fungsi | Contoh Penggunaan |
| :---: | :--- | :--- |
| `>` | Lebih besar dari (*greater than*) | `failed_logins > 5` |
| `<` | Kurang dari (*less than*) | `status < 200` |
| `>=` | Lebih besar atau sama dengan | `status >= 200` |
| `<=` | Kurang dari atau sama dengan | `status <= 226` |
| `==` | Sama dengan (*equal to*) | `operating_system == "OS 2"` |
| `!=` | Tidak sama dengan (*not equal to*) | `status != 200` |

**Catatan Penting tentang `==` dan `!=`:** 
Jangan tertukar antara tanda sama dengan tunggal (`=`) dan ganda (`==`). Tanda tunggal digunakan untuk *menetapkan* nilai ke dalam variabel (assignment), sedangkan **double equals (`==`)** adalah operator yang digunakan di dalam kondisi untuk *mengevaluasi* apakah dua objek cocok. Operator `==` dan `!=` ini juga sangat umum dan valid digunakan untuk membandingkan data *string*.

## Memberikan Alternatif dengan `else` dan `elif`
Terkadang, kita ingin program melakukan instruksi lain jika kondisi pertama tidak terpenuhi (False). 

* **`else`**: Kata kunci ini mendahului blok kode yang hanya akan dievaluasi dan dijalankan jika **semua** kondisi sebelumnya bernilai False. Sama seperti `if`, header `else` harus diakhiri dengan titik dua (`:`) dan body-nya harus di-indentasi.
* **`elif` (else if)**: Jika Anda memiliki lebih dari dua skenario alternatif, gunakan `elif`. `elif` memungkinkan Anda memeriksa kondisi baru jika kondisi `if` (atau `elif` sebelumnya) bernilai False. Anda bisa memiliki banyak `elif` dalam satu blok. Python akan memprosesnya dari atas ke bawah, dan begitu menemukan satu `elif` yang bernilai True, ia akan menjalankan aksinya dan **berhenti** mengecek `elif` selanjutnya. Ini sangat berbeda dengan menggunakan banyak pernyataan `if` terpisah, di mana Python akan mengecek dan mengeksekusi semua `if` yang bernilai True.

Anda bisa menutup rangkaian `if` dan `elif` dengan `else` di bagian paling bawah sebagai tindakan default (fallback) jika tidak ada satupun kondisi yang terpenuhi.

## Operator Logika untuk Kondisi Kompleks
Saat Anda butuh mengevaluasi lebih dari satu kondisi secara bersamaan, gunakan operator logika: `and`, `or`, dan `not`.

* **`and`**: Mengharuskan **kedua** kondisi di sisi kiri dan kanannya bernilai True. 
  * *Contoh:* `if status >= 200 and status <= 226:` (Hanya akan True jika status berada di rentang 200 hingga 226).
* **`or`**: Hanya membutuhkan **salah satu** kondisi bernilai True. 
  * *Contoh:* `if status == 100 or status == 102:` (Akan True jika statusnya 100, atau 102, atau keduanya).
* **`not`**: Membalik (*negate*) hasil evaluasi kondisi. Jika kondisi aslinya True, `not` akan membuatnya False, dan sebaliknya. 
  * *Contoh:* `if not(status >= 200 and status <= 226):` 
  * **Penting:** Pada penggunaan `not` dengan kondisi gabungan, tanda kurung `()` **sangat wajib** digunakan. Python akan mengevaluasi kondisi di dalam kurung terlebih dahulu, baru kemudian operator `not` membalik hasil akhirnya. Contoh di atas akan memicu aksi jika status kode berada di luar rentang kesuksesan (kurang dari 200 atau lebih dari 226).

## Loop
Terkadang, program tidak hanya digunakan untuk membuat keputusan (seperti pada *conditional statements*), tetapi juga untuk melakukan tugas yang berulang-ulang. Ketika berhadapan dengan tugas yang membosankan dan repetitif, manusia wajar kehilangan fokus dan energi. Di sinilah komputer sangat bisa diandalkan.

Dalam Python, kita dapat menyuruh komputer melakukan tugas berulang menggunakan **pernyataan iteratif** (*iterative statements*), yang lebih umum dikenal sebagai **loop**. Menyiapkan *loop* memungkinkan kita untuk mengeksekusi baris kode yang sama berulang kali tanpa harus mengetiknya secara manual berkali-kali. 

Ada dua jenis *loop* utama yang akan kita pelajari: **`for` loop** dan **`while` loop**. Pada bagian ini, kita akan berfokus pada `for` loop.

## Anatomi `for` Loop
`for` loop digunakan untuk mengulang kode untuk suatu urutan (*sequence*) tertentu, misalnya mencetak setiap item di dalam sebuah daftar (*list*). Sama seperti pernyataan kondisional, *loop* terdiri dari dua bagian utama: **Header** dan **Body**.

### 1. Header Loop
*Header* adalah baris pertama yang memberi tahu Python untuk memulai *loop*. Baris ini wajib diakhiri dengan tanda titik dua (`:`). Struktur *header* terdiri dari:
* **Kata kunci `for`**: Menandakan awal dari *loop*.
* **Loop variable**: Variabel sementara yang digunakan untuk mengontrol iterasi *loop*. Variabel ini datang tepat setelah kata kunci `for`. Nama yang umum digunakan adalah huruf `i`, tetapi Anda bisa memberinya nama apa saja. Penting untuk diingat bahwa variabel sementara ini **hanya digunakan di dalam loop** dan tidak bisa diakses di luar *loop* (di sisa kode).
* **Operator `in`**: Menghubungkan variabel dengan urutan data.
* **Sequence (Urutan)**: Kumpulan data yang akan diulang (misalnya, sebuah *list* yang berisi angka atau nama).

**Contoh sintaks Header:**
```python
for i in [1, 2, 3, 4]:
```

### 2. Body Loop
*Body* merujuk pada baris-baris kode yang **di-indentasi** (diberi spasi menjorok ke dalam) tepat setelah *header*. Bagian ini mewakili tindakan atau instruksi yang akan dieksekusi berulang kali selama *loop* berlangsung.

**Contoh sintaks Body:**
```python
    print(i)
```
*(Kode di atas akan mencetak angka 1, lalu 2, 3, dan 4 secara berurutan).*

## Menggunakan Fungsi `range()` untuk Pengulangan
Salah satu penggunaan penting dari `for` loop adalah mengulang suatu proses dalam jumlah tertentu tanpa harus membuat *list* secara manual. Ini dilakukan dengan menggabungkan `for` loop dengan fungsi **`range()`**.

Fungsi `range()` menghasilkan urutan angka dengan aturan sebagai berikut:
* **Titik Mulai (Start)**: Angka di posisi pertama. Jika Anda tidak memberikan titik awal, Python secara otomatis akan mulai dari **0**.
* **Titik Berhenti (Stop)**: Angka di posisi kedua yang memberi tahu Python kapan harus berhenti. **Penting:** Angka titik berhenti ini **dikecualikan** (*excluded*).

**Contoh Penggunaan `range()`:**
Jika Anda menggunakan `range(0, 10)`, urutan akan berjalan dari 0, 1, 2, hingga 9. Karena angka 10 dikecualikan, maka *loop* akan berulang tepat sebanyak 10 kali.

```python
for i in range(10):
    print("Error: tidak dapat terhubung ke tujuan.")
```
Dengan menggunakan kombinasi `for` loop dan `range(10)`, kita dapat meminta Python untuk mencetak pesan *error* yang sama sebanyak 10 kali secara otomatis, menghemat waktu dan mencegah kesalahan ketik (*human error*).

## Pengantar `while` Loop
Pada materi sebelumnya, kita telah membahas `for` loop yang mengeksekusi kode berdasarkan urutan (*sequence*) tertentu. Sekarang, kita akan mengeksplorasi jenis pernyataan iteratif lainnya, yaitu **`while` loop**.

Berbeda dengan `for` loop, `while` loop mengeksekusi dan mengulang kode berdasarkan sebuah **kondisi**. 
* Selama kondisi tersebut bernilai **True** (Benar), loop akan terus dieksekusi.
* Ketika kondisi berubah menjadi **False** (Salah), loop akan otomatis berhenti.

## Struktur dan Anatomi `while` Loop
Sama seperti `for` loop, `while` loop terdiri dari *header* dan *body*. Namun, ada perbedaan penting dalam cara kita mengatur variabelnya.

### 1. Inisialisasi Variabel (Sebelum Loop)
Ini adalah perbedaan paling krusial. Pada `while` loop, variabel yang digunakan untuk mengontrol iterasi **tidak dibuat di dalam pernyataan loop itu sendiri**. Anda harus menetapkan (*assign*) nilai awal variabel tersebut *sebelum* menulis header loop.

### 2. Header Loop
Header terdiri dari tiga komponen:
* Kata kunci `while` untuk menandakan awal loop.
* **Kondisi** yang berisi variabel loop dan akan dievaluasi menghasilkan nilai Boolean (`True` atau `False`).
* Tanda titik dua (`:`) di akhir baris.

### 3. Body Loop (Tindakan dan Pembaruan)
*Body* adalah baris kode yang di-indentasi (menjorok ke dalam). Karena `while` loop tidak memiliki urutan (*sequence*) bawaan untuk diiterasi, Anda harus secara eksplisit menentukan **bagaimana variabel loop berubah** di dalam *body* (misalnya, menambah nilainya di setiap iterasi). Jika Anda lupa memperbarui variabel ini, kondisi tidak akan pernah menjadi `False` dan Anda akan terjebak dalam **infinite loop** (loop tak berujung).

---

## Contoh Praktis: Membatasi Jumlah Perangkat Terhubung
Bayangkan kita ingin menerapkan kebijakan keamanan di mana seorang pengguna hanya boleh menghubungkan maksimal 5 perangkat. Kita dapat menggunakan `while` loop untuk mencetak status koneksi pengguna tersebut.

Berikut adalah langkah-langkah dan kode Python-nya:

```python
# 1. Tetapkan batas maksimum dan inisialisasi variabel loop di LUAR loop
max_devices = 5
i = 1 

# 2. Buat Header Loop dengan kondisi
while i < max_devices:
    # 3. Body Loop (Tindakan yang diulang)
    print("Pengguna masih dapat terhubung ke perangkat tambahan.")
    
    # 4. Perbarui variabel loop (Sangat Penting!)
    i = i + 1 

# 5. Kode di luar loop (dieksekusi setelah kondisi menjadi False)
print("Pengguna telah mencapai jumlah maksimum perangkat yang terhubung.")
```

**Bagaimana kode ini bekerja?**
1. Loop dimulai dengan `i = 1`. Karena 1 kurang dari 5, kondisi bernilai `True`.
2. Python mencetak pesan bahwa pengguna masih bisa menambah perangkat, lalu nilai `i` ditambah 1 menjadi 2.
3. Proses ini berulang terus hingga nilai `i` bertambah menjadi 5.
4. Saat `i = 5`, kondisi `i < max_devices` dievaluasi menjadi `False`.
5. Python keluar dari *loop*, mengabaikan *body*, dan langsung mengeksekusi baris kode di luar *loop* (mencetak pesan peringatan bahwa batas maksimum telah tercapai).
6. Dalam contoh di atas, pesan pertama akan dicetak sebanyak **4 kali** sebelum loop berhenti.

# Glosarium Modul 1

* **Automation (Otomatisasi)**: Penggunaan teknologi untuk mengurangi upaya manusia dan pekerjaan manual dalam menyelesaikan tugas-tugas yang umum dan berulang.
* **Boolean data**: Tipe data yang hanya dapat memiliki satu dari dua nilai: **True** (Benar) atau **False** (Salah).
* **Command-line interface (CLI)**: Antarmuka pengguna berbasis teks yang menggunakan perintah (*commands*) untuk berinteraksi dengan komputer.
* **Comment (Komentar)**: Catatan yang ditulis oleh programmer untuk menjelaskan niat atau tujuan di balik kode mereka. Komentar tidak dieksekusi oleh komputer.
* **Conditional statement (Pernyataan kondisional)**: Pernyataan yang mengevaluasi kode untuk menentukan apakah serangkaian kondisi tertentu terpenuhi, seperti penggunaan kata kunci `if`, `elif`, dan `else`.
* **Data type (Tipe data)**: Kategori untuk jenis item data tertentu, misalnya string, integer, float, Boolean, dan list.
* **Dictionary data**: Tipe data yang terdiri dari satu atau lebih pasangan kunci-nilai (*key-value pairs*).
* **Float data**: Tipe data numerik yang terdiri dari angka yang **memiliki** titik desimal (contoh: `2.5`, `-0.34`).
* **Integer data**: Tipe data numerik yang terdiri dari angka bulat dan **tidak** memiliki titik desimal (contoh: `-12`, `0`, `500`).
* **Integrated development environment (IDE)**: Aplikasi perangkat lunak yang digunakan untuk menulis kode, dilengkapi dengan fitur bantuan pengeditan dan alat koreksi kesalahan (*error correction*).
* **Interpreter**: Program komputer yang menerjemahkan kode Python menjadi instruksi yang dapat dijalankan baris demi baris.
* **Iterative statement (Pernyataan iteratif)**: Kode yang mengeksekusi serangkaian instruksi secara berulang-ulang, atau sering disebut sebagai **loop**.
* **List data**: Struktur data yang terdiri dari kumpulan data dalam bentuk berurutan (*sequential*), ditulis di dalam kurung siku `[]`.
* **Loop variable**: Variabel yang digunakan untuk mengontrol jumlah iterasi dalam sebuah loop.
* **Notebook**: Antarmuka online yang digunakan untuk menulis, menyimpan, dan menjalankan kode secara interaktif.
* **Programming (Pemrograman)**: Proses membuat serangkaian instruksi khusus agar komputer dapat menjalankan tugas tertentu.
* **Set data**: Tipe data yang terdiri dari kumpulan nilai yang **tidak berurutan** dan bersifat **unik** (tidak boleh ada duplikat).
* **String data**: Tipe data yang terdiri dari urutan karakter yang berurutan (huruf, angka, simbol, spasi) dan harus ditulis di dalam tanda kutip.
* **Syntax (Sintaks)**: Aturan yang menentukan struktur penulisan yang benar dalam sebuah bahasa pemrograman.
* **Tuple data**: Struktur data yang mirip dengan list, namun elemennya **tidak dapat diubah** (*immutable*) setelah dibuat. Ditulis di dalam tanda kurung `()`.
* **Type error**: Kesalahan yang terjadi akibat menggunakan tipe data yang salah atau tidak kompatibel, misalnya mencoba menjumlahkan string dengan integer.
* **Variable (Variabel)**: Wadah atau lokasi penyimpanan bernama di dalam memori komputer yang digunakan untuk menyimpan data.

---

[⬅️ Sebelumnya: Course 6 - Module 4](../../6.%20Sound%20the%20Alarm%20Detection%20and%20Response/Module%204%20-%20Network%20traffic%20and%20logs%20using%20IDS%20and%20SIEM%20tools/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Write%20effective%20Python%20code/README.md)

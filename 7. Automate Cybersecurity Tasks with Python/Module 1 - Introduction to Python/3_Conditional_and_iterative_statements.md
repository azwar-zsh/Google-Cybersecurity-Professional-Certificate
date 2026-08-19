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

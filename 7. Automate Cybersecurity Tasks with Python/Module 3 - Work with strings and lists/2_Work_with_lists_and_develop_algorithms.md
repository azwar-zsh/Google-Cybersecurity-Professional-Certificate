# Bekerja dengan List dan Algoritma di Python

## List dalam Konteks Keamanan
**List** (*daftar*) adalah struktur data yang terdiri dari kumpulan data dalam bentuk berurutan. List berguna karena memungkinkan Anda menyimpan beberapa bagian data dalam satu variabel, dan satu list dapat berisi beberapa tipe data sekaligus.

Dalam profesi keamanan, Anda akan sering bekerja dengan list, misalnya untuk menyimpan:
* Nama pengguna (*usernames*)
* Alamat IP yang telah mengakses jaringan
* URL dan ID perangkat
* Daftar aplikasi yang diblokir agar tidak berjalan di sistem

Menempatkan data dalam list memungkinkan Anda mengolahnya dengan berbagai cara. Misalnya, Anda dapat menggunakan `for` loop untuk melakukan tindakan yang sama pada semua item dalam list, lalu menggabungkannya dengan pernyataan kondisional agar tindakan tersebut hanya dijalankan jika kondisi tertentu terpenuhi.

## Membuat List dan Mengakses Elemen
Item dalam list dipisahkan dengan koma dan dikelilingi oleh tanda kurung siku `[]`. Anda juga dapat menetapkan list ke sebuah variabel agar lebih mudah digunakan.

```python
my_list = ["a", "b", "c", "d", "e"]
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
```

Sama seperti string, kita mengakses elemen list menggunakan **bracket notation**, yaitu menempatkan nilai indeks di dalam kurung siku setelah variabel list. Ingat, di Python indeks dimulai dari **0**, bukan 1.

| Elemen | Indeks |
|:------:|:------:|
| `"elarson"` | 0 |
| `"fgarcia"` | 1 |
| `"tshah"` | 2 |
| `"sgilmore"` | 3 |

```python
print(my_list[1])          # Output: b (elemen kedua)
print(username_list[2])    # Output: tshah
```

## Slicing: Mengambil Sublist
Sama seperti string, Anda dapat mengambil irisan (*slice*) dari list untuk mengekstrak lebih dari satu elemen. Hasil dari irisan list adalah list baru yang disebut **sublist**.

Saat mengambil sublist, Anda perlu menyertakan dua indeks: indeks awal (termasuk) dan indeks akhir (dikecualikan).

```python
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
print(username_list[0:2])   # Output: ["elarson", "fgarcia"]
```

Elemen pada indeks 0 (`"elarson"`) disertakan, tetapi elemen pada indeks 2 (`"tshah"`) dikecualikan, sehingga irisan berakhir satu elemen sebelum indeks tersebut.

## Concatenation List
Anda dapat menggabungkan dua list menjadi satu menggunakan tanda plus (`+`). Elemen dari list kedua akan ditempatkan langsung setelah elemen list pertama.

```python
my_list = ["a", "b", "c", "d", "e"]
numbers_list = [1, 2, 3, 4]
combined_list = my_list + numbers_list
print(combined_list)   # Output: ["a", "b", "c", "d", "e", 1, 2, 3, 4]
```

## Perbedaan List dan String: Mutability
Meskipun list dan string memiliki banyak kesamaan dalam hal indeks dan slicing, ada satu perbedaan penting:

* **String bersifat *immutable***: Setelah didefinisikan, string tidak dapat diubah.
* **List bersifat *mutable***: Kita dapat dengan bebas mengubah, menambah, dan menghapus nilai dalam list.

Sifat ini sangat berguna dalam keamanan. Misalnya, jika Anda memiliki list alamat IP berbahaya, setiap kali alamat IP berbahaya baru teridentifikasi, Anda dapat dengan mudah menambahkannya ke dalam list.

## Mengubah Elemen dalam List
Untuk mengubah elemen tertentu, kita menggabungkan bracket notation dengan sintaks penetapan variabel. Tempatkan elemen yang ingin diubah di sisi kiri tanda sama dengan (`=`), lalu berikan nilai barunya di sisi kanan.

```python
username_list = ["elarson", "fgarcia", "tshah", "sgilmore"]
username_list[1] = "bmoreno"   # Mengubah elemen di indeks 1
print(username_list)           # Output: ["elarson", "bmoreno", "tshah", "sgilmore"]
```

## Metode-Metode List
Metode list adalah fungsi yang spesifik untuk tipe data list. Empat metode penting yang perlu Anda ketahui adalah `.insert()`, `.remove()`, `.append()`, dan `.index()`.

### Metode `.insert()`: Menyisipkan Elemen
Metode `.insert()` menambahkan elemen pada **posisi tertentu** di dalam list. Metode ini menerima dua argumen:
1. Indeks tempat elemen baru akan disisipkan.
2. Elemen yang ingin ditambahkan.

```python
username_list = ["elarson", "bmoreno", "tshah", "sgilmore"]
username_list.insert(2, "wjaffrey")
print(username_list)
# Output: ["elarson", "bmoreno", "wjaffrey", "tshah", "sgilmore"]
```

Perhatikan bahwa elemen yang sudah ada **tidak diganti**. Elemen di indeks 2 dan seterusnya hanya **digeser** satu posisi ke kanan. `"tshah"` yang awalnya di indeks 2 kini berpindah ke indeks 3.

### Metode `.remove()`: Menghapus Elemen
Metode `.remove()` menghapus **kejadian pertama** dari elemen tertentu dalam list. Berbeda dengan `.insert()`, argumen dari `.remove()` bukanlah nilai indeks, melainkan langsung elemen yang ingin dihapus.

```python
username_list = ["elarson", "bmoreno", "wjaffrey", "tshah", "sgilmore"]
username_list.remove("elarson")
print(username_list)
# Output: ["bmoreno", "wjaffrey", "tshah", "sgilmore"]
```

Setelah dihapus, elemen-elemen setelahnya akan bergeser satu posisi lebih dekat ke awal list.

> **Catatan:** Jika ada dua elemen yang sama dalam list, `.remove()` hanya menghapus **kemunculan pertamanya**, bukan semua kemunculannya.

### Metode `.append()`: Menambahkan ke Akhir List
Metode `.append()` menambahkan elemen ke **akhir** list. Argumennya adalah elemen yang ingin ditambahkan.

```python
username_list = ["bmoreno", "wjaffrey", "tshah", "sgilmore"]
username_list.append("btang")
print(username_list)
# Output: ["bmoreno", "wjaffrey", "tshah", "sgilmore", "btang"]
```

Metode `.append()` sering digunakan bersama `for` loop untuk mengisi list kosong dengan elemen-elemen baru:

```python
numbers_list = []
for i in range(10):
    numbers_list.append(i)
print(numbers_list)   # Output: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### Metode `.index()`: Mencari Elemen
Metode `.index()` menemukan **kemunculan pertama** dari sebuah elemen dalam list dan mengembalikan indeksnya.

```python
username_list = ["bmoreno", "wjaffrey", "tshah", "sgilmore", "btang"]
username_index = username_list.index("tshah")
print(username_index)   # Output: 2
```

Jika elemen tersebut muncul lebih dari sekali, metode ini hanya mengembalikan indeks kemunculan pertama.

> **Catatan:** Meskipun memiliki nama dan kegunaan yang sama, metode `.index()` untuk list dan `.index()` untuk string adalah **dua metode yang berbeda**, karena metode didefinisikan saat tipe datanya dibuat, dan string serta list adalah tipe data yang berbeda.

## Algoritma: Memecahkan Masalah dengan Python
Dalam kehidupan sehari-hari, kita sering mengikuti aturan untuk memecahkan masalah. Misalnya, proses membuat kopi: ambil cangkir, isi air, tambahkan bubuk kopi, tekan tombol, lalu tunggu. Ketika Anda menyelesaikan tugas rutin seperti ini dengan mengikuti seperangkat aturan, Anda sebenarnya sedang menjalankan sebuah **algoritma**.

**Algoritma** adalah seperangkat aturan yang memecahkan masalah. Secara lebih rinci, algoritma adalah serangkaian langkah yang mengambil input dari masalah, menggunakan input tersebut untuk melakukan tugas, dan mengembalikan solusi sebagai output.

Merancang algoritma bisa menjadi tantangan. Strategi terbaik adalah **memecah masalah besar menjadi masalah-masalah kecil** sebelum mulai menulis kode.

## Contoh Praktis: Mengekstrak Tiga Digit Pertama dari Alamat IP
Bayangkan Anda sebagai analis keamanan memiliki daftar alamat IP dan ingin mengekstrak tiga digit pertama dari setiap alamat IP untuk mengetahui informasi tentang jaringan tempat alamat tersebut berada.

### Langkah 1: Selesaikan untuk Satu Alamat IP Terlebih Dahulu
Sebelum menangani seluruh list, kita selesaikan masalah untuk satu alamat IP menggunakan **string slicing**.

```python
ip_address = "198.567.123.456"
print(ip_address[0:3])   # Output: 198
```

Ingat, Python mulai menghitung dari indeks 0, dan indeks akhir (3) dikecualikan, sehingga kita mendapatkan karakter pada indeks 0, 1, dan 2.

### Langkah 2: Terapkan ke Seluruh List dengan Loop
Setelah solusi untuk satu IP berhasil, kita masukkan logika tersebut ke dalam `for` loop dan gunakan `.append()` untuk menyimpan hasilnya ke list baru.

```python
ip_list = ["198.567.123.456", "203.104.82.17", "172.16.254.1"]
network_list = []   # List kosong untuk menyimpan hasil

for address in ip_list:
    network_list.append(address[0:3])

print(network_list)   # Output: ["198", "203", "172"]
```

**Penjelasan kode:**
1. Kita membuat list kosong bernama `network_list` untuk menyimpan tiga digit pertama.
2. Kata kunci `for` memulai loop, dengan `address` sebagai variabel loop dan `ip_list` sebagai iterable.
3. Saat loop berjalan, setiap elemen dari `ip_list` disimpan sementara dalam variabel `address`.
4. Di dalam loop, kita mengiris tiga karakter pertama dari `address` dan menggunakan `.append()` untuk menambahkannya ke `network_list`.
5. Setelah loop selesai, `network_list` berisi tiga digit pertama dari setiap alamat IP.


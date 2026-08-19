# Otomatisasi Keamanan dengan Python dan CI/CD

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
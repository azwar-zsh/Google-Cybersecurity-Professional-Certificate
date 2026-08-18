# Operasi SIEM dan Teknik Pencarian Log (Splunk & Chronicle)

## Peran SIEM dan Tiga Proses Inti
Sebagai seorang analis keamanan, Anda harus dapat mengakses data yang relevan dengan cepat, baik untuk melakukan triase peringatan (*triaging alerts*), memantau sistem, maupun menganalisis data log selama investigasi insiden. Alat utama untuk melakukan semua ini adalah **SIEM** (*Security Information and Event Management*). SIEM adalah aplikasi yang mengumpulkan, menganalisis, dan melaporkan data keamanan dari berbagai sumber di seluruh lingkungan organisasi.

Agar data yang berasal dari berbagai perangkat dengan format yang berbeda-beda dapat dibaca dan dianalisis dengan mudah, SIEM melakukan tiga proses inti:
1. **Collect and Process (Mengumpulkan dan Memproses)**: SIEM menelan (*ingest*) sejumlah besar data mentah yang dihasilkan oleh perangkat dan sistem dari seluruh lingkungan jaringan.
2. **Normalize (Normalisasi)**: Data mentah diproses dan "dibersihkan" sehingga diformat secara konsisten. Hanya informasi peristiwa (*event*) yang relevan yang disertakan, menghilangkan atribut yang tidak perlu.
3. **Index (Pengindeksan)**: Data yang telah dinormalisasi kemudian diindeks agar dapat diakses dan dicari dengan cepat melalui mesin pencari SIEM.

Di industri saat ini, dua platform SIEM yang sangat populer adalah **Splunk** (yang menyimpan data dalam indeks untuk pencarian dan visualisasi) dan **Chronicle** (SIEM berbasis Google Cloud yang menormalisasi data untuk pencarian skala besar).

## Strategi Pencarian yang Efektif
Database SIEM dapat menyimpan data dalam jumlah masif, bahkan hingga bertahun-tahun ke belakang. Oleh karena itu, membuat *query* (kueri/pencarian) yang spesifik sangatlah penting. 

Jika Anda hanya mencari dengan kata kunci luas seperti "login gagal", mesin pencari akan memindai seluruh data yang diindeks dan mengembalikan ribuan hasil. Hal ini akan memperlambat waktu respons mesin pencari. Namun, jika Anda menentukan parameter tambahan seperti **ID peristiwa (*Event ID*)** dan **rentang tanggal/waktu**, Anda dapat mempersempit pencarian untuk mendapatkan hasil yang jauh lebih cepat dan tepat sasaran.

---

## Praktik Pencarian di Splunk (Menggunakan SPL)
Splunk menggunakan bahasa kueri proprietary yang disebut **SPL** (*Search Processing Language*). SPL memiliki berbagai opsi untuk mengoptimalkan hasil pencarian. 

Mari kita bedah contoh pencarian *raw log* (log mentah) di Splunk Cloud untuk mencari peristiwa kesalahan (*error*) atau kegagalan (*failure*) pada toko online fiksi bernama "Buttercup Games".

**Contoh Query:**
```spl
index=buttercupgames error OR fail*
```

**Bedah Komponen Query:**
* `index=buttercupgames`: Menentukan indeks spesifik tempat data berada.
* `error OR fail`: Istilah pencarian utama. Operator Boolean **OR** memastikan mesin pencari akan mengambil peristiwa yang mengandung kata "error" ATAU "fail".
* `*` (**Wildcard**): Tanda bintang di akhir `fail*` berfungsi sebagai *wildcard*. Ini akan mencari semua kemungkinan akhiran kata, seperti "fail", "failed", atau "failure". Ini sangat membantu karena sistem yang berbeda mungkin melabeli kegagalan dengan istilah yang berbeda.

### Elemen Antarmuka (UI) Splunk
* **Time Picker (Pemilih Waktu)**: Digunakan untuk membatasi rentang waktu pencarian (misalnya, hanya mencari data dari 30 hari terakhir). Semakin spesifik waktunya, semakin baik.
* **Timeline (Garis Waktu)**: Representasi visual dari jumlah peristiwa selama periode tertentu. Ini sangat membantu untuk mengidentifikasi pola, seperti lonjakan (*spike*) aktivitas yang mencurigakan.
* **Event Viewer (Penampil Peristiwa)**: Daftar peristiwa yang cocok dengan pencarian, lengkap dengan *timestamp* dan data *raw log*. Istilah pencarian Anda akan disorot (*highlighted*) di setiap peristiwa.

### Memfilter dan Mengecualikan Data
Anda dapat menyempurnakan pencarian secara dinamis. Misalnya, jika Anda melihat bahwa sebagian besar *error* berasal dari host `www1` dan Anda ingin melihat host lain, Anda dapat mengecualikannya. 
Dengan mengklik bidang host dan memilih *exclude*, Splunk akan memperbarui *query* Anda menjadi:
```spl
... host!=www1
```
Tanda `!=` berarti "tidak sama dengan". Hasil pencarian baru sekarang akan menyembunyikan `www1` dan hanya menampilkan peristiwa dari host lain seperti `www2` dan `www3`.

> **Catatan Kinerja:** Pencarian *raw log* (seperti contoh di atas) memiliki kinerja yang lebih lambat karena Splunk harus mengekstrak bidang data log *selama* proses pencarian berlangsung. Analis biasanya menggunakan perintah SPL tambahan untuk mengoptimalkan kecepatan ini.

---

## Praktik Pencarian di Chronicle (Menggunakan UDM)
Chronicle memungkinkan Anda mencari dan memfilter data log menggunakan berbagai bidang seperti *hostname*, domain, IP, URL, email, *username*, atau *hash* file. Chronicle juga menggunakan bahasa komputer bernama **YARA-L** untuk membuat aturan deteksi ancaman (misalnya, mendeteksi eksfiltrasi data).

### UDM vs. Raw Log
Saat mencari di Chronicle, Anda memiliki dua metode utama:
1. **UDM (Unified Data Model)**: Metode pencarian *default* yang mencari melalui data yang **sudah dinormalisasi**. UDM menyatukan berbagai format log ke dalam sekumpulan bidang (*fields*) umum yang standar.
2. **Raw Log Search**: Mencari melalui log mentah yang belum dinormalisasi. Ini berguna jika Anda perlu menemukan data spesifik yang belum dipetakan ke dalam UDM, atau untuk memecahkan masalah (*troubleshooting*) penyerapan data.

### Contoh Query UDM: Mencari Login yang Diblokir
Melalui *Structured Query Builder* di Chronicle, kita dapat mencari peristiwa otentikasi yang gagal menggunakan format UDM:

**Contoh Query:**
```text
metadata.event_type = "USER_LOGIN" AND security_result.action = "BLOCK"
```

**Bedah Komponen Query:**
* `metadata.event_type = "USER_LOGIN"`: Memberitahu Chronicle untuk mencari peristiwa dengan jenis aktivitas otentikasi login pengguna.
* `AND`: Operator logika yang mengharuskan kedua kondisi (kiri dan kanan) harus terpenuhi.
* `security_result.action = "BLOCK"`: Menentukan tindakan keamanan yang diambil. Dalam hal ini, "BLOCK" berarti login tersebut diblokir atau gagal.

### Elemen Antarmuka (UI) Chronicle
* **Visualisasi Grafik Batang**: Menampilkan garis waktu peristiwa login yang gagal, membantu analis melihat pola aktivitas dari waktu ke waktu secara sekilas.
* **Daftar Peristiwa & Aset**: Menampilkan *timestamp* dan nama aset (perangkat) yang terlibat. Misalnya, melihat bahwa pengguna bernama "alice" mengalami login yang gagal.
* **Drill-down ke Raw Log**: Dengan mengklik sebuah peristiwa di daftar UDM, Anda dapat membuka *raw log* aslinya untuk menafsirkan detail teknis yang lebih mendalam selama investigasi.
* **Quick Filters (Filter Cepat)**: Panel di sebelah kiri yang menampilkan bidang atau nilai tambahan (seperti `target.ip`). Dengan mengklik salah satu nilai IP, Anda dapat langsung memfilter hasil pencarian hanya untuk IP tersebut, menghemat waktu tanpa harus mengetik *query* manual.


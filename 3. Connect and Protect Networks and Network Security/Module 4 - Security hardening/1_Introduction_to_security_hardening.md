# Introduction to security hardening

## Apa itu Security Hardening?
**Security hardening** (pengerasan keamanan) adalah proses memperkuat sistem untuk mengurangi *vulnerabilities* (kerentanan) dan *attack surface* (permukaan serangan) miliknya. 

*Attack surface* mencakup semua potensi kerentanan yang bisa dieksploitasi oleh *threat actors* (aktor ancaman). Sebagai analogi sederhana, bayangkan jaringan Anda seperti sebuah rumah. *Attack surface* adalah semua pintu dan jendela yang bisa digunakan perampok untuk masuk ke dalam rumah tersebut. *Security hardening* ibarat memasang kunci di semua pintu dan jendela itu untuk meminimalkan celah masuk dan menjaga jaringan seaman mungkin.

## Ruang Lingkup Security Hardening
Sebagai bagian dari *security hardening*, seorang *security analyst* melakukan prosedur pemeliharaan rutin agar perangkat dan sistem jaringan tetap berfungsi dengan aman dan optimal. Proses ini bisa diterapkan pada apa saja yang berpotensi dikompromikan, meliputi:
* *Hardware* (perangkat keras)
* *Operating systems* (sistem operasi)
* Aplikasi
* Jaringan komputer
* *Database*
* **Keamanan fisik**: Seperti mengamankan ruang server dengan kamera keamanan dan penjaga keamanan.

## Prosedur dan Contoh Penerapan Security Hardening
Beberapa jenis prosedur *hardening* yang umum dilakukan meliputi:

### 1. Pembaruan Perangkat Lunak (Patch)
Melakukan *patch* atau pembaruan *software* secara rutin untuk meningkatkan keamanan dan menambal *security vulnerabilities* pada jaringan.

### 2. Perubahan Konfigurasi Keamanan
* **Kebijakan Password**: Mewajibkan penggunaan kata sandi yang lebih panjang atau mewajibkan pergantian kata sandi secara lebih sering. Hal ini mempersulit aktor jahat untuk mendapatkan *login credentials*.
* **Standar Enkripsi**: Memperbarui standar enkripsi untuk data yang disimpan di dalam *database*. Menjaga enkripsi tetap *up-to-date* membuat data jauh lebih sulit dibaca atau diakses jika aktor jahat berhasil menembus *database*.

### 3. Meminimalkan Attack Surface
* Menghapus atau menonaktifkan aplikasi dan *services* (layanan) yang tidak digunakan.
* Menonaktifkan *port* jaringan yang tidak terpakai.
* Mengurangi *access permissions* (izin akses) di seluruh perangkat dan jaringan.

Meminimalkan jumlah aplikasi, perangkat, *port*, dan izin akses yang aktif akan membuat proses pemantauan jaringan menjadi lebih efisien. Lebih importantly, ini secara langsung mengurangi *attack surface* secara keseluruhan, yang merupakan salah satu cara terbaik untuk mengamankan organisasi.

## Penetration Testing (Uji Penetrasi)
Strategi penting lainnya dalam *security hardening* adalah melakukan **penetration testing** (uji penetrasi) atau sering disebut **pen test** secara teratur. 

*Pen test* adalah serangan simulasi yang dirancang untuk membantu mengidentifikasi *vulnerabilities* dalam sistem, jaringan, situs web, aplikasi, dan proses bisnis. 

Cara kerjanya:
1. *Penetration tester* akan melakukan simulasi serangan dan mendokumentasikan semua temuan mereka ke dalam sebuah laporan.
2. Berdasarkan di mana letak kegagalan atau celah yang ditemukan saat pengujian, tim keamanan dapat menentukan jenis *vulnerability* apa saja yang harus segera diperbaiki.
3. Organisasi kemudian dapat meninjau celah-celah tersebut dan membuat rencana perbaikan untuk menambalnya sebelum dieksploitasi oleh aktor jahat sungguhan.
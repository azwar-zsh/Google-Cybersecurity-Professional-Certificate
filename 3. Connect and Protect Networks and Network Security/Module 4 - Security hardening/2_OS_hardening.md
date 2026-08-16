# OS Hardening (Pengerasan Sistem Operasi)

## Peran dan Pentingnya Mengamankan OS
**Sistem Operasi (OS)** adalah antarmuka antara *hardware* (perangkat keras) komputer dan pengguna. OS merupakan program pertama yang dimuat saat komputer menyala dan bertindak sebagai perantara antara aplikasi *software* dan *hardware*. 

Sangat penting untuk mengamankan OS di setiap sistem karena satu OS yang tidak aman dapat menyebabkan seluruh jaringan ikut dikompromikan. Meskipun ada banyak jenis sistem operasi, semuanya memiliki praktik *hardening* (pengerasan) keamanan yang serupa.

## Kategori Tugas OS Hardening
Tugas-tugas pengerasan OS umumnya dibagi menjadi dua kategori berdasarkan frekuensi pelaksanaannya:
* **Tugas Berkala:** Dilakukan secara rutin, seperti pembaruan (*updates*), pencadangan (*backups*), dan menjaga agar daftar perangkat serta pengguna resmi tetap terbarui.
* **Tugas Awal (Satu Kali):** Dilakukan hanya sekali sebagai bagian dari langkah-langkah keamanan awal, misalnya mengonfigurasi pengaturan perangkat agar sesuai dengan standar enkripsi yang aman.

## Patch Management (Pembaruan Patch)
**Patch update** adalah pembaruan *software* dan OS yang dirilis oleh vendor untuk mengatasi *security vulnerabilities* (kerentanan keamanan) dalam sebuah program atau produk. 

Ketika vendor OS menerbitkan *patch* untuk memperbaiki kerentanan, *malicious actors* (aktor jahat) akan langsung tahu persis di mana letak celah keamanan pada sistem yang masih menjalankan OS versi lama (*outdated*). Oleh karena itu, organisasi wajib menerapkan pembaruan *patch* segera setelah dirilis. Sebagai contoh, jika ditemukan kerentanan baru pada *programming library* (pustaka pemrograman) yang umum digunakan, tim harus segera melakukan *emergency patch* pada sebagian besar server dan aplikasi untuk menambal celah tersebut.

## Baseline Configuration (Konfigurasi Dasar)
OS yang baru diperbarui harus ditambahkan ke **baseline configuration** (konfigurasi dasar). *Baseline configuration* adalah kumpulan spesifikasi yang terdokumentasi dalam sistem dan digunakan sebagai acuan dasar untuk *build*, rilis, dan pembaruan di masa mendatang. 

Sebagai contoh, sebuah *baseline* mungkin berisi aturan *firewall* beserta daftar *port* jaringan yang diizinkan dan tidak diizinkan. Jika tim keamanan mencurigai adanya aktivitas tidak biasa yang memengaruhi OS, mereka dapat membandingkan konfigurasi saat ini dengan *baseline* untuk memastikan bahwa tidak ada pengaturan yang diubah secara diam-diam.

## Pembuangan Hardware dan Software
Tugas *hardening* rutin lainnya adalah pembuangan *hardware* dan *software*. Ini memastikan bahwa semua *hardware* lama dihapus dan dibuang dengan benar. 

Selain itu, sangat disarankan untuk menghapus aplikasi *software* yang tidak digunakan. Beberapa bahasa pemrograman populer memiliki kerentanan yang sudah diketahui (*known vulnerabilities*), sehingga menghapus *software* yang tidak terpakai akan menghilangkan risiko kerentanan yang tidak perlu dari sistem.

## Password Policies dan MFA
Menerapkan **strong password policies** (kebijakan kata sandi yang kuat) adalah teknik *hardening* OS yang krusial. Kebijakan ini mengharuskan kata sandi mengikuti aturan tertentu, seperti:
* Minimal delapan karakter.
* Menggunakan huruf kapital, angka, dan simbol.

Untuk mencegah aktor jahat, kebijakan kata sandi biasanya menetapkan bahwa pengguna akan kehilangan akses ke jaringan setelah memasukkan kata sandi yang salah beberapa kali berturut-turut.

Beberapa sistem juga mewajibkan **MFA (Multi-Factor Authentication)**. MFA adalah tindakan keamanan yang mengharuskan pengguna memverifikasi identitas mereka dalam dua cara atau lebih untuk mengakses sistem atau jaringan. Faktor autentikasi ini meliputi:
* **Something you know** (sesuatu yang Anda ketahui): Seperti kata sandi.
* **Something you have** (sesuatu yang Anda miliki): Seperti kartu ID.
* **Something you are** (sesuatu yang unik dari diri Anda): Seperti sidik jari.

## Brute Force Attacks, VM, Sandbox, dan Langkah Pencegahannya

### Mengapa Login Credentials Rentan?
**Username** dan **password** termasuk security controls yang paling umum dan penting saat ini. Keduanya digunakan dan diwajibkan pada segala sesuatu yang menyimpan atau mengakses informasi sensitif atau privat, seperti ponsel pribadi, komputer, hingga restricted applications di dalam organisasi.

Namun, masalah besar dari mengandalkan login credentials sebagai pertahanan utama adalah keduanya rentan dicuri dan ditebak oleh *malicious actors*.

### Apa itu Brute Force Attack?
**Brute force attack** adalah proses *trial-and-error* untuk menemukan informasi privat. Ada beberapa jenis brute force attack yang digunakan pelaku jahat untuk menebak password:

### Simple Brute Force Attack
Ketika penyerang mencoba menebak login credentials pengguna secara manual, itu disebut simple brute force attack. Mereka melakukannya dengan memasukkan berbagai kombinasi username dan password yang bisa mereka pikirkan sampai menemukan satu yang berhasil.

### Dictionary Attack
Dictionary attack menggunakan teknik serupa. Penyerang menggunakan daftar password yang umum digunakan serta kredensial curian dari kebocoran data (*breaches*) sebelumnya untuk mengakses sistem. Jenis ini disebut "dictionary" attack karena awalnya penyerang menggunakan daftar kata dari kamus untuk menebak password, sebelum aturan password yang kompleks menjadi praktik keamanan yang umum.

Menggunakan brute force untuk mengakses sistem bisa menjadi proses yang membosankan dan memakan waktu, terutama jika dilakukan secara manual. Oleh karena itu, ada berbagai tools yang digunakan penyerang untuk melakukan serangan mereka.

## Menilai Kerentanan (Assessing Vulnerabilities)
Sebelum brute force attack atau insiden cybersecurity lainnya terjadi, perusahaan dapat menjalankan serangkaian tes pada jaringan atau web applications mereka untuk menilai kerentanan. Analis dapat menggunakan **virtual machines** dan **sandbox** untuk menguji file yang mencurigakan, memeriksa kerentanan sebelum insiden terjadi, atau mensimulasikan insiden cybersecurity.

## Virtual Machines (VMs)
**Virtual Machines (VMs)** adalah versi perangkat lunak (*software versions*) dari komputer fisik. VM menyediakan lapisan keamanan tambahan bagi organisasi karena dapat digunakan untuk menjalankan kode di lingkungan yang terisolasi, sehingga mencegah kode jahat memengaruhi bagian lain dari komputer atau sistem. VM juga dapat dihapus dan diganti dengan *pristine image* (citra bersih) setelah selesai melakukan pengujian malware.

VM sangat berguna ketika menyelidiki mesin yang berpotensi terinfeksi atau menjalankan malware di lingkungan yang dibatasi (*constrained environment*). Penggunaan VM dapat mencegah kerusakan pada sistem Anda jika tools digunakan secara tidak benar. VM juga memberikan kemampuan untuk mengembalikan (*revert*) ke kondisi sebelumnya (*previous state*). 

Namun, masih ada beberapa risiko yang terlibat dengan VM. Masih ada risiko kecil bahwa program jahat dapat lolos dari virtualisasi dan mengakses mesin host. Di sisi lain, Anda dapat menguji dan menjelajahi aplikasi dengan mudah menggunakan VM, serta mudah beralih antara VM yang berbeda dari komputer Anda. Hal ini juga dapat membantu merampingkan banyak tugas keamanan.

## Sandbox Environments
**Sandbox** adalah jenis lingkungan pengujian yang memungkinkan Anda menjalankan perangkat lunak atau program secara terpisah dari jaringan Anda. Sandbox biasanya digunakan untuk menguji patch, mengidentifikasi dan mengatasi bug, atau mendeteksi kerentanan cybersecurity. Sandbox juga dapat digunakan untuk mengevaluasi perangkat lunak yang mencurigakan, mengevaluasi file yang berisi kode jahat, dan mensimulasikan skenario serangan.

Sandbox dapat berupa komputer fisik mandiri (*stand-alone*) yang tidak terhubung ke jaringan. Namun, sering kali lebih hemat waktu dan biaya untuk menggunakan perangkat lunak atau cloud-based virtual machines sebagai lingkungan sandbox. 

Perlu dicatat bahwa beberapa pembuat malware tahu cara menulis kode untuk mendeteksi apakah malware dijalankan di lingkungan VM atau sandbox. Penyerang dapat memprogram malware mereka agar berperilaku sebagai perangkat lunak yang tidak berbahaya ketika dijalankan di dalam lingkungan pengujian seperti ini.

## Langkah Pencegahan Brute Force Attack
Beberapa langkah umum yang digunakan organisasi untuk mencegah brute force attack dan serangan serupa meliputi:

### Salting dan Hashing
**Hashing** mengonversi informasi menjadi nilai unik (*unique value*) yang kemudian dapat digunakan untuk menentukan integritasnya. Hashing adalah fungsi satu arah (*one-way function*), artinya mustahil untuk didekripsi dan mendapatkan teks aslinya. 

**Salting** menambahkan karakter acak (*random characters*) ke password yang sudah di-*hash*. Hal ini meningkatkan panjang dan kompleksitas nilai hash, sehingga membuatnya lebih aman.

### Multi-Factor Authentication (MFA) dan Two-Factor Authentication (2FA)
**MFA** adalah ukuran keamanan yang mengharuskan pengguna memverifikasi identitasnya dalam dua atau lebih cara untuk mengakses sistem atau jaringan. Verifikasi ini terjadi menggunakan kombinasi faktor autentikasi: username dan password, sidik jari (*fingerprints*), pengenalan wajah (*facial recognition*), atau one-time password (OTP) yang dikirim ke nomor telepon atau email. 

**2FA** mirip dengan MFA, kecuali 2FA hanya menggunakan dua bentuk verifikasi.

### CAPTCHA dan reCAPTCHA
**CAPTCHA** adalah singkatan dari *Completely Automated Public Turing test to tell Computers and Humans Apart*. CAPTCHA meminta pengguna menyelesaikan tes sederhana yang membuktikan bahwa mereka adalah manusia. Ini membantu mencegah perangkat lunak mencoba melakukan brute force pada password. 

**reCAPTCHA** adalah layanan CAPTCHA gratis dari Google yang membantu melindungi situs web dari bot dan perangkat lunak jahat.

### Password Policies
Organisasi menggunakan **password policies** untuk menstandarisasi praktik password yang baik di seluruh bisnis. Kebijakan dapat mencakup panduan tentang seberapa kompleks sebuah password, seberapa sering pengguna perlu memperbarui password, apakah password dapat digunakan kembali atau tidak, dan apakah ada batasan berapa kali pengguna dapat mencoba login sebelum akunnya ditangguhkan (*suspended*).

# Module 4 - Security hardening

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

# OS Hardening (Pengerasan Sistem Operasi)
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

# Network Hardening (Pengerasan Jaringan)

## Fokus Network Hardening
Setelah sebelumnya membahas **OS hardening** yang berfokus pada keamanan perangkat melalui *patch updates*, konfigurasi aman, dan kebijakan akses akun, sekarang fokusnya beralih ke **network hardening**. 

Network hardening berfokus pada pengerasan keamanan yang terkait dengan jaringan, seperti *port filtering*, hak akses jaringan (*network access rights*), dan enkripsi di seluruh jaringan. Beberapa tugas network hardening dilakukan secara teratur, sementara yang lain dilakukan sekali dan kemudian diperbarui sesuai kebutuhan.

## Tugas Berkala (Regular Tasks)
Beberapa tugas yang dilakukan secara teratur meliputi:

### Pemeliharaan Aturan Firewall
Memastikan aturan *firewall* tetap relevan dan efektif dalam melindungi jaringan dari ancaman terbaru.

### Analisis Log Jaringan
**Analisis log jaringan** adalah proses memeriksa log jaringan untuk mengidentifikasi peristiwa yang menarik (*events of interest*). Perlu diingat bahwa log adalah catatan peristiwa yang terjadi dalam sistem organisasi.

Tim keamanan menggunakan alat analisis log atau alat **SIEM** (*Security Information and Event Management*) untuk melakukan analisis ini. SIEM adalah aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas penting dalam suatu organisasi. Alat ini mengumpulkan data keamanan dari jaringan dan menyajikannya pada satu dashboard tunggal, yang kadang-kadang disebut sebagai **single pane of glass**.

SIEM membantu analis untuk memeriksa, menganalisis, dan bereaksi terhadap peristiwa keamanan di seluruh jaringan berdasarkan prioritas mereka. Laporan dari SIEM memberikan daftar kerentanan jaringan baru atau yang sedang berlangsung, dan mencantumkannya pada skala prioritas dari tinggi ke rendah. Kerentanan prioritas tinggi memiliki tenggat waktu yang jauh lebih pendek untuk mitigasi.

### Pembaruan Patch dan Cadangan Server
Melakukan *patch updates* secara rutin untuk menambal kerentanan keamanan, serta melakukan pencadangan server (*server backups*) untuk memastikan data dapat dipulihkan jika terjadi insiden.

## Tugas Satu Kali (One-Time Tasks)
Tugas-tugas yang dilakukan sekali meliputi:

### Port Filtering pada Firewall
**Port filtering** adalah fungsi *firewall* yang memblokir atau mengizinkan nomor port tertentu untuk membatasi komunikasi yang tidak diinginkan. 

Prinsip dasarnya adalah: satu-satunya port yang dibutuhkan adalah yang diizinkan. Setiap port yang tidak digunakan oleh operasi jaringan normal harus tidak diizinkan. Hal ini melindungi jaringan dari kerentanan port (*port vulnerabilities*).

Selain itu, jaringan harus diatur dengan protokol nirkabel terbaru yang tersedia, dan protokol nirkabel lama harus dinonaktifkan.

### Hak Akses Jaringan
Mengatur siapa saja yang memiliki akses ke bagian-bagian tertentu dari jaringan, memastikan hanya pengguna yang berwenang yang dapat mengakses sumber daya yang mereka butuhkan.

### Enkripsi untuk Komunikasi
Semua komunikasi jaringan harus dienkripsi menggunakan standar enkripsi terbaru. **Standar enkripsi** adalah aturan atau metode yang digunakan untuk menyembunyikan data keluar dan mengungkap atau mendekripsi data yang masuk.

## Network Segmentation
Analis keamanan menggunakan **network segmentation** untuk membuat subnet yang terisolasi untuk departemen yang berbeda dalam suatu organisasi. Misalnya, satu subnet untuk departemen pemasaran dan satu subnet untuk departemen keuangan.

Tujuannya adalah:
* Agar masalah di setiap subnet tidak menyebar ke seluruh perusahaan.
* Hanya pengguna tertentu yang diberikan akses ke bagian jaringan yang mereka butuhkan untuk peran mereka.

Network segmentation juga dapat digunakan untuk memisahkan zona keamanan yang berbeda. Setiap zona terbatas (*restricted zone*) pada jaringan yang berisi data yang sangat rahasia atau sensitif harus terpisah dari jaringan lainnya.

Data di zona terbatas harus memiliki standar enkripsi yang jauh lebih tinggi, yang membuatnya lebih sulit untuk diakses oleh pihak yang tidak berwenang.

## Konsep Defense in Depth
Pendekatan menambahkan lapisan keamanan ke sebuah jaringan disebut sebagai **defense in depth** (pertahanan berlapis). Setiap perangkat, alat, atau strategi keamanan yang diterapkan oleh *security analyst* akan semakin melindungi atau mengerasakan (*harden*) jaringan hingga pemilik jaringan merasa puas dengan tingkat keamanannya. 

Profesional keamanan jaringan memiliki pilihan untuk menggunakan salah satu atau semua alat ini tergantung pada tingkat keamanan yang ingin mereka capai, mulai dari tingkat minimum (hanya menggunakan *firewall*) hingga tingkat tertinggi (menggabungkan *firewall*, *intrusion detection and prevention device*, serta *security event monitoring*).

## Peran Alat Keamanan dalam Arsitektur Jaringan
Setiap alat memiliki tempatnya sendiri dalam arsitektur jaringan (*network topology*). Memahami di mana alat-alat ini ditempatkan sangat penting bagi seorang analis keamanan.

### Firewall
*Firewall* mengizinkan atau memblokir lalu lintas (*traffic*) berdasarkan seperangkat aturan. Saat paket data masuk ke jaringan, *header* paket akan diperiksa dan diizinkan atau ditolak berdasarkan nomor portnya. *Next-Generation Firewalls* (NGFWs) juga mampu memeriksa *payload* paket. Terlepas dari *firewall* jaringan utama, setiap sistem individual juga harus memiliki *firewall*-nya sendiri.

### Intrusion Detection System (IDS)
**Intrusion Detection System (IDS)** adalah aplikasi yang memantau aktivitas sistem dan memberikan peringatan (*alert*) jika terjadi kemungkinan intrusi. IDS dikonfigurasi untuk mendeteksi serangan yang sudah diketahui (*known attacks*) dengan cara mengendus (*sniff*) paket data saat bergerak melintasi jaringan dan menganalisis karakteristiknya. Beberapa sistem IDS juga meninjau anomali yang bisa menjadi tanda aktivitas jahat. 

Ketika IDS menemukan anomali, ia akan mengirimkan peringatan kepada administrator jaringan untuk diselidiki lebih lanjut.

**Keterbatasan IDS:**
* Hanya dapat memindai serangan yang sudah diketahui atau anomali yang sangat jelas. Serangan baru dan canggih mungkin tidak terdeteksi.
* IDS tidak benar-benar menghentikan lalu lintas masuk yang mencurigakan. IDS hanya melapor, dan terserah pada administrator jaringan untuk menangkap aktivitas jahat tersebut sebelum merusak jaringan.

**Penempatan IDS:**
Ketika digabungkan dengan *firewall*, IDS menambahkan lapisan pertahanan lain. IDS ditempatkan di belakang *firewall* dan sebelum masuk ke LAN. Hal ini memungkinkan IDS untuk menganalisis aliran data setelah lalu lintas yang tidak diizinkan oleh *firewall* disaring keluar. Tujuannya adalah untuk mengurangi *noise* dalam peringatan IDS, yang juga dikenal sebagai **false positives** (positif palsu).

### Intrusion Prevention System (IPS)
**Intrusion Prevention System (IPS)** adalah aplikasi yang memantau aktivitas sistem dari aktivitas intrusif dan **mengambil tindakan untuk menghentikan** aktivitas tersebut. IPS menawarkan perlindungan lebih dari IDS karena secara aktif menghentikan anomali saat terdeteksi, mencari *signature* serangan yang diketahui serta anomali data, lalu memblokir pengirim tertentu atau menjatuhkan (*drop*) paket jaringan yang mencurigakan.

**Penempatan dan Keterbatasan IPS:**
Sama seperti IDS, IPS ditempatkan di belakang *firewall* dalam arsitektur jaringan. Ini menawarkan tingkat keamanan yang tinggi karena aliran data berisiko terputus sebelum mencapai bagian sensitif jaringan. 
* **Keterbatasan 1 (Inline):** Karena posisinya yang *inline* (berada langsung di jalur data), jika IPS rusak, koneksi antara jaringan privat dan internet akan ikut putus.
* **Keterbatasan 2 (False Positives):** Kemungkinan terjadinya *false positives* dapat mengakibatkan lalu lintas yang sah (*legitimate traffic*) ikut terblokir atau di-*drop*.

### Full Packet Capture Devices
**Full packet capture devices** (perangkat penangkap paket penuh) memungkinkan Anda untuk merekam dan menganalisis semua data yang ditransmisikan melalui jaringan Anda. Perangkat ini sangat berguna bagi administrator jaringan dan profesional keamanan, terutama untuk membantu menyelidiki peringatan (*alerts*) yang dibuat oleh IDS.

### Security Information and Event Management (SIEM)
**Security Information and Event Management (SIEM)** adalah aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas penting dalam sebuah organisasi secara *real-time*. Alat SIEM melaporkan aktivitas mencurigakan di sebuah dashboard terpusat.

SIEM mengagregasi data *log* jaringan yang bersumber dari IDS, IPS, *firewall*, VPN, *proxy*, dan log DNS. Pengumpulan data keamanan ini sehingga semuanya muncul di satu tempat untuk dianalisis oleh analis keamanan disebut sebagai **single pane of glass**.

Beberapa contoh alat SIEM:
* **Chronicle**: Alat *cloud-native* dari Google Cloud yang dirancang untuk menyimpan, menganalisis, dan mencari data.
* **Splunk**: Menawarkan opsi Splunk Enterprise dan Splunk Cloud, keduanya menyertakan dashboard terperinci.

Alat SIEM tidak menggantikan keahlian *security analyst* atau aktivitas *hardening* jaringan. Analis keamanan sering kali bekerja di **Security Operations Center (SOC)** di mana mereka dapat memantau aktivitas di seluruh jaringan. Mereka menggunakan keahlian dan pengalamannya untuk menentukan bagaimana merespons informasi di dashboard dan memutuskan kapan suatu peristiwa memenuhi kriteria untuk dieskalasi ke tingkat pengawasan yang lebih tinggi (*oversight*).

# Pengerasan Jaringan Cloud (Cloud Network Hardening)

## Mengapa Jaringan Cloud Perlu Diamankan?
Belakangan ini, banyak organisasi yang memindahkan dan menggunakan layanan jaringan mereka ke *cloud*. Oleh karena itu, sebagai seorang *security analyst*, Anda tidak hanya bertugas mengamankan jaringan lokal (*local network*), tetapi juga wajib mengamankan jaringan *cloud*.

**Jaringan cloud** adalah kumpulan server atau komputer yang menyimpan sumber daya dan data di pusat data jarak jauh (*remote data centers*) yang dapat diakses melalui internet. Jaringan ini digunakan untuk meng-*hosting* data dan aplikasi perusahaan menggunakan *cloud computing*, yang menyediakan penyimpanan sesuai permintaan (*on-demand storage*), daya pemrosesan, dan analisis data. 

Sama halnya seperti server web biasa, server *cloud* juga membutuhkan perawatan yang tepat melalui berbagai prosedur *security hardening* (pengerasan keamanan). Perlu diingat bahwa meskipun server *cloud* di-*hosting* oleh penyedia layanan (*cloud service provider*), penyedia tersebut **tidak dapat sepenuhnya mencegah intrusi** di dalam *cloud* terutama intrusi yang dilakukan oleh *malicious actors* (aktor jahat), baik dari internal maupun eksternal organisasi.

## Perbedaan Utama dengan Pengerasan Jaringan Tradisional
Salah satu perbedaan utama antara *cloud network hardening* dan pengerasan jaringan tradisional adalah penggunaan **server baseline image** (citra dasar server) untuk semua *instance* server yang disimpan di *cloud*. 

Dengan memiliki *baseline image*, Anda dapat membandingkan data di server *cloud* saat ini dengan gambar dasar tersebut untuk memastikan tidak ada perubahan yang tidak terverifikasi (*unverified changes*). Jika ditemukan perbedaan, perubahan yang tidak terverifikasi tersebut bisa menjadi indikator kuat bahwa telah terjadi intrusi di jaringan *cloud* Anda.

## Pemisahan Data dan Aplikasi
Mirip dengan praktik *OS hardening*, data dan aplikasi pada jaringan *cloud* harus disimpan secara terpisah tergantung pada kategori layanannya. Beberapa contoh pemisahan yang harus dilakukan meliputi:
* Aplikasi lawas (*legacy apps*) harus dipisahkan dari aplikasi yang lebih baru.
* Perangkat lunak yang berhubungan dengan fungsi internal organisasi harus dipisahkan dari aplikasi *front-end* yang diakses langsung oleh pengguna.

## Konsep Shared Responsibility (Tanggung Jawab Bersama)
Meskipun penyedia layanan *cloud* memiliki tanggung jawab atas keamanan infrastruktur dasar mereka, organisasi yang menggunakan layanan tersebut tetap harus mengambil langkah-langkah keamanan proaktif. Keamanan di *cloud* menganut prinsip **shared responsibility** (tanggung jawab bersama). Organisasi tetap bertanggung jawab penuh untuk memastikan bahwa operasi, data, dan aplikasi mereka di dalam *cloud* telah dikonfigurasi dan diamankan dengan benar.

## Pertimbangan Keamanan Cloud (Cloud Security Considerations)
*Cloud computing* adalah model yang memungkinkan akses jaringan yang nyaman dan *on-demand* ke kumpulan sumber daya komputasi yang dapat dikonfigurasi. Meskipun menawarkan kemudahan *deployment*, kecepatan, penghematan biaya, dan skalabilitas, cloud menghadirkan tantangan keamanan unik yang harus disadari oleh seorang *cybersecurity analyst*.

* **Identity Access Management (IAM)**: Kumpulan proses dan teknologi untuk mengelola identitas digital dan mengotorisasi bagaimana pengguna menggunakan sumber daya cloud. Masalah umum adalah konfigurasi *user roles* yang terlalu longgar, yang meningkatkan risiko dengan memberikan akses ke operasi cloud kritis kepada pengguna yang tidak berwenang.
* **Configuration**: Ekosistem cloud yang meluas menambah kompleksitas manajemen jaringan. Setiap layanan cloud membutuhkan konfigurasi yang presisi untuk menjaga standar keamanan dan kepatuhan. Kelalaian, terutama selama migrasi cloud, dapat mengekspos jaringan ke kerentanan. *Misconfigured cloud services* adalah sumber umum dari kebocoran keamanan.
* **Attack Surface**: Setiap layanan atau aplikasi membawa risikonya sendiri dan memperluas *attack surface* organisasi secara keseluruhan. Banyak layanan berarti banyak *entry points* yang bisa digunakan untuk menyuntikkan *malware*. Namun, perlu dicatat bahwa *Cloud Service Providers* (CSP) sering kali memiliki opsi keamanan yang lebih baik dan telah melalui pengawasan (*scrutiny*) yang lebih ketat dibandingkan jaringan *on-premise* tradisional.
* **Zero-day Attacks**: Eksploitasi yang sebelumnya tidak diketahui. CSP biasanya lebih cepat mengetahui dan menambal (*patching*) *hypervisor* atau memigrasikan *workload* ke *virtual machines* lain dibandingkan tim IT tradisional, sehingga pelanggan tidak terdampak serangan.
* **Visibility and Tracking**: Di jaringan *on-premise*, administrator bisa mengendus (*sniff*) setiap paket data. Di cloud, visibilitas ini ditawarkan melalui *flow logs* dan alat seperti *packet mirroring*. CSP tidak mengizinkan organisasi untuk memantau lalu lintas secara langsung di server CSP, tetapi mereka membayar audit pihak ketiga (*third-party audits*) untuk memverifikasi keamanan dan mengidentifikasi potensi kerentanan atau kepatuhan.
* **Things Change Fast**: CSP terus memperbarui teknologi mereka dengan cepat. Organisasi harus memperbarui proses IT dan konfigurasi koneksi mereka agar selaras dengan perubahan dari CSP. Setiap layanan tambahan menambah kompleksitas pada profil keamanan dan membutuhkan personel keamanan untuk memantaunya.

## Shared Responsibility Model (Model Tanggung Jawab Bersama)
Prinsip keamanan cloud yang umum diterima adalah **shared responsibility model**. Model ini memastikan bahwa CSP dan pengguna sepakat di mana tanggung jawab keamanan mereka dimulai dan berakhir.

* **Tanggung Jawab CSP**: Keamanan *dari* cloud (*security of the cloud*), termasuk infrastruktur fisik *data center*, *hypervisor*, dan sistem operasi *host*.
* **Tanggung Jawab Pelanggan**: Keamanan *di dalam* cloud (*security in the cloud*), termasuk aset, proses, data yang disimpan, dan konfigurasi aplikasi.

Masalah sering terjadi ketika organisasi berasumsi bahwa CSP menangani semua keamanan, padahal konfigurasi aplikasi dan layanan adalah tanggung jawab organisasi itu sendiri.

## Cloud Security Hardening (Pengerasan Keamanan Cloud)
Ada berbagai teknik dan alat yang dapat digunakan untuk mengamankan infrastruktur dan sumber daya jaringan cloud:

* **Identity Access Management (IAM)**: Mengelola identitas digital dan mengotorisasi penggunaan sumber daya cloud oleh pengguna.
* **Hypervisors**: Mengabstraksi perangkat keras *host* dari lingkungan perangkat lunak. 
  * **Type 1**: Berjalan langsung di atas perangkat keras (contoh: VMware ESXi). Ini yang umum digunakan oleh CSP.
  * **Type 2**: Berjalan di atas perangkat lunak *host* (contoh: VirtualBox).
  * CSP bertanggung jawab mengelola *hypervisor*. Kerentanan atau salah konfigurasi dapat menyebabkan **VM escape**, yaitu eksploitasi di mana aktor jahat mendapatkan akses ke *hypervisor* utama, komputer *host*, dan VM lainnya. Sebagai pelanggan, Anda jarang berurusan dengan *hypervisor* secara langsung.
* **Baselining**: Menetapkan titik referensi tetap (*fixed reference point*) untuk konfigurasi lingkungan cloud. *Baseline* digunakan untuk membandingkan perubahan yang dilakukan. Contohnya: membatasi akses ke portal admin, mengaktifkan manajemen *password*, enkripsi file, dan layanan deteksi ancaman untuk *database* SQL.
* **Cryptography**: Mengamankan data yang diproses dan disimpan di cloud menggunakan enkripsi dan manajemen kunci. Enkripsi mengacak informasi menjadi *ciphertext* yang tidak dapat dibaca tanpa kunci enkripsi. Keamanan enkripsi modern bergantung pada kerahasiaan kunci, bukan kerahasiaan algoritma.
* **Cryptographic Erasure (Crypto-shredding)**: Metode menghapus data di cloud dengan cara menghancurkan kunci enkripsi yang digunakan untuk mendekripsi data tersebut. Karena metode penghancuran data tradisional kurang efektif di cloud, menghancurkan semua salinan kunci membuat data tidak dapat dipecahkan (*undecipherable*) selamanya.
* **Key Management**: Enkripsi modern sangat bergantung pada menjaga keamanan kunci enkripsi. Beberapa langkah dan alat yang bisa digunakan meliputi:
  * **Trusted Platform Module (TPM)**: Chip komputer yang dapat menyimpan *password*, sertifikat, dan kunci enkripsi dengan aman.
  * **Cloud Hardware Security Module (CloudHSM)**: Perangkat komputasi yang menyediakan penyimpanan aman untuk kunci kriptografi dan memproses operasi kriptografi.
  * Hampir semua CSP mengizinkan pelanggan untuk menyediakan kunci enkripsi mereka sendiri. Jika pelanggan menggunakan kunci mereka sendiri, mereka bertanggung jawab penuh atas kerahasiaannya. CSP sangat terbatas dalam membantu jika kunci pelanggan hilang atau dikompromikan.
  * Organisasi dapat menilai risiko dengan meninjau audit dan kontrol keamanan CSP (misalnya, FEDRAMP untuk kontraktor federal).

# Glosarium Modul 4

* **Baseline configuration (baseline image)**: Kumpulan spesifikasi yang terdokumentasi di dalam sebuah sistem yang digunakan sebagai dasar (*basis*) untuk *build*, rilis, dan pembaruan (*updates*) di masa mendatang.
* **Hardware**: Komponen fisik dari sebuah komputer.
* **Multi-factor authentication (MFA)**: Tindakan keamanan yang mengharuskan pengguna untuk memverifikasi identitas mereka dalam dua cara atau lebih untuk mengakses sistem atau jaringan.
* **Network log analysis**: Proses memeriksa log jaringan untuk mengidentifikasi peristiwa yang menarik (*events of interest*).
* **Operating system (OS)**: Antarmuka antara perangkat keras (*hardware*) komputer dan pengguna.
* **Patch update**: Pembaruan perangkat lunak (*software*) dan sistem operasi yang dirilis untuk mengatasi *security vulnerabilities* (kerentanan keamanan) di dalam sebuah program atau produk.
* **Penetration testing (pen test)**: Serangan simulasi yang membantu mengidentifikasi *vulnerabilities* (kerentanan) dalam sistem, jaringan, situs web, aplikasi, dan proses.
* **Security hardening**: Proses memperkuat sistem untuk mengurangi *vulnerabilities* (kerentanan) dan *attack surface* (permukaan serangan) miliknya.
* **Security information and event management (SIEM)**: Aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas-aktivitas penting (*critical activities*) dalam sebuah organisasi.
* **World-writable file**: Sebuah file yang dapat diubah (*altered*) oleh siapa saja di seluruh dunia.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Secure%20against%20network%20intrusions/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 4 - Module 1 ➡️](../../4.%20Tools%20of%20the%20Trade%20Linux%20and%20SQL/Module%201%20-%20Introduction%20to%20operating%20systems/README.md)

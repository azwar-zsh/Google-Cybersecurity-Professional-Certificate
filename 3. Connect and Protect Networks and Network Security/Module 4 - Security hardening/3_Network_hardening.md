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
Pendekatan menambahkan lapisan keamanan ke sebuah jaringan disebut sebagai **defense in depth** (pertahanan berlapis). Setiap perangkat, alat, atau strategi keamanan yang diterapkan oleh *security analyst* akan semakin melindungi—atau mengerasakan (*harden*)—jaringan hingga pemilik jaringan merasa puas dengan tingkat keamanannya. 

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


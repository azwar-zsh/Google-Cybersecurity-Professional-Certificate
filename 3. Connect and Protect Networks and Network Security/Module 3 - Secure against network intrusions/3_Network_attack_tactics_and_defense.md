# Network attack tactics and defense

## Memahami Packet Sniffing
**Packet sniffing** adalah praktik menggunakan alat perangkat lunak (*software tools*) untuk mengamati data saat data tersebut bergerak melintasi jaringan. 

Sebagai seorang analis keamanan, Anda bisa menggunakan *packet sniffing* untuk menganalisis dan menangkap paket saat menyelidiki insiden yang sedang berlangsung atau saat melakukan *debugging* masalah jaringan. Namun, *malicious actors* (aktor jahat) juga dapat menggunakan teknik ini untuk melihat data yang sebenarnya tidak ditujukan kepada mereka—ibaratnya seperti membuka dan membaca surat orang lain.

Aktor jahat dapat menyisipkan diri mereka di tengah-tengah koneksi resmi antara dua perangkat. Dari sana, mereka menggunakan *packet sniffer* untuk memata-matai setiap paket data yang muncul, dengan tujuan menemukan informasi berharga yang bisa mereka manfaatkan. Mereka bisa menggunakan aplikasi perangkat lunak maupun perangkat keras (*hardware*) untuk melihat ke dalam paket data, bahkan membuat perubahan pada data tersebut, seperti mengubah nomor rekening bank penerima.

### Jenis-Jenis Packet Sniffing
* **Passive packet sniffing**: Jenis serangan di mana paket data hanya dibaca saat sedang dalam perjalanan (*in transit*). Karena semua lalu lintas di jaringan (terutama yang menggunakan *hub*) terlihat oleh host mana pun, aktor jahat dapat melihat semua informasi yang masuk dan keluar dari perangkat target. Ini bisa diibaratkan seperti petugas pos yang secara diam-diam membaca surat seseorang. Petugas pos berhak mengirimkan surat, tetapi tidak berhak membaca isinya.
* **Active packet sniffing**: Jenis serangan di mana paket data dimanipulasi saat dalam perjalanan. Ini bisa mencakup menyuntikkan protokol internet untuk mengarahkan paket ke port yang tidak diinginkan, atau mengubah informasi yang terkandung di dalam paket. Ini ibarat tetangga yang menawarkan diri untuk mengirimkan surat Anda, tetapi kemudian membacanya atau mengubah isinya sebelum memasukkannya ke kotak surat Anda.

### Cara Mencegah Packet Sniffing Berbahaya
* **Gunakan VPN**: VPN akan mengenkripsi dan melindungi data saat bergerak melintasi jaringan. Peretas mungkin bisa mencegat lalu lintas Anda, tetapi mereka tidak akan bisa memecahkan kode enkripsinya untuk membaca informasi pribadi Anda.
* **Pastikan menggunakan HTTPS**: Pastikan situs web yang Anda kunjungi menggunakan **HTTPS** di awal alamat domainnya. HTTPS menggunakan **SSL/TLS** untuk mengenkripsi data dan mencegah penyadapan saat aktor jahat memata-matai transmisi jaringan.
* **Hindari WiFi publik yang tidak terlindungi**: Jaringan WiFi di tempat umum seperti kedai kopi, restoran, atau bandara biasanya tidak menggunakan enkripsi. Siapa pun di jaringan tersebut dapat mengakses semua data yang bepergian ke dan dari perangkat Anda. Hindari WiFi publik gratis kecuali Anda sudah menginstal dan menggunakan layanan VPN di perangkat Anda.


## Memahami IP Spoofing
**IP spoofing** adalah serangan jaringan yang dilakukan ketika penyerang mengubah IP sumber (*source IP*) dari paket data untuk menyamar sebagai sistem resmi dan mendapatkan akses ke jaringan. Dalam serangan ini, peretas berpura-pura menjadi entitas lain sehingga mereka dapat berkomunikasi melalui jaringan dengan komputer target dan melewati aturan *firewall* yang seharusnya memblokir lalu lintas luar.

### Jenis-Jenis Serangan IP Spoofing
* **On-path attack**: Aktor jahat menempatkan diri mereka di tengah-tengah koneksi resmi dan mencegat atau mengubah data yang sedang transit. Penyerang mendapatkan akses ke jaringan, menempatkan diri di antara dua perangkat (seperti *browser* web dan *server* web), lalu mengendus (*sniff*) informasi paket untuk mempelajari alamat IP dan MAC dari perangkat yang sedang berkomunikasi. Setelah mendapatkan informasi ini, mereka dapat berpura-pura menjadi salah satu dari perangkat tersebut.
* **Replay attack**: Aktor jahat mencegat paket data dalam transit, lalu menunda atau mengulanginya di lain waktu. Paket yang tertunda dapat menyebabkan masalah koneksi pada komputer target. Selain itu, aktor jahat dapat mengambil transmisi jaringan yang dikirim oleh pengguna yang sah, lalu mengulanginya di waktu lain untuk menyamar sebagai pengguna yang sah tersebut.
* **Smurf attack**: Kombinasi dari serangan **DDoS** dan **IP spoofing**. Penyerang mengendus alamat IP pengguna yang sah, lalu membanjirinya dengan paket. Hal ini akan membebani komputer target secara masif dan dapat menjatuhkan (*crash*) server atau bahkan melumpuhkan seluruh jaringan.

### Cara Melindungi Jaringan dari IP Spoofing
* **Terapkan Enkripsi**: Enkripsi harus selalu diterapkan agar data dalam transfer jaringan Anda tidak dapat dibaca oleh aktor jahat.
* **Konfigurasi Firewall dengan Benar**: *Firewall* dapat dikonfigurasi untuk melindungi terhadap *IP spoofing*. Karena *IP spoofing* membuat seolah-olah aktor jahat adalah pengguna resmi dengan mengubah alamat pengirim paket data agar cocok dengan alamat jaringan target, *firewall* harus bisa mendeteksi anomali ini. Jika *firewall* menerima paket data dari internet di mana alamat IP pengirimnya sama dengan jaringan privat lokal, *firewall* harus menolak transmisi tersebut. Alasannya, semua perangkat dengan alamat IP tersebut seharusnya sudah berada di dalam jaringan lokal, bukan berasal dari internet.
* **Buat Aturan Penolakan (Deny Rules)**: Anda dapat memastikan *firewall* Anda dikonfigurasi dengan benar dengan membuat aturan khusus untuk menolak (*deny*) semua lalu lintas masuk (*incoming traffic*) yang memiliki alamat IP sumber yang sama dengan rentang IP jaringan lokal Anda.


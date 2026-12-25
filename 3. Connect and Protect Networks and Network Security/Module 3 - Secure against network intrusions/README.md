# Module 3 - Secure against network intrusions

Jaringan komputer terus-menerus berada dalam risiko serangan dari *malicious hackers* (peretas jahat). Penyerang dapat menyusup ke dalam jaringan menggunakan berbagai metode seperti *malware*, *spoofing*, atau *packet sniffing* (penyadapan paket). Selain pencurian data, operasional jaringan juga bisa dilumpuhkan melalui serangan seperti *packet flooding* (pembanjiran paket). 

## Dampak Fatal Serangan Siber
Melindungi jaringan dari berbagai jenis intrusi ini sangatlah krusial. Jika sebuah serangan berhasil menembus pertahanan, dampaknya bisa sangat bencana (*disastrous*) bagi sebuah organisasi:
* **Kebocoran Data:** Membocorkan informasi berharga atau rahasia perusahaan.
* **Kerusakan Reputasi:** Menurunkan kepercayaan publik dan merusak citra organisasi.
* **Retensi Pelanggan (*Customer Retention*):** Berdampak langsung pada hilangnya pelanggan.
* **Kerugian Finansial dan Waktu:** Proses mitigasi serangan (*attack mitigation*) akan menguras banyak uang dan waktu operasional organisasi.

## Studi Kasus: Serangan Home Depot (2014)
Sebagai contoh nyata dari kerusakan yang bisa ditimbulkan oleh serangan siber, kita bisa melihat insiden yang menimpa jaringan ritel perbaikan rumah asal Amerika Serikat, **Home Depot**, pada tahun 2014. 

Sekelompok peretas berhasil membobol dan menginfeksi server Home Depot dengan *malware*. Sebelum administrator jaringan berhasil menutup dan menghentikan serangan tersebut, para peretas telah berhasil mencuri informasi kartu kredit dan debit milik lebih dari **56 juta pelanggan**. 

## Network Interception Attacks
**Network interception attacks** (serangan intersepsi jaringan) bekerja dengan cara mencegat lalu lintas jaringan (*network traffic*) untuk mencuri informasi berharga atau mengganggu proses transmisi data.

*Malicious actors* (aktor jahat) dapat menggunakan alat berbasis *hardware* maupun *software* untuk menangkap dan memeriksa data yang sedang berpindah (*data in transit*). Proses penyadapan ini disebut sebagai **packet sniffing**. 

Selain melihat informasi yang bukan hak mereka, penyerang juga bisa memodifikasi lalu lintas jaringan yang mereka cegat. Mereka dapat menyisipkan kode berbahaya (*malicious code*), mengubah isi pesan, hingga melumpuhkan operasi jaringan. Sebagai contoh, seorang penyerang bisa mencegat transaksi transfer bank dan mengubah nomor rekening penerima dana ke rekening yang mereka kendalikan.

*(Catatan: Di modul selanjutnya, Anda akan mempelajari lebih dalam tentang malicious packet sniffing serta jenis network interception attacks lainnya seperti **on-path attacks** dan **replay attacks**).*

## Backdoor Attacks
Bayangkan sebuah gedung dengan keamanan fisik yang sangat ketat, lengkap dengan kamera, pemindaian biometrik, dan kode akses untuk memastikan tidak ada karyawan yang masuk atau keluar tanpa ketahuan. Namun, seorang karyawan bisa saja memintas (*bypass*) semua keamanan itu dengan menemukan pintu belakang (*backdoor*) yang tidak diawasi, memungkinkannya menyelinap keluar tanpa terlihat.

Dalam *cybersecurity*, **backdoor** adalah celah kelemahan yang sengaja ditinggalkan oleh *programmer* atau administrator sistem dan jaringan untuk memintas mekanisme kontrol akses normal. Tujuan awalnya adalah untuk memudahkan *programmer* melakukan *troubleshooting* atau tugas-tugas administrasi. 

Namun, *backdoor* juga bisa dipasang oleh penyerang setelah mereka berhasil membobol sebuah organisasi. Tujuannya adalah untuk memastikan mereka memiliki akses persisten (*persistent access*) ke dalam sistem kapan pun mereka mau.

Begitu *hacker* masuk ke jaringan yang tidak aman melalui *backdoor*, mereka dapat menyebabkan kerusakan yang sangat masif, seperti:
* Menginstal *malware*.
* Melakukan **Denial of Service (DoS) attack** (serangan yang menargetkan jaringan atau server dengan membanjirinya menggunakan lalu lintas jaringan hingga lumpuh).
* Mencuri informasi privat.
* Mengubah pengaturan keamanan lain yang membuat sistem semakin rentan terhadap serangan lanjutan.

## Dampak Serangan terhadap Organisasi (Possible Impacts)
Serangan jaringan dapat memberikan dampak negatif yang sangat signifikan bagi sebuah organisasi. Berikut adalah beberapa konsekuensi utama yang mungkin terjadi:

### 1. Finansial (Financial)
Ketika sistem dilumpuhkan (misalnya oleh serangan DoS atau taktik lainnya), perusahaan akan terhambat dalam melakukan tugas-tugas yang menghasilkan pendapatan. Tergantung pada ukuran organisasi, gangguan operasi ini bisa merugikan hingga jutaan dolar. 

Selain itu, biaya perbaikan (*reparation costs*) untuk membangun ulang infrastruktur *software* dan pembayaran tebusan dalam jumlah besar akibat *ransomware* akan sangat membebani finansial perusahaan. Jika aktor jahat berhasil mengakses informasi pribadi klien atau pelanggan, perusahaan juga bisa menghadapi tuntutan hukum (*litigation*) dan biaya penyelesaian (*settlement costs*) yang besar jika pelanggan menempuh jalur hukum.

### 2. Reputasi (Reputation)
Serangan siber juga dapat merusak reputasi organisasi. Jika publik mengetahui bahwa sebuah perusahaan telah mengalami serangan siber, masyarakat akan mulai meragukan dan mengkhawatirkan praktik keamanan dari organisasi tersebut. Hilangnya kepercayaan ini bisa membuat pelanggan berhenti memberikan data pribadi mereka dan memilih untuk beralih ke kompetitor.

# Secure networks against Denial of Service (DoS) attacks

## Apa itu Denial of Service (DoS) Attack?
**Denial of Service (DoS)** attack adalah serangan yang menargetkan jaringan atau server dengan cara membanjirinya menggunakan lalu lintas jaringan (*network traffic*). 

Tujuan utama dari serangan ini adalah mengganggu operasional bisnis normal dengan membebani (*overload*) jaringan organisasi. Perangkat jaringan akan dibanjiri dengan begitu banyak informasi hingga akhirnya macet (*crash*) atau tidak mampu lagi merespons permintaan dari pengguna yang sah (*legitimate users*). 

Dampak dari serangan ini sangat merugikan karena dapat menguras uang dan waktu organisasi untuk proses mitigasi. Selain itu, kondisi jaringan yang *down* atau tidak stabil juga bisa membuka celah yang membuat organisasi rentan terhadap ancaman dan serangan keamanan lainnya.

Prinsip dasar dari DoS sangat sederhana: selama penyerang berhasil membebani salah satu bagian dari jaringan, mereka menang. Terkadang, penyerang bahkan tidak membutuhkan volume trafik yang masif. Mereka bisa saja membuat paket data khusus (*carefully crafted packets*) yang dirancang sedemikian rupa sehingga memaksa *router* menghabiskan waktu ekstra hanya untuk memproses permintaan tersebut.

## Distributed Denial of Service (DDoS)
**DDoS** adalah varian dari serangan DoS yang menggunakan banyak perangkat atau server dari berbagai lokasi berbeda untuk membanjiri jaringan target secara bersamaan. Penggunaan banyak perangkat ini membuat volume total lalu lintas yang dikirim jauh lebih besar dan hampir pasti berhasil membanjiri server target.

## Tiga Jenis Serangan DoS Tingkat Jaringan (Network-Level)
Serangan DoS tingkat jaringan berfokus pada pemborosan *bandwidth* untuk memperlambat atau melumpuhkan lalu lintas data. Berikut adalah tiga jenis serangan yang umum terjadi:

### 1. SYN Flood Attack
Serangan ini memanfaatkan celah pada proses **TCP handshake** (jabat tangan TCP) yang digunakan untuk membangun koneksi antara perangkat dan server.
* **Proses Normal:** Perangkat mengirim permintaan **SYN** -> Server membalas dengan **SYN/ACK** (dan membiarkan *port* tetap terbuka sambil menunggu langkah terakhir) -> Perangkat membalas dengan **ACK** (koneksi resmi terbentuk).
* **Cara Serangan:** Aktor jahat membanjiri server dengan permintaan **SYN** secara terus-menerus, tetapi tidak pernah mengirim paket **ACK** terakhir. Server akan terus membuka *port* dan menunggu. Jika jumlah permintaan SYN melebihi jumlah *port* yang tersedia di server, server akan kewalahan dan berhenti berfungsi.

### 2. ICMP Flood Attack
**ICMP** (*Internet Control Message Protocol*) adalah protokol yang digunakan oleh perangkat jaringan untuk saling memberi tahu tentang status atau kesalahan transmisi data (bisa diibaratkan seperti *ping* untuk memastikan perangkat baik-baik saja).
* **Cara Serangan:** Penyerang secara berulang-ulang mengirim paket ICMP ke server jaringan. Hal ini memaksa server untuk terus-menerus membalas paket ICMP tersebut. Akibatnya, seluruh *bandwidth* habis terpakai hanya untuk menangani lalu lintas masuk dan keluar dari permintaan ICMP palsu ini, hingga akhirnya server macet.

### 3. Ping of Death
Berbeda dengan SYN Flood dan ICMP Flood yang membanjiri server dengan ribuan permintaan kecil, **Ping of Death** membanjiri server dengan **satu permintaan berukuran raksasa**.
* **Cara Serangan:** *Hacker* melakukan *ping* ke sistem target dengan mengirimkan paket ICMP yang ukurannya lebih besar dari **64 kilobyte** (batas ukuran maksimum untuk paket ICMP yang dibentuk dengan benar). 
* Sistem yang rentan tidak akan kuat memproses paket sebesar itu dan akhirnya *crash*. Analoginya seperti menjatuhkan batu besar ke sarang semut; semut-semut individual mungkin kuat membawa beban kecil, tetapi batu besar akan menghancurkan koloni dan membuat mereka tidak bisa berfungsi sampai mereka membangun ulang operasinya di tempat lain.

## Apa itu tcpdump?
**tcpdump** adalah *command-line network protocol analyzer* yang populer dan ringan (*lightweight*), artinya menggunakan sedikit memori dan memiliki penggunaan CPU yang rendah. tcpdump menggunakan library open-source bernama **libpcap**.

tcpdump berbasis teks (*text based*), yang berarti semua perintah di tcpdump dieksekusi di dalam terminal. tcpdump juga dapat diinstal pada sistem operasi berbasis Unix lainnya, seperti macOS, dan sudah terinstal secara default di banyak distribusi Linux.

## Fungsi dan Kemampuan tcpdump
tcpdump menyediakan analisis paket singkat dan mengonversi informasi kunci tentang lalu lintas jaringan menjadi format yang mudah dibaca oleh manusia. tcpdump mencetak informasi tentang setiap paket langsung ke terminal Anda.

tcpdump juga menampilkan alamat IP sumber (*source IP address*), alamat IP tujuan (*destination IP addresses*), dan nomor port yang digunakan dalam komunikasi.

## Menginterpretasikan Output tcpdump
tcpdump mencetak output dari perintah sebagai paket yang di-*sniff* di command line, dan secara opsional ke log file, setelah perintah dieksekusi. Output dari penangkapan paket (*packet capture*) mengandung banyak informasi penting tentang lalu lintas jaringan.

Beberapa informasi yang Anda dapatkan dari packet capture meliputi:

* **Timestamp**: Output dimulai dengan timestamp, yang diformat sebagai jam, menit, detik, dan pecahan detik.
* **Source IP**: Asal paket diberikan oleh alamat IP sumbernya.
* **Source port**: Nomor port ini adalah tempat asal paket.
* **Destination IP**: Alamat IP tujuan adalah tempat paket dikirimkan.
* **Destination port**: Nomor port ini adalah tempat tujuan pengiriman paket.

Secara default, tcpdump akan mencoba untuk menyelesaikan alamat host menjadi nama host (*hostnames*). tcpdump juga akan mengganti nomor port dengan layanan yang umum terkait yang menggunakan port tersebut.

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

# Glosarium Modul 3

* **Active packet sniffing**: Jenis serangan di mana paket data dimanipulasi saat sedang dalam perjalanan (*in transit*).
* **Botnet**: Kumpulan komputer yang terinfeksi *malware* dan berada di bawah kendali satu aktor ancaman (*threat actor*) tunggal, yang dikenal sebagai "bot-herder".
* **Denial of service (DoS) attack**: Serangan yang menargetkan jaringan atau server dan membanjirinya dengan lalu lintas jaringan (*network traffic*).
* **Distributed denial of service (DDoS) attack**: Jenis serangan DoS yang menggunakan beberapa perangkat atau server yang berlokasi di berbagai tempat berbeda untuk membanjiri jaringan target dengan lalu lintas yang tidak diinginkan.
* **Internet Control Message Protocol (ICMP)**: Protokol internet yang digunakan oleh perangkat jaringan untuk saling memberi tahu tentang kesalahan transmisi data di seluruh jaringan.
* **Internet Control Message Protocol (ICMP) flood**: Jenis serangan DoS yang dilakukan oleh penyerang dengan cara berulang kali mengirim paket permintaan ICMP ke server jaringan.
* **IP spoofing**: Serangan jaringan yang dilakukan ketika penyerang mengubah IP sumber (*source IP*) dari sebuah paket data untuk menyamar sebagai sistem resmi (*authorized system*) dan mendapatkan akses ke jaringan.
* **On-path attack**: Serangan di mana aktor jahat (*malicious actor*) menempatkan diri mereka di tengah-tengah koneksi resmi, lalu mencegat atau mengubah data yang sedang dalam perjalanan (*in transit*).
* **Packet sniffing**: Praktik menangkap dan memeriksa paket data yang melintasi sebuah jaringan.
* **Passive packet sniffing**: Jenis serangan di mana aktor jahat terhubung ke *network hub* dan mengamati semua lalu lintas (*traffic*) yang ada di jaringan tersebut.
* **Ping of death**: Jenis serangan DoS yang terjadi ketika seorang *hacker* melakukan *ping* ke sebuah sistem dengan mengirimkan paket ICMP berukuran raksasa yang lebih besar dari 64KB.
* **Replay attack**: Serangan jaringan yang dilakukan ketika aktor jahat mencegat paket data yang sedang dalam perjalanan (*in transit*), lalu menunda atau mengulang pengiriman paket tersebut di waktu lain.
* **Smurf attack**: Serangan jaringan yang dilakukan ketika penyerang mengendus (*sniff*) alamat IP pengguna resmi, lalu membanjirinya dengan paket ICMP.
* **Synchronize (SYN) flood attack**: Jenis serangan DoS yang mensimulasikan koneksi TCP/IP dan membanjiri server dengan paket SYN.

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20Network%20operations/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Security%20hardening/README.md)

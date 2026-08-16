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


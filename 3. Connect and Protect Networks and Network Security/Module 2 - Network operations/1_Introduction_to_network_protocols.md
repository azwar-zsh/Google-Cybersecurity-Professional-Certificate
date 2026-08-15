# Protokol Jaringan (Network Protocols, Kategori, dan Port)

Protokol jaringan adalah seperangkat aturan yang digunakan oleh dua atau lebih perangkat pada jaringan untuk menentukan urutan pengiriman dan struktur data. Protokol bertindak sebagai bahasa bersama yang memungkinkan perangkat di seluruh dunia saling berkomunikasi dan memahami data yang ditransmisikan. Bagi seorang analis keamanan, memahami cara kerja dan implikasi keamanan protokol sangat penting karena beberapa protokol memiliki kerentanan yang dapat dieksploitasi oleh penyerang, misalnya manipulasi DNS untuk mengalihkan lalu lintas ke situs web berbahaya

## Tiga Kategori Utama Protokol Jaringan

### Protokol Komunikasi (Communication Protocols)
Protokol komunikasi mengatur pertukaran informasi, waktu transmisi antarperangkat, serta metode pemulihan data yang hilang selama transit:
*   **Transmission Control Protocol (TCP):** Protokol transport layer yang membentuk koneksi dan mengalirkan data melalui proses *three-way handshake* (SYN -> SYN/ACK -> ACK).
*   **User Datagram Protocol (UDP):** Protokol transport layer tanpa koneksi (*connectionless*) yang cepat namun kurang andal dibanding TCP, sering digunakan untuk transmisi yang memerlukan kecepatan seperti permintaan DNS atau streaming.
*   **Hypertext Transfer Protocol (HTTP):** Protokol application layer yang mengatur komunikasi klien dan peladen web melalui port 80. Protokol ini tidak terenkripsi (tidak aman).
*   **Domain Name System (DNS):** Protokol application layer pada port 53 (umumnya UDP, beralih ke TCP jika respons data besar) yang menerjemahkan nama domain situs web menjadi alamat IP.

### Protokol Manajemen (Management Protocols)
Protokol manajemen digunakan untuk memantau, mengelola perangkat, melaporkan galat, dan mengoptimalkan performa jaringan:
*   **Simple Network Management Protocol (SNMP):** Protokol application layer untuk memantau, mengubah konfigurasi dasar perangkat, mereset kata sandi, dan melaporkan penggunaan bandwidth jaringan.
*   **Internet Control Message Protocol (ICMP):** Protokol internet layer untuk melaporkan kesalahan transmisi dan memeriksa konektivitas serta latensi jaringan (misalnya lewat perintah `ping`).
*   **Dynamic Host Configuration Protocol (DHCP):** Protokol application layer (server pada UDP port 67, klien pada UDP port 68) yang mengonfigurasi perangkat secara otomatis dengan memberikan alamat IP unik, alamat server DNS, dan gateway default.

### Protokol Keamanan (Security Protocols)
Protokol keamanan memanfaatkan algoritma enkripsi untuk melindungi kerahasiaan dan integritas data yang sedang transit:
*   **Hypertext Transfer Protocol Secure (HTTPS):** Protokol web aman pada application layer (port 443) yang mengenkripsi komunikasi menggunakan SSL/TLS.
*   **Secure File Transfer Protocol (SFTP):** Protokol transfer file aman pada application layer yang berjalan di atas Secure Shell (SSH) menggunakan TCP port 22 dan enkripsi seperti AES. Enkripsi ini mengamankan isi data tetapi tidak menyembunyikan alamat IP sumber maupun tujuan.

## Pengalamatan dan Protokol Pendukung (NAT & ARP)

### Network Address Translation (NAT)
NAT adalah mekanisme pada router atau firewall (beroperasi pada layer internet dan transport) yang menggantikan alamat IP privat dari jaringan lokal menjadi satu alamat IP publik saat mengakses internet, dan sebaliknya saat menerima respons.

| Kategori | IP Privat | IP Publik |
| :--- | :--- | :--- |
| **Penetapan** | Ditetapkan oleh router lokal | Ditetapkan oleh ISP dan IANA |
| **Keunikan** | Unik hanya di dalam LAN | Unik di seluruh internet global |
| **Biaya** | Gratis untuk digunakan | Berbayar (sewa dari ISP) |
| **Rentang Alamat** | `10.0.0.0` - `10.255.255.255`<br>`172.16.0.0` - `172.31.255.255`<br>`192.168.0.0` - `192.168.255.255` | `1.0.0.0` - `9.255.255.255`<br>`11.0.0.0` - `126.255.255.255`<br>`128.0.0.0` - `172.15.255.255`<br>`172.32.0.0` - `192.167.255.255`<br>`192.169.0.0` - `233.255.255.255` |

### Address Resolution Protocol (ARP)
ARP beroperasi pada network access layer untuk menerjemahkan alamat IP menjadi alamat fisik MAC perangkat lokal dan menyimpannya dalam *ARP cache*. ARP tidak memiliki nomor port khusus karena bekerja di bawah layer aplikasi.


## Protokol Akses Jarak Jauh dan Surat Elektronik (Email)

### Akses Jarak Jauh (Remote Access)
*   **Telnet:** Protokol application layer (TCP port 23) untuk mengendalikan perangkat jarak jauh melalui baris perintah. Telnet mengirim data dalam bentuk teks polos (*clear text*) sehingga tidak aman.
*   **Secure Shell (SSH):** Alternatif aman pengganti Telnet pada application layer (TCP port 22) yang menyediakan autentikasi aman dan komunikasi terenkripsi.

### Pengambilan dan Pengiriman Email
*   **Post Office Protocol 3 (POP3):** Mengunduh email dari peladen ke perangkat lokal (port 110 unencrypted, port 995 encrypted SSL/TLS). Email harus diunduh lengkap sebelum dibaca dan umumnya tidak tersinkronisasi di banyak perangkat.
*   **Internet Message Access Protocol (IMAP):** Mengunduh *header* dan isi email sambil tetap menyimpannya di peladen (TCP port 143 unencrypted, TCP port 993 encrypted SSL/TLS), memungkinkan sinkronisasi antarberbagai perangkat.
*   **Simple Mail Transfer Protocol (SMTP):** Mentransmisikan dan merutekan email dari pengirim ke peladen penerima (TCP/UDP port 25 unencrypted, TCP/UDP port 587 encrypted TLS). Port 25 sering menjadi target penyebaran spam bervolume tinggi.

## Port Protokol Standar

| Protokol | Port & Protokol Transport | Keterangan / Enkripsi |
| :--- | :--- | :--- |
| **DHCP Server** | UDP 67 | Konfigurasi jaringan |
| **DHCP Client** | UDP 68 | Penerimaan konfigurasi IP |
| **DNS** | UDP / TCP 53 | Translasi nama domain ke IP |
| **HTTP** | TCP 80 | Web transfer teks polos |
| **HTTPS** | TCP 443 | Web terenkripsi (SSL/TLS) |
| **Telnet** | TCP 23 | Baris perintah teks polos |
| **SSH / SFTP** | TCP 22 | Baris perintah & transfer file terenkripsi |
| **POP3** | TCP/UDP 110 / 995 | Port 110 (Plaintext), Port 995 (SSL/TLS) |
| **IMAP** | TCP 143 / 993 | Port 143 (Plaintext), Port 993 (SSL/TLS) |
| **SMTP** | TCP/UDP 25 / 587 | Port 25 (Plaintext), Port 587 (TLS / SMTPS) |
| **ARP** | Tidak ada | Beroperasi di Layer 2 (Network Access) |

## Standar Wi-Fi (IEEE 802.11) dan Evolusi Keamanannya

## Apa itu IEEE 802.11?
Secara sederhana, **IEEE 802.11** adalah istilah teknis dari teknologi yang sehari-hari kita kenal sebagai **Wi-Fi**. 

* **IEEE** (*Institute of Electrical and Electronics Engineers*) adalah organisasi global yang bertugas membuat, mengelola, dan mempertahankan standar-standar teknologi, termasuk standar Wi-Fi.
* **802.11** adalah kode untuk serangkaian protokol yang digunakan khusus untuk komunikasi *Wireless LAN* (WLAN) atau jaringan lokal tanpa kabel.

Seiring berjalannya waktu, teknologi Wi-Fi terus berevolusi. Tujuannya adalah agar koneksi *wireless* bisa menjadi lebih stabil, andal, dan memiliki tingkat keamanan yang setara dengan jaringan kabel (*wired connection*).

## Evolusi Keamanan Wi-Fi: Mengenal WPA
Dulu, jaringan Wi-Fi lebih rentan terhadap ancaman siber. Namun, pada tahun 2004, industri jaringan memperkenalkan standar keamanan baru bernama **WPA** (*Wi-Fi Protected Access*). WPA adalah protokol keamanan yang dirancang khusus untuk mengautentikasi pengguna dan melindungi data saat perangkat terhubung ke internet melalui Wi-Fi.

Sejak pertama kali dirilis, WPA terus mengalami pembaruan untuk menutupi celah keamanan (*vulnerabilities*) yang ditemukan. Saat ini, kita mengenal versi-versi pembaruannya seperti:
* **WPA2**
* **WPA3**

Versi-versi terbaru ini membawa peningkatan keamanan yang signifikan, terutama pada penggunaan metode *encryption* (enkripsi) data yang jauh lebih canggih. Enkripsi ini memastikan bahwa data yang "terbang" di udara melalui sinyal Wi-Fi diacak sedemikian rupa sehingga tidak bisa dibaca oleh peretas (*hackers*) yang mencoba menyadap jaringan.

## Peran seorang Security Analyst
Sebagai seorang *Security Analyst* (Analis Keamanan), salah satu tanggung jawab penting Anda di sebuah perusahaan adalah memastikan bahwa jaringan nirkabel (Wi-Fi) yang digunakan oleh organisasi sudah aman. Anda harus memahami cara mengonfigurasi *router*, memilih jenis enkripsi yang tepat (seperti mewajibkan penggunaan WPA2 atau WPA3), dan memantau jaringan dari ancaman eksternal maupun internal.

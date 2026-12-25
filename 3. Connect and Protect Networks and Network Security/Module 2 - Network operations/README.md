# Module 2 - Network operations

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

# System identification

## Apa itu Firewall?
**Firewall** adalah perangkat keamanan jaringan yang memantau lalu lintas data (*traffic*) yang masuk dan keluar dari jaringan Anda. Firewall bertugas untuk mengizinkan atau memblokir lalu lintas tersebut berdasarkan seperangkat aturan keamanan (*security rules*) yang telah ditentukan sebelumnya.

Salah satu teknik yang digunakan firewall adalah **port filtering** (pemfilteran port). Teknik ini memblokir atau mengizinkan nomor port tertentu untuk membatasi komunikasi yang tidak diinginkan.

Sebagai contoh, sebuah organisasi bisa saja memiliki aturan yang hanya mengizinkan komunikasi pada:
* **Port 443** untuk HTTPS (keamanan web)
* **Port 25** untuk Email

Dan memblokir semua port lainnya. Pengaturan firewall ini tentu akan ditentukan oleh kebijakan keamanan (*security policy*) dari organisasi tersebut.

## Jenis-Jenis Firewall

### 1. Hardware Firewall (Firewall Perangkat Keras)
Firewall perangkat keras dianggap sebagai cara paling dasar untuk bertahan dari ancaman terhadap jaringan. Firewall jenis ini memeriksa setiap paket data sebelum diizinkan masuk ke dalam jaringan.

### 2. Software Firewall (Firewall Perangkat Lunak)
Firewall perangkat lunak melakukan fungsi yang sama dengan firewall perangkat keras, tetapi bukan berupa perangkat fisik. Ini adalah program perangkat lunak yang diinstal pada komputer atau server.

* Jika diinstal pada **komputer**, firewall ini akan menganalisis semua lalu lintas yang diterima oleh komputer tersebut.
* Jika diinstal pada **server**, firewall ini akan melindungi semua perangkat yang terhubung ke server tersebut.

Keuntungan menggunakan software firewall adalah biasanya lebih murah daripada membeli perangkat fisik terpisah, dan tidak memakan ruang ekstra. Namun, karena ini adalah program perangkat lunak, ia akan menambah beban pemrosesan (*processing load*) ke perangkat individu.

### 3. Cloud-Based Firewall (Firewall Berbasis Cloud)
Organisasi juga dapat memilih untuk menggunakan firewall berbasis cloud. Penyedia layanan cloud menawarkan firewall sebagai layanan, atau dikenal dengan istilah **FWaaS** (*Firewall as a Service*).

Firewall berbasis cloud adalah firewall perangkat lunak yang di-hosting oleh penyedia layanan cloud. Organisasi dapat mengonfigurasi aturan firewall pada antarmuka (*interface*) penyedia layanan cloud, dan firewall akan melakukan operasi keamanan pada semua lalu lintas masuk sebelum mencapai jaringan di lokasi (*on-premises*) organisasi.

Firewall berbasis cloud juga melindungi aset atau proses apa pun yang mungkin digunakan organisasi di cloud.

## Stateful vs Stateless Firewall
Semua firewall yang telah kita diskusikan dapat berupa *stateful* atau *stateless*. Istilah ini mengacu pada bagaimana firewall beroperasi.

### Stateful Firewall
*Stateful* mengacu pada kelas firewall yang melacak informasi yang melewatinya dan secara proaktif menyaring ancaman. Firewall stateful menganalisis lalu lintas jaringan untuk mencari karakteristik dan perilaku yang tampak mencurigakan, lalu menghentikannya memasuki jaringan.

### Stateless Firewall
*Stateless* mengacu pada kelas firewall yang beroperasi berdasarkan aturan yang telah ditentukan dan tidak melacak informasi dari paket data. Firewall stateless hanya bertindak sesuai dengan aturan yang telah dikonfigurasi sebelumnya yang ditetapkan oleh administrator firewall.

Aturan yang diprogram oleh administrator firewall memberi tahu perangkat apa yang harus diterima dan apa yang harus ditolak. Firewall stateless tidak menyimpan informasi yang dianalisis, dan juga tidak menemukan tren mencurigakan seperti firewall stateful. Untuk alasan ini, firewall stateless dianggap kurang aman daripada firewall stateful.

## Next Generation Firewall (NGFW)
Firewall generasi berikutnya, atau **NGFW**, memberikan keamanan lebih dari firewall stateful. NGFW tidak hanya menyediakan inspeksi stateful terhadap lalu lintas masuk dan keluar, tetapi juga melakukan fungsi keamanan yang lebih mendalam seperti:

* **Deep Packet Inspection** (Inspeksi Paket Mendalam)
* **Intrusion Protection** (Perlindungan Intrusi)

Beberapa NGFW terhubung ke layanan intelijen ancaman berbasis cloud (*cloud-based threat intelligence*) sehingga mereka dapat dengan cepat memperbarui untuk melindungi dari ancaman cyber yang muncul.

## VPN (Virtual Private Network)

### Mengapa Kita Membutuhkan VPN?
Ketika Anda terhubung ke internet, **ISP** (*Internet Service Provider*) atau penyedia layanan internet akan menerima permintaan jaringan (*network requests*) Anda dan meneruskannya ke server tujuan. Namun, permintaan internet ini juga membawa informasi pribadi Anda.

Jika lalu lintas data (*traffic*) Anda dicegat oleh pihak yang tidak bertanggung jawab, mereka berpotensi menghubungkan aktivitas internet Anda dengan lokasi fisik dan informasi pribadi, termasuk data sensitif seperti nomor rekening bank dan kartu kredit.

### Apa itu VPN?
**VPN** (*Virtual Private Network*) adalah layanan keamanan jaringan yang mengubah alamat IP publik Anda dan menyembunyikan lokasi virtual, sehingga Anda dapat menjaga privasi data saat menggunakan jaringan publik seperti internet.

VPN juga mengenkripsi data Anda saat data tersebut bergerak melintasi internet untuk menjaga kerahasiaannya (*confidentiality*).

## Enkapsulasi: Cara VPN Melindungi Data
Layanan VPN melakukan proses yang disebut **enkapsulasi** (*encapsulation*) pada data Anda yang sedang dalam perjalanan (*data in transit*). Enkapsulasi adalah proses di mana layanan VPN melindungi data Anda dengan membungkus data sensitif tersebut ke dalam paket data lainnya.

Sebelumnya, kita sudah belajar bahwa alamat MAC dan alamat IP perangkat tujuan terdapat di dalam *header* dan *footer* dari sebuah paket data. Hal ini sebenarnya merupakan ancaman keamanan karena menunjukkan alamat IP dan lokasi virtual dari jaringan pribadi Anda.

Anda bisa saja mengenkripsi paket data agar informasinya tidak dapat diuraikan, tetapi masalahnya, *router* jaringan tidak akan bisa membaca alamat IP dan MAC untuk mengetahui ke mana data harus dikirim. Artinya, Anda tidak akan bisa terhubung ke situs web atau layanan yang Anda tuju.

Enkapsulasi memecahkan masalah ini. Layanan VPN akan mengenkripsi paket data asli Anda, lalu membungkusnya (*encapsulate*) di dalam paket data lain yang masih bisa dibaca oleh *router*. Dengan begitu, permintaan jaringan Anda tetap bisa mencapai tujuan, tetapi data pribadi Anda tetap terenkripsi dan tidak bisa dibaca selama dalam perjalanan (*in transit*).

### Encrypted Tunnel
VPN juga menggunakan **encrypted tunnel** (terowongan terenkripsi) antara perangkat Anda dan server VPN. Enkripsi ini tidak dapat diretas tanpa adanya **cryptographic key** (kunci kriptografi), sehingga tidak ada pihak lain yang dapat mengakses data Anda.

### Perlindungan yang Diberikan VPN
Dengan menggunakan VPN, Anda mendapatkan jaminan tambahan bahwa:
* Data Anda terenkripsi dengan aman.
* Alamat IP dan lokasi virtual Anda tidak dapat dibaca oleh **malicious actors** (aktor jahat).

## Apa itu VPN Protocol?
**VPN protocol** mirip dengan *network protocol*: ini adalah seperangkat aturan atau instruksi yang menentukan bagaimana data berpindah antar **endpoint**. Endpoint adalah perangkat apa pun yang terhubung dalam jaringan, seperti komputer, perangkat mobile, dan server.

Berbagai penyedia VPN menyediakan berbagai pilihan VPN protocol, dan pilihan antara IPSec dan WireGuard bergantung pada banyak faktor, termasuk kecepatan koneksi, kompatibilitas dengan infrastruktur jaringan yang ada, dan kebutuhan bisnis atau individu.

## Remote Access VPN vs Site-to-Site VPN

### Remote Access VPN
**Remote access VPN** digunakan oleh pengguna individu untuk membuat koneksi antara perangkat pribadi dan server VPN. Remote access VPN mengenkripsi data yang dikirim atau diterima melalui perangkat pribadi. Koneksi antara pengguna dan remote access VPN dibuat melalui internet.

### Site-to-Site VPN
**Site-to-site VPN** digunakan oleh perusahaan (*enterprises*) terutama untuk memperluas jaringan mereka ke jaringan dan lokasi lain. Ini sangat berguna untuk organisasi yang memiliki banyak kantor di seluruh dunia.

**IPSec** umumnya digunakan dalam site-to-site VPN untuk membuat terowongan terenkripsi (*encrypted tunnel*) antara jaringan utama dan jaringan jarak jauh. Salah satu kekurangan site-to-site VPN adalah kompleksitasnya dalam mengonfigurasi dan mengelola dibandingkan dengan remote VPN.

## WireGuard VPN
**WireGuard** adalah VPN protocol berkecepatan tinggi dengan enkripsi canggih untuk melindungi pengguna saat mengakses internet. WireGuard dirancang agar mudah diatur dan dipelihara.

WireGuard dapat digunakan untuk koneksi site-to-site maupun koneksi client-server. WireGuard relatif lebih baru dibandingkan IPSec, dan digunakan oleh banyak orang karena kecepatan unduhnya yang lebih baik berkat penggunaan baris kode (*lines of code*) yang lebih sedikit.

WireGuard juga bersifat **open source**, yang membuatnya lebih mudah bagi pengguna untuk melakukan deployment dan debugging. Protocol ini berguna untuk proses yang membutuhkan kecepatan unduh lebih cepat, seperti streaming konten video atau mengunduh file besar.

## IPSec VPN
**IPSec** adalah VPN protocol lain yang dapat digunakan untuk mengatur VPN. Sebagian besar penyedia VPN menggunakan IPSec untuk mengenkripsi dan mengautentikasi paket data guna membuat koneksi terenkripsi yang aman.

Karena IPSec adalah salah satu VPN protocol yang lebih awal, banyak sistem operasi (*operating systems*) mendukung IPSec dari penyedia VPN.

## Perbandingan WireGuard dan IPSec
Meskipun IPSec dan WireGuard sama-sama merupakan VPN protocol, IPSec lebih tua dan lebih kompleks daripada WireGuard.

Beberapa klien mungkin lebih memilih IPSec karena:
* Riwayat penggunaan yang lebih panjang
* Pengujian keamanan yang ekstensif
* Adopsi yang luas

Namun, yang lain mungkin lebih memilih WireGuard karena:
* Potensi performa yang lebih baik
* Konfigurasi yang lebih sederhana

## Apa itu Security Zones?
**Security zones** (zona keamanan) adalah segmen jaringan yang melindungi jaringan internal dari internet. Zona ini merupakan bagian dari teknik keamanan yang disebut **network segmentation** (segmentasi jaringan), yang membagi jaringan menjadi segmen-segmen. Setiap segmen jaringan memiliki izin akses (*access permissions*) dan aturan keamanannya sendiri.

Security zones mengontrol siapa yang dapat mengakses segmen jaringan yang berbeda. Zona ini bertindak sebagai penghalang (*barrier*) untuk jaringan internal, menjaga privasi dalam kelompok perusahaan, dan mencegah masalah menyebar ke seluruh jaringan.

## Contoh Network Segmentation
Salah satu contoh segmentasi jaringan adalah hotel yang menawarkan Wi-Fi publik gratis. Jaringan tamu (*guest network*) yang tidak aman disimpan terpisah dari jaringan terenkripsi lain yang digunakan oleh staf hotel.

Selain itu, jaringan organisasi dapat dibagi menjadi subjaringan, atau **subnet**, untuk menjaga privasi untuk setiap departemen dalam organisasi. Misalnya, di sebuah universitas, mungkin ada subnet fakultas dan subnet siswa yang terpisah. Jika ada kontaminasi pada subnet siswa, administrator jaringan dapat mengisolasinya dan menjaga sisa jaringan bebas dari kontaminasi.

## Dua Jenis Zona Keamanan
Jaringan organisasi diklasifikasikan menjadi dua jenis zona keamanan:

### 1. Uncontrolled Zone
**Uncontrolled zone** adalah jaringan apa pun di luar kendali organisasi, seperti internet.

### 2. Controlled Zone
**Controlled zone** adalah subnet yang melindungi jaringan internal dari uncontrolled zone. Di dalam controlled zone, terdapat beberapa jenis jaringan:

#### DMZ (Demilitarized Zone)
Di lapisan luar adalah **DMZ**, yang berisi layanan publik yang dapat mengakses internet. Ini termasuk:
* **Web servers** dan **proxy servers** yang meng-host situs web untuk publik.
* **DNS servers** yang menyediakan alamat IP untuk pengguna internet.
* **Email servers** dan **file servers** yang menangani komunikasi eksternal.

DMZ bertindak sebagai perimeter (*perimeter*) jaringan ke jaringan internal.

#### Internal Network
Jaringan internal berisi server pribadi dan data yang perlu dilindungi organisasi.

#### Restricted Zone
Di dalam jaringan internal ada zona lain yang disebut **restricted zone**. Zona ini melindungi informasi yang sangat rahasia yang hanya dapat diakses oleh karyawan dengan hak istimewa (*privileges*) tertentu.

## Arsitektur Firewall pada Security Zones
Idealnya, DMZ terletak di antara dua firewall. Salah satu firewall menyaring lalu lintas (*traffic*) di luar DMZ, dan salah satunya lagi menyaring lalu lintas yang memasuki jaringan internal. Ini melindungi jaringan internal dengan beberapa garis pertahanan (*lines of defense*).

Jika ada restricted zone, zona tersebut juga akan dilindungi dengan firewall lain. Dengan cara ini, serangan yang menembus ke jaringan DMZ tidak dapat menyebar ke jaringan internal, dan serangan yang menembus jaringan internal tidak dapat mengakses restricted zone.

## Apa itu Subnetting?
**Subnetting** adalah proses mengambil satu jaringan besar (*large network*) dan membaginya menjadi beberapa kelompok kecil yang lebih terorganisir, yang disebut **subnet**. Bayangkan seperti ini: jika jaringan perusahaan Anda adalah sebuah kota besar, maka setiap subnet adalah lingkungan atau kompleks perumahan yang berbeda di dalam kota tersebut.

Secara teknis, subnetting membagi rentang alamat jaringan (*network address range*) menjadi subnet-subnet yang lebih kecil. Subnet yang terorganisir ini didefinisikan oleh kombinasi unik antara **IP address** dan **network mask** yang ditetapkan ke setiap perangkat, yang secara efektif menciptakan "jaringan di dalam jaringan" (*network within a network*). 

Ketika perangkat dalam subnet yang sama saling berkomunikasi, **switch** akan mengatur transmisi data agar tetap berada di dalam subnet yang sama. Hal ini tidak hanya membuat jaringan lebih efisien, tetapi juga meningkatkan kecepatan komunikasi dan bisa digunakan untuk membuat **security zones** (zona keamanan). Sebagai ilustrasi sederhana, Anda bisa membayangkan dua subnet untuk dua jaringan yang terhubung ke satu *router*.

## Classless Inter-Domain Routing (CIDR)
**CIDR** adalah metode untuk menetapkan **subnet mask** ke IP address guna membuat sebuah subnet. Sistem pengalamatan *classless* (tanpa kelas) ini menggantikan sistem *classful addressing* yang digunakan pada tahun 1980-an. Dulu, IP address dikelompokkan ke dalam kelas-kelas (Class A hingga Class E) yang memiliki jumlah IP terbatas. Karena jumlah perangkat yang terhubung ke internet meledak pada tahun 1990-an, rentang IP *classful* ini akhirnya habis. CIDR hadir untuk memperluas jumlah alamat IPv4 yang tersedia.

CIDR memungkinkan profesional *cybersecurity* untuk membagi jaringan *classful* menjadi bagian-bagian yang lebih kecil. Format penulisan CIDR mirip dengan IPv4 biasa, tetapi diakhiri dengan garis miring ("/") diikuti oleh angka di belakangnya. Angka tambahan ini disebut **IP network prefix**.

Sebagai contoh perbandingan:
* **IPv4 biasa**: `198.51.100.0`
* **CIDR**: `198.51.100.0/24`

Alamat CIDR `/24` tersebut mencakup semua IP address dari `198.51.100.0` hingga `198.51.100.255`. Penggunaan sistem CIDR ini sangat menguntungkan karena mengurangi jumlah entri dalam **routing tables** (tabel routing) dan menyediakan lebih banyak IP address yang tersedia di dalam jaringan. 

*(Catatan: Anda bisa mencoba mengonversi CIDR ke alamat IPv4 dan sebaliknya melalui alat konversi online, seperti IPAddressGuide, untuk berlatih dan lebih memahami konsep ini. Untuk saat ini, fokuslah pada pemahaman konsep CIDR sebagai metode pengalamatan yang fleksibel untuk subnetting modern. Perhitungan matematika teknis CIDR yang lebih dalam bisa dipelajari lebih lanjut di pelatihan berikutnya).*

## Manfaat Keamanan dari Subnetting
Dari sisi keamanan dan performa, subnetting memungkinkan analis dan profesional jaringan untuk membuat jaringan di dalam jaringan mereka sendiri tanpa harus meminta alamat IP jaringan baru dari **ISP** (*Internet Service Provider*). Proses ini menggunakan *bandwidth* jaringan secara lebih efisien dan langsung meningkatkan performa jaringan secara keseluruhan.

Lebih dari itu, subnetting adalah salah satu komponen kunci dalam menciptakan **isolated subnetworks** (sub-jaringan yang terisolasi). Isolasi ini bisa dicapai melalui kombinasi isolasi fisik (*physical isolation*), konfigurasi routing (*routing configuration*), dan penggunaan **firewall**.

## Apa itu Server Proxy?
**Server proxy** adalah sistem lain yang membantu mengamankan jaringan. Definisi server proxy adalah server yang memenuhi permintaan klien (*client requests*) dengan meneruskannya ke server lain.

Server proxy adalah server khusus yang berada di antara internet dan seluruh jaringan. Ketika permintaan untuk terhubung ke jaringan masuk dari internet, server proxy akan menentukan apakah permintaan koneksi tersebut aman.

Server proxy memiliki alamat IP publik yang berbeda dari jaringan pribadi lainnya. Hal ini menyembunyikan alamat IP jaringan pribadi dari **malicious actors** (aktor jahat) di internet dan menambahkan lapisan keamanan (*security layer*).

## Cara Kerja Server Proxy
Sebagai contoh, ketika klien menerima respons HTTPS, mereka akan melihat alamat IP yang terdistorsi atau tidak ada alamat IP sama sekali, daripada melihat alamat IP asli dari server web organisasi.

Server proxy juga dapat digunakan untuk memblokir situs web yang tidak aman yang tidak diizinkan untuk diakses pengguna di jaringan organisasi.

Selain itu, server proxy menggunakan memori sementara untuk menyimpan data yang secara teratur diminta oleh server eksternal. Dengan cara ini, tidak perlu mengambil data dari server internal organisasi setiap saat. Ini meningkatkan keamanan dengan mengurangi kontak langsung dengan server internal.

## Jenis-Jenis Server Proxy
Ada berbagai jenis server proxy yang mendukung keamanan jaringan. Ini penting bagi analis keamanan yang memantau lalu lintas (*traffic*) dari berbagai server proxy dan mungkin perlu mengetahui tujuan apa yang mereka layani.

### Forward Proxy
**Forward proxy** mengatur dan membatasi seseorang dengan akses ke internet. Tujuannya adalah untuk menyembunyikan alamat IP pengguna dan menyetujui semua permintaan keluar (*outgoing requests*).

Dalam konteks organisasi, server proxy forward menerima lalu lintas keluar dari karyawan, menyetujuinya, dan kemudian meneruskannya ke tujuan di internet.

### Reverse Proxy
**Reverse proxy** mengatur dan membatasi akses internet ke server internal. Tujuannya adalah untuk menerima lalu lintas dari pihak eksternal, menyetujuinya, dan meneruskannya ke server internal.

Pengaturan ini berguna untuk melindungi server web internal yang berisi data rahasia agar tidak mengekspos alamat IP mereka ke pihak eksternal.

### Email Proxy
**Email proxy** adalah alat keamanan berharga lainnya. Server proxy email menyaring email spam dengan memverifikasi apakah alamat pengirim dipalsukan (*spoofed*). Ini mengurangi risiko serangan **phishing** yang menyamar sebagai orang yang dikenal organisasi.

## Contoh Dunia Nyata: Proxy Email di ISP
Beberapa tahun yang lalu ketika saya bekerja di ISP broadband AS yang besar, kami menggunakan server proxy untuk menerapkan beberapa lapisan penyaringan anti-spam sebelum pesan diizinkan untuk dikirim. Itu akhirnya menandai sekitar 95% pesan sebagai spam.

Server proxy memungkinkan kami untuk memfilter dan kemudian menskalakan filter tersebut tanpa memengaruhi platform email yang mendasarinya.

# Glosarium Modul 2

* **Address Resolution Protocol (ARP)**: Protokol jaringan yang digunakan untuk menentukan alamat MAC dari *router* atau perangkat berikutnya di jalur pengiriman data.
* **Cloud-based firewalls**: *Software firewall* (firewall perangkat lunak) yang di-*hosting* oleh penyedia layanan *cloud*.
* **Controlled zone**: *Subnet* yang melindungi jaringan internal dari *uncontrolled zone* (zona yang tidak terkendali).
* **Domain Name System (DNS)**: Protokol jaringan yang menerjemahkan nama domain internet menjadi alamat IP.
* **Encapsulation**: Proses yang dilakukan oleh layanan VPN untuk melindungi data Anda dengan cara membungkus data sensitif ke dalam paket data lainnya.
* **Firewall**: Perangkat keamanan jaringan yang memantau lalu lintas (*traffic*) masuk atau keluar dari jaringan Anda.
* **Forward proxy server**: Server yang mengatur dan membatasi akses seseorang ke internet.
* **Hypertext Transfer Protocol (HTTP)**: Protokol lapisan aplikasi (*application layer*) yang menyediakan metode komunikasi antara klien dan server situs web.
* **Hypertext Transfer Protocol Secure (HTTPS)**: Protokol jaringan yang menyediakan metode komunikasi yang aman antara klien dan server.
* **IEEE 802.11 (Wi-Fi)**: Serangkaian standar yang menentukan komunikasi untuk *Wireless LANs* (jaringan lokal nirkabel).
* **Network protocols**: Serangkaian aturan yang digunakan oleh dua atau lebih perangkat di dalam jaringan untuk mendeskripsikan urutan pengiriman dan struktur data.
* **Network segmentation**: Teknik keamanan yang membagi jaringan menjadi beberapa segmen.
* **Port filtering**: Fungsi *firewall* yang memblokir atau mengizinkan nomor port tertentu untuk membatasi komunikasi yang tidak diinginkan.
* **Proxy server**: Server yang memenuhi permintaan kliennya dengan meneruskannya ke server lain.
* **Reverse proxy server**: Server yang mengatur dan membatasi akses internet ke server internal.
* **Secure File Transfer Protocol (SFTP)**: Protokol aman yang digunakan untuk mentransfer *file* dari satu perangkat ke perangkat lain melalui jaringan.
* **Secure shell (SSH)**: Protokol keamanan yang digunakan untuk membuat *shell* (akses baris perintah) dengan sistem jarak jauh (*remote system*).
* **Security zone**: Segmen dari jaringan perusahaan yang melindungi jaringan internal dari internet.
* **Simple Network Management Protocol (SNMP)**: Protokol jaringan yang digunakan untuk memantau dan mengelola perangkat di dalam jaringan.
* **Stateful**: Kelas *firewall* yang melacak informasi yang melewatinya dan secara proaktif menyaring ancaman.
* **Stateless**: Kelas *firewall* yang beroperasi berdasarkan aturan yang telah ditentukan sebelumnya dan tidak melacak informasi dari paket data.
* **Subnetting**: Pembagian jaringan menjadi kelompok-kelompok logis yang disebut *subnet*.
* **Transmission Control Protocol (TCP)**: Protokol komunikasi internet yang memungkinkan dua perangkat untuk membentuk koneksi dan melakukan aliran (*streaming*) data.
* **Uncontrolled zone**: Bagian dari jaringan yang berada di luar kendali organisasi.
* **Virtual private network (VPN)**: Layanan keamanan jaringan yang mengubah alamat IP publik Anda dan menyamarkan lokasi virtual Anda sehingga data Anda tetap privat saat menggunakan jaringan publik seperti internet.
* **Wi-Fi Protected Access (WPA)**: Protokol keamanan nirkabel untuk perangkat agar dapat terhubung ke internet.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Network%20architecture/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Secure%20against%20network%20intrusions/README.md)

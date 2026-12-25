# Module 1 - Network architecture

## Definisi Jaringan
Jaringan adalah sekelompok perangkat yang saling terhubung satu sama lain.
*   **Contoh di Rumah:** Laptop, ponsel, dan perangkat pintar (*smart devices*) seperti lemari es pintar atau pendingin ruangan (AC).
*   **Contoh di Kantor:** Stasiun kerja (*workstations*), pencetak (*printers*), dan peladen (*servers*).
*   **Media Komunikasi:** Perangkat di dalam jaringan dapat berkomunikasi melalui media kabel jaringan (*network cables*) maupun koneksi nirkabel (*wireless connections*). Jaringan lokal juga dapat berkomunikasi dengan jaringan dan perangkat di lokasi lain.

## Mekanisme Identifikasi Perangkat
Agar komunikasi dapat terjalin, perangkat perlu menemukan satu sama lain di dalam jaringan menggunakan alamat atau pengidentifikasi unik (*unique identifier*) guna memastikan transmisi data tertuju pada perangkat yang benar:
*   **IP Address (Alamat IP)**
*   **MAC Address (Alamat MAC)**

## Jenis-Jenis Jaringan Berdasarkan Cakupan Geografis

### Local Area Network (LAN)
*   **Cakupan:** Meliputi area geografis kecil, seperti gedung perkantoran, sekolah, atau rumah.
*   **Contoh:** Perangkat pribadi seperti ponsel atau tablet yang terhubung ke Wi-Fi di rumah membentuk LAN, yang kemudian terhubung ke internet.

### Wide Area Network (WAN)
*   **Cakupan:** Meliputi wilayah geografis yang luas, seperti antarkota, negara bagian, atau antarnegara.
*   **Contoh:** Internet dapat dipandang sebagai satu WAN berskala besar. WAN memungkinkan karyawan di San Francisco berkomunikasi dan berbagi sumber daya secara langsung dengan rekan kerja di Dublin, Irlandia.

## Perangkat Pembentuk Jaringan (Hardware & Virtualisasi)

Jaringan komputer terbentuk dari kombinasi berbagai perangkat keras yang saling menghubungkan dan mengalirkan data antarperangkat secara aman dan efisien.

### Hub
*   **Definisi:** Perangkat jaringan yang menyiarkan (*broadcast*) informasi ke setiap perangkat yang terhubung di dalam jaringan.
*   **Karakteristik:** Bekerja mirip seperti menara radio yang memancarkan sinyal ke semua perangkat tanpa memilah tujuan spesifik.

### Switch
*   **Definisi:** Perangkat jaringan yang membuat koneksi antarperangkat tertentu dengan mengirim dan menerima data secara terarah.
*   **Keunggulan dibanding Hub:** Switch lebih cerdas karena hanya meneruskan data ke perangkat tujuan yang dimaksud (*intended destination*). Hal ini membuat switch lebih aman dibanding hub, mampu mengontrol aliran lalu lintas, dan meningkatkan performa jaringan.

### Router
*   **Definisi:** Perangkat jaringan yang menghubungkan beberapa jaringan yang berbeda secara bersama-sama.
*   **Alur Pengiriman Data Antarjaringan:**
    1. Komputer pengirim mentransfer informasi ke router lokal.
    2. Router membaca alamat tujuan dan meneruskan data ke router pada jaringan yang dituju.
    3. Router penerima mengarahkan informasi tersebut ke perangkat tujuan.


### Modem
*   **Definisi:** Perangkat yang menghubungkan router ke internet dan membawa akses internet masuk ke jaringan area lokal (LAN).
*   **Alur Komunikasi Jarak Jauh (Internet):**
    1. Komputer mengirim data ke router lokal.
    2. Router mentransfer data melalui modem menuju jaringan internet.
    3. Modem penerima menerima informasi dan meneruskannya ke router tujuan.
    4. Router tujuan mengirimkan informasi langsung ke perangkat penerima.

## Alat Virtualisasi (Virtualization Tools)
*   **Definisi:** Perangkat lunak yang menjalankan fungsi operasi jaringan yang biasanya dilakukan oleh perangkat fisik seperti hub, switch, router, atau modem.
*   **Penyedia & Manfaat:** Ditawarkan oleh penyedia layanan *Cloud* (*Cloud service providers*), alat virtualisasi memberikan efisiensi berupa penghematan biaya (*cost savings*) dan fleksibilitas pengembangan (*scalability*).

## Perangkat Jaringan dan Arsitektur Jaringan (Network Devices)

Perangkat jaringan (*network devices*) memelihara informasi dan layanan bagi pengguna dalam suatu jaringan melalui koneksi kabel (*wired*) maupun nirkabel (*wireless*). Perangkat mengirimkan paket data (*data packets*) yang memuat informasi sumber dan tujuan transmisi data. Jaringan adalah infrastruktur keseluruhan yang memungkinkan seluruh perangkat berkomunikasi satu sama lain.

## Perangkat Pengguna dan Komputer Desktop (Devices & Desktop Computers)
*   Mencakup perangkat sehari-hari seperti komputer pribadi (PC), laptop, ponsel pintar, dan tablet.
*   Setiap perangkat memiliki alamat fisik unik (**MAC address**) dan alamat logika (**IP address**) sebagai identitas di jaringan.
*   Memiliki antarmuka jaringan (*network interface*) untuk mengirim dan menerima paket data baik melalui kabel maupun nirkabel.

## Firewall
*   **Fungsi:** Perangkat keamanan jaringan yang memantau dan menyaring lalu lintas data yang masuk atau keluar dari jaringan (garis pertahanan pertama / *first line of defense*).
*   **Konfigurasi:** Organisasi mengonfigurasi aturan keamanan (*security rules*) untuk mengizinkan atau membatasi lalu lintas tertentu.
*   **Penempatan:** Berada di antara jaringan internal yang aman dan terkontrol dengan sumber daya jaringan luar yang tidak tepercaya (seperti internet).

## Server dan Model Client-Server
*   **Model Client-Server:** Perangkat yang terhubung ke server disebut *client*. *Client* mengirimkan permintaan (*request*) informasi atau layanan, dan *server* memproses permintaan tersebut.
*   **Contoh Server:**
    *   **DNS Server:** Melakukan pencarian nama domain (*domain name lookups*) untuk situs internet.
    *   **File Server:** Menyimpan dan mengambil berkas dari basis data.
    *   **Corporate Mail Server:** Mengatur dan mengelola lalu lintas email perusahaan.

## Hub vs. Switch

### Hub
*   Menyediakan titik koneksi umum bagi seluruh perangkat yang terhubung langsung dengannya.
*   Meneruskan (mengulang / *repeats*) semua informasi ke setiap *port* tanpa memilah tujuan.
*   **Aspek Keamanan:** Rentan terhadap penyadapan (*eavesdropping*), sehingga jarang digunakan pada jaringan modern dan lebih banyak dipakai pada pengaturan jaringan terbatas (seperti *home office*).

### Switch
*   Pilihan utama pada sebagian besar jaringan modern.
*   Menganalisis alamat tujuan dari setiap paket data dan hanya meneruskannya langsung ke perangkat yang dituju.
*   Menyimpan tabel alamat MAC (*MAC address table*) yang mencocokkan alamat MAC perangkat dengan nomor *port* pada switch.
*   Beroperasi pada lapisan tautan data (**Data Link Layer**) dalam model TCP/IP, serta meningkatkan performa dan keamanan jaringan.


## Router
*   Menghubungkan berbagai jaringan yang berbeda dan mengarahkan lalu lintas data berdasarkan alamat IP jaringan tujuan.
*   Beroperasi pada lapisan jaringan (**Network Layer**) dalam model TCP/IP.
*   Membaca informasi *IP header* pada paket data dan meneruskannya ke router berikutnya hingga mencapai jaringan tujuan.
*   Sering dilengkapi fitur *firewall* terintegrasi untuk memblokir lalu lintas berbahaya memasuki jaringan privat.


## Modem dan Wireless Access Point (WAP)

### Modem
*   Menghubungkan jaringan rumah/kantor dengan penyedia layanan internet (*Internet Service Provider* / ISP) melalui saluran telepon, kabel koaksial, atau serat optik (*fiber optic*).
*   Menerima sinyal digital dari internet dan mengubahnya ke format yang kompatibel dengan koneksi fisik ISP.
*   *Catatan Perusahaan:* Jaringan perusahaan besar (*enterprise networks*) biasanya menggunakan teknologi *broadband* lain untuk menangani lalu lintas data bervolume tinggi, alih-alih modem standar.

### Wireless Access Point (WAP)
*   Mengirim dan menerima sinyal digital melalui gelombang radio untuk menciptakan jaringan nirkabel.
*   Perangkat terhubung menggunakan standar Wi-Fi untuk mengirim data ke router dan switch menuju tujuan akhir.


## Penggunaan Diagram Jaringan bagi Analis Keamanan
*   **Definisi:** Peta visual yang menampilkan perangkat-perangkat dalam jaringan serta alur koneksinya menggunakan grafis representatif dan garis penghubung.
*   **Tujuan:** Membantu administrator jaringan dan analis keamanan memvisualisasikan arsitektur jaringan privat organisasi guna menyusun serta menyempurnakan strategi pengamanan jaringan.

## Komputasi Awan dan Keamanan Jaringan Cloud (Cloud Computing & Cloud Security)

Perusahaan secara tradisional memiliki perangkat jaringan sendiri dan menyimpannya di gedung perkantoran lokal. Namun saat ini, banyak organisasi beralih menggunakan penyedia pihak ketiga untuk mengelola jaringan mereka demi menghemat biaya (*cost-saving*), menyederhanakan operasional, dan memperoleh akses ke lebih banyak sumber daya jaringan.

### Definisi Komputasi Awan (Cloud Computing)
Komputasi awan adalah praktik menggunakan peladen jarak jauh (*remote servers*), aplikasi, dan layanan jaringan yang di-host di internet, bukan pada perangkat fisik lokal di kantor.

### Jaringan Cloud vs. Jaringan Tradisional

*   **Jaringan Tradisional (Traditional Networks):** Menghosting server web dan infrastruktur di lokasi fisik (*on-premises*) milik organisasi itu sendiri serta mengelolanya secara mandiri.
*   **Jaringan Cloud (Cloud Networks):** Kumpulan server atau komputer yang menyimpan sumber daya dan data di pusat data jarak jauh (*remote data centers*) yang dapat diakses melalui internet dari lokasi geografis mana pun.

### Layanan yang Ditawarkan Penyedia Layanan Cloud (Cloud Service Providers)
*   **Penyimpanan dan Pemrosesan Sesuai Permintaan (*On-Demand Storage & Processing*):** Pelanggan hanya membayar kapasitas penyimpanan dan daya komputasi sesuai dengan kebutuhan penggunaan (*pay-as-you-go*).
*   **Analisis Bisnis dan Web (*Business & Web Analytics*):** Alat untuk memantau lalu lintas web (*web traffic*) dan aktivitas penjualan secara langsung.

### Implikasi Keamanan Cloud (Cloud Security)
Dengan berpindahnya layanan jaringan ke komputasi awan, fokus keamanan siber mengalami pergeseran:
*   **Keamanan Berbasis Identitas (*Identity-Based Security*):** Terjadi perpaduan (*overlap*) antara keamanan berbasis identitas di atas solusi keamanan berbasis jaringan tradisional.
*   **Verifikasi Sumber & Identitas:** Fokus utama analis bergeser ke memverifikasi asal lalu lintas (*traffic origin*) serta identitas entitas/pengguna yang melakukan akses.
*   **Relevansi Karier:** Seiring semakin banyaknya organisasi yang bermigrasi ke layanan cloud, keamanan cloud menjadi aspek yang sangat krusial dalam keamanan jaringan.

## Komputasi Awan dan Software-Defined Networks (SDN)

Jaringan tradisional disebut jaringan *on-premise*, di mana seluruh perangkat operasional jaringan disimpan di lokasi fisik milik perusahaan. Sebaliknya, komputasi awan (*cloud computing*) mengacu pada praktik penggunaan peladen jarak jauh (*remote servers*), aplikasi, dan layanan jaringan yang dihosting di internet. Penyedia layanan cloud (*Cloud Service Provider* / CSP) memiliki pusat data berskala global dengan jutaan server untuk menyediakan layanan teknologi seperti penyimpanan dan komputasi yang dapat disewa serta dikonsumsi perusahaan melalui antarmuka pemrograman aplikasi (API) atau konsol web.

## Kategori Layanan Cloud (SaaS, IaaS, PaaS)
Penyedia layanan cloud menawarkan tiga kategori utama layanan. *Software as a Service* (SaaS) adalah rangkaian perangkat lunak yang dikelola oleh CSP dan dapat digunakan perusahaan dari jarak jauh tanpa perlu melakukan hosting mandiri. *Infrastructure as a Service* (IaaS) merujuk pada penggunaan komponen komputer virtual seperti *virtual containers* dan ruang penyimpanan yang dikonfigurasi melalui API atau konsol web, memungkinkan beban kerja dan aplikasi yang sudah ada dijalankan dengan memanfaatkan keunggulan ketersediaan, kinerja, serta keamanan cloud. *Platform as a Service* (PaaS) menyediakan seperangkat alat bagi pengembang untuk merancang dan mengakses aplikasi kustom di cloud sesuai kebutuhan bisnis spesifik perusahaan.

## Lingkungan Hybrid Cloud dan Multi-Cloud
Penggunaan layanan CSP yang digabungkan dengan komputer, jaringan, dan penyimpanan *on-premise* milik perusahaan disebut sebagai lingkungan *hybrid cloud*. Sementara itu, jika organisasi menggunakan lebih dari satu CSP sekaligus, lingkungan tersebut dinamakan *multi-cloud*. Mayoritas organisasi menerapkan lingkungan *hybrid cloud* untuk mengurangi biaya operasional sekaligus mempertahankan kendali langsung atas sumber daya jaringan mereka.

## Software-Defined Networks (SDN)
CSP menawarkan alat jaringan virtual yang dikenal sebagai *Software-Defined Networks* (SDN), yaitu jaringan yang tersusun dari perangkat dan layanan virtual seperti switch, router, dan firewall virtual. Perangkat keras jaringan modern saat ini umumnya telah mendukung virtualisasi dan SDN, yang berarti switch dan router fisik memanfaatkan perangkat lunak untuk menjalankan proses perutean paket (*packet routing*). Dalam arsitektur jaringan cloud, seluruh perangkat SDN tersebut dihosting di server yang berada di pusat data milik CSP.

### Keuntungan Komputasi Awan dan SDN
Daya tarik utama komputasi awan dan SDN bagi dunia bisnis mencakup tiga aspek penting, yaitu keandalan (*reliability*), penurunan biaya (*cost*), dan peningkatan skalabilitas (*scalability*).

Keandalan komputasi awan dinilai dari tingkat ketersediaan layanan dan sumber daya, keamanan koneksi, serta kelancaran operasional layanan dengan gangguan minimal bagi karyawan maupun pelanggan. Dari segi biaya, komputasi awan memangkas biaya awal yang besar (*upfront costs*) untuk pengadaan infrastruktur fisik, karena CSP menyediakan perangkat virtual dengan biaya pemeliharaan, penambalan (*patching*), dan pembaruan yang jauh lebih efisien. 

Dalam hal skalabilitas, model utilitas elastis (*elastic utility model*) memungkinkan perusahaan hanya membayar kapasitas yang digunakan sesuai kebutuhan fluktuasi bisnis tanpa risiko kerugian akibat pembelian perangkat keras berlebih. Selain itu, penyesuaian keamanan dapat diterapkan secara instan melalui API atau konsol web CSP seperti mengonfigurasi *Web Application Firewalls* (WAF), sistem deteksi/pencegahan intrusi (IDS/IPS), atau firewall L3/L4 untuk meningkatkan performa dan pertahanan jaringan secara cepat.

# Komunikasi Jaringan dan Paket Data

## Komunikasi dan Kerentanan Jaringan
Jaringan memfasilitasi komunikasi dan konektivitas bagi organisasi, namun aktivitas ini juga memperbesar kemungkinan terjadinya serangan jaringan. Proses komunikasi yang melibatkan transfer data dari satu titik ke titik lainnya memberikan celah bagi aktor jahat untuk mengambil keuntungan dari perangkat yang rentan maupun jaringan yang tidak terlindungi.

## Konsep Paket Data (Data Packets)
Komunikasi dalam jaringan bergantung pada perpindahan potongan data yang umumnya disebut sebagai paket data. Paket data merupakan unit dasar informasi yang bergerak dari satu perangkat ke perangkat lain, membawa detail penting mengenai lokasi tujuan, asal data, dan isi pesan itu sendiri. Konsep ini sangat mirip dengan pengiriman surat fisik, di mana amplop luar memuat alamat tujuan dan alamat pengembalian, sementara bagian dalamnya memuat pesan utama yang ingin dibaca oleh penerima.

## Struktur Paket Data
Setiap paket data dibangun dengan struktur spesifik yang terdiri dari beberapa bagian fungsional. Bagian pertama adalah *header* yang mencakup alamat protokol internet (alamat IP), alamat *Media Access Control* (MAC) dari perangkat tujuan, serta nomor protokol yang menginstruksikan perangkat penerima tentang apa yang harus dilakukan dengan informasi tersebut. Bagian kedua adalah badan paket (*body*) yang memuat pesan aktual yang perlu dikirim ke perangkat penerima. Bagian terakhir adalah *footer*, yang berfungsi layaknya tanda tangan pada surat fisik untuk memberikan sinyal kepada perangkat penerima bahwa transmisi paket tersebut telah selesai secara utuh.

## Kinerja Jaringan dan Pemantauan Keamanan
Pergerakan paket data melintasi jaringan berfungsi sebagai indikator utama untuk menilai kinerja jaringan secara keseluruhan. Kinerja ini diukur menggunakan *bandwidth*, yakni jumlah data yang diterima oleh sebuah perangkat setiap detiknya (dihitung dengan membagi jumlah data dengan waktu dalam satuan detik), serta metrik kecepatan (*speed*) yang mengacu pada tingkat kelancaran paket data diterima atau diunduh. Personel keamanan memantau *bandwidth* dan kecepatan jaringan secara ketat karena ketidakteraturan pada metrik tersebut sering kali menjadi indikator awal adanya serangan siber. Untuk menunjang hal ini, para analis menerapkan praktik *packet sniffing*, yaitu tindakan menangkap dan memeriksa paket data di seluruh jaringan guna memastikan komunikasi berjalan efektif dan aman.

## Model TCP/IP dan Model OSI

Model jaringan merupakan kerangka kerja konseptual yang digunakan untuk memvisualisasikan bagaimana data diatur, diformat, dan ditransmisikan melintasi jaringan. Bagi seorang analis keamanan, pemahaman mendalam tentang model TCP/IP dan OSI sangat penting karena membantu memetakan di lapisan mana sebuah gangguan, anomali, atau ancaman serangan siber sedang terjadi.


## Konsep Port dan Penanganan Lalu Lintas Jaringan
Dalam sistem operasi perangkat jaringan, port merupakan lokasi berbasis perangkat lunak yang mengatur pengiriman dan penerimaan data antarperangkat. Port berfungsi membagi lalu lintas jaringan ke dalam segmen-segmen tertentu berdasarkan layanan yang dijalankan antara dua perangkat. Analogi port mirip seperti nomor unit apartemen di sebuah gedung bertingkat; pengirim tidak hanya perlu mengetahui alamat gedung (alamat IP), tetapi juga harus mengetahui secara presisi unit apartemen yang dituju agar pesan sampai ke aplikasi yang tepat.

Nomor port umum yang sering digunakan antara lain:
*   **Port 20:** Digunakan untuk transfer berkas (*File Transfer Protocol* / FTP).
*   **Port 25:** Digunakan untuk perutean surat elektronik (*Simple Mail Transfer Protocol* / SMTP).
*   **Port 443:** Digunakan untuk komunikasi web yang aman dan terenkripsi (HTTPS).

## 4 Lapisan Model TCP/IP

### Network Access Layer
Lapisan ini menangani pembuatan paket data fisik dan transmisinya melintasi media transmisi jaringan. Network access layer mencakup komponen perangkat keras fisik, pengkabelan (*cables and wiring*), hub, modem, dan switch. Protokol penting yang beroperasi di lapisan ini adalah *Address Resolution Protocol* (ARP), yang memetakan alamat IP logis ke alamat fisik MAC untuk memfasilitasi komunikasi di jaringan lokal.

### Internet Layer
Lapisan internet bertanggung jawab memastikan paket data dikirim ke host tujuan, termasuk perangkat yang berada di jaringan berbeda. Lapisan ini menyematkan alamat IP pengirim dan penerima ke *header* paket data. Protokol utama di lapisan ini mencakup:
*   **Internet Protocol (IP):** Merutekan dan mengalamatkan paket data agar sampai ke jaringan tujuan yang benar.
*   **Internet Control Message Protocol (ICMP):** Berbagi informasi status dan pelaporan kesalahan jaringan, seperti paket yang hilang (*dropped packets*), masalah konektivitas, atau pengalihan router, yang sangat berguna untuk *troubleshooting*.

### Transport Layer
Lapisan transpor bertanggung jawab atas pengiriman data *end-to-end* antara dua sistem serta mengendalikan aliran lalu lintas (*traffic flow*) dan kontrol kesalahan (*error control*). Dua protokol transport utama adalah:
*   **Transmission Control Protocol (TCP):** Protokol berbasis koneksi (*connection-oriented*) yang andal, menyertakan nomor port tujuan di dalam header TCP, serta melakukan transmisi ulang terhadap data yang hilang atau rusak.
*   **User Datagram Protocol (UDP):** Protokol tanpa koneksi (*connectionless*) yang memprioritaskan kecepatan daripada keandalan, cocok untuk aplikasi *real-time* seperti *video streaming*.

### Application Layer
Lapisan aplikasi mendefinisikan aplikasi dan layanan internet yang dapat diakses pengguna serta mengatur bagaimana paket data berinteraksi dengan perangkat penerima. Protokol umum yang beroperasi di lapisan ini meliputi HTTP, SMTP, SSH, FTP, dan DNS.

## 7 Lapisan Model OSI (Open Systems Interconnection)

Model OSI menyediakan gambaran terperinci mengenai proses komunikasi data dalam 7 lapisan:
*   **Layer 7 - Application Layer:** Berinteraksi langsung dengan aplikasi pengguna akhir, seperti peramban web (menggunakan HTTP/HTTPS dan DNS) atau klien email (menggunakan SMTP).
*   **Layer 6 - Presentation Layer:** Menangani penerjemahan format data, kompresi, dan enkripsi jaringan (misalnya enkripsi SSL/TLS).
*   **Layer 5 - Session Layer:** Membuka, memelihara, dan mengakhiri sesi komunikasi antarperangkat, serta menetapkan titik pemeriksaan (*checkpoints*) untuk melanjutkan transfer jika koneksi terputus.
*   **Layer 4 - Transport Layer:** Mengelola segmentasi data besar menjadi bagian-bagian kecil, mengatur laju transfer (*flow control*), dan merakit kembali segmen di tempat tujuan menggunakan TCP atau UDP.
*   **Layer 3 - Network Layer:** Menerima *frame* dan merutekannya antarjaringan yang berbeda berdasarkan alamat IP.
*   **Layer 2 - Data Link Layer:** Mengatur pengiriman paket data di dalam satu jaringan lokal menggunakan alamat MAC melalui switch dan Network Interface Card (NIC).
*   **Layer 1 - Physical Layer:** Mengonversi paket data menjadi aliran biner (bit 0 dan 1) untuk ditransmisikan melalui kabel fisik, serat optik, atau gelombang radio.

## Perbandingan Model TCP/IP dan OSI
Meskipun keduanya membagi proses komunikasi ke dalam lapisan-lapisan standar, model TCP/IP merupakan bentuk penyederhanaan yang lebih praktis dari model OSI. Lapisan aplikasi pada model TCP/IP menggabungkan fungsi dari tiga lapisan teratas OSI (Application, Presentation, dan Session). Sementara itu, lapisan akses jaringan (*Network Access Layer*) pada TCP/IP mencakup fungsi dari Data Link Layer dan Physical Layer pada model OSI.

# Komunikasi Lapisan Jaringan dan Pengalamatan IP (Network Layer & IP Addressing)

Lapisan 3 dalam model OSI, yaitu *network layer*, bertanggung jawab untuk mengorganisasi pengalamatan (*addressing*) dan pengiriman paket data dari perangkat sumber (*host*) menuju perangkat tujuan melintasi berbagai jaringan di internet. Router memanfaatkan informasi pada *header* protokol internet (IP) untuk meneruskan paket dari satu router ke router berikutnya berdasarkan tabel perutean (*routing tables*). Istilah paket data sering disebut sebagai **IP packet** pada koneksi TCP, atau **datagram** pada koneksi UDP.

## Format Paket IPv4
Paket IPv4 terdiri dari dua bagian utama, yaitu *header* dan *data section*. Ukuran *header* IPv4 berkisar antara 20 hingga 60 byte, di mana 20 byte pertama merupakan informasi tetap (*fixed set*) dan sisanya (0 hingga 40 byte) berupa bidang opsi (*options*). Bagian *data* berisi pesan aktual yang ditransfer (seperti data halaman web atau teks email) dengan ukuran maksimal keseluruhan paket IPv4 mencapai 65.535 byte.

Bidang (*fields*) di dalam header IPv4 meliputi:
* **Version (VER):** Komponen 4-bit yang mengidentifikasi versi protokol yang digunakan (misalnya IPv4).
* **IP Header Length (HLEN / IHL):** Menunjukkan panjang *header* paket dan titik awal segmen data.
* **Type of Service (ToS):** Memberikan informasi prioritas agar router dapat menjaga *Quality of Service* (QoS) pada jaringan.
* **Total Length:** Mengomunikasikan panjang total seluruh paket IP (termasuk *header* dan *data*).
* **Identification:** Memberikan pengidentifikasi unik bagi seluruh fragmen dari paket asli agar dapat dirakit kembali di perangkat tujuan.
* **Flags:** Menginformasikan perangkat perutean apakah paket mengalami fragmentasi dan apakah masih ada fragmen lanjutan dalam transmisi.
* **Fragmentation Offset:** Memberi tahu router letak posisi fragmen di dalam paket aslinya.
* **Time to Live (TTL):** Penghitung (*counter*) batas masa hidup paket yang dikurangi satu setiap melewati router untuk mencegah perputaran paket tanpa henti. Jika nilai mencapai nol, paket akan dibuang dan router mengirimkan pesan galat *ICMP Time Exceeded* ke pengirim.
* **Protocol:** Menunjukkan protokol yang digunakan pada bagian data paket (misalnya TCP atau UDP).
* **Header Checksum:** Digunakan untuk mendeteksi kerusakan pada *header* IP selama transit; paket yang rusak akan langsung dibuang.
* **Source IP Address:** Alamat IPv4 milik perangkat pengirim.
* **Destination IP Address:** Alamat IPv4 milik perangkat tujuan.
* **Options:** Bidang opsional untuk menerapkan parameter keamanan khusus jika nilai HLEN lebih besar dari 5.

## Perbedaan IPv4 dan IPv6
Pertumbuhan pesat perangkat yang terhubung ke internet memicu terjadinya kehabisan alamat (*IPv4 address exhaustion*), yang kemudian melahirkan IPv6 sebagai solusinya.

* **Format dan Panjang Alamat:** IPv4 berukuran 32-bit (4 byte) dan ditulis dalam empat angka desimal yang dipisahkan oleh titik (rentang 0–255), menyediakan sekitar 4,3 miliar alamat. IPv6 berukuran 128-bit (16 byte) dan ditulis dalam delapan kelompok heksadesimal yang dipisahkan tanda titik dua, menyediakan hingga 340 *undecillion* alamat. Penulisan angka nol berurutan pada IPv6 dapat disingkat menggunakan titik dua ganda (`::`).
* **Struktur Header:** *Header* IPv6 jauh lebih sederhana dan efisien karena menghilangkan bidang *IHL*, *Identification*, dan *Flags*, serta memperkenalkan bidang baru bernama **Flow Label** untuk menandai paket yang membutuhkan penanganan khusus.
* **Keamanan dan Performa:** IPv6 menawarkan perutean yang lebih efisien serta meniadakan tabrakan alamat privat (*address collisions*) yang kerap terjadi pada IPv4.

## Alamat IP Publik vs. Pribadi dan Alamat MAC
Alamat IP berfungsi sebagai pengenal logis perangkat di internet. Alamat IP publik ditetapkan oleh ISP dan mewakili identitas seluruh perangkat di jaringan lokal saat berkomunikasi ke internet luar (seperti halnya satu alamat surat untuk seluruh penghuni rumah). Sebaliknya, alamat IP pribadi (*private IP*) hanya berlaku dan terlihat di dalam jaringan lokal internal agar antardevice dapat saling berkomunikasi secara privat.

Selain alamat IP, komunikasi jaringan memanfaatkan alamat fisik yang disebut **MAC Address** (*Media Access Control*). Alamat MAC adalah pengenal alfanumerik permanen pada setiap antarmuka fisik perangkat. Sakelar (*switch*) membaca alamat MAC tujuan dari bingkai data yang masuk dan menyimpannya di dalam tabel alamat MAC (*MAC address table*) untuk mengarahkan lalu lintas data secara tepat ke *port* tujuan.

# Glosarium Modul 1

*   **Bandwidth:** Kapasitas transmisi data maksimum melalui suatu jaringan, diukur dalam bit per detik (*bits per second*).
*   **Cloud computing:** Praktik menggunakan peladen jarak jauh (*remote servers*), aplikasi, dan layanan jaringan yang di-host di internet, bukan pada perangkat fisik lokal.
*   **Cloud network:** Kumpulan peladen atau komputer yang menyimpan sumber daya dan data di pusat data jarak jauh (*remote data centers*) yang dapat diakses melalui internet.
*   **Data packet:** Unit dasar informasi yang berpindah dari satu perangkat ke perangkat lain di dalam jaringan.
*   **Hub:** Perangkat jaringan yang menyiarkan (*broadcast*) informasi ke setiap perangkat di dalam jaringan.
*   **Internet Protocol (IP):** Kumpulan standar yang digunakan untuk merutekan dan mengalamatkan paket data saat berpindah antarperangkat di jaringan.
*   **Internet Protocol (IP) address:** Deretan karakter unik yang mengidentifikasi lokasi suatu perangkat di internet.
*   **Local Area Network (LAN):** Jaringan yang mencakup area kecil seperti gedung perkantoran, sekolah, atau rumah.
*   **Media Access Control (MAC) address:** Pengidentifikasi alfanumerik unik yang ditetapkan untuk setiap perangkat fisik pada jaringan.
*   **Modem:** Perangkat yang menghubungkan router ke internet dan membawa akses internet ke LAN.
*   **Network:** Sekelompok perangkat yang saling terhubung.
*   **Open Systems Interconnection (OSI) model:** Konsep standar yang menjelaskan tujuh lapisan yang digunakan komputer untuk berkomunikasi dan mengirim data melalui jaringan.
*   **Packet sniffing:** Praktik menangkap dan memeriksa paket data di seluruh jaringan.
*   **Port:** Lokasi berbasis perangkat lunak yang mengatur pengiriman dan penerimaan data antarperangkat pada jaringan.
*   **Router:** Perangkat jaringan yang menghubungkan beberapa jaringan secara bersama-sama.
*   **Speed:** Laju atau kecepatan saat perangkat mengirim dan menerima data, diukur dalam bit per detik (*bits per second*).
*   **Switch:** Perangkat yang membuat koneksi antarperangkat tertentu di jaringan dengan mengirim dan menerima data di antara perangkat-perangkat tersebut.
*   **TCP/IP model:** Kerangka kerja yang digunakan untuk memvisualisasikan bagaimana data diatur dan ditransmisikan di seluruh jaringan.
*   **Transmission Control Protocol (TCP):** Protokol komunikasi internet yang memungkinkan dua perangkat untuk membangun koneksi dan mengalirkan (*stream*) data.
*   **User Datagram Protocol (UDP):** Protokol tanpa koneksi (*connectionless*) yang tidak membangun koneksi antarperangkat sebelum melakukan transmisi.
*   **Wide Area Network (WAN):** Jaringan yang mencakup wilayah geografis yang luas seperti kota, negara bagian, atau negara.

---

[⬅️ Sebelumnya: Course 2 - Module 4](../../2.%20Play%20It%20Safe%20-%20Manage%20Security%20Risks/Module%204%20-%20Use%20playbooks%20to%20respond%20to%20incidents/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Network%20operations/README.md)

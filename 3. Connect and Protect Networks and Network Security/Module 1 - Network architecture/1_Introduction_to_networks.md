# Pengantar Jaringan Komputer (Struktur, Alamat, dan Jenis Jaringan)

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

Dalam hal skalabilitas, model utilitas elastis (*elastic utility model*) memungkinkan perusahaan hanya membayar kapasitas yang digunakan sesuai kebutuhan fluktuasi bisnis tanpa risiko kerugian akibat pembelian perangkat keras berlebih. Selain itu, penyesuaian keamanan dapat diterapkan secara instan melalui API atau konsol web CSP—seperti mengonfigurasi *Web Application Firewalls* (WAF), sistem deteksi/pencegahan intrusi (IDS/IPS), atau firewall L3/L4 untuk meningkatkan performa dan pertahanan jaringan secara cepat.
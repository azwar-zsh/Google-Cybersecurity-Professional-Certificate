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
# Analisis Paket Jaringan dan Packet Sniffer

## Struktur Paket Jaringan
Baik itu karyawan yang mengirim email biasa maupun aktor jahat yang mencoba mengeksfiltrasi data rahasia, setiap tindakan yang dilakukan pada jaringan pada dasarnya dapat diidentifikasi melalui pemeriksaan arus lalu lintas jaringan. Memahami komunikasi jaringan ini memberikan wawasan berharga tentang aktivitas yang terjadi di lingkungan sistem, sehingga Anda dapat lebih memahami situasi dan bertahan dari potensi ancaman.

Ketika data dikirim melalui jaringan, data tersebut dipecah menjadi bagian-bagian kecil yang disebut **paket**. Sama seperti amplop surat yang memiliki alamat tujuan dan isi surat di dalamnya, paket membawa informasi pengiriman yang digunakan untuk mengarahkannya ke tujuan yang benar. Informasi ini mencakup alamat IP pengirim dan penerima, jenis paket yang dikirim, dan masih banyak lagi.

Setiap paket jaringan umumnya terdiri dari tiga komponen utama:
* **Header**: Berisi informasi pengiriman seperti jenis protokol jaringan, *port* yang digunakan, serta alamat IP pengirim dan penerima. Komponen ini mirip dengan nama dan alamat yang tertulis di bagian luar amplop surat.
* **Payload**: Berisi data aktual atau pesan yang sedang dikirimkan. Ini adalah isi surat yang berada di dalam amplop.
* **Footer**: Menandakan akhir dari paket dan memastikan bahwa pengiriman data telah selesai.

Dalam *header*, terdapat dua konsep penting yang mengatur lalu lintas data:
* **Network Protocol**: Seperangkat aturan yang menentukan bagaimana data ditransmisikan antar perangkat dalam sebuah jaringan.
* **Port**: Lokasi logis (non-fisik) pada komputer yang mengatur transmisi data antar perangkat pada jaringan.

## Packet Sniffer dan Packet Capture (Pcap)
Paket jaringan tidak terlihat oleh mata manusia, tetapi dapat ditangkap dan dianalisis menggunakan alat yang disebut **packet sniffer** (atau *network protocol analyzer*). 

* **Packet Sniffer**: Alat yang dirancang khusus untuk menangkap dan menganalisis lalu lintas data dalam jaringan. Sebagai analis keamanan, Anda akan menggunakan *packet sniffer* untuk memeriksa paket guna mencari *Indicators of Compromise* (IoC) atau tanda-tanda ancaman.
* **Packet Capture (Pcap)**: File yang berisi kumpulan paket data yang telah dicegat dari sebuah antarmuka (*interface*) atau jaringan. Melalui penangkapan paket, kita dapat mengambil "foto" atau rekaman detail dari paket yang melintas di jaringan. Konsepnya mirip seperti mencegat dan membuka amplop surat untuk melihat isinya.

## Manfaat dalam Investigasi Insiden
Tangkapan paket (*packet captures*) sangat berguna dan krusial selama penyelidikan insiden keamanan. Dengan memiliki akses ke komunikasi yang terjadi antar perangkat di jaringan, Anda dapat mengamati interaksi jaringan secara langsung dan mulai membangun alur cerita untuk menentukan apa yang sebenarnya terjadi di balik sebuah insiden.

## Dari Penangkapan ke Analisis
Jika penangkapan paket (*packet capture*) diibaratkan seperti mencegat amplop di surat, maka **analisis paket** (*packet analysis*) adalah seperti membaca surat di dalam amplop tersebut. Analisis paket membantu kita menafsirkan dan memahami komunikasi jaringan yang terjadi antar perangkat.

## Tantangan dalam Analisis Paket
Seperti yang sudah diketahui, jaringan itu sangat "berisik". Ada sejumlah besar komunikasi yang terjadi antara perangkat pada waktu tertentu. Karena itu, sebuah file penangkapan paket (*packet capture*) dapat berisi volume komunikasi jaringan yang sangat besar, sehingga proses analisis menjadi menantang dan memakan waktu.

Sebagai profesional keamanan, Anda akan bekerja melawan waktu untuk melindungi jaringan dan sistem komputer dari potensi serangan. Anda dapat menganalisis bukti jaringan dalam bentuk penangkapan paket untuk mengidentifikasi **Indicators of Compromise (IoC)**.

## Pentingnya Kemampuan Filtering
Memiliki kemampuan untuk menyaring (*filter*) lalu lintas jaringan menggunakan *packet sniffer* guna mengumpulkan informasi yang relevan adalah keterampilan penting yang harus dimiliki oleh setiap analis keamanan.

Sebagai contoh, katakanlah Anda ditugaskan menganalisis sebuah file penangkapan paket untuk menemukan indikasi pemindahan data yang tidak sah (*unauthorized data transfer*). Bagaimana Anda akan melakukannya?

Menggunakan alat penganalisis jaringan, Anda dapat menerapkan filter pada penangkapan paket untuk mengurutkan paket-paket tersebut. Ini dapat membantu Anda dengan cepat mengidentifikasi peristiwa yang terkait dengan pemindahan data tidak sah, seperti melihat adanya sejumlah besar data yang keluar dari database.

Ada banyak filter lain yang dapat Anda terapkan pada penangkapan paket untuk menemukan informasi yang Anda butuhkan guna mendukung penyelidikan secara efisien.

## Alat Penganalisis Jaringan Populer
Dua contoh alat penganalisis jaringan (*network analyzer*) yang paling umum digunakan adalah:

* **tcpdump**: Diakses melalui *command line*. Cocok untuk penggunaan cepat di terminal atau server tanpa GUI.
* **Wireshark**: Memiliki antarmuka pengguna grafis (GUI). Lebih visual dan interaktif untuk eksplorasi paket secara mendalam.

Kedua alat ini sangat berguna bagi analis keamanan, dan Anda akan segera memiliki kesempatan untuk menjelajahi keduanya.

## Struktur Paket Jaringan dan Header IP
Meskipun ada banyak alat (*tools*) berbeda yang tersedia untuk analisis jaringan, penting bagi seorang analis keamanan untuk mempelajari cara **membaca dan menganalisis paket secara manual**. Keterampilan ini memberikan pemahaman mendalam tentang apa yang sebenarnya terjadi di dalam lalu lintas jaringan.

## Komponen Penting: Header IP
Untuk membaca paket secara manual, mari kita periksa komponen paket yang sangat penting: **header IP**.

Sebagai pengingat, **model TCP/IP** adalah kerangka kerja yang digunakan untuk memvisualisasikan bagaimana data diatur dan dikirim melalui jaringan. Lapisan internet (*internet layer*) menerima dan mengirimkan paket untuk jaringan, dan ini juga merupakan lapisan di mana **Internet Protocol (IP)** beroperasi sebagai dasar untuk semua komunikasi di internet. IP bertanggung jawab untuk memastikan paket mencapai tujuan mereka.

Internet Protocol beroperasi seperti kurir surat yang mengirimkan amplop. Alih-alih menggunakan informasi pengiriman pada amplop, Internet Protocol menggunakan informasi yang ditemukan di **header paket**, seperti alamat IP. Kemudian menentukan rute terbaik yang tersedia untuk paket diambil, sehingga data dapat dikirim dan diterima antar *host*.

## Versi Internet Protocol: IPv4 dan IPv6
Paket IP berisi header yang memuat bidang data penting untuk transfer data ke tujuan yang dimaksudkan. Perlu dicatat bahwa **protokol yang berbeda menggunakan header yang berbeda**.

Ada dua versi berbeda dari Internet Protocol:
* **IPv4**: Dianggap sebagai dasar komunikasi internet dan masih yang paling banyak digunakan saat ini.
* **IPv6**: Versi terbaru dari Internet Protocol.

Header IPv4 dan IPv6 berbeda, tetapi mereka berisi bidang serupa dengan nama yang berbeda. Karena IPv4 masih yang paling umum digunakan, kita akan fokus memeriksa bidang header IPv4.

## Bidang-Bidang dalam Header IPv4

### Version dan IHL
* **Version**: Menentukan versi IP mana yang digunakan (IPv4 atau IPv6). Mengacu pada analogi surat, bidang ini seperti kelas surat yang berbeda (prioritas, ekspres, atau reguler).
* **IHL (Internet Header Length)**: Menentukan panjang header IP ditambah opsi apa pun.

### ToS dan Total Length
* **ToS (Type of Service)**: Memberi tahu apakah paket tertentu harus diperlakukan dengan perawatan yang berbeda. Ini seperti stiker "fragile" pada paket yang dikirim.
* **Total Length**: Mengidentifikasi panjang seluruh paket, termasuk header dan data. Ini dapat dibandingkan dengan dimensi dan berat amplop.

### Fragmentasi: Identification, Flags, dan Fragment Offset
Tiga bidang ini menangani informasi yang terkait dengan **fragmentasi**, yaitu ketika paket IP dipecah menjadi potongan-potongan, yang kemudian ditransmisikan melalui kabel dan dipasang kembali ketika mereka tiba di tujuan.

* **Identification, Flags, dan Fragment Offset** menentukan apakah fragmentasi telah digunakan dan bagaimana memasang kembali paket yang rusak dalam urutan yang benar. Ini mirip dengan bagaimana surat dapat melakukan perjalanan melalui beberapa rute (kotak surat, fasilitas pemrosesan, pesawat terbang, dan truk surat) sebelum mencapai tujuannya.

### TTL dan Protocol
* **TTL (Time to Live)**: Menentukan berapa lama paket dapat hidup sebelum dijatuhkan (*dropped*). Tanpa bidang ini, paket dapat berputar melalui *router* tanpa henti. TTL mirip dengan informasi pelacakan yang memberikan rincian tentang tanggal pengiriman amplop yang diharapkan.
* **Protocol**: Menentukan protokol yang digunakan dengan memberikan nilai yang sesuai. Misalnya, TCP diwakili oleh angka 6. Ini mirip dengan memasukkan nomor rumah di alamat pos.

### Alamat Sumber dan Tujuan
* **Source Address**: Menentukan alamat IP sumber.
* **Destination Address**: Menentukan alamat IP tujuan.

Ini sama seperti informasi kontak pengirim dan penerima yang ditemukan di amplop surat.

### Checksum dan Options
* **Header Checksum**: Menyimpan nilai yang disebut *checksum*, yang digunakan untuk menentukan apakah ada kesalahan yang terjadi di header.
* **Options**: Tidak diperlukan dan biasanya digunakan untuk pemecahan masalah jaringan daripada lalu lintas umum. Jika digunakan, panjang header meningkat. Ini seperti membeli asuransi pos untuk amplop.

### Data Paket
Akhirnya, di akhir header paket adalah tempat data paket berada, seperti teks dalam pesan email.


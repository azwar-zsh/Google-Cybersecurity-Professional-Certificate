# Module 2 - Network monitoring and analysis

## Tantangan Melindungi Komunikasi Jaringan
Di banyak organisasi modern, komunikasi jaringan melintasi berbagai infrastruktur di berbagai negara dan perangkat. Data sering kali dikirim dan disimpan kadang secara tidak sengaja di tempat yang kurang aman, seperti kotak masuk email pribadi atau platform penyimpanan *cloud* publik. Pengguna umumnya berasumsi bahwa data mereka dikirim dan disimpan dengan aman, dan merupakan tugas profesional keamanan seperti Anda untuk membantu melindungi komunikasi ini baik saat sedang berpindah (*in transit*) maupun saat disimpan (*at rest*). 

Selain menggunakan kontrol keamanan preventif seperti klasifikasi data dan enkripsi, salah satu cara proaktif untuk memantau dan melindungi aset adalah melalui **analisis lalu lintas jaringan** (*network traffic analysis*).

## Memahami Network Traffic dan Baseline
**Network traffic** (lalu lintas jaringan) adalah jumlah total data yang bergerak melintasi sebuah jaringan, sedangkan *network data* adalah data spesifik yang ditransmisikan antar perangkat. Pada organisasi multinasional besar, volume *network traffic* bisa sangat masif pada waktu tertentu, misalnya ketika ribuan karyawan mengirim dan menerima email secara bersamaan.

Dengan volume yang begitu besar, bagaimana cara membedakan perilaku normal dan aktivitas tidak biasa yang berpotensi menjadi insiden keamanan? 

Bayangkan Anda sedang berkendara ke tempat kerja. Anda sudah hafal pola lalu lintas normal, seperti kemacetan jam sibuk di pagi atau sore hari yang memang sudah diharapkan. Namun, jika Anda terjebak dalam kemacetan yang tidak terduga di luar jam sibuk, Anda akan langsung menyadari bahwa ada anomali, misalnya kecelakaan kendaraan yang menghalangi jalan. 

Lalu lintas jaringan bekerja dengan cara yang persis sama. Dengan memahami bagaimana data seharusnya mengalir di dalam jaringan, Anda dapat membangun pemahaman tentang **alur lalu lintas yang diharapkan** (*baseline*). Ketika Anda tahu seperti apa kondisi "normal", Anda akan dengan sangat mudah menemukan anomali atau ketidakwajaran yang memerlukan investigasi.

## Indikator Kompromi (IoC) dan Eksfiltrasi Data
Kita dapat mendeteksi anomali lalu lintas melalui pengamatan untuk menemukan **Indicators of Compromise (IoC)**. IoC adalah bukti yang dapat diamati (*observable evidence*) yang menunjukkan tanda-tanda potensi insiden keamanan.

Salah satu contoh ancaman yang bisa dideteksi melalui IoC adalah **unauthorized data transfer** (pemindahan data tidak sah atau eksfiltrasi data). Ini adalah transmisi data secara tidak sah dari dalam sistem ke luar. Penyerang menggunakan metode ini untuk mencuri atau membocorkan data sensitif seperti *username*, *password*, atau kekayaan intelektual (*intellectual property*).

Dengan mengamati *network traffic*, kita dapat mencari IoC yang mengarah pada eksfiltrasi data. Sebagai contoh, jika Anda melihat **volume besar lalu lintas keluar (*outbound traffic*)** yang secara tiba-tiba meninggalkan sebuah *host* atau server, ini adalah indikator kuat adanya pemindahan data tidak sah yang harus segera diselidiki lebih lanjut.

Memahami pola normal dan memantau *network traffic* untuk mencari ketidakkonsistenan adalah aspek yang sangat penting dan rutin dalam pekerjaan seorang profesional keamanan siber.

## Pentingnya Pemantauan Lalu Lintas Jaringan
Pemantauan lalu lintas jaringan (*network traffic monitoring*) adalah kemampuan krusial yang membantu profesional keamanan mendeteksi, mencegah, dan menanggapi serangan. Berdasarkan pengalaman di lapangan, memantau penyimpangan dari pola lalu lintas jaringan yang normal sering kali mengungkap ancaman yang tersembunyi. Penting untuk dicatat bahwa bahkan jika data yang dikirim sudah dienkripsi, pemantauan pola lalu lintas jaringan tetap sangat esensial untuk tujuan keamanan.

## Perspektif Penyerang: Anatomi Serangan Eksfiltrasi Data
Untuk memahami cara bertahan, kita perlu membedah serangan pemindahan data tidak sah (*unauthorized data transfer* atau eksfiltrasi data) dari sudut pandang penyerang. Serangan ini umumnya mengikuti beberapa tahapan:

* **Akses Awal (*Initial Access*)**: Penyerang harus mendapatkan pijakan awal di dalam jaringan. Ini sering kali dilakukan melalui serangan *social engineering* seperti *phishing*, di mana penyerang mengirim email dengan lampiran atau tautan berbahaya untuk menipu target agar menyerahkan kredensial mereka.
* **Gerakan Lateral (*Lateral Movement*)**: Setelah berhasil masuk, penyerang tidak langsung melarikan diri. Mereka melakukan *lateral movement* (bergerak menyamping di dalam jaringan) untuk menjelajahi sistem lain, memperluas akses, dan mempertahankan kehadiran mereka selama mungkin tanpa terdeteksi.
* **Identifikasi Aset**: Saat berputar di dalam jaringan, penyerang mencari lokasi seperti *network file shares*, situs intranet, atau repositori kode untuk mengidentifikasi aset berharga seperti kode sumber proprietari, Informasi Identitas Pribadi (PII), atau catatan keuangan.
* **Pengemasan Data**: Setelah data berharga ditemukan, penyerang mengumpulkan dan mengemasnya. Mereka sering kali mengompresi atau mengurangi ukuran data untuk menyembunyikan aktivitasnya dan melewati kontrol keamanan jaringan.
* **Eksfiltrasi (*Exfiltration*)**: Tahap akhir adalah memindahkan data keluar dari jaringan organisasi ke tangan penyerang. Ini bisa dilakukan dengan berbagai cara, misalnya mengirim data yang dicuri ke email pribadi mereka menggunakan akun email perusahaan yang telah dikompromikan.

## Perspektif Pertahanan: Mencegah dan Merespons
Organisasi dapat bertahan melawan serangan eksfiltrasi data dengan menerapkan strategi pertahanan berlapis:

* **Mencegah Akses Awal**: Lindungi jaringan dari upaya *phishing* dan akses tidak sah dengan mewajibkan penggunaan **Multi-Factor Authentication (MFA)** dan kontrol akses yang ketat.
* **Inventaris dan Perlindungan Aset**: Sesuai dengan kebijakan keamanan organisasi, semua aset harus dikatalogkan dengan baik dalam inventaris aset. Kontrol keamanan yang tepat kemudian harus diterapkan untuk melindungi aset-aset tersebut dari akses yang tidak sah.
* **Pemantauan Aktivitas yang Mencurigakan**: Penyerang yang berhasil menembus pertahanan awal bisa bersembunyi di dalam jaringan untuk sementara waktu. Tim keamanan harus secara aktif memantau jaringan untuk mengidentifikasi anomali, seperti percobaan *login* pengguna yang tiba-tiba berasal dari alamat IP asing atau di luar jaringan normal.
* **Mendeteksi dan Menghentikan Eksfiltrasi**: Jika serangan eksfiltrasi sedang berlangsung, tim keamanan harus mencari indikator pengumpulan data yang tidak biasa. Indikator ini meliputi: transfer file internal dalam ukuran besar, unggahan (*upload*) eksternal yang masif, dan penulisan file yang tidak terduga. 

## Alat Deteksi dan Respons
Untuk mendeteksi anomali tersebut, organisasi sangat mengandalkan alat **SIEM** (*Security Information and Event Management*). SIEM dapat mendeteksi pola aktivitas yang tidak biasa dan mengirimkan peringatan (*alerts*) kepada tim keamanan. 

Setelah peringatan dikirim, tim keamanan akan menyelidiki dan mengambil tindakan cepat untuk menghentikan serangan agar tidak berlanjut. Salah satu cara paling efektif untuk menghentikan eksfiltrasi yang sedang berlangsung adalah dengan memblokir alamat IP yang terkait dengan penyerang menggunakan aturan *firewall*.

Selain menggunakan SIEM untuk melihat log dan peringatan, pada tahap selanjutnya analis keamanan juga dapat memantau dan menganalisis komunikasi jaringan secara lebih mendalam dan *real-time* menggunakan alat yang disebut **packet sniffer**.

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


# Overview of tcpdump

## Apa itu tcpdump?
**Tcpdump** adalah *command-line network protocol analyzer*. Sebagai pengingat, *command-line interface* (CLI) adalah antarmuka pengguna berbasis teks yang menggunakan perintah untuk berinteraksi dengan komputer.

Tcpdump digunakan untuk menangkap lalu lintas jaringan. Lalu lintas ini dapat disimpan ke dalam file **packet capture (p-cap)**, yaitu file yang berisi paket data yang dicegat dari sebuah *interface* atau jaringan. File p-cap dapat diakses, dianalisis, atau dibagikan di lain waktu. Analis menggunakan tcpdump untuk berbagai keperluan, mulai dari *troubleshooting* masalah jaringan hingga mengidentifikasi aktivitas berbahaya. Tcpdump sudah terinstal secara *pre-installed* di banyak distribusi Linux dan juga dapat diinstal di sistem operasi berbasis Unix lainnya seperti macOS.

> **Catatan:** Umumnya lalu lintas jaringan terenkripsi, yang berarti data dikodekan dan tidak dapat dibaca. Menginspeksi paket jaringan mungkin memerlukan dekripsi data menggunakan *private keys* yang sesuai.

## Menangkap Paket dengan tcpdump
Seperti yang telah dipelajari sebelumnya, *root user* (atau *superuser*) di Linux memiliki hak istimewa tinggi untuk memodifikasi sistem, dan perintah `sudo` memberikan izin tinggi sementara kepada pengguna tertentu. Seperti banyak alat *packet sniffing* lainnya, Anda memerlukan hak akses tingkat administrator untuk menangkap lalu lintas jaringan menggunakan tcpdump. Artinya, Anda harus masuk sebagai *root user* atau memiliki kemampuan untuk menggunakan perintah `sudo`.

Berikut adalah uraian sintaks tcpdump untuk menangkap paket:

```bash
sudo tcpdump [-i interface] [option(s)] [expression(s)]
```

* Perintah `sudo tcpdump` mulai menjalankan tcpdump menggunakan izin tinggi sebagai sudo.
* Parameter `-i` menentukan *network interface* tempat lalu lintas jaringan akan ditangkap. Anda harus menentukan *network interface* untuk mulai menangkap paket. Misalnya, jika Anda menentukan `-i any`, Anda akan meng-*sniff* lalu lintas dari semua *network interfaces* di sistem.
* `option(s)` bersifat opsional dan memberikan kemampuan untuk mengubah eksekusi perintah. `expression(s)` adalah cara untuk lebih memfilter paket lalu lintas jaringan sehingga Anda dapat mengisolasi lalu lintas jaringan.

> **Catatan:** Sebelum Anda dapat mulai menangkap lalu lintas jaringan, Anda harus mengidentifikasi *network interface* mana yang akan digunakan untuk menangkap paket. Anda dapat menggunakan flag `-D` untuk menampilkan daftar *network interfaces* yang tersedia di sistem.

## Options (Flags)
Dengan tcpdump, Anda dapat menerapkan *options*, juga dikenal sebagai *flags*, di akhir perintah untuk memfilter lalu lintas jaringan. *Short options* disingkat dan direpresentasikan dengan tanda hubung dan satu karakter seperti `-i`. *Long options* dieja lengkap menggunakan tanda hubung ganda seperti `--interface`. Tcpdump memiliki lebih dari lima puluh *options* yang dapat Anda jelajahi melalui *manual page*. Berikut adalah beberapa *options* tcpdump esensial:

> **Catatan:** *Options* bersifat *case sensitive*. Misalnya, `-w` huruf kecil adalah *option* terpisah dengan penggunaan yang berbeda dari *option* dengan huruf besar `-W`.

> **Catatan:** *Options* tcpdump yang ditulis menggunakan *short options* dapat ditulis dengan atau tanpa spasi antara *option* dan nilainya. Misalnya, `sudo tcpdump -i any -c 3` dan `sudo tcpdump -iany -c3` adalah perintah yang setara.

### -w (Write)
Menggunakan flag `-w`, Anda dapat menulis atau menyimpan paket jaringan yang di-*sniff* ke file *packet capture* alih-alih hanya mencetaknya di terminal. Ini sangat berguna karena Anda dapat merujuk ke file yang disimpan ini untuk analisis nanti. Dalam perintah ini, tcpdump menangkap lalu lintas jaringan dari semua *network interfaces* dan menyimpannya ke file *packet capture* bernama `packetcapture.pcap`:

```bash
sudo tcpdump -i any -w packetcapture.pcap
```

### -r (Read)
Menggunakan flag `-r`, Anda dapat membaca file *packet capture* dengan menentukan nama file sebagai parameter. Berikut adalah contoh perintah tcpdump yang membaca file bernama `packetcapture.pcap`:

```bash
sudo tcpdump -r packetcapture.pcap
```

### -v (Verbose)
Seperti yang telah dipelajari, paket mengandung banyak informasi. Secara default, tcpdump tidak akan mencetak semua informasi paket. *Option* ini, yang merupakan singkatan dari *verbose*, memungkinkan Anda mengontrol seberapa banyak informasi paket yang ingin dicetak oleh tcpdump.

Ada tiga tingkat *verbosity* yang dapat Anda gunakan tergantung pada seberapa banyak informasi paket yang ingin dicetak oleh tcpdump. Tingkatannya adalah `-v`, `-vv`, dan `-vvv`. Tingkat *verbosity* meningkat dengan setiap penambahan `v`. *Option verbose* dapat membantu jika Anda mencari informasi paket seperti detail bidang *IP header* paket. Berikut adalah contoh perintah tcpdump yang membaca file `packetcapture.pcap` dengan *verbosity*:

```bash
sudo tcpdump -r packetcapture.pcap -v
```

### -c (Count)
*Option* `-c` adalah singkatan dari *count*. *Option* ini memungkinkan Anda mengontrol berapa banyak paket yang akan ditangkap oleh tcpdump. Misalnya, menentukan `-c 1` hanya akan mencetak satu paket tunggal, sedangkan `-c 10` mencetak 10 paket. Contoh ini memberitahu tcpdump untuk hanya menangkap tiga paket pertama yang di-*sniff* dari *network interface* mana pun:

```bash
sudo tcpdump -i any -c 3
```

### -n (Disable Name Resolution)
Secara default, tcpdump akan melakukan *name resolution*. Artinya, tcpdump secara otomatis mengonversi alamat IP menjadi nama. Ia juga akan me-*resolve* port ke layanan yang umumnya terkait yang menggunakan port tersebut. Ini bisa menjadi masalah karena tcpdump tidak selalu akurat dalam *name resolution*. Misalnya, tcpdump dapat menangkap lalu lintas dari port 80 dan secara otomatis menerjemahkan port 80 menjadi HTTP dalam output. Namun, ini menyesatkan karena port 80 tidak selalu menggunakan HTTP; bisa jadi menggunakan protokol lain.

Selain itu, *name resolution* menggunakan apa yang dikenal sebagai **reverse DNS lookup**. *Reverse DNS lookup* adalah *query* yang mencari nama domain yang terkait dengan alamat IP. Jika Anda melakukan *reverse DNS lookup* pada sistem penyerang, mereka mungkin diberi tahu bahwa Anda sedang menyelidiki mereka melalui catatan DNS mereka.

Menggunakan flag `-n` menonaktifkan pemetaan otomatis angka ke nama ini dan dianggap sebagai *best practice* saat meng-*sniff* atau menganalisis lalu lintas. Menggunakan `-n` tidak akan me-*resolve* *hostnames*, sedangkan `-nn` tidak akan me-*resolve* baik *hostnames* maupun port. Berikut adalah contoh perintah tcpdump yang membaca file `packetcapture.pcap` dengan *verbosity* dan menonaktifkan *name resolution*:

```bash
sudo tcpdump -r packetcapture.pcap -v -n
```

> **Pro tip:** Anda dapat menggabungkan *options* bersama-sama. Misalnya, `-v` dan `-n` dapat digabungkan menjadi `-vn`. Tetapi, jika sebuah *option* menerima parameter tepat setelahnya seperti `-c 1` atau `-r capture.pcap` maka Anda tidak dapat menggabungkan *options* lain ke dalamnya.

## Expressions (Filter)
Menggunakan *filter expressions* dalam perintah tcpdump juga bersifat opsional, tetapi mengetahui bagaimana dan kapan menggunakan *filter expressions* dapat membantu selama analisis paket. Ada banyak cara untuk menggunakan *filter expressions*.

Jika Anda ingin secara spesifik mencari lalu lintas jaringan berdasarkan protokol, Anda dapat menggunakan *filter expressions* untuk mengisolasi paket jaringan. Misalnya, Anda dapat memfilter untuk menemukan hanya lalu lintas IPv6 menggunakan *filter expression* `ip6`.

Anda juga dapat menggunakan *boolean operators* seperti `and`, `or`, atau `not` untuk lebih memfilter lalu lintas jaringan untuk alamat IP tertentu, port, dan lainnya. Contoh di bawah ini membaca file `packetcapture.pcap` dan menggabungkan dua ekspresi `ip` dan `port 80` menggunakan *boolean operator* `and`:

```bash
sudo tcpdump -r packetcapture.pcap -n 'ip and port 80'
```

> **Pro tip:** Anda dapat menggunakan tanda kutip tunggal atau ganda untuk memastikan bahwa tcpdump mengeksekusi semua ekspresi. Anda juga dapat menggunakan tanda kurung untuk mengelompokkan dan memprioritaskan ekspresi yang berbeda. Mengelompokkan ekspresi sangat membantu untuk perintah yang kompleks atau panjang. Misalnya, perintah `ip and (port 80 or port 443)` memberitahu tcpdump untuk memprioritaskan eksekusi filter yang tertutup dalam tanda kurung sebelum memfilter untuk IPv4.

## Menginterpretasikan Output
Setelah Anda menjalankan perintah untuk menangkap paket, tcpdump akan mencetak output perintah sebagai paket yang di-*sniff*. Dalam output, tcpdump mencetak satu baris teks untuk setiap paket dengan setiap baris dimulai dengan *timestamp*. Berikut adalah contoh perintah dan output untuk satu paket TCP:

```bash
sudo tcpdump -i any -v -c 1
```

Perintah ini memberitahu tcpdump untuk menangkap paket pada *network interface* `-i any`. *Option* `-v` mencetak paket dengan informasi terperinci dan *option* `-c 1` mencetak hanya satu paket. Berikut adalah interpretasi dari output perintah ini:

* **Timestamp**: Output dimulai dengan *timestamp*, yang dimulai dengan jam, menit, detik, dan fraksi detik.
* **Source IP**: Asal paket diberikan oleh alamat IP sumbernya.
* **Source port**: Nomor port ini adalah tempat paket berasal.
* **Destination IP**: Alamat IP tujuan adalah tempat paket sedang ditransmisikan.
* **Destination port**: Nomor port ini adalah tempat paket sedang ditransmisikan.

Sisa output berisi detail koneksi TCP termasuk *flags* dan *sequence number*. Informasi *options* adalah informasi paket tambahan yang telah disediakan oleh *option* `-v`.

# Glosarium Module 2

* **Command and control (C2)**: Teknik yang digunakan oleh aktor jahat (*malicious actors*) untuk mempertahankan jalur komunikasi dengan sistem yang telah berhasil mereka kompromikan.
* **Command-line interface (CLI)**: Antarmuka pengguna berbasis teks yang menggunakan perintah ketikan (*commands*) untuk berinteraksi dengan sistem operasi komputer.
* **Data exfiltration**: Transmisi atau pemindahan data secara tidak sah (*unauthorized*) dari dalam sebuah sistem atau jaringan ke luar (sering disebut sebagai eksfiltrasi data).
* **Data packet**: Unit dasar informasi yang dipecah dan berpindah dari satu perangkat ke perangkat lain di dalam sebuah jaringan.
* **Indicators of compromise (IoC)**: Bukti yang dapat diamati (*observable evidence*) pada jaringan atau sistem yang menunjukkan tanda-tanda potensi insiden atau pelanggaran keamanan.
* **Internet Protocol (IP)**: Seperangkat standar dan aturan yang digunakan untuk merutekan serta mengalamati paket data saat berpindah antar perangkat dalam sebuah jaringan.
* **Intrusion detection systems (IDS)**: Aplikasi atau sistem yang memantau aktivitas jaringan dan sistem, lalu memberikan peringatan (*alerts*) kepada personel keamanan jika mendeteksi kemungkinan intrusi.
* **Media Access Control (MAC) Address**: Pengenal alfanumerik unik yang secara fisik ditetapkan oleh pabrikan untuk setiap perangkat keras (*hardware*) jaringan.
* **National Institute of Standards and Technology (NIST) Incident Response Lifecycle**: Kerangka kerja respons insiden dari NIST yang terdiri dari empat fase: Persiapan (*Preparation*); Deteksi dan Analisis (*Detection and Analysis*); Penahanan, Pemberantasan, dan Pemulihan (*Containment, Eradication and Recovery*); serta Aktivitas Pasca-insiden (*Post-incident activity*).
* **Network data**: Data spesifik atau muatan yang sedang ditransmisikan antar perangkat di dalam sebuah jaringan.
* **Network protocol analyzer (packet sniffer)**: Alat perangkat lunak yang dirancang khusus untuk menangkap (*capture*) dan menganalisis lalu lintas data yang melintas dalam sebuah jaringan.
* **Network traffic**: Jumlah total atau volume data yang bergerak melintasi sebuah jaringan pada waktu tertentu.
* **Network Interface Card (NIC)**: Komponen perangkat keras (*hardware*) yang memungkinkan komputer atau perangkat untuk terhubung ke sebuah jaringan.
* **Packet capture (p-cap)**: File hasil tangkapan yang berisi kumpulan paket data yang berhasil dicegat dari sebuah antarmuka (*interface*) atau jaringan untuk keperluan analisis.
* **Packet sniffing**: Praktik atau proses menangkap dan memeriksa paket data yang sedang melintas di seluruh jaringan.
* **Playbook**: Buku pedoman atau manual yang memberikan rincian instruksi langkah demi langkah tentang tindakan operasional spesifik yang harus diambil saat menghadapi skenario keamanan tertentu.
* **Root user (or superuser)**: Pengguna dengan hak akses istimewa (*elevated privileges*) tertinggi yang memiliki kendali penuh untuk memodifikasi sistem (umumnya di lingkungan Linux/Unix).
* **Sudo**: Perintah di lingkungan Linux/Unix yang memberikan izin tingkat tinggi (*elevated permissions*) secara sementara kepada pengguna tertentu untuk menjalankan tugas administratif tanpa harus masuk sebagai *root*.
* **tcpdump**: Alat penganalisis protokol jaringan berbasis baris perintah (*command-line*) yang sangat kuat untuk menangkap dan memfilter komunikasi jaringan.
* **Wireshark**: Alat penganalisis protokol jaringan *open-source* populer yang memiliki antarmuka pengguna grafis (GUI) untuk analisis dan visualisasi paket secara mendalam.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Introduction%20to%20detection%20and%20incident%20response/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Incident%20investigation%20and%20response/README.md)

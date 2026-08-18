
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


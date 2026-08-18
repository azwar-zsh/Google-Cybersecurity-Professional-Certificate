# Symmetric dan Asymmetric Encryption

## Jenis-Jenis Enkripsi
Ada dua jenis utama enkripsi yang perlu Anda pahami:

**Symmetric encryption** adalah penggunaan satu *secret key* tunggal untuk bertukar informasi. Karena hanya menggunakan satu kunci untuk enkripsi dan dekripsi, pengirim dan penerima harus sama-sama mengetahui *secret key* tersebut untuk mengunci atau membuka *cipher*.

**Asymmetric encryption** adalah penggunaan pasangan *public key* dan *private key* untuk enkripsi dan dekripsi data. Sistem ini menggunakan dua kunci terpisah: *public key* digunakan untuk mengenkripsi data, dan *private key* digunakan untuk mendekripsinya. *Private key* hanya diberikan kepada pengguna yang memiliki akses terotorisasi.

## Pentingnya Key Length
*Cipher* rentan terhadap *brute force attacks*, yang menggunakan proses coba-coba (*trial and error*) untuk menemukan informasi privat. Taktik ini adalah ekuivalen digital dari mencoba setiap nomor pada kunci kombinasi untuk menemukan yang benar. Dalam enkripsi modern, **key length yang lebih panjang dianggap lebih aman** karena berarti lebih banyak kemungkinan yang harus dicoba penyerang untuk membuka *cipher*.

Satu kelemahan dari *encryption keys* yang panjang adalah waktu pemrosesan yang lebih lambat. Meskipun *key length* yang pendek umumnya kurang aman, mereka jauh lebih cepat untuk dikomputasi. Menyediakan komunikasi data yang cepat secara online sambil tetap menjaga keamanan informasi adalah sebuah *balancing act* yang rumit.

## Algoritma yang Disetujui (Approved Algorithms)
Banyak aplikasi web menggunakan kombinasi *symmetric* dan *asymmetric encryption*. Inilah cara mereka menyeimbangkan pengalaman pengguna dengan perlindungan informasi. Sebagai seorang analis, Anda harus mengetahui algoritma yang paling banyak digunakan.

### Algoritma Simetris

**Triple DES (3DES)** dikenal sebagai *block cipher* karena cara ia mengubah *plaintext* menjadi *ciphertext* dalam bentuk "blok." Asal-usulnya dapat ditelusuri kembali ke Data Encryption Standard (DES), yang dikembangkan pada awal 1970-an. DES adalah salah satu algoritma enkripsi simetris paling awal yang menghasilkan kunci 64-bit, meskipun hanya 56 bit yang digunakan untuk enkripsi. Sebuah *bit* adalah unit pengukuran data terkecil pada komputer. Triple DES menerapkan algoritma DES tiga kali, menggunakan tiga kunci 56-bit yang berbeda. Ini menghasilkan *effective key length* sebesar 168 bit. Meskipun kuncinya lebih panjang, banyak organisasi mulai meninggalkan Triple DES karena keterbatasan jumlah data yang dapat dienkripsi. Namun, Triple DES kemungkinan akan tetap digunakan untuk tujuan *backwards compatibility*.

**Advanced Encryption Standard (AES)** adalah salah satu algoritma simetris paling aman saat ini. AES menghasilkan kunci berukuran 128, 192, atau 256 bit. Kunci kriptografi berukuran ini dianggap aman dari *brute force attacks*. Diperkirakan bahwa melakukan *brute force* pada kunci AES 128-bit bisa memakan waktu miliaran tahun bagi komputer modern!

### Algoritma Asimetris

**Rivest Shamir Adleman (RSA)** dinamai berdasarkan tiga penciptanya yang mengembangkannya saat berada di Massachusetts Institute of Technology (MIT). RSA adalah salah satu algoritma enkripsi asimetris pertama yang menghasilkan pasangan *public key* dan *private key*. Algoritma asimetris seperti RSA menghasilkan *key length* yang bahkan lebih panjang. Sebagian, ini karena fungsi-fungsi ini membuat dua kunci. Ukuran kunci RSA adalah 1.024, 2.048, atau 4.096 bit. RSA utamanya digunakan untuk melindungi data yang sangat sensitif.

**Digital Signature Algorithm (DSA)** adalah algoritma asimetris standar yang diperkenalkan oleh NIST pada awal 1990-an. DSA juga menghasilkan *key length* sebesar 2.048 bit. Algoritma ini banyak digunakan saat ini sebagai pelengkap RSA dalam *public key infrastructure*.

## Generating Keys
Algoritma-algoritma ini harus diimplementasikan ketika sebuah organisasi memilih salah satunya untuk melindungi data mereka. Salah satu cara melakukannya adalah menggunakan **OpenSSL**, yang merupakan *open-source command line tool* yang dapat digunakan untuk menghasilkan *public key* dan *private key*. OpenSSL umumnya digunakan oleh komputer untuk memverifikasi *digital certificates* yang dipertukarkan sebagai bagian dari *public key infrastructure*.

> **Catatan:** OpenSSL hanyalah satu opsi. Ada berbagai opsi lain yang tersedia yang dapat menghasilkan kunci dengan algoritma-algoritma umum ini.

Pada awal 2014, OpenSSL mengungkapkan sebuah kerentanan yang dikenal sebagai **Heartbleed bug**, yang mengekspos data sensitif di memori situs web dan aplikasi. Meskipun versi OpenSSL yang belum di-*patch* masih tersedia, Heartbleed bug telah di-*patch* pada tahun yang sama (2014). Banyak bisnis saat ini menggunakan versi OpenSSL yang aman untuk menghasilkan *public key* dan *private key*, menunjukkan pentingnya menggunakan *software* yang selalu diperbarui.

## Obscurity is Not Security
Dalam dunia kriptografi, sebuah *cipher* harus terbukti tidak dapat dipecahkan sebelum diklaim sebagai aman. Menurut **Kerckhoff's principle**, kriptografi harus dirancang sedemikian rupa sehingga semua detail dari sebuah algoritma—kecuali *private key*—harus dapat diketahui tanpa mengorbankan keamanannya. Sebagai contoh, Anda dapat mengakses semua detail tentang cara kerja enkripsi AES secara online, namun ia tetap tidak dapat dipecahkan.

Kadang-kadang, organisasi mengimplementasikan algoritma enkripsi kustom mereka sendiri. Ada beberapa kasus di mana sistem kriptografi rahasia tersebut dengan cepat dipecahkan setelah dipublikasikan.

> **Pro tip:** Sebuah sistem kriptografi tidak boleh dianggap aman jika ia membutuhkan kerahasiaan tentang cara kerjanya.

## Enkripsi Ada di Mana-Mana
Perusahaan menggunakan kedua jenis enkripsi, simetris dan asimetris. Mereka sering bekerja sebagai satu tim, menyeimbangkan keamanan dengan pengalaman pengguna.

Sebagai contoh, situs web cenderung menggunakan *asymmetric encryption* untuk mengamankan blok-blok kecil data yang penting. *Username* dan *password* sering diamankan dengan *asymmetric encryption* saat memproses permintaan *login*. Setelah pengguna mendapatkan akses, sisa sesi web mereka sering beralih menggunakan *symmetric encryption* karena kecepatannya.

Menggunakan enkripsi data seperti ini semakin diwajibkan oleh hukum. Regulasi seperti **Federal Information Processing Standards (FIPS 140-3)** dan **General Data Protection Regulation (GDPR)** menguraikan bagaimana data harus dikumpulkan, digunakan, dan ditangani. Mencapai *compliance* dengan regulasi-regulasi ini sangat penting untuk mendemonstrasikan kepada mitra bisnis dan pemerintah bahwa data pelanggan ditangani secara bertanggung jawab.

## Asal-Usul Hashing
Hash functions telah ada sejak awal era komputasi. Awalnya, mereka dibuat sebagai cara untuk mencari data dengan cepat. Sejak awal, algoritma-algoritma ini dirancang untuk merepresentasikan data berukuran apa pun sebagai nilai kecil berukuran tetap, yang disebut **digest**. Dengan menggunakan **hash table**, yaitu struktur data yang digunakan untuk menyimpan dan mereferensikan hash values, nilai-nilai kecil ini menjadi cara yang lebih aman dan efisien bagi komputer untuk mereferensikan data.

Salah satu hash function paling awal adalah **Message Digest 5**, yang lebih dikenal sebagai **MD5**. Profesor Ronald Rivest dari Massachusetts Institute of Technology (MIT) mengembangkan MD5 pada awal 1990-an sebagai cara untuk memverifikasi bahwa file yang dikirim melalui jaringan cocok dengan file sumbernya.

Baik digunakan untuk mengonversi satu email atau source code sebuah aplikasi, MD5 bekerja dengan mengonversi data menjadi nilai **128-bit**. Sebuah *bit* adalah unit pengukuran data terkecil pada komputer, yang bisa berupa 0 atau 1. Dalam hash table, ini muncul sebagai string sepanjang 32 karakter. Mengubah apa pun di file sumber akan menghasilkan hash value yang sepenuhnya baru.

Secara umum, semakin panjang hash value, semakin aman ia. Tidak lama setelah MD5 dibuat, para praktisi keamanan menemukan bahwa digest 128-bit menghasilkan kerentanan besar.

## Hash Collisions
Salah satu kelemahan MD5 ternyata merupakan karakteristik dari semua hash functions. Algoritma hash memetakan input apa pun, terlepas dari panjangnya, menjadi nilai berukuran tetap yang terdiri dari huruf dan angka. Apa masalahnya dengan itu? Meskipun ada jumlah input yang tak terbatas, hanya ada set output yang terbatas!

Nilai MD5 terbatas pada 32 karakter. Karena ukuran output yang terbatas, algoritma ini dianggap rentan terhadap **hash collision**, yaitu situasi di mana input yang berbeda menghasilkan hash value yang sama. Karena hash digunakan untuk autentikasi, hash collision mirip dengan menyalin identitas seseorang. Penyerang dapat melakukan **collision attacks** untuk secara curang menyamar sebagai data yang autentik.

## Next-Generation Hashing: SHA
Untuk menghindari risiko hash collisions, dibutuhkan fungsi-fungsi yang menghasilkan nilai lebih panjang. Kelemahan MD5 membuka jalan bagi kelompok fungsi baru yang dikenal sebagai **Secure Hashing Algorithms**, atau **SHA**.

National Institute of Standards and Technology (NIST) menyetujui masing-masing algoritma ini. Angka di samping setiap fungsi SHA menunjukkan ukuran hash value-nya dalam bit. Kecuali **SHA-1**, yang menghasilkan digest 160-bit, algoritma-algoritma ini dianggap tahan terhadap collision. Namun, itu tidak membuat mereka kebal terhadap eksploitasi lainnya.

Lima fungsi yang membentuk keluarga algoritma SHA adalah:
* SHA-1
* SHA-224
* SHA-256
* SHA-384
* SHA-512

## Penyimpanan Password yang Aman
Password biasanya disimpan dalam database di mana mereka dipetakan ke sebuah username. Server menerima permintaan autentikasi yang berisi kredensial yang diberikan oleh pengguna. Server kemudian mencari username tersebut di database dan membandingkannya dengan password yang diberikan, lalu memverifikasi bahwa keduanya cocok sebelum memberikan akses.

Ini adalah sistem yang aman, kecuali jika penyerang berhasil mendapatkan akses ke database pengguna. Jika password disimpan dalam bentuk plaintext, maka penyerang dapat mencuri informasi tersebut dan menggunakannya untuk mengakses sumber daya perusahaan. Hashing menambahkan lapisan keamanan tambahan. Karena hash values tidak dapat dibalik (*reversed*), penyerang tidak akan mampu mencuri kredensial login seseorang bahkan jika mereka berhasil mengakses database.

## Rainbow Tables
**Rainbow table** adalah file berisi hash values yang telah dibuat sebelumnya beserta plaintext yang terkait dengannya. Mereka seperti kamus untuk password lemah. Penyerang yang mampu mendapatkan database password sebuah organisasi dapat menggunakan rainbow table untuk membandingkannya dengan semua kemungkinan nilai.

## Salting
Fungsi dengan digest yang lebih besar lebih tahan terhadap serangan collision dan rainbow table. Namun, tidak ada kontrol keamanan yang sempurna.

**Salting** adalah pengaman tambahan yang digunakan untuk memperkuat hash functions. Sebuah **salt** adalah string karakter acak yang ditambahkan ke data sebelum data tersebut di-hash. Karakter tambahan ini menghasilkan hash value yang lebih unik, membuat data yang di-salt tahan terhadap serangan rainbow table.

Sebagai contoh, sebuah database yang berisi password mungkin memiliki beberapa entri hash untuk password "password". Jika password-password tersebut semuanya di-salt, setiap entri akan sepenuhnya berbeda. Itu berarti penyerang yang menggunakan rainbow table tidak akan mampu menemukan nilai yang cocok untuk "password" di database tersebut.

Untuk alasan ini, salting menjadi semakin umum digunakan saat menyimpan password dan jenis data sensitif lainnya. Panjang dan keunikan sebuah salt sangat penting. Mirip dengan hash values, semakin panjang dan kompleks sebuah salt, semakin sulit ia untuk dipecahkan.


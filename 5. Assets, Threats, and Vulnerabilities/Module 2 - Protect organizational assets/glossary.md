# Gloarium Modul 2

* **Access controls**: Kontrol keamanan yang mengelola akses, otorisasi (*authorization*), dan akuntabilitas (*accountability*) atas sebuah informasi.
* **Algorithm**: Serangkaian aturan atau langkah logis yang digunakan untuk memecahkan masalah atau memproses data.
* **Application programming interface (API) token**: Blok kode terenkripsi kecil yang berisi informasi tentang pengguna dan izin aksesnya, digunakan untuk memverifikasi akses antar aplikasi tanpa membagikan *password*.
* **Asymmetric encryption**: Enkripsi asimetris; penggunaan sepasang kunci, yaitu *public key* (kunci publik) dan *private key* (kunci privat), untuk proses enkripsi dan dekripsi data.
* **Basic auth**: Autentikasi dasar; teknologi atau protokol yang digunakan untuk memvalidasi permintaan akses pengguna ke sebuah server (biasanya menggunakan *username* dan *password* yang dikirim melalui jaringan).
* **Bit**: Unit pengukuran data terkecil pada komputer (bernilai 0 atau 1).
* **Brute force attack**: Serangan *brute force*; metode coba-coba (*trial and error*) yang digunakan penyerang untuk menebak dan menemukan informasi privat seperti *password* atau kunci enkripsi.
* **Cipher**: Algoritma khusus yang digunakan untuk mengenkripsi informasi (mengubah *plaintext* menjadi *ciphertext*).
* **Cryptographic key**: Kunci kriptografi; mekanisme atau deretan karakter yang digunakan untuk mendekripsi *ciphertext* kembali menjadi data aslinya.
* **Cryptography**: Kriptografi; proses mengubah informasi menjadi bentuk yang tidak dapat dipahami oleh pembaca yang tidak berwenang (*unintended readers*).
* **Data custodian**: Penjaga data; siapa pun atau sistem apa pun yang bertanggung jawab atas penanganan, pengangkutan, dan penyimpanan informasi yang aman secara teknis.
* **Data owner**: Pemilik data; orang atau pihak yang memiliki wewenang untuk memutuskan siapa yang dapat mengakses, mengedit, menggunakan, atau menghancurkan informasi mereka.
* **Digital certificate**: Sertifikat digital; file elektronik yang memverifikasi identitas pemegang *public key* dan digunakan untuk membangun kepercayaan dalam pertukaran data online.
* **Encryption**: Enkripsi; proses mengubah data dari format yang dapat dibaca (*plaintext*) menjadi format yang terkodekan dan tidak dapat dibaca (*ciphertext*).
* **Hash collision**: Tabrakan *hash*; kondisi di mana dua input data yang berbeda secara tidak sengaja menghasilkan nilai *hash* (output) yang sama persis.
* **Hash function**: Fungsi *hash*; algoritma satu arah yang memproses data input dan menghasilkan kode unik yang tidak dapat didekripsi kembali ke bentuk aslinya.
* **Hash table**: Tabel *hash*; struktur data yang digunakan untuk menyimpan, mengelola, dan mereferensikan nilai-nilai *hash*.
* **Identity and access management (IAM)**: Kumpulan proses dan teknologi yang membantu organisasi mengelola identitas digital dan hak akses pengguna di dalam lingkungan IT mereka.
* **Information privacy**: Privasi informasi; perlindungan atas data pribadi dari akses, penggunaan, atau distribusi yang tidak sah (*unauthorized*).
* **Multi-factor authentication (MFA)**: Autentikasi multi-faktor; tindakan keamanan yang mengharuskan pengguna memverifikasi identitas mereka menggunakan dua atau lebih cara (faktor) sebelum diberikan akses ke sistem.
* **Non-repudiation**: Non-repudiasi; konsep jaminan bahwa keaslian dan asal-usul suatu informasi tidak dapat disangkal oleh pengirim atau pembuatnya.
* **OAuth**: Protokol otorisasi standar terbuka (*open-standard*) yang memungkinkan aplikasi pihak ketiga untuk berbagi akses yang ditunjuk menggunakan *API token* tanpa harus membagikan kredensial *login* utama.
* **Payment Card Industry Data Security Standards (PCI DSS)**: Standar keamanan data yang dibentuk oleh organisasi besar di industri keuangan untuk mengamankan transaksi kartu kredit dan debit dari pencurian data dan penipuan.
* **Personally identifiable information (PII)**: Informasi identitas pribadi; data apa pun yang dapat digunakan untuk mengidentifikasi, menyimpulkan identitas, atau melacak seorang individu.
* **Principle of least privilege**: Prinsip hak istimewa terendah; konsep keamanan yang mewajibkan pengguna atau sistem hanya diberikan tingkat akses dan otorisasi minimum yang mutlak diperlukan untuk menyelesaikan tugas mereka.
* **Protected health information (PHI)**: Informasi kesehatan yang dilindungi; data yang berkaitan dengan kondisi kesehatan fisik atau mental seseorang di masa lalu, sekarang, atau masa depan.
* **Public key infrastructure (PKI)**: Infrastruktur kunci publik; kerangka kerja enkripsi yang menggunakan sertifikat digital untuk mengamankan pertukaran informasi secara online dan membangun kepercayaan antar jaringan.
* **Rainbow table**: Tabel pelangi; file berisi kumpulan nilai *hash* yang telah dihitung sebelumnya beserta *plaintext*-nya, sering digunakan oleh penyerang untuk mencocokkan dan meretas *password*.
* **Salting**: Proses penambahan *salt* (deretan karakter acak) ke dalam data sebelum di-*hash* untuk memperkuat fungsi *hash* dan mencegah serangan *rainbow table*.
* **Security assessment**: Penilaian keamanan; pemeriksaan proaktif untuk menentukan seberapa tangguh implementasi keamanan saat ini dalam menghadapi berbagai ancaman.
* **Security audit**: Audit keamanan; tinjauan formal terhadap kontrol, kebijakan, dan prosedur keamanan organisasi untuk memastikan kepatuhan terhadap standar atau ekspektasi tertentu.
* **Security controls**: Kontrol keamanan; perlindungan atau tindakan pencegahan yang dirancang untuk mengurangi risiko keamanan spesifik.
* **Separation of duties**: Pemisahan tugas; prinsip keamanan yang memastikan bahwa tidak ada satu pengguna pun yang diberikan tingkat otorisasi yang memungkinkan mereka menyalahgunakan sistem (misalnya, memisahkan orang yang meminta pembelian dan orang yang menyetujui pembelian).
* **Session**: Sesi; urutan permintaan dan respons jaringan (seperti HTTP) yang terkait dengan pengguna yang sama selama mereka berinteraksi dengan sistem.
* **Session cookie**: *Cookie* sesi; token kecil yang digunakan situs web untuk memvalidasi sesi pengguna dan menentukan berapa lama sesi tersebut harus bertahan.
* **Session hijacking**: Pembajakan sesi; peristiwa di mana penyerang berhasil mencuri atau mendapatkan ID sesi pengguna yang sah untuk menyamar sebagai pengguna tersebut dan mengambil alih akses.
* **Session ID**: ID sesi; token unik yang diberikan sistem untuk mengidentifikasi pengguna dan perangkat mereka selama sesi akses berlangsung.
* **Single Sign-On (SSO)**: Teknologi autentikasi yang menggabungkan beberapa *login* dari berbagai aplikasi atau layanan menjadi satu kali proses *login* utama untuk meningkatkan kenyamanan dan keamanan.
* **Symmetric encryption**: Enkripsi simetris; penggunaan satu *secret key* (kunci rahasia) yang sama untuk proses enkripsi dan dekripsi data.
* **User provisioning**: Proses pembuatan, pemeliharaan, dan pengelolaan identitas digital serta hak akses pengguna dalam sebuah sistem.
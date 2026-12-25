# Module 2 - Protect organizational assets

## Principle of Least Privilege (PoLP)
**Principle of Least Privilege (PoLP)** atau prinsip hak istimewa terendah adalah konsep keamanan di mana seorang pengguna (*user*) hanya diberikan tingkat akses dan otorisasi minimum yang mutlak mereka butuhkan untuk menyelesaikan suatu tugas. Konsep ini adalah kontrol keamanan fundamental yang mendukung triad CIA (*Confidentiality, Integrity, Availability*) dan sangat efektif untuk mengurangi risiko insiden mahal seperti kebocoran data. PoLP bekerja dengan membatasi akses ke informasi sensitif, mengurangi peluang modifikasi atau kehilangan data yang tidak disengaja, serta mendukung pemantauan sistem. Prinsip ini juga berkaitan erat dengan *separation of duties* (pemisahan tugas), yang mencegah satu pengguna memiliki kontrol penuh atas fungsi bisnis yang kritis.

Untuk menerapkan PoLP, kita harus menentukan siapa penggunanya dan seberapa banyak akses yang mereka butuhkan terhadap sumber daya tertentu. Pengguna bisa berupa manusia (karyawan, pelanggan), perangkat, atau perangkat lunak. Secara umum, setiap pengguna harus memiliki akunnya sendiri yang dikelola dalam *directory service* organisasi. 

Beberapa jenis akun pengguna yang paling umum meliputi:
* **Guest accounts**: Diberikan kepada pengguna eksternal seperti klien atau kontraktor yang butuh akses ke jaringan internal.
* **User accounts**: Diberikan kepada staf berdasarkan tugas pekerjaan mereka.
* **Service accounts**: Diberikan kepada aplikasi atau perangkat lunak yang perlu berinteraksi dengan perangkat lunak lain di jaringan.
* **Privileged accounts**: Akun dengan izin tinggi atau akses administratif.

Menetapkan tingkat akses dasar (*baseline*) untuk setiap jenis akun adalah langkah awal yang baik, tetapi akses ini harus fleksibel. Misalnya, agen *customer support* hanya boleh mengakses data Anda saat mereka sedang membantu Anda, dan akses itu harus hilang saat mereka menangani pelanggan lain. Oleh karena itu, akun harus dipantau secara rutin. Jangan lupa, *password* yang aman juga memainkan peran penting dalam menjaga efektivitas PoLP.

### Auditing Account Privileges
Menetapkan akun yang tepat hanyalah langkah awal; melakukan audit secara berkala adalah kunci untuk menjaga sistem tetap aman. Ada tiga pendekatan umum dalam mengaudit akun:
* **Usage audits**: Tim keamanan meninjau sumber daya apa yang diakses oleh setiap akun dan apa yang dilakukan pengguna dengan sumber daya tersebut. Ini membantu mengidentifikasi izin yang tidak lagi digunakan dan bisa dicabut.
* **Privilege audits**: Seiring waktu, pengguna sering kali mengumpulkan lebih banyak akses daripada yang mereka butuhkan, sebuah masalah yang dikenal sebagai **privilege creep** (misalnya karena promosi atau pindah tim). Audit ini menilai apakah peran pengguna masih selaras dengan sumber daya yang bisa mereka akses.
* **Account change audits**: Memeriksa log dan catatan direktori untuk aktivitas mencurigakan, seperti beberapa upaya pergantian *password*, untuk memastikan semua perubahan akun dilakukan oleh pihak yang berwenang.

## The Data Lifecycle dan Data Governance
Data rentan terhadap ancaman baik saat sedang diam (*at rest*), digunakan (*in use*), maupun dalam perjalanan (*in transit*). Untuk memetakan kerentanan ini, tim keamanan menggunakan model yang disebut **data lifecycle** (siklus hidup data). Model ini memengaruhi bagaimana kebijakan keamanan dibuat dan teknologi apa yang digunakan agar informasi tetap dapat diakses namun aman. 

Secara umum, siklus hidup data memiliki lima tahapan yang menggambarkan bagaimana data mengalir di dalam organisasi sejak dibuat hingga tidak lagi berguna:
1. **Collect** (Pengumpulan)
2. **Store** (Penyimpanan)
3. **Use** (Penggunaan)
4. **Archive** (Pengarsipan)
5. **Destroy** (Pemusnahan)

Untuk mengelola data dalam jumlah besar secara terstruktur, organisasi menerapkan **data governance** (tata kelola data). Ini adalah serangkaian proses dan kebijakan yang menentukan bagaimana informasi dijaga privasi, keakuratan, ketersediaan, dan keamanannya sepanjang siklus hidupnya. Kebijakan tata kelola data biasanya membagi individu ke dalam peran-peran spesifik:
* **Data owner**: Orang yang memutuskan siapa yang dapat mengakses, mengedit, menggunakan, atau menghancurkan informasi mereka.
* **Data custodian**: Siapa pun (atau sistem apa pun) yang bertanggung jawab atas penanganan, pengangkutan, dan penyimpanan informasi yang aman. Sebagai profesional keamanan, Anda akan banyak berperan sebagai *data custodian* yang menjaga aturan privasi dan keamanan.
* **Data steward**: Orang atau kelompok yang memelihara dan menerapkan kebijakan tata kelola data yang telah ditetapkan oleh organisasi.

### Informasi yang Dilindungi Secara Hukum
Data bukan sekadar angka 1 dan 0; data mewakili pikiran, tindakan, dan pilihan pribadi seseorang. Karena pemilik data sering kali menghasilkan lebih banyak data daripada yang bisa mereka kelola, pemerintah membuat aturan untuk melindungi jenis informasi tertentu secara *default*:
* **PII (Personally Identifiable Information)**: Informasi apa pun yang dapat digunakan untuk menyimpulkan identitas individu, atau digunakan untuk menghubungi dan menemukan seseorang.
* **PHI (Protected Health Information)**: Informasi yang berkaitan dengan kondisi kesehatan fisik atau mental seseorang di masa lalu, sekarang, atau masa depan. Di AS ini diatur oleh HIPAA, sementara di Uni Eropa diatur oleh GDPR.
* **SPII (Sensitive PII)**: Jenis PII spesifik yang jatuh di bawah pedoman penanganan yang jauh lebih ketat. Ini adalah informasi yang hanya boleh diakses berdasarkan prinsip *need-to-know* (seperti nomor rekening bank atau kredensial login).

## Information Privacy vs Information Security
Meskipun sering digunakan secara bergantian, privasi dan keamanan memiliki fungsi yang berbeda namun saling melengkapi. **Information privacy** (privasi informasi) berfokus pada perlindungan dari akses dan distribusi data yang tidak sah, serta memberikan kontrol kepada orang-orang atas data pribadi mereka dan bagaimana data itu dibagikan. Sebaliknya, **Information security (InfoSec)** adalah praktik menjaga data di semua statusnya agar terhindar dari pengguna yang tidak sah. 

Singkatnya, privasi adalah tentang memberikan kendali kepada pengguna atas pilihan mereka, sementara keamanan adalah tentang melindungi pilihan dan informasi tersebut dari ancaman. Sebagai contoh, sebuah perusahaan ritel mungkin ingin mengumpulkan data usia dan lokasi pelanggan untuk pemasaran (privasi mengatur apakah pelanggan setuju atau memilih *opt-out*), sementara kontrol keamanan diterapkan untuk melindungi data yang sudah dikumpulkan tersebut dari kebocoran.

Isu privasi data mulai menarik banyak perhatian pada akhir 1990-an ketika perusahaan teknologi mulai menyimpan dan menggunakan riwayat pencarian pengguna untuk memberikan pengalaman belanja yang dipersonalisasi. Hal ini memicu percakapan global tentang hak organisasi untuk mengumpulkan data dan menyadari bahwa semakin banyak data yang dikumpulkan, semakin rentan data tersebut terhadap penyalahgunaan atau pencurian.

## Regulasi Privasi Utama dan Compliance
Organisasi diwajibkan untuk mematuhi hukum dan **regulations** (peraturan) yang ditetapkan oleh pemerintah atau otoritas untuk melindungi pengguna dari pengumpulan atau pembagian data tanpa persetujuan mereka. Tiga regulasi industri paling berpengaruh yang harus diketahui oleh setiap profesional keamanan adalah:

* **GDPR (General Data Protection Regulation)**: Separangkat aturan dari Uni Eropa (EU) yang memberikan kontrol penuh atas informasi pribadi kepada pemilik data (termasuk nama, alamat, info keuangan, dan medis). GDPR berlaku untuk bisnis apa pun yang menangani data warga atau penduduk EU, terlepas di mana bisnis tersebut beroperasi.
* **PCI DSS (Payment Card Industry Data Security Standard)**: Standar keamanan yang dibentuk oleh organisasi besar di industri keuangan untuk mengamankan transaksi kartu kredit dan debit dari pencurian data serta penipuan.
* **HIPAA (Health Insurance Portability and Accountability Act)**: Hukum di AS yang mewajibkan perlindungan informasi kesehatan pasien yang sensitif dan melarang pengungkapan informasi medis tanpa sepengetahuan dan persetujuan pasien.

## Security Audits vs Security Assessments
Memenuhi standar kepatuhan (*compliance*) terhadap regulasi di atas biasanya merupakan proses berkelanjutan yang melibatkan dua jenis evaluasi:

**Security audit** adalah tinjauan terhadap kontrol, kebijakan, dan prosedur keamanan organisasi berdasarkan seperangkat ekspektasi atau aturan tertentu. Misalnya, jika regulasi mewajibkan *Multi-Factor Authentication* (MFA) untuk semua akun admin, audit akan memeriksa apakah akun-akun tersebut sudah mematuhi aturan MFA. Audit biasanya dilakukan lebih jarang (sekitar setahun sekali) dan bisa dilakukan oleh tim internal maupun pihak ketiga (eksternal).

Di sisi lain, **security assessment** adalah pemeriksaan untuk menentukan seberapa tangguh implementasi keamanan saat ini terhadap ancaman. Melanjutkan contoh MFA di atas, setelah audit selesai, tim internal mungkin melakukan *assessment* dan menemukan bahwa banyak pengguna masih menggunakan *password* yang lemah. Berdasarkan temuan ini, tim bisa memutuskan untuk mengaktifkan MFA di semua akun pengguna (bukan hanya admin) untuk meningkatkan postur keamanan mereka secara keseluruhan. *Assessment* biasanya dilakukan lebih sering (setiap 3 hingga 6 bulan) dan umumnya dilakukan oleh karyawan internal sebagai persiapan sebelum menghadapi *security audit*.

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

# SSO, MFA, dan Identity and Access Management (IAM)

## Pendekatan Autentikasi yang Lebih Baik: SSO dan MFA
Kebanyakan perusahaan menjaga data mereka di balik sistem autentikasi menggunakan *username* dan *password*. Namun, kredensial ini saja sering kali tidak cukup. Untuk mengatasi hal ini, dua teknologi yang memanfaatkan tiga faktor autentikasi (*knowledge*, *ownership*, dan *characteristic*) menjadi sangat populer: **Single Sign-On (SSO)** dan **Multi-Factor Authentication (MFA)**.

### Single Sign-On (SSO)
SSO adalah teknologi yang menggabungkan beberapa *login* yang berbeda menjadi satu. Perusahaan beralih ke SSO karena tiga alasan utama: meningkatkan pengalaman pengguna (tidak perlu mengingat banyak *password*), menurunkan biaya manajemen layanan, dan meningkatkan keamanan secara keseluruhan dengan mengurangi jumlah titik akses yang bisa ditargetkan penyerang. SSO sangat membantu mengatasi *password fatigue*, yaitu kecenderungan orang menggunakan *password* yang sama di berbagai layanan yang merupakan risiko keamanan besar.

Cara kerja SSO adalah dengan mengotomatiskan pembentukan kepercayaan antara pengguna dan penyedia layanan menggunakan pihak ketiga yang tepercaya. Hal ini dilakukan melalui pertukaran *encrypted access tokens* antara *identity provider* dan *service provider*. Implementasi SSO umumnya mengandalkan dua protokol autentikasi: 
* **LDAP** (*Lightweight Directory Access Protocol*): Sebagian besar digunakan untuk transmisi informasi *on-premises*.
* **SAML** (*Security Assertion Markup Language*): Sebagian besar digunakan untuk transmisi informasi *off-premises* seperti di *cloud*. 
Kedua protokol ini sering digunakan bersama-sama.

Meskipun bermanfaat, SSO memiliki batasan karena masih mengandalkan satu bentuk autentikasi. Jika *password* hilang atau dicuri, informasi di berbagai layanan bisa terekspos.

### Multi-Factor Authentication (MFA)
Untuk mengatasi kelemahan SSO, hadir MFA yang mengharuskan pengguna memverifikasi identitas mereka dalam dua atau lebih cara untuk mengakses sistem. Konsepnya mirip dengan penggunaan ATM, di mana Anda membutuhkan kartu debit (sesuatu yang Anda miliki) dan nomor PIN (sesuatu yang Anda tahu).

MFA membangun manfaat dari SSO dengan meminta pengguna memberikan bukti identitas berdasarkan faktor-faktor berikut:
* **Something a user knows**: Sesuatu yang diketahui pengguna, seperti *username* dan *password*.
* **Something a user has**: Sesuatu yang dimiliki pengguna, seperti *one-time passcode* (OTP) yang dikirim via SMS.
* **Something a user is**: Karakteristik fisik pengguna, seperti sidik jari atau pemindaian wajah (*biometrics*).

Mewajibkan beberapa bentuk identifikasi adalah langkah keamanan yang sangat efektif, terutama di lingkungan *cloud*, karena mengurangi risiko autentikasi pengguna yang salah dengan mensyaratkan identifikasi yang sulit ditiru atau di-*brute force*.

## Identity and Access Management (IAM)
Keamanan bukan sekadar menggabungkan proses dan teknologi, tetapi memastikan keduanya menciptakan lingkungan yang aman. Dua prinsip keamanan fundamental yang membatasi akses ke sumber daya organisasi adalah:
1. **Principle of least privilege**: Pengguna hanya diberikan tingkat akses dan otorisasi minimum yang diperlukan untuk menyelesaikan tugas.
2. **Separation of duties** (atau *segregation of duties*): Prinsip bahwa pengguna tidak boleh diberikan tingkat otorisasi yang memungkinkan mereka menyalahgunakan sistem. Tanggung jawab dibagi di antara beberapa orang agar tidak ada satu orang yang memiliki terlalu banyak kendali.

Untuk menerapkan prinsip-prinsip ini, banyak bisnis menggunakan model AAA (*Authentication, Authorization, and Accounting*). Namun, ada kerangka kerja utama lain yang disebut **Identity and Access Management (IAM)**. IAM adalah kumpulan proses dan teknologi yang membantu organisasi mengelola identitas digital di lingkungan mereka. Baik AAA maupun IAM dirancang untuk mengautentikasi pengguna, menentukan hak akses mereka, dan melacak aktivitas mereka.

Proses dalam IAM mencakup beberapa tahap penting:

### 1. Authenticating Users
Memastikan pengguna yang tepat mencoba mengakses sumber daya dengan meminta bukti identitas. Verifikasi ini umumnya dilakukan melalui kredensial *login*, serta alat seperti SSO dan MFA yang memanfaatkan faktor *knowledge*, *ownership*, dan *characteristic*.

### 2. User Provisioning
Sistem *back-end* perlu memverifikasi keakuratan informasi pengguna melalui proses *user provisioning*, yaitu proses membuat dan memelihara identitas digital pengguna (misalnya, membuat akun baru untuk instruktur dengan akses ke sumber daya khusus). Sebagai analis keamanan, Anda juga akan terlibat dalam **deprovisioning**, yaitu praktik penting untuk menghapus hak akses pengguna ketika mereka tidak lagi membutuhkannya.

### 3. Granting Authorization
Setelah pengguna diautentikasi, jaringan harus memastikan sumber daya yang tepat tersedia bagi mereka. Ada tiga kerangka kerja umum yang digunakan organisasi untuk menangani otorisasi:

* **Mandatory Access Control (MAC)**: Kerangka kerja paling ketat. Otorisasi didasarkan pada prinsip *need-to-know* dan harus diberikan secara manual oleh otoritas pusat atau administrator sistem. Sering digunakan di penegak hukum atau militer. Dikenal juga sebagai *non-discretionary control* karena akses tidak diberikan atas kebijakan pemilik data.
* **Discretionary Access Control (DAC)**: Diterapkan ketika pemilik data memutuskan tingkat akses yang sesuai. Contohnya adalah saat pemilik folder Google Drive membagikan akses *editor* atau *viewer* kepada orang lain.
* **Role-Based Access Control (RBAC)**: Otorisasi ditentukan oleh peran pengguna dalam organisasi. Misalnya, pengguna di departemen pemasaran memiliki akses ke analitik pengguna tetapi tidak ke administrasi jaringan.

### Access Control Technologies
Pengguna sering kali merasakan autentikasi dan otorisasi sebagai satu pengalaman yang mulus berkat teknologi kontrol akses yang dikonfigurasi untuk bekerja bersama. Sistem IAM atau AAA biasanya terdiri dari direktori pengguna, seperangkat alat untuk mengelola data di direktori tersebut, sistem otorisasi, dan sistem audit. 

Beberapa organisasi membangun solusi internal (*in-house*) yang disesuaikan dengan kebutuhan mereka, meskipun ini memakan banyak waktu dan sumber daya. Oleh karena itu, banyak organisasi memilih untuk melisensikan solusi pihak ketiga. Namun, perlu diingat bahwa sekadar menggabungkan alat tidak cukup; teknologi ini harus dikonfigurasi dengan benar untuk menyediakan lingkungan yang aman.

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

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Introduction%20to%20asset%20security/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Vulnerabilities%20in%20systems/README.md)

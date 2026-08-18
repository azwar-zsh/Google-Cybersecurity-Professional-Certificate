# Pendekatan Vulnerability Scanning dan Pentingnya Updates

## Vulnerability Assessment
**Vulnerability assessment** adalah proses tinjauan internal terhadap sistem keamanan organisasi. Tujuan utamanya adalah untuk mengidentifikasi titik-titik lemah dan mencegah serangan sebelum terjadi. Sebagai seorang analis keamanan, Anda akan memainkan peran kunci selama proses ini berlangsung.

Secara umum, vulnerability assessment mengikuti proses empat langkah:
* **Identifikasi**: Alat pemindaian (*scanning tools*) dan pengujian manual digunakan untuk menemukan kerentanan. Tujuannya adalah memahami keadaan sistem keamanan saat ini.
* **Analisis kerentanan**: Setiap kerentanan yang teridentifikasi akan diuji untuk menemukan sumber masalahnya.
* **Penilaian risiko**: Skor diberikan untuk setiap kerentanan berdasarkan dua faktor, yaitu seberapa parah dampaknya jika dieksploitasi dan seberapa besar kemungkinan hal itu terjadi. Langkah ini membantu memprioritaskan sumber daya.
* **Remediasi**: Kerentanan yang berpotensi berdampak pada organisasi akan diatasi, misalnya dengan menegakkan prosedur keamanan baru, memperbarui sistem operasi, atau menerapkan *patch* sistem.

## Apa itu Vulnerability Scanner?
**Vulnerability scanner** adalah perangkat lunak yang secara otomatis membandingkan kerentanan (*vulnerabilities*) dan eksposur (*exposures*) yang telah diketahui terhadap teknologi yang ada di jaringan. Secara umum, alat-alat ini memindai sistem untuk menemukan salah konfigurasi (*misconfigurations*) atau kekurangan dalam pemrograman (*programming flaws*).

Alat pemindaian ini bersifat **non-intrusive**, artinya mereka tidak merusak atau mengeksploitasi sistem layaknya seorang penyerang. Mereka hanya memindai sebuah permukaan dan memberi tahu Anda jika ada "pintu yang tidak terkunci" di sistem Anda. Namun, perlu dicatat bahwa dalam beberapa kasus, sebuah pemindaian bisa secara tidak sengaja menyebabkan masalah, seperti membuat sistem menjadi *crash*.

Ketika sebuah pemindaian dimulai, alat pemindaian akan membandingkan temuannya dengan basis data (*database*) ancaman keamanan. Di akhir pemindaian, alat ini akan menandai kerentanan apa pun yang ditemukan dan menambahkannya ke basis data referensinya. Setiap pemindaian akan menambah lebih banyak informasi ke basis data, sehingga membantu alat tersebut menjadi lebih akurat dalam analisisnya. Basis data kerentanan ini juga secara rutin diperbarui oleh perusahaan yang merancang perangkat lunak pemindaian tersebut.

### Lima Attack Surfaces yang Dipindai
Alat pemindaian digunakan untuk menganalisis masing-masing dari lima lapisan *attack surface* yang berkaitan dengan strategi *defense in depth*:
* **Perimeter layer**: Sistem autentikasi yang memvalidasi akses pengguna.
* **Network layer**: Teknologi seperti *network firewalls* dan sejenisnya.
* **Endpoint layer**: Perangkat yang terhubung ke jaringan, seperti laptop, desktop, atau server.
* **Application layer**: Perangkat lunak yang berinteraksi dengan pengguna.
* **Data layer**: Informasi apa pun yang sedang disimpan, dalam perjalanan (*in transit*), atau sedang digunakan (*in use*).

## Jenis-Jenis Pendekatan Scanning
Ada beberapa cara berbeda dalam menggunakan alat-alat ini untuk memindai sebuah permukaan. Setiap pendekatan berkorespondensi dengan jalur yang mungkin diambil oleh seorang *threat actor*.

### External vs Internal Scans
Pemindaian eksternal dan internal mensimulasikan pendekatan seorang penyerang.

**External scans** menguji lapisan perimeter di luar jaringan internal. Mereka menganalisis sistem yang menghadap ke luar, seperti situs web dan *firewalls*. Jenis pemindaian ini dapat mengungkap hal-hal yang rentan seperti *network ports* atau server yang rentan.

**Internal scans** memulai dari ujung yang berlawanan dengan memeriksa sistem internal organisasi. Sebagai contoh, jenis pemindaian ini mungkin menganalisis perangkat lunak aplikasi untuk mencari kelemahan dalam cara ia menangani input pengguna.

### Authenticated vs Unauthenticated Scans
Pemindaian terautentikasi dan tidak terautentikasi mensimulasikan apakah seorang pengguna memiliki akses ke sebuah sistem atau tidak.

**Authenticated scans** mungkin menguji sebuah sistem dengan masuk (*login*) menggunakan akun pengguna asli atau bahkan akun admin. Akun-akun layanan ini digunakan untuk memeriksa kerentanan seperti *broken access controls*.

**Unauthenticated scans** mensimulasikan *threat actors* eksternal yang tidak memiliki akses ke sumber daya bisnis Anda. Sebagai contoh, sebuah pemindaian mungkin menganalisis *file shares* di dalam organisasi yang digunakan untuk menyimpan dokumen internal. Pengguna yang tidak terautentikasi seharusnya menerima hasil "akses ditolak" jika mereka mencoba membuka file-file ini. Namun, sebuah kerentanan akan teridentifikasi jika Anda ternyata mampu mengakses file tersebut.

### Limited vs Comprehensive Scans
Pemindaian terbatas dan komprehensif berfokus pada perangkat-perangkat tertentu yang diakses oleh pengguna internal maupun eksternal.

**Limited scans** menganalisis perangkat tertentu di jaringan, seperti mencari salah konfigurasi pada sebuah *firewall*.

**Comprehensive scans** menganalisis semua perangkat yang terhubung ke jaringan. Ini mencakup sistem operasi, basis data pengguna, dan banyak lagi.

> **Pro tip:** **Discovery scanning** sebaiknya dilakukan sebelum pemindaian terbatas atau komprehensif. Discovery scanning digunakan untuk mendapatkan gambaran tentang komputer, perangkat, dan *open ports* yang ada di sebuah jaringan.

## Pentingnya Updates dalam Keamanan
Pada titik tertentu, Anda mungkin bertanya-tanya mengapa perangkat Anda terus-menerus membutuhkan pembaruan. Bagi konsumen, pembaruan (*updates*) memberikan peningkatan performa, stabilitas, dan bahkan fitur baru. Namun dari sudut pandang keamanan, pembaruan memiliki tujuan spesifik: memungkinkan organisasi untuk mengatasi kerentanan keamanan yang dapat membahayakan pengguna, perangkat, dan jaringan mereka.

Pembaruan merupakan bagian dari strategi remediasi setiap tim keamanan dan biasanya dilakukan setelah sebuah vulnerability assessment selesai.

### Patch Updates
Sebuah komputer yang ketinggalan zaman sangat mirip dengan rumah yang pintunya tidak terkunci. Aktor jahat menggunakan celah keamanan ini dengan cara yang sama untuk mendapatkan akses tidak sah. Pembaruan perangkat lunak mirip dengan mengunci pintu agar mereka tetap di luar.

**Patch update** adalah pembaruan perangkat lunak dan sistem operasi yang menangani kerentanan keamanan di dalam sebuah program atau produk. Patch biasanya berisi perbaikan bug (*bug fixes*) yang mengatasi kerentanan dan eksposur keamanan umum. Idealnya, patch menangani kerentanan dan eksposur umum sebelum peretas jahat menemukannya. Namun, patch kadang-kadang dikembangkan sebagai hasil dari **zero-day**, yaitu eksploitasi yang sebelumnya tidak diketahui.

### Strategi Update: Manual vs Automatic
Ketika pembaruan perangkat lunak tersedia, klien dan pengguna memiliki dua opsi instalasi: pembaruan manual atau otomatis. Masing-masing strategi memiliki kelebihan dan kekurangannya sendiri.

**Manual updates** mengandalkan departemen IT atau pengguna untuk mendapatkan pembaruan dari pengembang. Di lingkungan kantor rumah atau bisnis kecil, Anda mungkin perlu mencari, mengunduh, dan menginstal pembaruan sendiri. Di lingkungan enterprise, proses ini biasanya ditangani dengan alat manajemen konfigurasi yang menawarkan berbagai opsi untuk menyebarkan pembaruan.

* **Kelebihan**: Kontrol yang lebih baik. Ini berguna jika pembaruan perangkat lunak tidak diuji secara menyeluruh oleh pengembang, yang dapat menyebabkan masalah ketidakstabilan.
* **Kekurangan**: Pembaruan kritis bisa terlupakan atau bahkan diabaikan sepenuhnya.

**Automatic updates** mengambil pendekatan sebaliknya. Dengan opsi ini, proses mencari, mengunduh, dan menginstal pembaruan dapat dilakukan oleh sistem atau aplikasi itu sendiri.

* **Kelebihan**: Proses penyebaran menjadi lebih sederhana dan menjaga sistem serta perangkat lunak tetap terkini dengan patch kritis terbaru.
* **Kekurangan**: Masalah ketidakstabilan dapat terjadi jika patch tidak diuji secara menyeluruh oleh vendor. Ini dapat mengakibatkan masalah performa dan pengalaman pengguna yang buruk.

> **Pro tip:** Cybersecurity and Infrastructure Security Agency (CISA) merekomendasikan penggunaan opsi otomatis kapan pun opsi tersebut tersedia. Izin tertentu perlu diaktifkan oleh pengguna atau grup IT sebelum pembaruan dapat diinstal atau didorong (*push*) ketika tersedia. Menjadi tanggung jawab pengembang untuk menguji patch mereka secara memadai sebelum dirilis.

### End-of-Life (EOL) Software
Kadang-kadang pembaruan tidak tersedia untuk jenis perangkat lunak tertentu yang dikenal sebagai **end-of-life (EOL) software**. Semua perangkat lunak memiliki siklus hidup yang dimulai ketika diproduksi dan berakhir ketika versi yang lebih baru dirilis. Pada titik itu, pengembang harus mengalokasikan sumber daya ke versi yang lebih baru, yang mengarah pada perangkat lunak EOL. Meskipun perangkat lunak lama masih berguna, produsen tidak lagi mendukungnya.

Perlu diingat bahwa patch dan pembaruan sangat berbeda dari **upgrades**. Upgrades mengacu pada versi perangkat keras atau perangkat lunak yang sepenuhnya baru yang dapat dibeli.

CISA merekomendasikan untuk menghentikan penggunaan perangkat lunak EOL karena menimbulkan risiko yang tidak dapat diperbaiki terhadap sistem. Namun, rekomendasi ini tidak selalu diikuti karena mengganti teknologi EOL bisa mahal bagi bisnis maupun pengguna individu.

Risiko yang ditimbulkan oleh perangkat lunak EOL terus tumbuh seiring semakin banyaknya perangkat terhubung yang masuk ke pasar. Sebagai contoh, ada miliaran perangkat **Internet of Things (IoT)**, seperti bola lampu pintar, yang terhubung ke jaringan rumah dan kerja. Di beberapa pengaturan bisnis, yang dibutuhkan penyerang hanyalah satu perangkat yang tidak di-*patch* untuk mendapatkan akses ke jaringan dan menyebabkan masalah.


## Apa itu Penetration Testing?
Rencana keamanan yang efektif bergantung pada pengujian rutin untuk menemukan kelemahan organisasi. Sebelumnya kita telah mengenal *vulnerability assessment* sebagai proses tinjauan internal terhadap sistem keamanan organisasi yang digunakan untuk merancang strategi pertahanan. Kali ini, kita akan melihat cara tim keamanan mengevaluasi efektivitas pertahanan mereka melalui **penetration testing**.

**Penetration test** (atau *pen test*) adalah serangan simulasi yang membantu mengidentifikasi kerentanan dalam sistem, jaringan, situs web, aplikasi, dan proses. Serangan simulasi ini menggunakan alat dan teknik yang sama dengan yang digunakan oleh *malicious actors* untuk meniru serangan di dunia nyata. Karena pen test merupakan serangan yang diotorisasi (*authorized*), ia dianggap sebagai bentuk **ethical hacking**.

Perbedaan penting dengan *vulnerability assessment*: jika vulnerability assessment hanya **menemukan** kelemahan dalam keamanan sistem, pen test justru **mengeksploitasi** kelemahan tersebut untuk menentukan konsekuensi potensial jika sistem benar-benar dirusak atau dibobol oleh *threat actor*.

Sebagai contoh, tim keamanan siber di perusahaan finansial mungkin mensimulasikan serangan pada aplikasi *banking* mereka untuk mengetahui apakah ada kelemahan yang memungkinkan penyerang mencuri informasi nasabah atau mentransfer dana secara ilegal. Jika pen test menemukan *misconfigurations*, tim dapat mengatasinya dan meningkatkan keamanan aplikasi secara keseluruhan.

> **Catatan:** Organisasi yang diatur oleh regulasi seperti **PCI DSS**, **HIPAA**, atau **GDPR** wajib melakukan penetration testing secara rutin untuk mempertahankan standar kepatuhan mereka.

## Perspektif yang Berbeda: Red, Blue, dan Purple Team
Serangan yang diotorisasi ini dilakukan oleh *pen testers* yang terampil dalam pemrograman dan arsitektur jaringan. Tergantung pada tujuannya, organisasi dapat menggunakan beberapa pendekatan berbeda dalam penetration testing:

* **Red team tests**: Mensimulasikan serangan untuk mengidentifikasi kerentanan dalam sistem, jaringan, atau aplikasi.
* **Blue team tests**: Berfokus pada pertahanan dan respons insiden untuk memvalidasi sistem keamanan organisasi yang sudah ada.
* **Purple team tests**: Bersifat kolaboratif, berfokus pada peningkatan postur keamanan organisasi dengan menggabungkan elemen dari latihan red team dan blue team.

Red team tests umumnya dilakukan oleh *pen testers* independen yang disewa untuk mengevaluasi sistem internal. Meskipun demikian, tim keamanan siber juga mungkin memiliki ahli pen testing mereka sendiri. Terlepas dari pendekatannya, penetration tester harus membuat keputusan penting sebelum mensimulasikan serangan: **seberapa banyak akses dan informasi yang saya butuhkan?**

## Strategi Penetration Testing
Ada tiga strategi umum dalam penetration testing:

* **Open-box testing**: Tester memiliki akses *privileged* yang sama dengan yang dimiliki oleh *developer* internal, seperti informasi tentang arsitektur sistem, aliran data, dan diagram jaringan. Strategi ini juga dikenal dengan nama lain seperti **internal**, **full knowledge**, **white-box**, dan **clear-box penetration testing**.

* **Closed-box testing**: Tester memiliki sedikit atau bahkan tidak ada akses ke sistem internal, mirip dengan *malicious hacker*. Strategi ini kadang disebut sebagai **external**, **black-box**, atau **zero knowledge penetration testing**.

* **Partial knowledge testing**: Tester memiliki akses dan pengetahuan terbatas tentang sistem internal, misalnya seperti seorang *customer service representative*. Strategi ini juga dikenal sebagai **gray-box testing**.

Tester dengan pendekatan *closed box* cenderung menghasilkan simulasi yang paling akurat dari serangan dunia nyata. Namun demikian, setiap strategi menghasilkan temuan berharga dengan menunjukkan bagaimana penyerang dapat menginfiltrasi sistem dan informasi apa yang dapat mereka akses.

## Menjadi Penetration Tester
Penetration tester sangat dibutuhkan di bidang *cybersecurity* yang berkembang pesat. Semua keterampilan yang Anda pelajari dalam program ini dapat membantu Anda meniti karier di bidang pen testing:

* Keamanan jaringan dan aplikasi (*Network and application security*)
* Pengalaman dengan sistem operasi, seperti **Linux**
* Analisis kerentanan dan pemodelan ancaman (*Vulnerability analysis and threat modeling*)
* Alat deteksi dan respons (*Detection and response tools*)
* Bahasa pemrograman, seperti **Python** dan **BASH**
* Keterampilan komunikasi

Keterampilan pemrograman sangat membantu dalam penetration testing karena pengujian ini sering dilakukan pada perangkat lunak dan sistem IT. Dengan latihan dan dedikasi yang cukup, profesional keamanan siber di level mana pun dapat mengembangkan keterampilan yang dibutuhkan untuk menjadi pen tester.

## Bug Bounty Programs
Organisasi umumnya menjalankan **bug bounty programs** yang menawarkan hadiah finansial kepada *freelance pen testers* atas penemuan dan pelaporan kerentanan dalam produk mereka. Bug bounties adalah peluang besar bagi para profesional keamanan amatir untuk berpartisipasi dan mengembangkan keterampilan mereka.

> **Pro tip:** **HackerOne** adalah komunitas *ethical hackers* di mana Anda dapat menemukan bug bounties yang aktif untuk diikuti.


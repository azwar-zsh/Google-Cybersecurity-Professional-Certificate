# Memahami Attack Surface dan Security Hardening

## Apa itu Attack Surface?
Menilai kelemahan dalam sistem adalah proses yang memakan waktu. Untuk selangkah lebih maju dari ancaman dan memanfaatkan sumber daya yang terbatas, perusahaan harus mulai dengan memahami lingkungan di sekitar operasi mereka. Bagian penting dari proses ini adalah memetakan **attack surface** (permukaan serangan) mereka.

**Attack surface** adalah semua potensi kerentanan (*vulnerabilities*) yang dapat dieksploitasi oleh *threat actor* (aktor ancaman). Menganalisis attack surface biasanya merupakan hal pertama yang dilakukan oleh tim keamanan.

Sebagai analogi, bayangkan Anda adalah bagian dari tim keamanan di sebuah kastil tua. Tim Anda perlu memutuskan bagaimana mengalokasikan sumber daya untuk pertahanan. Dinding raksasa, menara batu, dan gerbang kayu adalah beberapa kontrol keamanan umum untuk struktur ini. Meskipun semuanya dirancang untuk melindungi aset di dalam dari serangan, pertahanan ini tidak memperhitungkan semua kemungkinan. Bagaimana jika kastil itu berada di dekat laut? Jika ya, pertahanan darat tersebut akan rentan terhadap serangan jarak jauh dari kapal. Pemahaman yang tepat tentang attack surface berarti tim keamanan Anda juga harus melengkapi kastil dengan pertahanan tambahan (seperti ketapel) untuk mengantisipasi dan menangani ancaman dari arah laut tersebut.

## Physical Attack Surface (Permukaan Serangan Fisik)
Organisasi modern perlu memperhatikan attack surface fisik maupun digital. **Physical attack surface** terdiri dari orang-orang dan perangkat fisik mereka. Uniknya, permukaan serangan ini dapat dieksploitasi baik dari dalam maupun dari luar organisasi.

* **Ancaman Eksternal**: Bayangkan sebuah laptop yang ditinggalkan tanpa pengawasan di ruang publik seperti kedai kopi, dengan informasi perusahaan yang sensitif masih terlihat di layar. Informasi ini rentan terhadap ancaman eksternal, seperti pesaing bisnis yang dapat dengan mudah merekam informasi tersebut dan mengeksploitasinya.
* **Ancaman Internal**: Di sisi lain, ancaman internal dari permukaan serangan ini sering kali berasal dari karyawan yang tidak puas (*disgruntled employee*). Karyawan ini mungkin dengan sengaja membocorkan atau membagikan informasi privat organisasi kepada pihak luar.

## Security Hardening (Pengerasan Keamanan)
Secara umum, attack surface fisik harus dipenuhi dengan berbagai rintangan yang mencegah serangan terjadi. Proses ini disebut sebagai **security hardening** (pengerasan keamanan). 

Security hardening adalah proses memperkuat sistem untuk mengurangi kerentanan dan mempersempit attack surface-nya. Dengan kata lain, *hardening* adalah tindakan meminimalkan permukaan serangan dengan membatasi titik masuknya (*entry points*). Dalam dunia keamanan, prinsipnya sangat sederhana: **semakin kecil attack surface-nya, semakin mudah untuk melindunginya**. 

Faktanya, beberapa kontrol keamanan seperti kebijakan organisasi (*organizational policies*) dan kontrol akses (*access controls*) adalah cara umum yang digunakan organisasi untuk melakukan *hardening* pada attack surface fisik mereka.

## Digital Attack Surface (Permukaan Serangan Digital)
Berbeda dengan fisik, **digital attack surface** sedikit lebih sulit untuk di-*harden*. Permukaan serangan digital mencakup segala sesuatu yang berada di luar *firewall* organisasi. Dengan kata lain, ini mencakup apa pun yang terhubung ke organisasi secara online.

Evolusi penyimpanan data sangat memengaruhi luasnya serangan digital:
* **Di masa lalu**: Organisasi biasanya menyimpan data mereka di satu lokasi fisik, yang sebagian besar terdiri dari server yang dikelola di tempat (*on-premises*). Mengakses informasi yang disimpan di server tersebut mengharuskan pengguna untuk terhubung langsung ke jaringan internal tempat kerja yang dikelola dengan ketat.
* **Saat ini**: Informasi sering kali diakses dari luar jaringan organisasi karena disimpan di **cloud**. Data dapat diakses dari mana saja di dunia. Seseorang bisa berada di satu negara, terbang ke negara lain, dan terus bekerja—semuanya terjadi di luar jaringan tradisional organisasi.

Kemunculan *cloud computing* pada dasarnya telah **memperluas digital attack surface** secara masif. Akses informasi yang lebih cepat dan fleksibel adalah sesuatu yang sangat kita nikmati saat ini, tetapi hal itu datang dengan biaya keamanan. Organisasi dari semua ukuran kini berada di bawah tekanan yang jauh lebih besar untuk bertahan melawan ancaman yang dapat datang dari berbagai titik masuk (*entry points*) yang berbeda di seluruh internet.


## Pendekatan Cybersecurity dengan Mindset Penyerang
Dunia *cybersecurity* berubah dengan sangat cepat. Sebagai profesional keamanan, Anda harus siap mengantisipasi perubahan dengan mengidentifikasi kerentanan (*vulnerabilities*) secara proaktif. Salah satu cara terbaik untuk melakukannya adalah dengan mengadopsi **attacker mindset** (pola pikir penyerang). 

Menerapkan *attacker mindset* mirip seperti melakukan eksperimen: Anda sengaja memicu masalah di lingkungan yang terkontrol untuk mengevaluasi hasilnya dan mendapatkan wawasan (*insights*). Wawasan ini sangat berharga saat Anda perlu membuat atau memodifikasi rencana keamanan organisasi.

### Simulasi Ancaman (Threat Simulations)
Tim keamanan sering melakukan simulasi untuk menguji ketahanan sistem. Ada dua pendekatan utama dalam simulasi ini:
* **Proactive simulations (Red Team)**: Tim bertindak sebagai penyerang yang mengeksploitasi kerentanan dan mencoba menembus pertahanan. Tim proaktif biasanya menghabiskan lebih banyak waktu untuk merencanakan serangan, misalnya dengan mengirimkan email palsu (*phishing*) untuk menguji tingkat kesadaran keamanan karyawan.
* **Reactive simulations (Blue Team)**: Tim bertindak sebagai pertahanan yang merespons serangan. Fokus mereka adalah mengumpulkan informasi tentang aset yang dilindungi, sering kali dengan bantuan alat pemindaian kerentanan (*vulnerability scanning tools*).

### Scanning dan Penilaian Kerentanan
*Vulnerability scanner* adalah perangkat lunak yang secara otomatis membandingkan kerentanan umum (CVE) dengan teknologi yang ada di jaringan. Tim reaktif sangat bergantung pada hasil *scan* ini untuk menimbang risiko dan menentukan cara perbaikan (*remediation*). Proses ini biasanya mengikuti empat langkah:
1. **Identification**: Menandai sistem yang rentan, misalnya server dengan sistem operasi (OS) yang sudah usang.
2. **Vulnerability analysis**: Meneliti OS yang usang tersebut dan kerentanan apa saja yang dimilikinya.
3. **Risk assessment**: Memberikan skor tingkat keparahan pada setiap kerentanan dan mengevaluasi dampaknya jika tidak segera diperbaiki.
4. **Remediation**: Menggunakan informasi yang terkumpul untuk mengatasi masalah, seperti menegakkan prosedur baru, memperbarui OS, atau menerapkan *patch*.

Setelah simulasi atau penilaian selesai, Anda harus membuat laporan temuan dan mengomunikasikannya dengan jelas kepada penyedia layanan atau atasan Anda. Untuk tetap *update* dengan tren keamanan dan kerentanan terbaru, Anda bisa merujuk pada sumber daya seperti **NIST National Vulnerability Database (NVD)**.

## Memahami Threat Actor dan Hacker
Kunci untuk mempertahankan *attack surface* (permukaan serangan) seperti jaringan, server, perangkat, dan staf adalah dengan membatasi akses. Untuk melakukannya secara efektif, Anda harus memahami siapa yang mungkin menyerang.

**Threat actor** adalah individu atau kelompok apa pun yang menimbulkan risiko keamanan, baik dari dalam maupun luar organisasi, serta disengaja maupun tidak disengaja. Berdasarkan motivasinya, mereka dibagi menjadi lima kategori:
* **Competitors**: Perusahaan pesaing yang bisa diuntungkan dari kebocoran informasi.
* **State actors**: Badan intelijen pemerintah.
* **Criminal syndicates**: Kelompok terorganisir yang mencari keuntungan finansial dari aktivitas kriminal.
* **Insider threats**: Individu yang memiliki (atau pernah memiliki) akses resmi ke sumber daya organisasi. Ini termasuk karyawan yang secara tidak sengaja membahayakan aset atau sengaja melakukannya untuk keuntungan pribadi.
* **Shadow IT**: Individu yang menggunakan teknologi di luar tata kelola IT resmi, seperti karyawan yang menggunakan email pribadi untuk mengirim dokumen pekerjaan.

### Jenis-Jenis Hacker
Istilah *hacker* secara umum merujuk pada siapa pun yang menggunakan komputer untuk mendapatkan akses tidak sah. Dalam keamanan, hacker diklasifikasikan berdasarkan niat mereka:
* **Unauthorized hackers (Malicious/Unethical)**: Individu yang menggunakan keahlian pemrograman untuk melakukan kejahatan. Kategori ini juga mencakup **script kiddies**, yaitu hacker dengan keterampilan terbatas yang hanya menggunakan kode berbahaya (*malware*) buatan orang lain.
* **Authorized hackers (Ethical)**: Individu yang menggunakan keahlian mereka untuk meningkatkan keamanan organisasi. Ini termasuk anggota tim keamanan internal, vendor eksternal, atau hacker lepas yang berpartisipasi dalam **bug bounty programs** (program hadiah bagi penemu kerentanan).
* **Semi-authorized hackers**: Individu yang mungkin melanggar standar etika tetapi tidak dianggap jahat. Contohnya adalah **hacktivist**, yang mengeksploitasi kerentanan untuk mencapai tujuan politik atau menyebarkan kesadaran tentang suatu isu.

### Advanced Persistent Threats (APT)
Berbeda dengan hacker biasa yang masuk, membuat kekacauan, lalu pergi, **Advanced Persistent Threat (APT)** merujuk pada kondisi di mana *threat actor* mempertahankan akses tidak sah ke dalam sistem untuk **jangka waktu yang lama**. 

APT umumnya dikaitkan dengan aktor negara (*state-sponsored actors*) yang memata-matai target untuk mengumpulkan intelijen guna memanipulasi layanan pemerintah, pertahanan, keuangan, atau telekomunikasi. Karena meretas agensi pemerintah sangat mahal dan memakan waktu, APT sering kali menargetkan organisasi swasta terlebih dahulu sebagai "batu loncatan" untuk masuk ke entitas yang lebih besar.

## Vektor Serangan (Access Points)
Setiap *threat actor* memiliki motivasi dan cara yang unik untuk menargetkan aset. Mengenali niat mereka dapat membantu Anda menentukan titik akses mana yang mungkin mereka incar. Secara umum, *threat actor* mendapatkan akses melalui salah satu dari vektor serangan berikut:

* **Direct access**: Akses fisik langsung ke sistem.
* **Removable media**: Perangkat keras portabel seperti *USB flash drive*.
* **Social media platforms**: Platform yang digunakan untuk komunikasi dan berbagi konten.
* **Email**: Baik akun email pribadi maupun bisnis.
* **Wireless networks**: Jaringan nirkabel di lokasi perusahaan (*on-premises*).
* **Cloud services**: Layanan pihak ketiga yang meng-*hosting* data atau aplikasi.
* **Supply chains**: Vendor pihak ketiga yang dapat menjadi "pintu belakang" (*backdoor*) ke dalam sistem utama.

Sebagai contoh, pekerja jarak jauh (*remote workers*) lebih mungkin menghadirkan ancaman melalui vektor email dibandingkan dengan ancaman akses fisik langsung. Memahami vektor-vektor ini sangat penting untuk merancang kontrol keamanan yang tepat sasaran.

## Memahami Attack Vectors (Vektor Serangan)
Perkembangan *cloud computing* telah memperluas *digital attack surface* (permukaan serangan digital) organisasi, yang secara langsung juga meningkatkan jumlah **attack vectors** (vektor serangan) yang tersedia. 

**Attack vector** merujuk pada jalur atau cara yang digunakan oleh penyerang untuk menembus pertahanan keamanan. Jika *attack surface* diibaratkan sebagai sebuah rumah, maka vektor serangan adalah pintu dan jendela yang bisa dieksploitasi. Contoh umum dari vektor serangan meliputi media sosial dan *removable media* (seperti *USB flash drive*).

Penting untuk dipahami bahwa vektor serangan tidak hanya dieksploitasi oleh peretas jahat (*malicious hackers*). Karyawan internal juga bisa menjadi sumber eksploitasi, baik secara tidak sengaja maupun sengaja. Misalnya, seorang karyawan mungkin secara tidak sengaja memposting berita perusahaan yang sensitif di media sosial, atau karyawan yang tidak puas (*disgruntled employee*) dengan sengaja membagikan informasi rahasia yang dapat membahayakan perusahaan melalui platform tersebut.

## Menerapkan Attacker Mindset pada Vektor Serangan
Penyerang biasanya menghabiskan banyak upaya untuk merencanakan serangan mereka sebelum mengeksekusinya. Sebagai profesional keamanan, kita harus melakukan upaya yang lebih besar untuk menghentikan mereka dengan memikirkan setiap vektor menggunakan **attacker mindset** (pola pikir penyerang). 

Proses ini dimulai dengan pertanyaan sederhana: *"Bagaimana kita akan mengeksploitasi vektor ini?"* Untuk menjawabnya, tim keamanan melalui proses langkah demi langkah berikut:

1. **Mengidentifikasi target**: Target bisa berupa informasi spesifik, sistem, individu, kelompok, atau organisasi secara keseluruhan.
2. **Menentukan cara akses**: Menilai informasi apa saja yang tersedia yang mungkin dimanfaatkan oleh penyerang untuk mencapai target tersebut.
3. **Mengevaluasi vektor serangan**: Menentukan vektor serangan mana yang paling mungkin dieksploitasi untuk mendapatkan jalan masuk (*entry*).
4. **Menemukan alat dan metode serangan**: Mengidentifikasi alat atau teknik spesifik apa yang akan digunakan penyerang untuk melancarkan serangan.

Sepanjang proses ini, menerapkan *attacker mindset* akan memberikan wawasan yang sangat berharga mengenai kontrol keamanan terbaik yang perlu diterapkan dan kerentanan mana yang harus dipantau secara ketat.

## Aturan Umum untuk Mempertahankan Vektor Serangan
Setiap organisasi memiliki daftar vektor serangan yang panjang untuk dipertahankan. Meskipun ada banyak cara untuk melindunginya, berikut adalah beberapa aturan umum dan praktik terbaik yang harus diterapkan:

* **Mendidik Pengguna (User Education)**: Salah satu kunci pertahanan adalah mengedukasi pengguna tentang kerentanan keamanan. Upaya ini biasanya dikaitkan dengan peristiwa atau ancaman terkini, seperti memberi peringatan kepada karyawan tentang kampanye *phishing* baru yang sedang menargetkan organisasi.
* **Menerapkan Principle of Least Privilege**: Hak akses harus dibatasi hanya pada apa yang mutlak diperlukan untuk menyelesaikan tugas. Praktik ini secara efektif menutup banyak lubang keamanan di dalam *attack surface* organisasi.
* **Menggunakan Kontrol dan Alat Keamanan yang Tepat**: Bahkan karyawan yang paling berpengetahuan pun bisa melakukan kesalahan keamanan (*human error*), seperti tidak sengaja mengklik tautan berbahaya di email. Memiliki alat keamanan yang tepat, seperti perangkat lunak antivirus, membantu mempertahankan vektor serangan dengan lebih efisien dan memitigasi risiko dari kesalahan manusia.
* **Membangun Tim Keamanan yang Beragam (Diverse Team)**: Membangun tim dengan latar belakang yang beragam adalah salah satu cara terbaik untuk mengurangi risiko vektor serangan. Perspektif unik dari setiap anggota tim dapat sangat meningkatkan kemampuan organisasi dalam menerapkan *attacker mindset* dan tetap selangkah lebih maju dari potensi ancaman.

## Mengapa Login Credentials Sangat Kritis?
*Username* dan *password* adalah salah satu kontrol keamanan yang paling umum dan penting saat ini. Mereka ibarat kunci pintu yang digunakan organisasi untuk membatasi akses ke jaringan, layanan, dan data mereka.

Namun, masalah besar dari mengandalkan *login credentials* sebagai garis pertahanan utama adalah mereka rentan untuk dicuri atau ditebak oleh penyerang. Di sinilah serangan **brute force** masuk. Brute force adalah proses coba-coba (*trial and error*) untuk menemukan informasi privat.

## Taktik Serangan Brute Force
Cara paling dasar untuk membuka kunci yang tertutup adalah mencoba sebanyak mungkin kombinasi. Penyerang menggunakan taktik serupa untuk mendapatkan akses ke aplikasi atau jaringan. Berikut adalah beberapa taktik yang sering digunakan:

* **Simple brute force attacks**: Penyerang menebak kredensial login pengguna secara langsung. Mereka bisa saja memasukkan kombinasi *username* dan *password* apa pun yang terlintas di pikiran mereka sampai menemukan yang berhasil.
* **Dictionary attacks**: Teknik serupa, tetapi penyerang menggunakan daftar kredensial yang umum digunakan untuk mengakses sistem. Daftar ini mirip seperti mencocokkan definisi sebuah kata di kamus.
* **Reverse brute force attacks**: Mirip dengan *dictionary attacks*, tetapi dimulai dengan **satu kredensial tunggal** dan mencobanya di berbagai sistem sampai ada yang cocok.
* **Credential stuffing**: Penyerang menggunakan kredensial login yang dicuri dari kebocoran data (*data breach*) sebelumnya untuk mengakses akun pengguna di organisasi lain. Bentuk khusus dari serangan ini disebut **pass the hash**, yaitu menggunakan kredensial hash yang dicuri dan tidak di-*salt* untuk menipu sistem autentikasi agar membuat sesi pengguna baru di jaringan.

> **Catatan:** Selain kredensial akses, informasi terenkripsi juga kadang bisa dibongkar dengan teknik yang disebut **exhaustive key search**.

Semua metode ini melibatkan banyak tebakan. Melakukan brute force secara manual adalah proses yang membosankan dan memakan waktu. Oleh karena itu, *threat actors* sering menggunakan alat khusus untuk melakukan serangan mereka.

## Tools yang Digunakan Penyerang
Jumlah kombinasi karakter, huruf, dan angka yang bisa digunakan untuk membuat satu set kredensial login benar-benar luar biasa banyak. Jika dilakukan secara manual, seseorang bisa menghabiskan bertahun-tahun hanya untuk mencoba setiap kemungkinan kombinasi.

Alih-alih menghabiskan waktu untuk itu, penyerang sering menggunakan perangkat lunak untuk melakukan tebakan secara otomatis. Beberapa alat brute force yang umum meliputi:

* **Aircrack-ng**
* **Hashcat**
* **John the Ripper**
* **Ophcrack**
* **THC Hydra**

Menariknya, profesional keamanan juga kadang menggunakan alat-alat ini untuk menguji dan menganalisis sistem mereka sendiri. Masing-masing alat memiliki tujuan yang berbeda. Misalnya, **Aircrack-ng** dapat digunakan untuk menguji apakah jaringan Wi-Fi rentan terhadap serangan brute force.

## Langkah Pencegahan (Prevention Measures)
Organisasi bertahan melawan serangan brute force dengan kombinasi kontrol teknis dan manajerial. Empat strategi utama yang digunakan adalah:

### 1. Hashing dan Salting
**Hashing** mengubah informasi menjadi nilai unik yang dapat digunakan untuk menentukan integritasnya. **Salting** adalah pengaman tambahan yang digunakan untuk memperkuat fungsi hash dengan menambahkan karakter acak ke data, seperti *password*.

Proses ini meningkatkan panjang dan kompleksitas nilai hash, sehingga membuatnya jauh lebih sulit untuk di-*brute force* dan mengurangi kerentanan terhadap *dictionary attacks*.

### 2. Multi-Factor Authentication (MFA)
**MFA** adalah langkah keamanan yang mengharuskan pengguna memverifikasi identitas mereka dalam dua cara atau lebih untuk mengakses sistem atau jaringan. MFA adalah pendekatan berlapis untuk melindungi informasi.

MFA membatasi peluang keberhasilan serangan brute force karena pengguna yang tidak sah kemungkinan tidak akan mampu memenuhi setiap persyaratan autentikasi, bahkan jika satu kredensial mereka berhasil dicuri.

### 3. CAPTCHA
**CAPTCHA** adalah singkatan dari *Completely Automated Public Turing test to tell Computers and Humans Apart*. Ini dikenal sebagai sistem autentikasi *challenge-response*. CAPTCHA meminta pengguna menyelesaikan tes sederhana untuk membuktikan bahwa mereka adalah manusia, bukan perangkat lunak yang mencoba melakukan brute force pada password.

Ada dua jenis tes CAPTCHA yang umum:
* Tes yang mengacak dan mendistorsi urutan huruf dan/atau angka yang dibuat secara acak, lalu meminta pengguna memasukkannya ke dalam kotak teks.
* Tes yang meminta pengguna mencocokkan gambar dengan kata yang dibuat secara acak.

Anda kemungkinan besar pernah melewati tes CAPTCHA saat mengakses layanan web yang berisi informasi sensitif, seperti rekening bank online.

### 4. Password Policy
Organisasi menggunakan kontrol manajerial ini untuk menstandarisasi praktik *password* yang baik di seluruh bisnis. Contohnya, sebuah kebijakan mungkin mengharuskan pengguna membuat *password* yang setidaknya 8 karakter panjangnya dan memiliki kombinasi huruf, angka, dan simbol.

Persyaratan umum lainnya mencakup kebijakan **password lockout**, misalnya:
* Membatasi jumlah percobaan login sebelum akses ke akun ditangguhkan.
* Mengharuskan pengguna membuat *password* baru yang unik setelah jangka waktu tertentu.

Tujuan dari semua persyaratan ini adalah untuk menciptakan lebih banyak kemungkinan kombinasi *password*, sehingga memperpanjang waktu yang dibutuhkan penyerang untuk menemukan satu kombinasi yang berhasil.

> **Pro tip:** **NIST Special Publication 800-63B-4** menyediakan panduan rinci yang dapat dirujuk organisasi saat membuat kebijakan *password* mereka sendiri.


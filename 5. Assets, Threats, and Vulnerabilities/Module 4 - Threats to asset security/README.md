# Module 4 - Threats to asset security

## Memahami Social Engineering
**Social engineering** adalah teknik manipulasi yang mengeksploitasi kesalahan manusia (*human error*) untuk mendapatkan informasi pribadi, akses, atau barang berharga. *Threat actor* (aktor ancaman) sering memilih metode ini karena menipu orang agar memberikan akses biasanya jauh lebih mudah daripada harus mengeksploitasi kerentanan perangkat lunak atau jaringan. 

Serangan ini pada dasarnya adalah bentuk penipuan yang memanfaatkan cara berpikir manusia. Penyerang membidik sifat alami manusia yang suka membantu, rasa penasaran, kedermawanan, dan antusiasme, lalu memutarbalikkan perasaan tersebut untuk memengaruhi penilaian korban. Karena sangat mudah dilakukan dan tidak selalu memerlukan keterampilan pemrograman yang canggih, *social engineering* dapat menimbulkan risiko dan kekacauan yang luar biasa bagi organisasi.

Sebagai contoh nyata, pada **Twitter Hack tahun 2020**, sekelompok peretas menelepon karyawan Twitter dengan menyamar sebagai staf departemen IT. Melalui penipuan dasar ini, mereka berhasil masuk ke jaringan dan alat internal perusahaan, yang pada akhirnya memungkinkan mereka mengambil alih akun milik pengguna berprofil tinggi seperti politisi, selebritas, dan pengusaha.

## Jenis-Jenis Taktik Social Engineering
Meskipun orang sering kali tidak menyadari bahwa mereka sedang diserang hingga semuanya terlambat, mengenali tanda-tanda dan jenis serangan ini adalah kunci untuk mengurangi risiko. Berikut adalah beberapa taktik umum yang perlu diwaspadai:

* **Baiting**: Taktik yang memancing orang untuk mengorbankan keamanan mereka. Contoh yang paling umum adalah *USB baiting*, di mana penyerang meninggalkan *flashdisk* yang terinfeksi di tempat umum, dengan harapan seseorang akan menemukannya dan mencolokkannya ke perangkat mereka.
* **Phishing**: Penggunaan komunikasi digital (paling sering melalui email) untuk menipu orang agar membocorkan data sensitif atau mengunduh *malicious software* (malware). Ini adalah salah satu bentuk *social engineering* yang paling umum terjadi.
* **Quid pro quo**: Jenis *baiting* di mana penyerang menawarkan imbalan atau hadiah sebagai ganti akses, informasi, atau uang. Misalnya, penyerang menyamar sebagai petugas pinjaman bank dan menelepon nasabah untuk menawarkan suku bunga kartu kredit yang lebih rendah, dengan syarat nasabah harus memberikan detail akun mereka untuk "mengklaim" penawaran tersebut.
* **Tailgating** (atau *piggybacking*): Taktik fisik di mana orang yang tidak berwenang mengikuti orang yang berwenang masuk ke dalam area terbatas.
* **Watering hole**: Serangan di mana *threat actor* mengompromikan dan menyusupkan *malware* ke situs web yang diketahui sering dikunjungi oleh kelompok target tertentu. Contohnya adalah serangan *Holy Water* pada tahun 2020 yang menginfeksi berbagai situs web keagamaan, amal, dan relawan.

## Mendorong Kewaspadaan dan Pencegahan
Mempertahankan organisasi dari *social engineering* memerlukan pendekatan berlapis (*multi-layered approach*) yang menggabungkan kontrol teknologi dengan kesadaran pengguna (*user awareness*). Penyebaran kesadaran ini biasanya dimulai dengan pelatihan keamanan komprehensif yang berfokus pada tiga area utama:

1. **Waspada terhadap komunikasi mencurigakan**: Selalu berhati-hati terhadap email atau orang yang tidak dikenal. Perhatikan kesalahan ejaan, dan selalu periksa ulang nama pengirim serta alamat email mereka.
2. **Berhati-hati dalam membagikan informasi**: Terutama di media sosial. *Threat actor* sering menjelajahi platform ini untuk mencari informasi apa pun yang dapat mereka gunakan untuk keuntungan mereka.
3. **Kendalikan rasa penasaran**: Jika sesuatu terdengar terlalu bagus untuk menjadi kenyataan (*too good to be true*), tahan diri Anda. Ini termasuk menahan keinginan untuk mengklik tautan, lampiran email, atau iklan yang mencurigakan.

### Peran Kontrol Teknologi dan Analis
Selain melatih karyawan, organisasi harus menerapkan kontrol teknologi seperti *firewalls*, **Multi-Factor Authentication (MFA)**, *block lists*, dan *email filtering*. Teknologi ini berfungsi sebagai lapisan pertahanan tambahan seandainya seseorang tidak sengaja membuat kesalahan.

Idealnya, edukasi keamanan juga harus meluas ke pelanggan, bukan hanya karyawan internal. Sebagai seorang *security analyst*, Anda memainkan peran penting dalam mempromosikan praktik yang aman. Sebagian besar dari pekerjaan Anda akan melibatkan pengujian sistem dan mendokumentasikan *best practices* (praktik terbaik) agar dapat diikuti oleh seluruh orang di organisasi untuk mencegah serangan semacam ini.

## Apa itu Phishing?
**Phishing** adalah salah satu jenis *social engineering* yang paling umum. *Social engineering* sendiri adalah teknik manipulasi yang mengeksploitasi kesalahan manusia (*human error*) untuk mendapatkan informasi pribadi, akses, atau barang berharga. Secara spesifik, phishing adalah penggunaan komunikasi digital untuk menipu orang agar membocorkan data sensitif atau menyebarkan *malicious software*.

Kadang-kadang, serangan phishing terlihat seolah-olah berasal dari orang atau bisnis yang tepercaya. Hal ini dapat membuat penerima yang tidak curiga bertindak melawan penilaian terbaik mereka, sehingga mereka melanggar prosedur keamanan.

## Asal-Usul Phishing
Phishing sudah ada sejak awal era internet dan dapat ditelusuri kembali ke tahun 1990-an. Pada saat itu, orang-orang di seluruh dunia mulai terhubung ke internet untuk pertama kalinya. Ketika internet menjadi lebih mudah diakses, ia mulai menarik perhatian para *malicious actors* (aktor jahat). Mereka menyadari bahwa internet memberikan mereka tingkat anonimitas untuk melakukan kejahatan.

## Taktik Persuasi Awal
Salah satu instance phishing paling awal ditujukan pada layanan obrolan populer bernama **AOL Instant Messenger (AIM)**. Pengguna layanan ini mulai menerima email yang meminta mereka untuk memverifikasi akun atau memberikan informasi penagihan pribadi. Para pengguna tidak menyadari bahwa pesan-pesan ini dikirim oleh *malicious actors* yang berpura-pura sebagai penyedia layanan.

Ini adalah salah satu contoh pertama dari **mass phishing**, yaitu serangan yang mengirim email berbahaya ke sejumlah besar orang, sehingga meningkatkan kemungkinan memancing seseorang ke dalam perangkap.

Selama serangan AIM, *malicious actors* dengan hati-hati membuat email yang tampak berasal langsung dari AOL. Pesan-pesan tersebut menggunakan logo, warna, dan *fonts* resmi untuk menipu pengguna yang tidak curiga agar membagikan informasi dan detail akun mereka.

Penyerang menggunakan informasi yang dicuri untuk membuat akun AOL palsu yang dapat mereka gunakan untuk melakukan kejahatan lain secara anonim. AOL terpaksa mengadaptasi kebijakan keamanan mereka untuk mengatasi ancaman ini, dan mulai menyertakan pesan peringatan kepada pengguna tentang serangan phishing di platform mereka.

## Evolusi Phishing
Phishing terus berevolusi pada pergantian abad ketika bisnis dan teknologi baru mulai memasuki lanskap digital. Pada awal 2000-an, sistem pembayaran online dan *e-commerce* mulai menjadi alternatif populer untuk pasar tradisional. Pengenalan transaksi online ini menghadirkan peluang baru bagi penyerang untuk melakukan kejahatan.

Sejumlah teknik mulai muncul pada periode ini, dan banyak di antaranya masih digunakan hingga saat ini. Ada lima jenis phishing umum yang harus diketahui oleh setiap analis keamanan:

* **Email phishing**: Jenis serangan yang dikirim melalui email di mana *threat actors* mengirim pesan dengan berpura-pura menjadi orang atau entitas yang tepercaya.
* **Smishing**: Jenis phishing yang menggunakan **Short Message Service (SMS)**, teknologi yang mendukung pengiriman pesan teks. Smishing mencakup semua bentuk layanan pesan teks, termasuk iMessage Apple, WhatsApp, dan media obrolan lainnya di ponsel.
* **Vishing**: Mengacu pada penggunaan panggilan suara (*voice calls*) atau pesan suara untuk menipu target agar memberikan informasi pribadi melalui telepon.
* **Spear phishing**: Sebuah subset dari email phishing di mana orang-orang tertentu ditargetkan secara sengaja, seperti akuntan dari sebuah bisnis kecil.
* **Whaling**: Mengacu pada kategori upaya *spear phishing* yang ditujukan pada eksekutif tingkat tinggi dalam sebuah organisasi.

Sejak awal phishing, serangan email tetap menjadi jenis yang paling umum digunakan. Meskipun awalnya digunakan untuk menipu orang agar membagikan kredensial akses dan informasi kartu kredit, email phishing menjadi metode populer untuk menginfeksi sistem komputer dan jaringan dengan *malicious software*.

Pada akhir tahun 2003, penyerang di seluruh dunia membuat situs web palsu yang menyerupai bisnis seperti eBay dan PayPal™. Kampanye mass phishing untuk mendistribusikan program berbahaya juga diluncurkan terhadap situs *e-commerce* dan perbankan.

## Tren Terkini: Targeted dan Angler Phishing
Mulai tahun 2010-an, penyerang mulai beralih dari upaya mass phishing yang mengandalkan memancing orang yang tidak curiga ke dalam perangkap. Dengan memanfaatkan teknologi baru, para penjahat mulai melakukan apa yang dikenal sebagai **targeted phishing attempts**. Targeted phishing menggambarkan serangan yang dikirim ke target tertentu menggunakan metode yang sangat dikustomisasi untuk menciptakan rasa keakraban yang kuat.

Sebuah jenis targeted phishing yang berevolusi pada tahun 2010-an adalah **angler phishing**. Angler phishing adalah teknik di mana penyerang menyamar sebagai perwakilan layanan pelanggan (*customer service representatives*) di media sosial. Taktik ini berevolusi dari kecenderungan orang untuk mengeluh tentang bisnis secara online.

*Threat actors* mencegat keluhan dari tempat-tempat seperti *message boards* atau bagian komentar, lalu menghubungi pelanggan yang marah melalui media sosial. Seperti serangan AIM pada tahun 1990-an, mereka menggunakan akun palsu yang tampak mirip dengan akun bisnis yang sebenarnya. Mereka kemudian menipu pelanggan yang marah agar membagikan informasi sensitif dengan janji akan memperbaiki masalah mereka.

#  Malware dan Jenis-Jenisnya

## Apa itu Malware?
**Malware** (*malicious software*) adalah perangkat lunak yang secara khusus dirancang untuk membahayakan perangkat, jaringan, atau sistem komputer. Sejak kemunculannya pertama kali di komputer pribadi puluhan tahun lalu, malware telah berkembang menjadi berbagai jenis varian. Sebagai seorang profesional keamanan, kemampuan untuk mengidentifikasi berbagai jenis malware dan memahami cara penyebarannya sangat penting agar Anda bisa tetap waspada dan mengambil tindakan pencegahan yang tepat.

## Jenis-Jenis Malware Umum

### Virus
Virus adalah kode berbahaya yang dirancang untuk mengganggu operasi komputer serta merusak data dan perangkat lunak. Agar virus dapat menyebar dan menyebabkan kerusakan, jenis malware ini harus diinstal atau dieksekusi terlebih dahulu oleh pengguna target. Salah satu cara penyebaran yang paling umum adalah melalui kampanye *phishing*, di mana tautan atau lampiran berbahaya disembunyikan di dalam email.

### Worm
Berbeda dengan virus, *worm* adalah malware yang dapat menggandakan dan menyebarkan dirinya sendiri ke seluruh sistem secara mandiri. Meskipun pengguna tetap harus tidak sengaja menginstalnya pada awalnya (misalnya melalui email berbahaya), *worm* tidak memerlukan tindakan lebih lanjut dari pengguna untuk menyebar ke perangkat atau *drive* lain yang memiliki akses bersama dalam satu jaringan. 

Contoh terkenal adalah *Blaster worm* pada awal 2000-an yang menginfeksi sistem operasi Windows XP dan 2000, memaksa komputer untuk terus-menerus masuk ke dalam siklus *shutdown* dan *restart*. Meskipun tidak merusak data secara langsung, *worm* ini berhasil menyebar ke ratusan ribu pengguna di seluruh dunia. Saat ini, serangan *worm* sudah jarang digunakan dibandingkan pada pertengahan 2000-an.

### Trojan
*Trojan* (atau *Trojan horse*) adalah malware yang menyamar sebagai file atau program yang sah dan tidak berbahaya. Penyerang mengandalkan trik psikologis untuk menipu pengguna agar mengunduh dan menginstal file tersebut. Setelah berada di dalam sistem, *trojan* dapat digunakan untuk memata-matai pengguna, memberikan akses jarak jauh ke perangkat, hingga membuka jalan bagi malware lainnya.

### Adware dan PUA (Potentially Unwanted Application)
*Adware* (*advertising-supported software*) aslinya adalah perangkat lunak sah yang menampilkan iklan digital untuk menutupi biaya produksi pengembang, sehingga aplikasi bisa dirilis secara gratis (*freeware* atau *shareware*). 

Namun, *malicious adware* masuk ke dalam sub-kategori malware yang disebut **PUA** (*Potentially Unwanted Application*). PUA adalah perangkat lunak tidak diinginkan yang dibundel dengan program sah, yang dapat memperlambat perangkat, memunculkan iklan paksa, atau menginstal perangkat lunak lain tanpa persetujuan pengguna, bahkan jika pengguna sudah secara eksplisit menolak untuk menerima iklan.

### Spyware
*Spyware* juga dikategorikan sebagai PUA. Malware ini digunakan untuk mengumpulkan dan menjual informasi sensitif pengguna tanpa persetujuan mereka. *Spyware* sering kali disembunyikan di dalam *bundleware* (perangkat lunak tambahan yang dikemas bersama aplikasi utama). Hal ini telah menjadi tantangan serius, terutama dalam ekosistem pengembangan perangkat lunak *open-source*, di mana pengembang terkadang kurang memperhatikan bagaimana kode mereka bisa disalahgunakan oleh pihak lain.

### Scareware
Jenis PUA lainnya adalah *scareware*, yang menggunakan taktik manipulasi dengan menakut-nakuti pengguna agar menginfeksi perangkat mereka sendiri. *Scareware* menampilkan peringatan palsu yang seolah-olah berasal dari perusahaan keamanan sah melalui *pop-up* atau email, dengan klaim palsu bahwa file atau data pengguna sedang dalam bahaya dan harus segera "diperbaiki" dengan mengunduh perangkat lunak mereka.

### Fileless Malware
*Fileless malware* tidak perlu diinstal oleh pengguna karena malware ini mengeksploitasi program sah yang sudah ada di dalam sistem untuk menginfeksi komputer. Infeksi ini hanya berada di dalam memori (RAM) dan tidak pernah menyentuh *hard drive* dalam bentuk file fisik, membuatnya sangat tersembunyi (*stealthy*). Malware jenis ini biasanya masuk ke sistem operasi atau bersembunyi di dalam aplikasi tepercaya, dan hanya dapat dideteksi melalui analisis memori yang membutuhkan pemahaman mendalam tentang sistem operasi.

### Rootkits
*Rootkit* adalah malware yang memberikan akses administratif jarak jauh kepada penyerang. Penyerang menggunakan *rootkit* untuk membuka pintu belakang (*backdoor*) ke dalam sistem, memungkinkan mereka menginstal malware lain atau melancarkan serangan jaringan. Penyebarannya sering kali melibatkan dua komponen:
* **Dropper**: Malware yang menyamar sebagai file sah (dokumen, gambar, dll.) untuk menipu target agar membukanya. Saat dibuka, *dropper* akan mengeksekusi dan menyembunyikan kode berbahaya di sistem target.
* **Loader**: Malware yang bertugas mengunduh varian kode berbahaya dari sumber eksternal dan menginstalnya ke sistem target. *Loader* sering digunakan dalam serangan multi-tahap untuk menyiapkan infeksi lanjutan seperti *botnet*.

### Botnet
*Botnet* (singkatan dari *robot network*) adalah kumpulan komputer yang terinfeksi malware dan dikendalikan secara terpusat oleh satu *threat actor* yang disebut **bot-herder**. Virus, *worm*, dan *trojan* sering digunakan sebagai infeksi awal untuk mengubah perangkat menjadi "bot". Penyerang kemudian menggunakan protokol berbagi file, email, atau media sosial untuk memperluas jaringan bot mereka. Setelah terinfeksi, komputer akan melaporkan informasi kembali ke *bot-herder* dan siap untuk mengeksekusi perintah apa pun yang diberikan.

### Ransomware
*Ransomware* adalah serangan di mana *threat actor* mengenkripsi data milik organisasi atau individu, lalu menuntut pembayaran tebusan (biasanya dalam bentuk mata uang kripto) untuk memulihkan akses. Menurut CISA (*Cybersecurity and Infrastructure Security Agency*), kejahatan *ransomware* terus meningkat dan semakin canggih. Serangan ini dapat menyebabkan kerusakan finansial dan operasional yang masifik. Salah satu contoh serangan *ransomware* paling terkenal adalah **WannaCry**, yang melumpuhkan komputer korban hingga tebusan dibayarkan.

## Cryptojacking?
Salah satu jenis malware yang paling terkenal untuk memeras uang adalah *ransomware*. Namun, ada jenis malware lain yang lebih baru dan semakin populer, yaitu **cryptojacking**. 

**Cryptojacking** adalah bentuk malware yang secara diam-diam menginstal perangkat lunak untuk menambang *cryptocurrency* secara ilegal di perangkat korban. *Cryptocurrency* sendiri adalah bentuk uang digital yang memiliki nilai dunia nyata, umumnya dikenal sebagai koin atau token. 

Secara sederhana, **penambangan kripto** (*crypto mining*) adalah proses yang digunakan untuk mendapatkan koin baru. Jika penambangan emas menggunakan alat berat untuk menggali bumi, penambangan kripto menggunakan komputer untuk memproses miliaran baris kode terenkripsi. Semakin banyak komputer yang menambang, semakin besar peluang untuk menemukan koin kripto baru. Sayangnya, para penjahat siber memanfaatkan konsep ini dengan membajak komputer orang lain untuk melakukan penambangan bagi mereka.

## Cara Kerja dan Penyebaran Cryptojacking
Mulai tahun 2017, malware *cryptojacking* mulai digunakan untuk mengambil alih kendali komputer pribadi secara tidak sah. Sejak saat itu, tekniknya menjadi jauh lebih canggih. Saat ini, penjahat siber secara rutin menargetkan server yang rentan (*vulnerable servers*) untuk menyebarkan perangkat lunak penambangan mereka. 

Setiap perangkat yang berkomunikasi dengan server yang terinfeksi tersebut juga akan ikut terinfeksi. Kode berbahaya kemudian berjalan di latar belakang (*background*), menambang koin tanpa sepengetahuan pemilik perangkat.

## Mendeteksi Cryptojacking
Perangkat lunak *cryptojacking* memang dirancang agar sulit dideteksi. Untungnya, profesional keamanan memiliki alat canggih seperti **Intrusion Detection System (IDS)**. IDS adalah aplikasi yang memantau aktivitas sistem dan memberikan peringatan jika terjadi kemungkinan intrusi atau aktivitas abnormal, seperti proses penambangan yang tidak wajar.

Meskipun sangat berguna, IDS memiliki kelemahan utama: bentuk malware baru terkadang bisa lolos dan tetap tidak terdeteksi. Oleh karena itu, penting untuk mengenali tanda-tanda fisik infeksi *cryptojacking* atau malware lainnya pada sebuah perangkat:
* **Penurunan performa (*slowdowns*)**: Ini adalah tanda yang paling mencolok karena perangkat dipaksa bekerja keras di latar belakang.
* **Peningkatan penggunaan CPU**: Sumber daya prosesor tersedot untuk proses penambangan.
* **Crash sistem mendadak**: Perangkat sering mati atau *restart* sendiri karena kepanasan atau kelebihan beban.
* **Baterai cepat habis**: Terutama pada perangkat *mobile* atau laptop yang tidak dicolokkan ke sumber daya.
* **Tagihan listrik yang membengkak**: Proses penambangan kripto sangat intensif terhadap sumber daya dan konsumsi daya.

## Langkah Pencegahan dan Mitigasi
Ada beberapa langkah proaktif yang dapat Anda ambil untuk mengurangi kemungkinan terkena serangan malware seperti *cryptojacking*:
* Menggunakan ekstensi browser yang dirancang khusus untuk memblokir *malware* dan skrip penambangan.
* Menggunakan *ad blockers* (pemblokir iklan) yang andal.
* Menonaktifkan JavaScript pada situs web yang tidak tepercaya.
* Selalu waspada dan *update* terhadap tren ancaman siber terbaru.

Selain melindungi sistem, seorang *security analyst* juga memiliki tanggung jawab untuk mengedukasi orang lain di dalam organisasinya tentang bahaya dan tanda-tanda serangan malware. Meskipun *cryptojacking* masih tergolong relatif baru, serangan ini menjadi semakin umum. Dibutuhkan pengalaman bertahun-tahun untuk sepenuhnya menganalisis bentuk-bentuk baru malware, namun dengan memahami cara kerja dan tanda-tandanya, Anda sudah berada di jalan yang tepat untuk bertahan melawan ancaman ini.

# Eksploitasi Berbasis Web dan Serangan Injeksi (XSS & SQLi)

## Pengantar Eksploitasi Berbasis Web
Semua perangkat lunak berbahaya (*malware*) harus dikirim ke target sebelum dapat bekerja. Selain menggunakan *phishing* dan teknik manipulasi sosial lainnya, penyerang sering menggunakan kelas ancaman luas yang dikenal sebagai **web-based exploits** (eksploitasi berbasis web). 

*Web-based exploits* adalah kode atau perilaku berbahaya yang dimanfaatkan untuk mengeksploitasi kelemahan pengkodean dalam aplikasi web guna mencuri informasi pribadi yang sensitif. Serangan ini terjadi karena aplikasi web berinteraksi dengan banyak pengguna di berbagai jaringan. Penjahat siber biasanya mengeksploitasi interaksi tingkat tinggi ini menggunakan **injection attacks** (serangan injeksi).

**Injection attack** adalah kode berbahaya yang disisipkan ke dalam aplikasi yang rentan. Aplikasi yang terinfeksi sering kali tampak bekerja secara normal karena kode yang disuntikkan berjalan di latar belakang tanpa sepengetahuan pengguna. Aplikasi menjadi rentan terhadap serangan injeksi karena mereka memang diprogram untuk menerima *input* data (seperti ketikan, klik, atau data dari program lain). Jika tidak dikodekan dengan benar untuk memvalidasi dan menangani *input* yang tidak terduga, aplikasi akan menjadi sasaran empuk. Salah satu tantangan terbesar bagi pengembang adalah memikirkan semua cara untuk membersihkan (*sanitize*) *input* dari berbagai objek interaktif di situs web.

## Cross-Site Scripting (XSS)
Salah satu jenis serangan injeksi yang umum dan sangat berbahaya bagi aplikasi web adalah **Cross-Site Scripting (XSS)**. XSS adalah serangan injeksi yang menyisipkan kode ke situs web atau aplikasi web yang rentan, sering kali dengan mengeksploitasi dua bahasa yang digunakan oleh sebagian besar situs web: HTML dan JavaScript. Keduanya dapat memberikan akses kepada penjahat siber ke semua yang dimuat di halaman web yang terinfeksi, termasuk *session cookies*, geolokasi, hingga webcam dan mikrofon.

Ada tiga jenis utama serangan XSS:

* **Reflected XSS**: Skrip berbahaya dikirim ke server dan diaktifkan selama respons server. Contoh umumnya adalah melalui bilah pencarian atau tautan web. Penyerang mengirim tautan yang tampak menuju ke situs tepercaya. Saat korban mengkliknya, permintaan HTTP dikirim ke server yang rentan, dan skrip penyerang dipantulkan kembali (*reflected*) ke browser korban. Browser memuat skrip berbahaya tersebut karena mempercayai respons server, sehingga informasi seperti *session cookies* dikirim kembali ke penyerang.
* **Stored XSS**: Skrip berbahaya tidak disembunyikan di tautan, melainkan disuntikkan secara langsung ke dalam server. Penyerang menargetkan elemen situs yang disajikan kepada pengguna, seperti gambar atau tombol. Elemen yang terinfeksi akan memicu kode berbahaya setiap kali pengguna mengunjungi situs tersebut. Serangan ini sangat merusak karena pengguna tidak memiliki cara untuk mengetahui bahwa situs tersebut telah terinfeksi sebelumnya.
* **DOM-based XSS**: DOM (*Document Object Model*) pada dasarnya adalah kode sumber dari sebuah situs web. Pada serangan ini, skrip berbahaya ada di halaman web yang dimuat oleh browser dan tidak perlu dikirim ke server untuk diaktifkan. Skrip berbahaya sering kali dapat dilihat atau dimanipulasi melalui URL. Misalnya, jika sebuah situs menggunakan nilai parameter di URL untuk memuat tema warna, penyerang dapat mengubah parameter tersebut dan menyembunyikan JavaScript berbahaya di dalam tag HTML. Browser kemudian akan memproses HTML dan menjalankan JavaScript tersebut.

## SQL Injection (SQLi)
Jenis eksploitasi berbasis web lainnya menargetkan cara situs web mengakses informasi dari *database*. Sebagian besar aplikasi web, seperti situs belanja *online*, menggunakan SQL di latar belakang untuk berinteraksi dengan *database* (misalnya, memicu *query* saat pengguna mengklik tombol untuk menambahkan barang ke keranjang).

**SQL Injection** adalah serangan yang mengeksekusi *query* tak terduga pada *database*. Sama seperti XSS, SQL Injection terjadi karena kurangnya *sanitized input* (input yang tidak dibersihkan). Injeksi dilakukan di area situs web yang dirancang untuk menerima masukan pengguna, seperti formulir *login*. 

Situs web yang rentan terhadap SQL Injection akan menyalin *input* pengguna persis seperti yang ditulis ke dalam pernyataan SQL, lalu mengirimkannya ke server untuk menjalankan *query*. Ini adalah cacat desain yang serius karena pengembang sering kali hanya mengantisipasi pengguna normal dan tidak memikirkan kemungkinan penyerang mengeksploitasi kolom *input*. Dengan memasukkan kode SQL tambahan, peretas jahat dapat memaksa server untuk menjalankan *query* berbahaya, yang memungkinkan mereka mencuri informasi sensitif, memodifikasi tabel, atau bahkan mendapatkan hak administratif penuh ke *database*.

## Pencegahan dan Mitigasi
Cara terbaik untuk bertahan melawan serangan injeksi (baik XSS maupun SQLi) adalah dengan menulis kode yang secara ketat membersihkan (*sanitize*) *input*. Pengembang dapat menulis kode untuk mencari dan memfilter karakter spesifik (seperti karakter SQL atau tag HTML) sehingga server memiliki gambaran yang lebih jelas tentang *input* apa yang sebenarnya diharapkan.

Untuk mencegah SQL Injection secara spesifik, praktik terbaik adalah menggunakan **prepared statements** (pernyataan yang disiapkan). *Prepared statements* adalah teknik pengkodean yang mengeksekusi dan memvalidasi pernyataan SQL sebelum meneruskannya ke *database*. Dengan menambahkan beberapa baris kode ini, *input* pengguna dapat divalidasi terlebih dahulu sebelum *query* benar-benar dilakukan, sehingga mencegah kode berbahaya dieksekusi.

# Threat Modeling (Pemodelan Ancaman)

## Mengantisipasi Serangan dengan Threat Modeling
Mempersiapkan diri dari serangan adalah tugas krusial yang menjadi tanggung jawab seluruh tim keamanan. Karena setiap target mulai dari bisnis kecil hingga utilitas publik memiliki aset dan pertahanan yang unik, mengantisipasi serangan adalah kunci utama. Dalam dunia keamanan, hal ini dilakukan melalui aktivitas yang disebut **threat modeling** (pemodelan ancaman). 

Threat modeling adalah proses mengidentifikasi aset, kerentanan (*vulnerabilities*) yang dimilikinya, dan bagaimana aset-aset tersebut terpapar oleh ancaman. Proses ini diterapkan pada segala sesuatu yang perlu dilindungi, baik itu seluruh sistem, aplikasi, maupun proses bisnis, dengan memeriksa semuanya dari perspektif keamanan.

Membuat model ancaman adalah kegiatan yang panjang, sangat mendetail, dan umumnya dianggap sebagai keterampilan tingkat lanjut (*advanced skill*) yang dilakukan oleh sekelompok profesional dengan pengalaman bertahun-tahun. Namun, sebagai seorang analis, Anda tetap akan dilibatkan dalam proses ini. Di lapangan, ada beberapa kerangka kerja (*frameworks*) threat modeling yang digunakan; beberapa lebih cocok untuk keamanan jaringan, sementara yang lain lebih difokuskan pada keamanan informasi atau pengembangan aplikasi.

## Enam Langkah Threat Modeling
Secara umum, terdapat enam langkah utama dalam proses threat modeling:

* **Menentukan ruang lingkup (*Define the scope*)**: Tim menentukan apa yang sedang mereka bangun atau lindungi dengan cara membuat inventaris aset dan mengklasifikasikannya.
* **Mengidentifikasi ancaman (*Identify threats*)**: Tim mendefinisikan semua *threat actors* (aktor ancaman) potensial, baik yang bersifat internal (seperti karyawan yang sengaja membocorkan aset) maupun eksternal (seperti peretas jahat atau bisnis pesaing). Setelah aktor ancaman diidentifikasi, tim akan menyusun **attack tree** (pohon serangan), yaitu sebuah diagram yang memetakan ancaman secara sangat detail terhadap aset-aset yang ada.
* **Mengkarakterisasi lingkungan (*Characterize the environment*)**: Tim menerapkan *attacker mindset* (pola pikir penyerang) terhadap bisnis. Mereka mempertimbangkan bagaimana pelanggan, karyawan, mitra eksternal, dan vendor pihak ketiga berinteraksi dengan lingkungan sistem.
* **Menganalisis ancaman (*Analyze threats*)**: Tim bekerja sama untuk memeriksa pertahanan yang sudah ada dan mengidentifikasi celah atau kesenjangan (*gaps*). Ancaman kemudian diberi peringkat berdasarkan skor risiko yang telah ditetapkan.
* **Mengurangi risiko (*Mitigate risks*)**: Tim membuat rencana untuk bertahan melawan ancaman yang telah dianalisis. Pada tahap ini, mereka memutuskan bagaimana menangani risiko tersebut: apakah akan menghindarinya (*avoid*), mentransfernya (*transfer*), menguranginya (*reduce/mitigate*), atau menerimanya (*accept*).
* **Mengevaluasi temuan (*Evaluate findings*)**: Semua proses yang dilakukan selama latihan didokumentasikan dan perbaikan mulai diterapkan. Tim mencatat keberhasilan yang dicapai serta pelajaran (*lessons learned*) yang didapat untuk menyempurnakan pendekatan threat modeling di masa depan.

Proses yang dieksplorasi di atas merupakan gambaran umum dari threat modeling. Metode ini hanyalah salah satu dari banyak pendekatan yang ada di industri, namun pemahaman ini memberikan fondasi yang kuat tentang bagaimana tim keamanan secara proaktif merancang pertahanan sebelum serangan benar-benar terjadi.

## Kerangka Kerja Threat Modeling yang Umum
Karena melakukan analisis perangkat lunak yang menyeluruh (mulai dari arsitektur hingga tujuan bisnis) membutuhkan banyak waktu dan sumber daya, berbagai kerangka kerja (*frameworks*) telah dikembangkan untuk membuat prosesnya lebih lancar. Pemilihan model yang "tepat" sangat bergantung pada situasi dan jenis risiko yang dihadapi aplikasi.

* **STRIDE**: Dikembangkan oleh Microsoft, kerangka kerja ini umum digunakan untuk mengidentifikasi kerentanan pada enam vektor serangan spesifik: *Spoofing* (pemalsuan identitas), *Tampering* (perusakan/modifikasi data), *Repudiation* (penyangkalan aksi), *Information disclosure* (kebocoran informasi), *Denial of service* (penolakan layanan), dan *Elevation of privilege* (peningkatan hak akses secara ilegal).
* **PASTA (Process of Attack Simulation and Threat Analysis)**: Proses yang berpusat pada risiko (*risk-centric*) yang dikembangkan oleh para pemimpin OWASP dan didukung oleh firma keamanan siber VerSprite. Fokus utamanya adalah menemukan bukti ancaman yang viabel dan merepresentasikannya sebagai sebuah model. PASTA memiliki proses tujuh tahap yang menggabungkan berbagai artefak keamanan lingkungan, seperti laporan *vulnerability assessment*.
* **Trike**: Metodologi dan alat *open-source* yang mengambil pendekatan berpusat pada keamanan (*security-centric*). Trike sering digunakan untuk berfokus pada izin keamanan, kasus penggunaan aplikasi, model hak akses (*privilege models*), dan elemen lain yang mendukung lingkungan yang aman.
* **VAST (Visual, Agile, and Simple Threat)**: Merupakan bagian dari platform otomatis bernama ThreatModeler®. Banyak tim keamanan memilih VAST sebagai cara untuk mengotomatiskan dan merampingkan penilaian *threat modeling* mereka.

## Berpartisipasi dalam Threat Modeling
*Threat modeling* sering kali dipimpin oleh profesional keamanan yang berpengalaman, tetapi hampir tidak pernah dilakukan sendirian. Aplikasi adalah sistem kompleks yang menangani banyak data dan memproses berbagai perintah, sehingga membutuhkan kolaborasi tim.

Salah satu kunci dari *threat modeling* yang efektif adalah dengan **mengajukan pertanyaan yang tepat**:
* Apa yang sedang kita kerjakan?
* Hal buruk apa saja yang bisa terjadi?
* Apa yang kita lakukan untuk mengatasinya?
* Apakah kita sudah menangani semuanya?
* Apakah kita sudah melakukan pekerjaan yang baik?

Mempelajari cara bekerja dengan *data flow diagrams* (diagram aliran data) dan *attack trees* (pohon serangan) memang membutuhkan waktu dan latihan. Namun, siapa pun bisa belajar menjadi *threat modeler* yang efektif. Terlepas dari tingkat pengalaman Anda, berpartisipasi dalam latihan ini selalu dimulai dengan sekadar mengajukan pertanyaan-pertanyaan dasar yang tepat.

# Glosarium Modul 4

* **Angler phishing**: Teknik *social engineering* di mana penyerang menyamar sebagai perwakilan layanan pelanggan (*customer service*) di media sosial untuk menargetkan pengguna yang sedang mengeluh.
* **Advanced persistent threat (APT)**: Kondisi di mana seorang *threat actor* (aktor ancaman) berhasil mempertahankan akses tidak sah ke dalam sebuah sistem untuk jangka waktu yang lama, biasanya untuk memata-matai atau mencuri data.
* **Adware**: Jenis perangkat lunak sah yang terkadang digunakan untuk menampilkan iklan digital di dalam aplikasi, namun bisa disalahgunakan menjadi *malware* jika memaksakan iklan atau memperlambat perangkat.
* **Attack tree**: Diagram visual yang memetakan berbagai ancaman (*threats*) dan jalur serangan terhadap aset-aset organisasi.
* **Baiting**: Taktik *social engineering* yang memancing orang untuk mengorbankan keamanan mereka, misalnya dengan meninggalkan *flashdisk* terinfeksi di tempat umum.
* **Botnet**: Kumpulan komputer yang terinfeksi *malware* dan dikendalikan secara terpusat dari jarak jauh oleh satu *threat actor*, yang dikenal sebagai "bot-herder".
* **Cross-site scripting (XSS)**: Serangan injeksi yang menyisipkan skrip berbahaya ke dalam situs web atau aplikasi web yang rentan, sering kali mengeksploitasi HTML dan JavaScript.
* **Cryptojacking**: Bentuk *malware* yang secara diam-diam menginstal perangkat lunak di perangkat korban untuk menambang *cryptocurrency* secara ilegal.
* **DOM-based XSS attack**: Jenis serangan XSS di mana skrip berbahaya dieksekusi di halaman web yang dimuat oleh browser (berasal dari *Document Object Model*), tanpa perlu dikirim ke server terlebih dahulu.
* **Dropper**: Jenis *malware* yang dikemas dengan kode berbahaya, dikirim, dan diinstal ke sistem target (sering kali menyamar sebagai dokumen atau gambar sah) untuk "menjatuhkan" (*drop*) muatan berbahaya.
* **Fileless malware**: *Malware* yang tidak perlu diinstal sebagai file fisik oleh pengguna karena mengeksploitasi program sah yang sudah ada di sistem (berjalan di memori/RAM) untuk menginfeksi komputer.
* **Hacker**: Siapa pun atau kelompok yang menggunakan komputer dan keahlian teknis untuk mendapatkan akses tidak sah ke data, jaringan, atau sistem.
* **Identity and access management (IAM)**: Kumpulan proses dan teknologi yang membantu organisasi mengelola identitas digital, hak akses, dan otentikasi pengguna di lingkungan IT mereka.
* **Injection attack**: Kode berbahaya yang disisipkan ke dalam aplikasi yang rentan (seperti melalui kolom *input*) untuk memanipulasi sistem atau database.
* **Input validation**: Teknik pemrograman yang memvalidasi *input* dari pengguna dan program lain untuk memastikan data tersebut aman dan memenuhi ekspektasi sistem.
* **Intrusion detection system (IDS)**: Aplikasi atau perangkat yang memantau aktivitas sistem dan jaringan, lalu memberikan peringatan jika mendeteksi kemungkinan intrusi atau aktivitas mencurigakan.
* **Loader**: Jenis *malware* yang bertugas mengunduh varian kode berbahaya tambahan dari sumber eksternal dan menginstalnya ke sistem target yang sudah terinfeksi.
* **Malware**: Singkatan dari *malicious software*; perangkat lunak apa pun yang secara khusus dirancang untuk membahayakan, mengganggu, atau mengeksploitasi perangkat, jaringan, atau sistem komputer.
* **Process of Attack Simulation and Threat Analysis (PASTA)**: Kerangka kerja *threat modeling* populer yang berpusat pada risiko (*risk-centric*) dan digunakan di berbagai industri untuk mensimulasikan serangan.
* **Phishing**: Penggunaan komunikasi digital (seperti email) untuk menipu orang agar membocorkan data sensitif, kredensial, atau mengunduh perangkat lunak berbahaya.
* **Phishing kit**: Kumpulan alat perangkat lunak dan templat yang dibutuhkan oleh penyerang untuk melancarkan kampanye *phishing* dengan cepat.
* **Prepared statement**: Teknik pengkodean database yang mengeksekusi dan memvalidasi pernyataan SQL sebelum meneruskannya ke database, sangat efektif untuk mencegah serangan *SQL injection*.
* **Potentially unwanted application (PUA)**: Jenis perangkat lunak tidak diinginkan yang sering kali dibundel dengan program sah, yang dapat menampilkan iklan paksa, memperlambat perangkat, atau menginstal perangkat lunak lain tanpa persetujuan penuh.
* **Quid pro quo**: Jenis *baiting* yang menipu seseorang dengan menjanjikan imbalan atau layanan (seperti penurunan suku bunga) sebagai ganti akses, informasi, atau uang.
* **Ransomware**: Jenis serangan *malware* di mana penyerang mengenkripsi data atau sistem organisasi dan menuntut pembayaran tebusan (biasanya kripto) untuk memulihkan akses.
* **Reflected XSS attack**: Jenis serangan XSS di mana skrip berbahaya dikirim ke server (misalnya melalui tautan *phishing* atau bilah pencarian) dan "dipantulkan" kembali (*reflected*) ke browser korban sebagai bagian dari respons server.
* **Rootkit**: *Malware* yang memberikan akses administratif jarak jauh tingkat tinggi ke komputer, sering digunakan untuk membuka pintu belakang (*backdoor*) dan menyembunyikan keberadaan *malware* lain.
* **Scareware**: *Malware* yang menggunakan taktik manipulasi psikologis dengan menakut-nakuti pengguna (misalnya melalui peringatan antivirus palsu) agar mereka mengunduh perangkat lunak berbahaya.
* **Smishing**: Penggunaan pesan teks (SMS atau aplikasi *chatting*) untuk menipu pengguna agar membocorkan informasi sensitif atau mengklik tautan berbahaya.
* **Social engineering**: Teknik manipulasi psikologis yang mengeksploitasi kesalahan manusia (*human error*), rasa percaya, atau emosi untuk mendapatkan informasi pribadi, akses, atau barang berharga.
* **Spear phishing**: Serangan *phishing* yang sangat ditargetkan pada pengguna, departemen, atau kelompok spesifik, dan dirancang agar tampak sangat meyakinkan seolah berasal dari sumber tepercaya.
* **Spyware**: *Malware* yang secara diam-diam memantau, mengumpulkan, dan menjual informasi sensitif pengguna tanpa persetujuan mereka.
* **SQL (Structured Query Language)**: Bahasa pemrograman standar yang digunakan untuk membuat, berinteraksi dengan, mengelola, dan meminta informasi dari sebuah *database* relasional.
* **SQL injection (SQLi)**: Serangan injeksi yang mengeksekusi *query* database tak terduga atau berbahaya melalui *input* pengguna yang tidak disanitasi dengan benar.
* **Stored XSS attack**: Jenis serangan XSS di mana skrip berbahaya disuntikkan dan disimpan secara langsung di dalam server (misalnya di database komentar atau profil pengguna), dan akan aktif setiap kali halaman tersebut dimuat oleh pengunjung.
* **Tailgating**: Taktik *social engineering* fisik di mana orang yang tidak berwenang membuntuti atau mengikuti orang yang berwenang masuk ke dalam area terbatas atau gedung keamanan.
* **Threat**: Keadaan, peristiwa, atau aktor apa pun yang memiliki potensi untuk berdampak negatif dan membahayakan aset organisasi.
* **Threat actor**: Individu, kelompok, atau entitas apa pun yang secara sengaja maupun tidak sengaja menimbulkan risiko keamanan.
* **Threat modeling**: Proses proaktif untuk mengidentifikasi aset, kerentanannya, dan bagaimana masing-masing aset tersebut terpapar oleh berbagai ancaman.
* **Trojan horse**: *Malware* yang menyamar dan terlihat seperti file atau program yang sah dan berguna untuk menipu pengguna agar menginstalnya.
* **Vishing**: Eksploitasi komunikasi suara (panggilan telepon atau pesan suara) untuk menipu korban agar memberikan informasi sensitif atau mentransfer uang.
* **Watering hole attack**: Jenis serangan di mana *threat actor* mengompromikan dan menyusupkan *malware* ke situs web sah yang diketahui sering dikunjungi oleh kelompok target tertentu.
* **Whaling**: Kategori serangan *spear phishing* yang secara spesifik ditujukan pada "ikan besar" (*big fish*), yaitu eksekutif tingkat tinggi atau pembuat keputusan dalam sebuah organisasi.
* **Web-based exploits**: Kode atau perilaku berbahaya yang digunakan oleh penyerang untuk memanfaatkan kelemahan pengkodean (*coding flaws*) dalam aplikasi web.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Vulnerabilities%20in%20systems/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 6 - Module 1 ➡️](../../6.%20Sound%20the%20Alarm%20Detection%20and%20Response/Module%201%20-%20Introduction%20to%20detection%20and%20incident%20response/README.md)

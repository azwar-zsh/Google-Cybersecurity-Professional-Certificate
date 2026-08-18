# Fase Deteksi dan Analisis dalam Respons Insiden

## Memasuki Fase Deteksi dan Analisis
Insiden keamanan pasti akan terjadi, dan sebagai seorang analis keamanan, Anda akan ditugaskan untuk menyelidiki serta menanganinya. Dalam **Siklus Hidup Respons Insiden** (*Incident Response Lifecycle*), tahap yang sangat krusial adalah fase **Deteksi dan Analisis** (*Detection and Analysis*). Di sinilah tim respons insiden bekerja untuk memverifikasi dan menganalisis apakah sebuah insiden benar-benar terjadi.

## Deteksi: Menemukan Peristiwa Keamanan
Fase deteksi berfokus pada penemuan peristiwa keamanan secara cepat. Sebagai pengingat, tidak semua *event* (peristiwa) adalah *incident* (insiden), tetapi semua insiden pasti berawal dari sebuah *event*. *Event* hanyalah kejadian biasa yang dapat diamati dalam operasi bisnis sehari-hari, seperti seseorang mengunjungi situs web atau meminta *reset password*.

Alat-alat keamanan seperti **IDS** (*Intrusion Detection System*) dan **SIEM** (*Security Information and Event Management*) bertugas mengumpulkan dan menganalisis data dari berbagai *event* ini untuk mengidentifikasi potensi aktivitas yang tidak biasa. Jika sistem mendeteksi adanya anomali—misalnya, seorang *threat actor* berhasil mendapatkan akses tidak sah ke sebuah akun—maka sistem akan mengirimkan sebuah peringatan (*alert*).

## Analisis: Investigasi dan Validasi
Setelah peringatan (*alert*) diterima, tim keamanan akan memasuki fase Analisis. Tahap ini melibatkan penyelidikan mendalam dan validasi terhadap peringatan tersebut. 

Selama proses analisis, seorang analis harus menerapkan pemikiran kritis dan keterampilan investigasinya untuk memeriksa **Indicators of Compromise (IoC)**. Tujuannya adalah untuk menentukan secara pasti apakah peringatan tersebut merupakan insiden keamanan yang sah atau hanya aktivitas normal.

## Tantangan dalam Deteksi dan Analisis
Meskipun terdengar lurus ke depan, fase ini memiliki beberapa tantangan besar di dunia nyata:

* **Keterbatasan Alat dan Sumber Daya**: Sangat tidak mungkin untuk mendeteksi 100% ancaman. Bahkan alat deteksi terbaik pun memiliki keterbatasan, dan tidak semua organisasi memiliki sumber daya untuk menerapkan alat otomatisasi secara menyeluruh di seluruh infrastruktur mereka. Karena beberapa insiden pada akhirnya tidak dapat dihindari, memiliki rencana respons insiden (*incident response plan*) yang matang sangatlah penting.
* **Volume Peringatan yang Tinggi**: Seorang analis sering kali menerima ratusan hingga ribuan peringatan dalam satu *shift*, yang bisa menyebabkan kelelahan (*alert fatigue*). 
* **Positif Palsu (*False Positives*)**: Sebagian besar waktu, lonjakan volume peringatan disebabkan oleh konfigurasi aturan *alert* yang salah. Misalnya, aturan peringatan yang terlalu luas dan tidak disesuaikan dengan lingkungan spesifik organisasi akan menciptakan banyak positif palsu (peringatan yang dibunyikan untuk aktivitas yang sebenarnya aman).
* **Eksploitasi Kerentanan Baru**: Di sisi lain, lonjakan peringatan yang sah bisa terjadi ketika *threat actor* secara aktif mengeksploitasi kerentanan baru yang baru saja ditemukan oleh publik.

Sebagai seorang analis keamanan, Anda harus membekali diri dengan kemampuan untuk memilah dan menganalisis peringatan secara efektif di tengah kebisingan (*noise*) jaringan, sehingga Anda dapat fokus pada ancaman yang nyata dan mengambil tindakan yang tepat.

## Metode Deteksi Lanjutan (Advanced Detection Methods)
Selama fase Deteksi dan Analisis dalam siklus hidup respons insiden, tim keamanan mengandalkan alat seperti *Intrusion Detection System* (IDS) dan *Security Information and Event Management* (SIEM) untuk mengumpulkan dan menganalisis data. Namun, deteksi otomatis memiliki keterbatasan. Alat-alat ini pada dasarnya hanya dapat mendeteksi apa yang dikonfigurasi untuk dipantau oleh tim keamanan. Jika konfigurasinya tidak tepat, alat tersebut bisa gagal mendeteksi aktivitas mencurigakan dan membiarkan sistem rentan terhadap serangan. 

Karena lanskap ancaman yang terus berkembang dan taktik penyerang yang semakin canggih, tim keamanan perlu menggunakan metode deteksi tambahan yang menggabungkan teknologi dengan analisis manusia untuk meningkatkan cakupan dan akurasi mereka.

## Threat Hunting (Perburuan Ancaman)
**Threat hunting** adalah pencarian ancaman secara proaktif di dalam sebuah jaringan. Metode ini menggabungkan kekuatan teknologi dengan elemen manusia untuk menemukan aktivitas berbahaya yang tersembunyi dan tidak terdeteksi oleh alat otomatis, serta untuk melakukan analisis lebih dalam terhadap deteksi yang ada. 

Salah satu contoh ancaman yang sulit dideteksi oleh alat tradisional adalah **fileless malware**. Jenis malware ini menggunakan teknik penghindaran yang canggih, seperti bersembunyi di memori (RAM) alih-alih menggunakan file atau aplikasi, sehingga dapat melewati metode deteksi tradisional seperti analisis *signature*. Dengan *threat hunting*, analisis manusia yang aktif dipadukan dengan teknologi untuk mengidentifikasi ancaman tersembunyi seperti ini sebelum mereka menyebabkan kerusakan.

Spesialis yang melakukan pekerjaan ini dikenal sebagai **threat hunters**. Mereka meneliti ancaman dan serangan yang baru muncul, lalu menentukan probabilitas organisasi menjadi rentan terhadap serangan tertentu. Dalam operasinya, *threat hunters* menggunakan kombinasi intelijen ancaman (*threat intelligence*), *Indicators of Compromise* (IoC), *Indicators of Attack* (IoA), dan *machine learning* untuk memburu ancaman di dalam jaringan organisasi.

## Threat Intelligence (Intelijen Ancaman)
Organisasi dapat meningkatkan kemampuan deteksi mereka dengan terus memperbarui pengetahuan tentang lanskap ancaman dan memahami hubungan antara lingkungan mereka dengan aktor jahat. Hal ini dilakukan melalui **threat intelligence**, yaitu informasi ancaman berbasis bukti yang memberikan konteks tentang ancaman yang sudah ada atau baru muncul.

*Threat intelligence* dapat berasal dari berbagai sumber publik maupun privat:
* **Industry reports (Laporan industri)**: Sering kali mencakup detail tentang Taktik, Teknik, dan Prosedur (*Tactics, Techniques, and Procedures* / TTP) yang digunakan penyerang.
* **Government advisories (Imbauan pemerintah)**: Mirip dengan laporan industri, imbauan ini juga memberikan rincian mengenai TTP penyerang.
* **Threat data feeds (Aliran data ancaman)**: Menyediakan aliran data terkait ancaman secara berkelanjutan (seperti daftar alamat IP, domain, dan *hash* file) yang sangat berguna untuk melindungi organisasi dari penyerang canggih seperti **Advanced Persistent Threats (APTs)**.

Karena volume *threat intelligence* bisa sangat besar dan sulit dikelola secara manual, organisasi dapat menggunakan **Threat Intelligence Platform (TIP)**. TIP adalah aplikasi yang mengumpulkan, memusatkan, dan menganalisis intelijen ancaman dari berbagai sumber, sehingga organisasi dapat mengidentifikasi dan memprioritaskan ancaman yang relevan dengan lebih baik untuk meningkatkan postur keamanan mereka.

> **Catatan Penting:** *Threat data feeds* sebaiknya digunakan untuk menambahkan konteks pada sebuah deteksi, bukan untuk menggerakkan deteksi secara keseluruhan. Data dari *feeds* harus selalu dievaluasi terlebih dahulu sebelum diterapkan ke dalam sistem organisasi.

## Cyber Deception (Tipuan Siber)
**Cyber deception** melibatkan teknik-teknik yang dengan sengaja menipu aktor jahat dengan tujuan untuk meningkatkan deteksi dan memperbaiki strategi pertahanan. 

Salah satu contoh mekanisme pertahanan siber aktif yang menggunakan teknologi tipuan adalah **honeypots**. *Honeypots* adalah sistem atau sumber daya yang sengaja dibuat sebagai umpan (*decoy*) yang tampak rentan terhadap serangan, dengan tujuan untuk menarik perhatian penyusup potensial. 

Sebagai contoh, tim keamanan dapat membuat file palsu dengan nama yang memancing, seperti "Client Credit Card Information - 2022". File ini dirancang untuk menangkap aktivitas aktor jahat dengan menipu mereka agar mengakses file tersebut karena mengira itu adalah data asli yang sah. Segera setelah aktor jahat mencoba mengakses atau berinteraksi dengan *honeypot* ini, tim keamanan akan langsung menerima peringatan (*alert*), memberikan mereka wawasan berharga tentang taktik penyerang tanpa membahayakan aset produksi yang sebenarnya.

## Pentingnya Otomatisasi dalam Mencari Ancaman
*CI/CD pipeline* memang membantu organisasi merilis perangkat lunak dengan lebih cepat, tetapi di sisi lain, pipeline ini juga membuka celah kerentanan (*vulnerabilities*) baru bagi penyerang. Jika seseorang berhasil menembus *pipeline*, mereka bisa menyisipkan kode berbahaya, mencuri informasi privat, atau bahkan melumpuhkan perangkat lunak. 

Oleh karena itu, pemantauan berkelanjutan (*ongoing monitoring*) yang memanfaatkan otomatisasi sangat krusial. Pemantauan CI/CD yang efektif tidak hanya sekadar mengumpulkan *log*, tetapi menggunakan alat monitoring untuk secara otomatis menemukan aktivitas tidak wajar pada proses *build*, kode, atau tahap *deployment*. Ketika ancaman ini ditemukan, tim keamanan dapat merespons dengan cepat dan membatasi kerusakan. Deteksi ancaman otomatis ini adalah tujuan utama dari keamanan CI/CD yang kuat.

## Indikator Kompromi (IoC) Umum dalam CI/CD Pipeline
Memahami **Indicators of Compromise (IoC)** yang umum terjadi pada CI/CD akan membantu Anda memantau secara efektif dan menemukan insiden keamanan dengan cepat. Berikut adalah beberapa contoh IoC yang harus diwaspadai:

* **Unauthorized Code Changes (Perubahan Kode Tidak Sah)**: Perubahan yang dilakukan oleh orang yang tidak berwenang, dilakukan pada waktu yang tidak wajar (misalnya tengah malam), atau memiliki karakteristik mencurigakan seperti kode yang membingungkan, penghapusan kode dalam jumlah besar tanpa alasan jelas, atau kode yang melanggar aturan penulisan.
* **Suspicious Deployment Patterns (Pola Deployment Mencurigakan)**: *Deployment* ke sistem yang tidak disetujui (misalnya rilis langsung ke *production* dari *branch developer*), terjadi di luar jadwal rilis yang direncanakan, atau dipicu oleh akun otomatis yang tidak seharusnya memiliki hak akses rilis.
* **Compromised Dependencies (Dependency yang Terkompromi)**: Ditemukannya kerentanan (CVE) pada *dependencies* saat pengecekan otomatis, penambahan *dependency* baru yang tidak terduga ke dalam pengaturan *build*, atau upaya mengunduh *dependency* dari sumber tidak resmi.
* **Unusual Pipeline Execution (Eksekusi Pipeline yang Tidak Wajar)**: Tahapan *pipeline* yang biasanya lancar tiba-tiba gagal, durasi eksekusi yang memanjang tanpa alasan yang jelas, atau adanya perubahan urutan langkah eksekusi tanpa persetujuan.
* **Secrets Exposure Attempts (Upaya Paparan Secrets)**: *Log* yang menunjukkan upaya mengakses *secrets* (kunci API, password) dari lokasi yang tidak disetujui di dalam *pipeline*, atau ditemukannya *secrets* yang di-*hardcode* di dalam perubahan kode.

## Keuntungan Pemantauan Proaktif
Dengan memantau *pipeline* CI/CD secara terus-menerus dan berfokus pada deteksi anomali serta IoC, postur keamanan organisasi akan menjadi jauh lebih proaktif. Beberapa manfaat utamanya meliputi:
1. **Merespons Insiden dengan Cepat**: Menemukan IoC lebih awal membantu tim keamanan bereaksi dengan cepat, menghentikan masalah sebelum penyerang mencapai tujuan mereka.
2. **Membatasi Dampak Kerusakan**: Respons yang cepat berdasarkan deteksi IoC akan membatasi seberapa lama penyerang dapat bertahan di dalam *pipeline*, sehingga mengurangi dampak insiden.
3. **Meningkatkan Pengetahuan Ancaman (*Threat Knowledge*)**: Menganalisis IoC memberikan wawasan berharga tentang bagaimana penyerang menargetkan CI/CD Anda, yang sangat berguna untuk meningkatkan strategi *threat hunting* di masa depan.

## Metode Otomatisasi untuk Menemukan Anomali dan IoC
Untuk memantau *pipeline* CI/CD dan secara otomatis mendeteksi ancaman, Anda dapat menggunakan beberapa metode berikut:

### Comprehensive Logging and Auditing
*Log* yang detail adalah fondasi dari pemantauan. Alat monitoring akan memeriksa *log* untuk mencari aktivitas tidak wajar:
* **Pipeline Execution Logs**: Alat khusus akan menggunakan teknik *baselining* otomatis. Mereka menganalisis *log* dari eksekusi *pipeline* yang sukses dan normal untuk membuat profil operasi standar (seperti durasi normal setiap tahap dan tingkat keberhasilan). Penyimpangan dari *baseline* ini, seperti tahap yang memakan waktu terlalu lama atau urutan langkah yang berubah, akan ditandai sebagai IoC.
* **Code Commit, Access, & Deployment Logs**: Memantau siapa yang melakukan *commit* atau *login*, dari mana, dan kapan. *Login* dari negara asing, percobaan *login* yang gagal lalu berhasil, atau *deployment* di waktu aneh adalah indikator kuat adanya kompromi.

### Integrasi SIEM (Security Information and Event Management)
Menghubungkan *log* CI/CD ke platform SIEM memungkinkan deteksi anomali dalam skala besar. SIEM menggunakan *machine learning* dan analitik untuk menemukan pola tidak wajar secara otomatis. Selain itu, Anda dapat mengatur aturan (*rules*) spesifik untuk IoC yang sudah diketahui, seperti:
* Mendeteksi *hash file* berbahaya di hasil *build*.
* Menemukan koneksi dari server CI/CD ke server *Command and Control* (C2) yang dikenal jahat.
* Mendeteksi upaya seseorang mengakses *secrets* di luar langkah *pipeline* yang disetujui.

### Real-time Alerting (Peringatan Waktu Nyata)
Notifikasi otomatis memastikan tim keamanan langsung diberitahu tentang aktivitas mencurigakan. *Alert* harus dikonfigurasi untuk hal-hal seperti kegagalan *build* yang berulang, perubahan kode yang sangat anomali, upaya pencurian *secrets*, serta lalu lintas jaringan tidak wajar yang keluar dari server CI/CD ke lokasi yang tidak dikenal.

### Performance Monitoring dan Continuous Vulnerability Scanning
* **Performance Monitoring**: Meskipun utamanya digunakan untuk memastikan kelancaran sistem, masalah performa seperti server CI/CD yang tiba-tiba lambat atau kehabisan sumber daya dapat menjadi **Indicators of Attack (IoA)**. IoA ini dapat memicu investigasi lebih dalam yang pada akhirnya mengungkap IoC yang tersembunyi.
* **Continuous Vulnerability Scanning**: Memindai infrastruktur CI/CD secara rutin (termasuk alat, *plugin*, dan *containers*) untuk menemukan kelemahan seperti CVE. Kerentanan yang ditemukan ini adalah potensi IoC yang menyoroti area yang harus segera ditambal (*patched*) untuk mencegah kompromi pada *pipeline*.

## Memahami Perbedaan IoC dan IoA
Dalam investigasi insiden keamanan, sangat penting untuk membedakan antara bukti dari serangan yang sudah terjadi dan perilaku serangan yang sedang berlangsung. 

**Indicators of Compromise (IoC)** adalah bukti yang dapat diamati (*observable evidence*) yang menunjukkan tanda-tanda potensi insiden keamanan. IoC memetakan potongan bukti spesifik yang terkait dengan sebuah serangan, seperti nama file yang diketahui sebagai malware. Anda bisa menganggap IoC sebagai bukti yang menunjuk pada sesuatu yang *sudah terjadi*, mirip seperti menyadari ada barang berharga yang dicuri dari dalam mobil. IoC membantu tim keamanan mengidentifikasi "siapa" dan "apa" dari sebuah serangan setelah serangan itu terjadi. Namun, perlu dicatat bahwa IoC tidak selalu menjadi konfirmasi mutlak bahwa insiden keamanan telah terjadi; terkadang IoC bisa saja merupakan akibat dari kesalahan manusia (*human error*), malfungsi sistem, atau alasan lain yang tidak terkait dengan keamanan.

Di sisi lain, **Indicators of Attack (IoA)** adalah serangkaian peristiwa yang diamati yang mengindikasikan adanya insiden yang sedang berlangsung secara *real-time*. IoA berfokus pada identifikasi bukti perilaku (*behavioral evidence*) dari penyerang, termasuk metode dan niat mereka. IoA membantu menemukan "mengapa" dan "bagaimana" dari sebuah serangan yang sedang atau belum diketahui. 

Sebagai contoh untuk membedakan keduanya: mengamati sebuah proses yang tiba-tiba membuat koneksi jaringan adalah contoh dari **IoA** (karena ini adalah perilaku yang sedang terjadi). Sementara itu, nama file dari proses tersebut dan alamat IP yang dihubungi oleh proses itu adalah contoh dari **IoC** yang terkait.

## Konsep Pyramid of Pain
Tidak semua IoC memiliki nilai atau bobot yang sama bagi tim keamanan. Untuk memahami hal ini, peneliti keamanan David J. Bianco menciptakan konsep **Pyramid of Pain**. Konsep ini menangkap hubungan antara jenis IoC dan tingkat kesulitan (atau "rasa sakit" / *pain*) yang dialami oleh aktor jahat ketika IoC tersebut berhasil diblokir oleh tim keamanan.

Setiap jenis IoC dipisahkan ke dalam tingkat kesulitan yang berbeda. Semakin ke atas posisi IoC di dalam piramida, semakin sulit bagi penyerang untuk melanjutkan serangan mereka jika indikator tersebut diblokir. Sebagai contoh, memblokir alamat IP dikategorikan sebagai hal yang "mudah" (*easy*) karena penyerang dapat dengan mudah mengganti IP mereka dan melanjutkan aktivitas tanpa hambatan berarti. Namun, jika tim keamanan mampu memblokir IoC yang berada di puncak piramida, hal itu akan sangat menyulitkan dan memaksa penyerang untuk mengubah cara kerja mereka secara fundamental.

## Tingkatan dalam Pyramid of Pain
Berikut adalah rincian jenis-jenis IoC yang ada di dalam Pyramid of Pain, dari yang paling dasar hingga yang paling sulit bagi penyerang untuk diatasi:

* **Hash values**: Nilai hash yang sesuai dengan file berbahaya yang diketahui. Ini sering digunakan sebagai referensi unik untuk sampel malware tertentu atau file yang terlibat dalam sebuah intrusi.
* **IP addresses**: Alamat protokol internet, seperti `192.168.1.1`.
* **Domain names**: Alamat web atau domain, seperti `www.google.com`.
* **Network artifacts**: Bukti yang dapat diamati yang ditinggalkan atau dibuat oleh aktor jahat di jaringan. Contohnya adalah informasi yang ditemukan dalam protokol jaringan seperti *User-Agent strings*.
* **Host artifacts**: Bukti yang dapat diamati yang dibuat oleh aktor jahat pada sebuah *host* (perangkat apa pun yang terhubung ke jaringan). Contohnya adalah nama file spesifik yang dibuat oleh malware di komputer korban.
* **Tools**: Perangkat lunak atau alat yang digunakan oleh aktor jahat untuk mencapai tujuan mereka. Misalnya, penyerang menggunakan alat *password cracking* seperti John the Ripper untuk melakukan serangan kata sandi guna mendapatkan akses ke sebuah akun.
* **Tactics, techniques, and procedures (TTPs)**: Ini adalah perilaku dari aktor jahat dan merupakan IoC yang paling sulit dideteksi. *Tactics* merujuk pada gambaran tingkat tinggi dari perilaku penyerang. *Techniques* memberikan deskripsi terperinci tentang perilaku yang terkait dengan taktik tersebut. *Procedures* adalah deskripsi yang sangat mendetail dari teknik yang digunakan. Memblokir atau mendeteksi TTPs akan memberikan "rasa sakit" terbesar bagi penyerang karena mereka harus merombak total metode dan operasi serangan mereka.


## Melampaui IoC Tunggal: Membangun Gambaran yang Lebih Besar
Seperti yang telah dipelajari melalui konsep *Pyramid of Pain*, memblokir satu *Indicator of Compromise* (IoC) seperti alamat IP tunggal tidak selalu menghentikan aktor jahat atau memberikan wawasan yang luas tentang sebuah serangan. Berfokus pada satu bukti tunggal ibarat hanya menatap satu bagian kecil dari sebuah lukisan besar; Anda akan kehilangan gambaran utuhnya (*the bigger picture*). Aktor jahat dapat dengan mudah menghindari deteksi dan terus mengompromikan sistem meskipun satu IoC mereka telah diblokir.

Oleh karena itu, analis keamanan membutuhkan cara untuk memperluas penggunaan IoC guna menambahkan konteks pada peringatan (*alerts*). Di sinilah **Threat intelligence** berperan. *Threat intelligence* adalah informasi ancaman berbasis bukti yang memberikan konteks tentang ancaman yang ada atau baru muncul. 

Dengan menambahkan konteks pada sebuah IoC—misalnya, mengidentifikasi artefak lain yang terkait dengan alamat IP mencurigakan, seperti komunikasi jaringan yang tidak biasa atau proses yang aneh—tim keamanan dapat mulai mengembangkan gambaran rinci tentang sebuah insiden. Konteks ini membantu tim mendeteksi insiden lebih cepat dan mengambil pendekatan yang lebih terinformasi serta tepat sasaran dalam respons mereka.

## Kekuatan Crowdsourcing dalam Keamanan Siber
Secara tradisional, respons organisasi terhadap insiden dilakukan secara terisolasi. Tim keamanan akan menerima *alert*, menganalisisnya, dan memperbaikinya tanpa wawasan tambahan dari luar. Tanpa kolaborasi, penyerang dapat dengan mudah melakukan serangan yang sama terhadap berbagai organisasi yang berbeda.

**Crowdsourcing** mengubah paradigma ini dengan mempraktikkan pengumpulan informasi menggunakan input dan kolaborasi publik. Platform *threat intelligence* menggunakan *crowdsourcing* untuk mengumpulkan informasi dari komunitas keamanan siber global, yang mencakup vendor produk keamanan, lembaga pemerintah, dan penyedia *cloud*. 

Beberapa metode dan organisasi berbagi informasi yang umum digunakan meliputi:
* **Information Sharing and Analysis Centers (ISACs)**: Berfokus pada pengumpulan dan berbagi *threat intelligence* spesifik sektor kepada perusahaan-perusahaan dalam industri tertentu (seperti energi, perawatan kesehatan, dll).
* **Open-source intelligence (OSINT)**: Pengumpulan dan analisis informasi dari sumber yang tersedia secara publik untuk menghasilkan intelijen yang dapat ditindaklanjuti terkait aktor ancaman, kerentanan, dan lainnya.

Dengan *crowdsourcing*, ketika satu organisasi mendeteksi serangan, mereka dapat segera mempublikasikan detail serangan (seperti file berbahaya, alamat IP, atau URL) ke alat bersama. Data ini kemudian membantu organisasi lain di seluruh dunia untuk mempertahankan diri dari serangan yang sama, secara efektif memutus rantai keberhasilan penyerang yang mencoba menggunakan taktik yang sama berulang kali.

## Memanfaatkan VirusTotal untuk Analisis Artefak
**VirusTotal** adalah layanan populer yang memungkinkan siapa saja menganalisis file, domain, URL, dan alamat IP yang mencurigakan untuk mendeteksi konten berbahaya. Layanan ini sangat mengandalkan *crowdsourcing* dari komunitas keamanan global. 

Ketika Anda mengirimkan sebuah artefak (seperti *file hash* atau IP) ke VirusTotal, Anda akan mendapatkan laporan yang memberikan informasi mendalam tentang apakah IoC tersebut berbahaya, bagaimana ia terhubung dengan IoC lain, dan sebagainya. Berikut adalah rincian dari tab-tab dalam laporan VirusTotal:

* **Detection**: Menyediakan daftar vendor keamanan pihak ketiga beserta keputusan (*verdict*) deteksi mereka terhadap IoC tersebut (misalnya: *malicious*, *suspicious*, *unsafe*).
* **Details**: Memberikan informasi tambahan yang diekstrak dari analisis statis IoC, seperti berbagai jenis *hashes*, tipe file, ukuran file, *headers*, waktu pembuatan, serta informasi pengiriman pertama dan terakhir.
* **Relations**: Menunjukkan IoC lain yang terhubung dengan artefak tersebut, seperti URL, domain, alamat IP yang dihubungi, atau *dropped files* (jika artefak tersebut adalah file yang dapat dieksekusi).
* **Behavior**: Berisi informasi terkait aktivitas dan perilaku yang diamati setelah artefak dieksekusi di lingkungan terkontrol atau *sandboxed environment*. Ini mencakup taktik dan teknik yang terdeteksi, komunikasi jaringan, tindakan pada *registry* dan sistem file, serta proses yang berjalan.
* **Community**: Tempat di mana anggota komunitas VirusTotal, seperti peneliti atau profesional keamanan, dapat meninggalkan komentar dan wawasan mereka tentang IoC tersebut.

Di bagian atas laporan, terdapat **Vendors' ratio** yang menunjukkan berapa banyak vendor keamanan yang menandai IoC tersebut sebagai berbahaya. Di bawahnya terdapat **Community score** yang didasarkan pada input komunitas. Semakin tinggi deteksi dan skor komunitasnya, semakin besar kemungkinan file tersebut adalah *malware*.

> **Peringatan Privasi:** Data yang diunggah ke VirusTotal akan dibagikan secara publik kepada seluruh komunitas VirusTotal. Berhati-hatilah dengan apa yang Anda提交kan, dan pastikan Anda **tidak** mengunggah informasi pribadi atau data sensitif perusahaan.

## Alat Investigasi dan Threat Intelligence Lainnya
Selain VirusTotal, terdapat beberapa alat investigasi gratis lainnya yang juga berkontribusi pada komunitas keamanan dengan membagikan data yang diunggah kepada mereka:

* **Jotti's malware scan**: Layanan gratis yang memungkinkan Anda memindai file mencurigakan menggunakan beberapa program antivirus sekaligus. (Terdapat batasan jumlah file yang dapat dikirimkan).
* **Urlscan.io**: Layanan gratis yang memindai dan menganalisis URL, lalu memberikan laporan terperinci yang merangkum informasi serta perilaku URL tersebut.
* **MalwareBazaar**: Repositori gratis untuk sampel *malware*. Sampel *malware* adalah sumber *threat intelligence* yang luar biasa dan sering digunakan oleh para profesional untuk keperluan riset dan analisis ancaman lebih lanjut.


# Module 3 - Incident investigation and response

## Memasuki Fase Deteksi dan Analisis
Insiden keamanan pasti akan terjadi, dan sebagai seorang analis keamanan, Anda akan ditugaskan untuk menyelidiki serta menanganinya. Dalam **Siklus Hidup Respons Insiden** (*Incident Response Lifecycle*), tahap yang sangat krusial adalah fase **Deteksi dan Analisis** (*Detection and Analysis*). Di sinilah tim respons insiden bekerja untuk memverifikasi dan menganalisis apakah sebuah insiden benar-benar terjadi.

## Deteksi: Menemukan Peristiwa Keamanan
Fase deteksi berfokus pada penemuan peristiwa keamanan secara cepat. Sebagai pengingat, tidak semua *event* (peristiwa) adalah *incident* (insiden), tetapi semua insiden pasti berawal dari sebuah *event*. *Event* hanyalah kejadian biasa yang dapat diamati dalam operasi bisnis sehari-hari, seperti seseorang mengunjungi situs web atau meminta *reset password*.

Alat-alat keamanan seperti **IDS** (*Intrusion Detection System*) dan **SIEM** (*Security Information and Event Management*) bertugas mengumpulkan dan menganalisis data dari berbagai *event* ini untuk mengidentifikasi potensi aktivitas yang tidak biasa. Jika sistem mendeteksi adanya anomali misalnya, seorang *threat actor* berhasil mendapatkan akses tidak sah ke sebuah akun maka sistem akan mengirimkan sebuah peringatan (*alert*).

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

Dengan menambahkan konteks pada sebuah IoC misalnya, mengidentifikasi artefak lain yang terkait dengan alamat IP mencurigakan, seperti komunikasi jaringan yang tidak biasa atau proses yang aneh tim keamanan dapat mulai mengembangkan gambaran rinci tentang sebuah insiden. Konteks ini membantu tim mendeteksi insiden lebih cepat dan mengambil pendekatan yang lebih terinformasi serta tepat sasaran dalam respons mereka.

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

# Manfaat Dokumentasi dalam Respons Insiden

## Mengapa Dokumentasi Sangat Penting?
Dalam operasi keamanan, mendokumentasikan setiap tindakan seperti apa arti sebuah aturan deteksi saat diaktifkan, tingkat keparahan (*severity*) yang harus ditetapkan, potensi positif palsu (*false positives*), dan cara analis memvalidasi peringatan adalah hal yang sangat krusial. Tanpa dokumentasi yang baik, sebuah tim operasi keamanan tidak akan pernah bisa berkembang atau berskala melampaui satu atau dua analis saja. 

Secara umum, ada tiga manfaat utama yang ditawarkan oleh dokumentasi yang efektif bagi sebuah organisasi:

### 1. Transparansi (*Transparency*)
Ketika sesuatu didokumentasikan, akan ada catatan resmi bahwa hal tersebut telah terjadi, yang berarti informasi relevan dapat diakses oleh pihak yang membutuhkan. Dokumentasi yang transparan sangat berguna sebagai sumber bukti yang sah untuk berbagai keperluan krusial, seperti:
* Klaim asuransi keamanan siber.
* Investigasi kepatuhan regulasi (*regulatory investigations*).
* Proses hukum (*legal proceedings*).

### 2. Standardisasi (*Standardization*)
Dokumentasi menyediakan seperangkat pedoman atau standar baku yang dapat diikuti oleh seluruh anggota organisasi untuk menyelesaikan tugas atau alur kerja (*workflows*). Contoh nyata dari standardisasi melalui dokumentasi adalah penetapan kebijakan, proses, dan prosedur keamanan organisasi. Hal ini sangat membantu dalam menjaga kualitas dan konsistensi pekerjaan karena ada aturan main yang jelas yang harus diikuti oleh semua orang.

### 3. Kejelasan (*Clarity*)
Dokumentasi yang efektif tidak hanya memberikan pemahaman yang jelas kepada anggota tim tentang peran dan tanggung jawab mereka, tetapi juga memberikan panduan teknis tentang cara menyelesaikan pekerjaan tersebut. Sebagai contoh, sebuah buku pedoman (*playbook*) yang memberikan instruksi terperinci akan mencegah ketidakpastian dan kebingungan di tengah tekanan tinggi saat respons insiden sedang berlangsung.

## Pemeliharaan dan Nilai Jangka Panjang
Bidang keamanan siber terus berubah; taktik serangan berevolusi dan persyaratan regulasi sering kali diperbarui. Oleh karena itu, sangat penting untuk secara rutin memelihara, meninjau, dan memperbarui dokumentasi agar tetap relevan dengan perubahan lanskap ancaman yang ada.

Sebagai seorang profesional keamanan, Anda mungkin harus membagi waktu antara tugas teknis dan tanggung jawab dokumentasi. Namun, meluangkan waktu untuk menuliskan tindakan dan temuan Anda akan sangat bermanfaat. Proses ini membantu Anda mengingat fakta dan informasi penting, serta memungkinkan Anda mengevaluasi dan menemukan celah (*gaps*) dari tindakan yang telah Anda ambil sebelumnya. Pada akhirnya, waktu yang Anda investasikan untuk mendokumentasikan insiden tidak hanya berharga untuk pengembangan diri Anda, tetapi juga untuk ketahanan keamanan seluruh organisasi.

## Apa itu Chain of Custody?
Dalam respons insiden, bukti digital harus dipertanggungjawabkan dan dilacak sepanjang siklus hidup insiden. Pelacakan ini menjadi sangat krusial jika bukti tersebut nantinya diminta sebagai bagian dari proses hukum. Untuk memastikan hal ini terjadi, tim keamanan menggunakan sebuah formulir dan proses yang disebut **Chain of Custody** (rantai penahanan). 

*Chain of custody* adalah proses mendokumentasikan kepemilikan dan kontrol atas suatu bukti selama siklus hidup insiden. Segera setelah bukti dikumpulkan, formulir rantai penahanan harus dibuat dan diisi dengan detail setiap kali bukti tersebut ditangani atau dipindahkan.

## Contoh Penerapan dalam Forensik Digital
Mari kita lihat contoh sederhana penggunaan *chain of custody* dalam **digital forensics** (forensik digital), yaitu praktik mengumpulkan dan menganalisis data untuk menentukan apa yang terjadi setelah sebuah serangan.

Bayangkan seorang analis bernama Aisha memverifikasi bahwa sebuah *hard drive* yang dikompromikan memerlukan pemeriksaan oleh tim forensik. Langkah-langkah yang diambil untuk menjaga integritas bukti adalah:
1. Aisha memastikan *hard drive* tersebut **write-protected** (dilindungi dari penulisan/modifikasi) sehingga data di dalamnya tidak dapat diedit atau dihapus.
2. Ia menghitung dan mencatat nilai **cryptographic hash** (fungsi hash kriptografi) dari salinan (*image*) *hard drive* tersebut. Nilai hash ini berfungsi sebagai sidik jari digital; jika ada satu byte saja yang diubah, nilai hash-nya akan berubah.
3. Aisha kemudian mentransfer *hard drive* tersebut ke Colin di departemen forensik, yang kemudian meneruskannya ke Nav, dan akhirnya ke manajer mereka, Arman.

Setiap kali *hard drive* berpindah tangan, perpindahan tersebut **harus dicatat** dalam formulir *chain of custody*. Jika ada upaya pengutak-atikan data pada *hard drive*, hal itu akan langsung terdeteksi karena nilai hash aslinya (yang didokumentasikan oleh Aisha di awal) tidak akan lagi cocok. Proses ini memastikan adanya jejak audit (*paper trail*) yang transparan mengenai siapa yang menangani bukti, serta kapan, di mana, dan mengapa bukti tersebut ditangani.

## Elemen Umum dalam Formulir Chain of Custody
Meskipun tidak ada templat standar industri yang baku untuk *chain of custody*, formulir log ini umumnya mengandung beberapa elemen penting berikut:
* **Deskripsi bukti**: Mencakup informasi pengenal apa pun terkait bukti tersebut, seperti lokasi fisik, nama *host*, alamat MAC, atau alamat IP.
* **Log penahanan (*Custody log*)**: Merinci nama-nama orang yang mentransfer dan menerima bukti.
* **Waktu dan tujuan**: Mencatat tanggal dan waktu bukti dikumpulkan atau ditransfer, serta tujuan dari transfer tersebut.

## Broken Chain of Custody (Rantai Penahanan yang Rusak)
Apa yang terjadi jika bukti dicatat secara tidak benar atau ada entri yang hilang? Kondisi ini dikenal sebagai **broken chain of custody** (rantai penahanan yang rusak), yang terjadi ketika ada inkonsistensi dalam pengumpulan dan pencatatan bukti.

Di pengadilan, dokumen *chain of custody* digunakan untuk menetapkan integritas, keandalan, dan keakuratan bukti. Jika seorang *threat actor* (aktor jahat) mengompromikan sistem, bukti yang valid harus tersedia untuk menentukan tindakan mereka sehingga tindakan hukum yang tepat dapat diambil. Namun, jika terjadi gangguan besar atau ketidaklengkapan dalam rantai penahanan, hal itu dapat meragukan integritas bukti tersebut. Akibatnya, bukti bisa dianggap tidak tepercaya dan **tidak dapat digunakan (tidak sah) di pengadilan**. 

Oleh karena itu, memelihara *chain of custody* yang ketat adalah metode fundamental untuk mempertahankan keabsahan bukti, memastikan bahwa aktor jahat dapat dimintai pertanggungjawaban secara hukum atas tindakan mereka.

## Analogi dan Definisi Playbook
Pernahkah Anda menggunakan rencana perjalanan (*itinerary*) saat berkunjung ke tempat baru? Rencana perjalanan membantu Anda tetap terorganisir, merinci kegiatan, dan memberikan gambaran yang jelas tentang perjalanan Anda. 

Dalam keamanan siber, **Playbook** (buku pedoman) berfungsi dengan cara yang sangat mirip. Playbook adalah manual yang memberikan rincian tentang tindakan operasional apa pun. Dokumen ini memberikan instruksi yang jelas kepada analis keamanan tentang langkah-langkah spesifik yang harus diambil ketika sebuah insiden terjadi, membimbing mereka sepanjang siklus hidup respons insiden.

## Mengapa Playbook Sangat Penting?
Menanggapi insiden keamanan sering kali merupakan situasi yang tidak dapat diprediksi, penuh tekanan, dan kacau. Di tengah kekacauan ini, tim keamanan dituntut untuk bertindak cepat dan efektif. 

Playbook menawarkan struktur dan urutan dengan menguraikan tindakan yang harus diambil untuk insiden tertentu (seperti *ransomware*, pelanggaran data, *malware*, atau serangan DDoS). Dengan mengikuti pedoman ini, tim keamanan dapat:
* Mengurangi dugaan dan ketidakpastian.
* Bertindak dengan cepat dan tanpa ragu-ragu.
* Menggunakan daftar periksa (*checklists*) untuk memastikan tidak ada langkah yang terlewat selama masa-masa stres.

Tanpa playbook, respons yang efektif dan cepat terhadap suatu insiden hampir mustahil untuk dilakukan. Sebagai contoh, sebuah playbook untuk deteksi DDoS mungkin menggunakan diagram *flowchart* yang dimulai dengan menentukan *Indicators of Compromise* (IoC) seperti lalu lintas masuk yang tidak diketahui, dilanjutkan dengan mengumpulkan *log*, dan diakhiri dengan menganalisis bukti.

## Tiga Jenis Playbook
Berdasarkan tingkat otomatisasinya, playbook dibagi menjadi tiga jenis utama:

1. **Non-automated Playbook (Manual)**: Membutuhkan tindakan langkah demi langkah yang dilakukan secara manual oleh seorang analis. Contoh flowchart DDoS di atas adalah bentuk playbook non-otomatis.
2. **Automated Playbook (Otomatis)**: Mengotomatiskan tugas-tugas dalam proses respons insiden, seperti mengkategorikan tingkat keparahan insiden atau mengumpulkan bukti secara otomatis. Alat seperti **SIEM** dan **SOAR** dapat dikonfigurasi untuk menjalankan playbook jenis ini, yang sangat membantu dalam mengurangi waktu penyelesaian (*resolution time*).
3. **Semi-automated Playbook (Semi-Otomatis)**: Menggabungkan tindakan manusia dengan otomatisasi. Tugas-tugas yang membosankan, rawan kesalahan (*error-prone*), atau memakan waktu akan diotomatiskan, sehingga analis dapat memprioritaskan waktu mereka untuk tugas-tugas lain yang membutuhkan pemikiran kritis. Ini adalah cara terbaik untuk meningkatkan produktivitas sekaligus mempercepat resolusi.

## Pemeliharaan dan Pembaruan Playbook
Ancaman siber terus berevolusi, sehingga playbook tidak bisa dibiarkan statis. Agar tetap efektif, playbook harus dipelihara dan diperbarui secara teratur. 

Waktu yang paling tepat untuk meninjau dan memperkenalkan perubahan pada playbook adalah selama fase **Post-incident activity** (aktivitas pasca-insiden), di mana tim dapat mengevaluasi apa yang berhasil, apa yang gagal, dan bagaimana prosedur dapat ditingkatkan untuk menghadapi insiden di masa depan.

# Triase Peringatan (Alert Triage)

## Analogi Triase di Rumah Sakit
Bayangkan departemen gawat darurat di sebuah rumah sakit yang menerima banyak pasien setiap hari. Tidak semua pasien dapat ditangani sekaligus karena sumber daya yang terbatas. Rumah sakit menggunakan proses **triase** (*triage*) untuk mengkategorikan pasien berdasarkan urgensi kondisi mereka. Pasien dengan kondisi mengancam jiwa (seperti serangan jantung) akan ditangani segera, sementara kondisi yang tidak mengancam jiwa (seperti jari patah) mungkin harus menunggu.

## Triase dalam Keamanan Siber
Konsep yang sama diterapkan dalam keamanan siber. Analis keamanan sering kali dibanjiri dengan ribuan peringatan (*alerts*) dalam satu hari. **Triase peringatan** adalah proses memprioritaskan insiden sesuai dengan tingkat kepentingan atau urgensinya sebelum dilakukan eskalasi.

Tidak semua insiden memiliki bobot yang sama. Insiden diurutkan berdasarkan ancaman yang ditimbulkannya terhadap **kerahasiaan, integritas, dan ketersediaan (CIA)** sistem.
* **Contoh Prioritas Tinggi:** Serangan *ransomware*. Ini membutuhkan respons segera karena dapat menyebabkan kerusakan finansial, reputasi, dan operasional yang masif.
* **Contoh Prioritas Rendah:** Karyawan yang menerima email *phishing* tetapi tidak mengklik tautan berbahaya.

## Kapan dan Bagaimana Triase Dilakukan?
Triase dimulai segera setelah insiden terdeteksi dan peringatan dikirim oleh alat pemantauan (seperti SIEM atau IDS). Proses triase umumnya mengikuti langkah-langkah berikut:

1. **Menerima dan Menilai Peringatan**: Langkah pertama adalah menentukan apakah peringatan tersebut adalah **positif palsu** (*false positive*) atau terkait dengan insiden yang sudah ada. Jika valid, peringatan akan diprioritaskan.
2. **Menetapkan Prioritas**: Berdasarkan kebijakan dan pedoman organisasi, tentukan tingkat urgensi peringatan. Tingkat prioritas ini akan menentukan bagaimana tim keamanan merespons.
3. **Menyelidiki dan Mengumpulkan Bukti**: Lakukan analisis mendalam terhadap peringatan dan kumpulkan bukti terkait, seperti log sistem. Pastikan analisis menyeluruh dilakukan agar keputusan yang diambil berbasis data, bukan asumsi.

## Pentingnya Konteks dalam Investigasi
Saat menyelidiki peringatan, analis harus menambahkan konteks untuk menghindari kesimpulan yang salah. Misalnya, jika ada peringatan "upaya login gagal", jangan langsung berasumsi itu serangan. Ajukan pertanyaan investigasi:
* Apakah ada sesuatu yang luar biasa dari peringatan ini?
* Apakah terjadi beberapa kali percobaan login gagal secara beruntun?
* Apakah login terjadi di luar jam kerja normal?
* Apakah login berasal dari luar jaringan atau lokasi yang tidak biasa?

Dengan menambahkan konteks ini, analis dapat membedakan antara kesalahan pengguna biasa dan aktivitas berbahaya yang sesungguhnya.

## Fase Containment, Eradication, dan Recovery
Dalam *Incident Response Lifecycle* (Siklus Hidup Respons Insiden), fase ketiga berfokus pada langkah-langkah praktis untuk menangani insiden yang sedang berlangsung. Fase ini mencakup tiga langkah utama yang sangat saling terkait: **Containment** (Penahanan), **Eradication** (Pemberantasan), dan **Recovery** (Pemulihan). 

Keberhasilan pada tahap penahanan akan mempermudah tahap pemberantasan, yang pada akhirnya memuluskan jalan untuk pemulihan. Secara strategis, fase ini terintegrasi langsung dengan fungsi inti dari **NIST Cybersecurity Framework**, yaitu *Respond* (Merespons) dan *Recover* (Memulihkan).

## Tiga Langkah Utama dalam Penanganan Insiden

### 1. Containment (Penahanan)
Setelah sebuah insiden berhasil dideteksi, langkah pertama yang harus dilakukan adalah membatasinya. *Containment* adalah tindakan untuk membatasi ruang lingkup dan mencegah kerusakan tambahan yang disebabkan oleh insiden tersebut. 

Strategi penahanan biasanya telah diuraikan secara rinci di dalam *incident response plan* (rencana respons insiden) dan akan berbeda tergantung pada jenis insiden yang dihadapi.
* **Contoh Tindakan:** Jika terjadi insiden *malware* pada satu komputer, strategi penahanan yang umum adalah mengisolasi sistem yang terdampak dengan cara memutuskannya dari jaringan. Tindakan ini mencegah *malware* menyebar ke komputer lain, sehingga membatasi kerusakan hanya pada satu sistem yang dikompromikan. Penahanan adalah langkah krusial pertama untuk mulai menghilangkan ancaman dari lingkungan.

### 2. Eradication (Pemberantasan)
Setelah insiden berhasil dikendalikan dan ditahan, tim keamanan akan bekerja untuk menghapus semua jejak insiden melalui tahap *eradication*. Tahap ini melibatkan penghapusan tuntas dan menyeluruh terhadap elemen-elemen insiden dari semua sistem yang terdampak.
* **Contoh Tindakan:** Melakukan pengujian kerentanan (*vulnerability testing*) dan menerapkan *patch* (tambalan) pada celah keamanan yang dieksploitasi oleh ancaman tersebut agar tidak bisa digunakan lagi.

### 3. Recovery (Pemulihan)
Langkah terakhir dalam fase ini adalah *recovery*, yaitu proses mengembalikan sistem yang terdampak kembali ke operasi normal. Sebuah insiden sering kali mengganggu operasional bisnis dan layanan utama, sehingga fokus utama di sini adalah memulihkan layanan tersebut secepat dan seaman mungkin.
* **Contoh Tindakan:** Melakukan *reimaging* (pencitraan ulang/pemasangan ulang sistem operasi) pada sistem yang terpengaruh, mengatur ulang (*reset*) kata sandi pengguna, serta menyesuaikan konfigurasi jaringan seperti memperbarui aturan *firewall* untuk mencegah terulangnya insiden yang sama.

## Sifat Siklus Hidup yang Berulang (Cyclical)
Penting untuk selalu diingat bahwa *Incident Response Lifecycle* bersifat **siklus (cyclical)**, bukan garis lurus. Dalam kenyataannya, beberapa insiden bisa terjadi secara bersamaan atau saling berkaitan satu sama lain. Oleh karena itu, setelah masuk ke tahap pemulihan, tim keamanan mungkin harus kembali ke fase-fase sebelumnya (seperti deteksi atau analisis) jika ditemukan bukti baru atau jika diperlukan penyelidikan tambahan.

# Aktivitas Pasca-Insiden (Post-Incident Activity)

## Fase Terakhir dalam Siklus Hidup Respons Insiden
Setelah tim keamanan berhasil menahan (*contain*), memberantas (*eradicate*), dan memulihkan (*recover*) sistem dari sebuah insiden, apakah pekerjaan mereka selesai? Jawabannya adalah belum. Di bidang keamanan siber, selalu ada hal baru yang bisa dipelajari, baik itu terkait teknologi maupun kerentanan baru. Waktu yang paling tepat untuk pembelajaran dan peningkatan proses ini terjadi selama fase akhir dari siklus hidup respons insiden, yang dikenal sebagai **Post-incident activity** (Aktivitas Pasca-Insiden).

Fase ini melibatkan proses peninjauan kembali seluruh insiden untuk mengidentifikasi area-area yang perlu diperbaiki dalam cara tim menangani insiden tersebut. Selama fase ini, berbagai jenis dokumentasi diperbarui atau dibuat dari awal.

## Laporan Akhir (Final Report)
Salah satu bentuk dokumentasi paling kritis yang dihasilkan pada fase ini adalah **laporan akhir** (*final report*). Laporan akhir adalah dokumentasi komprehensif yang memberikan tinjauan utuh mengenai insiden yang baru saja terjadi. Dokumen ini mencakup garis waktu (*timeline*), rincian lengkap dari semua peristiwa yang terkait dengan insiden, serta rekomendasi strategis untuk pencegahan di masa depan. 

Jika selama insiden berlangsung tujuan utama tim keamanan adalah memfokuskan seluruh upaya pada respons dan pemulihan secepat mungkin, maka setelah insiden selesai, fokus tim bergeser untuk meminimalkan risiko insiden yang sama terulang kembali.

## Pertemuan Lessons Learned (Pelajaran yang Dipetik)
Salah satu cara paling efektif untuk meningkatkan proses respons adalah dengan mengadakan **lessons learned meeting** (pertemuan pelajaran yang dipetik). Pertemuan ini melibatkan semua pihak yang terlibat dalam penanganan insiden dan idealnya diselenggarakan dalam waktu maksimal dua minggu setelah insiden berakhir. 

Selama pertemuan ini, insiden ditinjau secara mendalam untuk menentukan apa yang sebenarnya terjadi, tindakan apa saja yang telah diambil, dan seberapa efektif tindakan tersebut bekerja. Laporan akhir yang telah disusun sebelumnya akan digunakan sebagai dokumen referensi utama selama diskusi berlangsung. Tujuan utama dari pertemuan ini adalah untuk berbagi ide, informasi, dan merumuskan cara meningkatkan upaya respons di masa depan.

Beberapa pertanyaan kunci yang harus dijawab selama pertemuan *lessons learned* meliputi:
* Apa yang sebenarnya terjadi?
* Jam berapa insiden itu terjadi dan berapa lama berlangsung?
* Siapa yang pertama kali menemukannya?
* Bagaimana insiden tersebut berhasil ditahan (*contained*)?
* Tindakan apa yang diambil untuk proses pemulihan (*recovery*)?
* Apa yang bisa dilakukan secara berbeda agar hasilnya lebih baik?

## Budaya Belajar, Bukan Menyalahkan
Tinjauan insiden yang jujur sering kali mengungkap adanya kesalahan manusia (*human error*), baik sebelum deteksi maupun selama proses respons. Kesalahan ini bisa berupa analis keamanan yang tidak sengaja melewatkan satu langkah dalam prosedur pemulihan, atau karyawan yang secara tidak sengaja mengklik tautan pada email *phishing* yang berujung pada penyebaran *malware*. 

Meskipun demikian, **menyalahkan seseorang** atas tindakan yang mereka lakukan atau tidak lakukan **harus sangat dihindari**. Sebaliknya, tim keamanan dan organisasi harus memandang temuan ini sebagai kesempatan emas untuk belajar dari apa yang telah terjadi, memperbaiki celah pada prosedur (seperti memperbarui *playbook* atau menambah pelatihan kesadaran keamanan bagi karyawan), dan secara terus-menerus meningkatkan postur keamanan organisasi secara keseluruhan.

# Glosarium Modul 3

* **Analysis (Analisis)**: Proses penyelidikan dan validasi terhadap peringatan (*alerts*) keamanan untuk menentukan apakah sebuah insiden benar-benar terjadi.
* **Broken chain of custody**: Kondisi di mana terdapat inkonsistensi atau ketidaklengkapan dalam pengumpulan dan pencatatan bukti pada *chain of custody*, yang dapat membuat bukti tidak sah di pengadilan.
* **Business continuity plan (BCP)**: Dokumen yang menguraikan prosedur untuk mempertahankan operasi bisnis selama dan setelah terjadinya gangguan signifikan (*significant disruption*).
* **Chain of custody**: Proses mendokumentasikan kepemilikan dan kontrol atas suatu bukti selama siklus hidup insiden, untuk memastikan integritas bukti dapat dipertanggungjawabkan secara hukum.
* **Containment (Penahanan)**: Tindakan membatasi dan mencegah kerusakan tambahan yang disebabkan oleh sebuah insiden, misalnya dengan mengisolasi sistem yang terdampak dari jaringan.
* **Crowdsourcing**: Praktik pengumpulan informasi menggunakan input dan kolaborasi publik, yang dalam konteks keamanan siber digunakan untuk berbagi *threat intelligence* antar organisasi secara global.
* **Detection (Deteksi)**: Penemuan peristiwa keamanan (*security events*) secara cepat dan tepat waktu.
* **Documentation (Dokumentasi)**: Segala bentuk konten yang direkam (audio, digital, tulisan tangan, atau video) yang digunakan untuk tujuan, instruksi, atau panduan tertentu.
* **Eradication (Pemberantasan)**: Penghapusan tuntas dan menyeluruh terhadap semua elemen insiden dari seluruh sistem yang terdampak, termasuk menutup celah keamanan yang dieksploitasi.
* **Final report (Laporan akhir)**: Dokumentasi yang memberikan tinjauan komprehensif dari sebuah insiden, mencakup garis waktu (*timeline*), rincian peristiwa, dan rekomendasi untuk pencegahan di masa depan.
* **Honeypot**: Sistem atau sumber daya yang sengaja dibuat sebagai umpan (*decoy*) yang tampak rentan terhadap serangan, dengan tujuan menarik dan mendeteksi penyusup potensial.
* **Incident response plan**: Dokumen formal yang menguraikan prosedur langkah demi langkah yang harus diambil oleh organisasi pada setiap tahap respons insiden.
* **Indicators of attack (IoA)**: Serangkaian peristiwa yang diamati yang mengindikasikan adanya insiden yang sedang berlangsung secara *real-time*, berfokus pada "mengapa" dan "bagaimana" dari sebuah serangan.
* **Indicators of compromise (IoC)**: Bukti yang dapat diamati (*observable evidence*) yang menunjukkan tanda-tanda potensi insiden keamanan, berfokus pada "siapa" dan "apa" dari sebuah serangan.
* **Intrusion detection system (IDS)**: Aplikasi yang memantau aktivitas sistem dan jaringan, lalu memberikan peringatan (*alerts*) kepada personel keamanan jika mendeteksi kemungkinan intrusi.
* **Lessons learned meeting**: Pertemuan yang melibatkan semua pihak yang terkait setelah terjadinya insiden besar, untuk meninjau apa yang terjadi, mengevaluasi respons, dan merumuskan perbaikan di masa depan.
* **Open-source intelligence (OSINT)**: Pengumpulan dan analisis informasi dari sumber yang tersedia secara publik untuk menghasilkan intelijen yang dapat ditindaklanjuti terkait ancaman, kerentanan, atau aktor ancaman.
* **Playbook**: Buku pedoman atau manual yang memberikan rincian instruksi tentang tindakan operasional spesifik yang harus diambil saat menghadapi skenario keamanan tertentu.
* **Post-incident activity**: Proses peninjauan kembali sebuah insiden untuk mengidentifikasi area-area yang perlu diperbaiki dalam penanganan insiden, serta memperbarui dokumentasi terkait.
* **Recovery (Pemulihan)**: Proses mengembalikan sistem yang terdampak kembali ke operasi normal, misalnya melalui *reimaging*, *reset* kata sandi, atau penyesuaian konfigurasi jaringan.
* **Resilience (Ketahanan)**: Kemampuan organisasi untuk mempersiapkan diri, merespons, dan memulihkan diri dari berbagai gangguan (*disruptions*).
* **Standards (Standar)**: Referensi atau pedoman yang menginformasikan bagaimana cara menetapkan kebijakan (*policies*) dalam sebuah organisasi.
* **Threat hunting**: Pencarian ancaman secara proaktif di dalam sebuah jaringan, menggabungkan analisis manusia dengan teknologi untuk menemukan ancaman yang tidak terdeteksi oleh alat otomatis.
* **Threat intelligence**: Informasi ancaman berbasis bukti yang memberikan konteks tentang ancaman yang sudah ada atau baru muncul, sering kali bersumber dari laporan industri, imbauan pemerintah, atau *threat data feeds*.
* **Triage**: Proses memprioritaskan insiden berdasarkan tingkat kepentingan atau urgensinya, sehingga masalah yang paling kritis dapat ditangani terlebih dahulu.
* **VirusTotal**: Layanan yang memungkinkan siapa saja menganalisis file, domain, URL, dan alamat IP yang mencurigakan untuk mendeteksi konten berbahaya, dengan dukungan data dari komunitas keamanan global.

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20Network%20monitoring%20and%20analysis/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Network%20traffic%20and%20logs%20using%20IDS%20and%20SIEM%20tools/README.md)

# Module 3 - Vulnerabilities in systems

## Apa itu CI/CD dan Mengapa Penting?
Pipeline **CI/CD** (*Continuous Integration, Continuous Delivery, and Continuous Deployment*) mengotomatiskan seluruh proses rilis perangkat lunak, mulai dari pembuatan kode hingga *deployment*. Otomatisasi inilah yang memungkinkan tim pengembangan modern menjadi *agile* dan merespons kebutuhan pengguna dengan cepat. Mari kita uraikan bagian-bagian utamanya:

### Continuous Integration (CI): Membangun Fondasi yang Kuat
**Continuous Integration (CI)** berfokus pada penggabungan (*merging*) perubahan kode dari berbagai *developer* ke satu lokasi pusat secara berkala. Setiap kali kode diintegrasikan, sistem akan secara otomatis memicu proses seperti *building* dan *testing*. 

*Feedback loop* langsung ini mengungkapkan masalah integrasi segera setelah terjadi, sehingga membantu menangkap masalah lebih awal dan menghasilkan kode berkualitas lebih tinggi. Anda bisa memandangnya sebagai fondasi dari pipeline.

### Continuous Delivery (CD): Siap untuk Dirilis
**Continuous Delivery** berarti kode Anda selalu siap untuk dirilis ke pengguna. Setelah melewati pengujian otomatis, kode secara otomatis di-*deploy* ke *staging environment* (lingkungan praktik) atau disiapkan untuk rilis final. Biasanya, masih diperlukan langkah persetujuan manual (*manual approval*) sebelum naik ke *production*, yang berfungsi sebagai titik kontrol.

### Continuous Deployment (CD): Rilis Sepenuhnya Otomatis
**Continuous Deployment** mengotomatiskan seluruh proses rilis. Perubahan yang lolos semua pemeriksaan otomatis akan langsung di-*deploy* ke lingkungan *production* yang aktif, **tanpa persetujuan manual**. Ini sepenuhnya tentang kecepatan dan efisiensi.

## Manfaat Keamanan dari Continuous Delivery dan Deployment
Anda mungkin bertanya-tanya bagaimana keamanan masuk ke dalam semua otomatisasi ini. Kabar baiknya, Continuous Delivery dan Deployment sebenarnya dapat meningkatkan keamanan. CD memungkinkan Anda membangun pemeriksaan keamanan (*security checks*) langsung ke dalam pipeline *deployment*, sehingga memastikan hanya versi perangkat lunak yang telah diuji secara menyeluruh yang dirilis.

Pemeriksaan keamanan otomatis ini dapat meliputi:
* **Dynamic Application Security Testing (DAST)**: Pengujian otomatis yang menemukan *vulnerabilities* pada aplikasi yang sedang berjalan di lingkungan *staging* yang realistis.
* **Security Compliance Checks**: Pemeriksaan otomatis yang memastikan perangkat lunak memenuhi aturan dan kebijakan keamanan organisasi Anda.
* **Infrastructure Security Validations**: Pemeriksaan yang memastikan sistem yang meng-*hosting* perangkat lunak Anda aman.

## Mengapa Pipeline CI/CD yang Aman Tidak Bisa Ditawar
Melindungi pipeline bukanlah hal opsional; ini sangat penting. Berikut beberapa poin penting mengapa keamanan CI/CD tidak bisa diabaikan:

* **Secure Automation**: CI/CD mengotomatiskan tugas-tugas repetitif seperti *building*, *testing*, dan *deploying*. Ketika otomatisasi diimplementasikan secara aman, ini mengurangi kesalahan dari pekerjaan manual dan mengurangi *human errors* yang menciptakan *vulnerabilities*. Namun, otomatisasi yang tidak aman justru mengotomatiskan pengenalan *vulnerabilities* dalam skala besar.
* **Improved Code Quality Via Security Checks**: Pengujian otomatis dalam CI/CD memeriksa kode secara ketat sebelum rilis, termasuk pengujian keamanan otomatis. Ini menghasilkan lebih sedikit *bugs* dan kelemahan keamanan pada perangkat lunak final, tetapi hanya jika pengujian keamanan terintegrasi secara efektif dalam pipeline.
* **Faster Time to Market for Security Updates**: CI/CD mempercepat rilis, sehingga memungkinkan pengiriman fitur baru, perbaikan *bugs*, dan pembaruan keamanan (*security updates*) lebih cepat. Rilis cepat untuk pembaruan keamanan ini merupakan keuntungan keamanan signifikan dari pipeline CI/CD yang diamankan dengan baik.
* **Enhanced Collaboration and Feedback with Safety Focus**: CI/CD mendorong kolaborasi antara tim *development*, *security*, *testing*, dan *operations*. *Feedback loops* yang cepat membantu mengidentifikasi dan menyelesaikan *vulnerabilities* lebih awal dalam pengembangan. Lingkungan kolaboratif ini esensial untuk membangun keamanan ke dalam pipeline.
* **Reduced Risk**: Rilis yang lebih sering dan lebih kecil (hasil dari CI/CD) lebih tidak berisiko daripada rilis besar yang jarang. Jika masalah muncul (termasuk masalah keamanan), menemukan dan memperbaiki masalah menjadi lebih mudah. Rilis kecil yang sering membatasi dampak potensial dari cacat keamanan yang diperkenalkan dalam satu rilis.

Pada intinya, CI/CD adalah mesin dari pengembangan perangkat lunak *agile* modern yang memungkinkan pengiriman perangkat lunak yang andal, efisien, dan responsif. Namun, pipeline CI/CD yang tidak diamankan dapat menjadi titik masuk utama bagi *vulnerabilities*.

## Kerentanan Umum dalam Pipeline CI/CD
Mengetahui manfaat CI/CD hanyalah separuh dari perjuangan. Anda juga perlu memahami kelemahan keamanan potensial. Berikut adalah beberapa kerentanan umum yang harus diwaspadai:

### Insecure Dependencies: Risiko dari Kode Pihak Ketiga
Pipeline CI/CD sering menggunakan banyak *libraries* dan komponen pihak ketiga. Jika komponen-komponen ini memiliki *vulnerabilities* yang diketahui (*Common Vulnerabilities and Exposures*, atau CVE), *vulnerabilities* tersebut dapat secara tidak sadar ditambahkan ke aplikasi Anda selama proses *build* otomatis.

> **Langkah Tindakan:** Pindai dan perbarui *dependencies* Anda secara berkala. Pastikan Anda menggunakan versi aman dari semua komponen eksternal.

### Misconfigured Permissions: Mengontrol Akses
Kontrol akses yang lemah dalam alat CI/CD, repositori kode, dan sistem terkait adalah kerentanan yang signifikan. Akses tidak sah dapat memungkinkan penyerang untuk memodifikasi kode, konfigurasi pipeline, atau menyuntikkan konten berbahaya.

> **Langkah Tindakan:** Terapkan manajemen akses yang kuat menggunakan **Role-Based Access Control (RBAC)**. Pastikan hanya individu yang berwenang yang dapat mengakses dan mengubah elemen pipeline kritis.

### Lack of Automated Security Testing: Melewatkan Pemeriksaan Kritis
Gagal menyertakan pengujian keamanan otomatis dalam pipeline CI/CD adalah kesalahan serius. Tanpa alat seperti **SAST** dan **DAST**, Anda hampir pasti akan merilis perangkat lunak penuh *vulnerabilities* yang tidak terdeteksi hingga setelah aplikasi berjalan di *production*, yang mengarah pada biaya dan upaya perbaikan yang jauh lebih tinggi.

> **Langkah Tindakan:** Integrasikan pengujian keamanan otomatis (SAST dan DAST) ke dalam pipeline CI/CD Anda. Ini harus menjadi bagian inti dari strategi CI/CD yang aman.

### Exposed Secrets: Melindungi Informasi Sensitif
Menyematkan (*hardcoding*) data sensitif seperti **API keys**, **passwords**, dan **tokens** langsung ke dalam kode atau pengaturan pipeline adalah kesalahan keamanan serius. Jika terekspos, *secrets* ini dapat menyebabkan pelanggaran keamanan besar.

> **Langkah Tindakan:** Jangan pernah *hardcode* secrets. Gunakan *secure vaults* atau alat manajemen *secrets* khusus untuk menyimpan dan mengelola informasi sensitif. Terapkan praktik ini di seluruh tim Anda.

### Unsecured Build Environments: Melindungi Infrastruktur Pipeline
Lingkungan CI/CD itu sendiri (server dan sistem yang menjalankan pipeline Anda) perlu diamankan. Jika lingkungan ini rentan, penyerang dapat mengompromikannya untuk mengubah *builds*, menyuntikkan kode berbahaya, atau mencuri data sensitif.

> **Langkah Tindakan:** Perkuat (*harden*) lingkungan *build* Anda. Gunakan *containers* atau *virtual machines* yang aman untuk meminimalkan risiko pipeline yang dikompromikan.

## Membangun Pipeline CI/CD yang Aman: Defense in Depth
Untuk secara proaktif mengatasi kerentanan-kerentanan ini, pendekatan keamanan berlapis (*layered security*) adalah kuncinya. Berikut adalah praktik terbaik esensial untuk strategi keamanan CI/CD Anda:

* **Integrate Security from the Start (Embrace DevSecOps)**: Adopsi pola pikir **DevSecOps**. Ini berarti membangun keamanan ke dalam setiap tahap pengembangan, mulai dari perencanaan hingga *deployment* dan seterusnya. Ini secara alami mencakup menyematkan pemeriksaan keamanan ke dalam pipeline CI/CD Anda.
* **Implement Strong Access Controls**: Gunakan kebijakan izin ketat berdasarkan prinsip **least privilege**. Hanya berikan akses yang diperlukan ke kode, pengaturan pipeline, dan konfigurasi *deployment*. Gunakan alat seperti **Multi-Factor Authentication (MFA)** dan **Role-Based Access Control (RBAC)** untuk mengamankan lingkungan CI/CD Anda.
* **Automate Security Testing Everywhere**: Jadikan pemindaian dan pengujian keamanan otomatis sebagai bagian fundamental dari proses *build* dan *deployment*. Alat seperti **SAST**, **Software Composition Analysis (SCA)**, dan **DAST** bukan tambahan opsional, melainkan esensial untuk pipeline CI/CD yang aman agar Anda dapat menangkap *vulnerabilities* lebih awal.
* **Keep Dependencies Updated**: Pertahankan inventaris terkini dari semua *dependencies* pihak ketiga, *libraries*, dan *plugins* CI/CD. Perbarui komponen-komponen ini secara berkala untuk menambal *vulnerabilities* keamanan (CVE). Alat seperti **Dependabot** dan **Snyk** dapat mengotomatiskan manajemen *dependencies*.
* **Secure Secrets Management**: Jangan pernah *hardcode* informasi sensitif dalam kode atau konfigurasi pipeline Anda. Wajibkan penggunaan alat manajemen *secrets* khusus seperti **HashiCorp Vault** atau **AWS Secrets Manager**. Simpan, akses, dan rotasi *secrets* secara aman sepanjang proses CI/CD.

## Konsep Defense in Depth
**Defense in depth** adalah model keamanan yang memanfaatkan pendekatan berlapis untuk manajemen kerentanan guna mengurangi risiko. Prinsip utamanya adalah: ketika satu penghalang gagal, penghalang lain akan menggantikannya untuk menghentikan serangan. 

Konsep ini sering disebut sebagai **pendekatan kastil** (*castle approach*) karena sangat menyerupai sistem pertahanan berlapis pada kastil Abad Pertengahan yang sulit ditembus:
* **Parit (*moat*)**: Berfungsi sebagai penghalang pertama untuk mencegah kelompok besar penyerang mencapai dinding kastil.
* **Dinding batu**: Jika beberapa penyerang berhasil melewati parit, mereka akan menghadapi dinding batu raksasa. Kerentanan dari dinding ini adalah bisa dipanjat.
* **Menara pengawas**: Jika penyerang mencoba mengeksploitasi kelemahan dinding dengan memanjatnya, mereka akan langsung dihadang oleh lapisan pertahanan lain, yaitu menara pengawas yang dipenuhi pembela yang siap mencegah mereka masuk.

Setiap tingkat pertahanan pada struktur ini meminimalkan risiko serangan dengan mengidentifikasi kerentanan dan menerapkan kontrol keamanan baru jika satu sistem gagal. Prinsip yang sama persis diterapkan dalam *defense in depth* untuk melindungi aset di dunia siber.

## Lima Lapisan Keamanan Siber
Dalam *cybersecurity*, *defense in depth* umumnya diterapkan menggunakan desain **lima lapisan**. Setiap lapisan memiliki sejumlah kontrol keamanan yang melindungi informasi saat data tersebut bergerak masuk dan keluar melalui jaringan.

1. **Perimeter Layer (Lapisan Perimeter)**
   Ini adalah lapisan pertahanan pertama yang bertugas menyaring akses eksternal. Lapisan ini sangat berfokus pada **otentikasi pengguna**, seperti penggunaan *username* dan *password*. Fungsinya adalah memastikan hanya pihak atau mitra tepercaya yang diizinkan melewati lapisah ini untuk mencapai lapisan pertahanan berikutnya.

2. **Network Layer (Lapisan Jaringan)**
   Lapisan kedua ini lebih selaras dengan proses **otorisasi**. Lapisan jaringan terdiri dari teknologi seperti *network firewall* dan sistem keamanan jaringan lainnya yang mengatur serta memantau lalu lintas data.

3. **Endpoint Layer (Lapisan Titik Akhir / Perangkat)**
   *Endpoint* mengacu pada perangkat fisik yang memiliki akses ke jaringan, seperti laptop, desktop, atau server. Contoh teknologi yang melindungi perangkat di lapisan ini adalah perangkat lunak anti-virus dan proteksi *endpoint* lainnya.

4. **Application Layer (Lapisan Aplikasi)**
   Lapisan ini mencakup semua antarmuka yang digunakan pengguna untuk berinteraksi dengan teknologi. Pada tahap ini, langkah-langkah keamanan diprogram langsung sebagai bagian dari aplikasi itu sendiri. Salah satu contoh kontrol yang paling umum di lapisan ini adalah **Multi-Factor Authentication (MFA)**, seperti mengharuskan pengguna memasukkan *password* sekaligus kode verifikasi yang dikirim melalui SMS.

5. **Data Layer (Lapisan Data)**
   Ini adalah lapisan pertahanan kelima dan terakhir, di mana kita berurusan langsung dengan data penting yang harus dilindungi, seperti Informasi Identitas Pribadi (*Personally Identifiable Information* / PII). Salah satu kontrol keamanan paling krusial di lapisan ini adalah **klasifikasi aset** (*asset classification*) untuk memastikan data sensitif ditangani dan dienkripsi sesuai dengan tingkat kerahasiaannya.

## Open Source Intelligence (OSINT)
**Open Source Intelligence (OSINT)** adalah proses pengumpulan dan analisis informasi dari sumber-sumber yang tersedia secara publik untuk menghasilkan intelijen (*intelligence*) yang dapat ditindaklanjuti. OSINT sangat umum digunakan untuk mendukung aktivitas *cybersecurity*, seperti mengidentifikasi potensi ancaman dan kerentanan.

### Information vs Intelligence
Seringkali istilah informasi dan intelijen digunakan secara bergantian, padahal keduanya memiliki fokus dan tujuan yang berbeda:
* **Information (Informasi)**: Mengacu pada kumpulan data mentah atau fakta tentang suatu subjek.
* **Intelligence (Intelijen)**: Mengacu pada hasil analisis dari informasi untuk menghasilkan pengetahuan atau wawasan (*insights*) yang dapat mendukung pengambilan keputusan.

Sebagai contoh, rilis pembaruan sistem operasi (OS) adalah sebuah *information*. Namun, ketika Anda meneliti berbagai sumber berita *cybersecurity* dan menemukan bahwa pembaruan OS tersebut memiliki kaitan dengan ancaman siber baru, analisis tersebut menjadi *intelligence* yang memandu keputusan organisasi Anda tentang apakah akan menginstal pembaruan tersebut pada workstation karyawan atau tidak.

### Peran OSINT dalam Keamanan
Dalam *Information Security* (InfoSec), tim keamanan menggunakan OSINT untuk memantau forum online dan komunitas *hacker* guna mengawasi kerentanan yang baru muncul. Jika mereka menemukan kelemahan baru pada perangkat lunak yang digunakan perusahaan, tim dapat dengan cepat menilai risiko, memprioritaskan *patching*, dan menerapkan perlindungan yang diperlukan.

Beberapa cara OSINT digunakan untuk menghasilkan intelijen:
* Memberikan wawasan tentang serangan siber.
* Mendeteksi potensi paparan data (*data exposures*).
* Mengevaluasi pertahanan yang sudah ada.
* Mengidentifikasi kerentanan yang tidak diketahui.

### Alat-alat OSINT Populer
Ada sangat banyak informasi *open-source* di internet. Berikut adalah beberapa alat yang dapat membantu proses pengumpulan intelijen Anda:
* **VirusTotal**: Layanan untuk menganalisis file, domain, URL, dan alamat IP yang mencurigakan untuk mendeteksi konten berbahaya.
* **MITRE ATT&CK®**: Basis pengetahuan tentang taktik dan teknik lawan (*adversary*) berdasarkan pengamatan dunia nyata.
* **OSINT Framework**: Antarmuka berbasis web di mana Anda dapat menemukan alat OSINT untuk hampir semua jenis sumber atau platform.
* **Have I been Pwned**: Alat yang dapat digunakan untuk mencari tahu apakah akun email pernah terkena kebocoran data (*breached*).

---

## The OWASP Top 10
**OWASP** (Open Worldwide Application Security Project) adalah yayasan nirlaba yang bekerja untuk meningkatkan keamanan perangkat lunak. OWASP adalah platform terbuka yang digunakan oleh profesional keamanan di seluruh dunia untuk berbagi informasi, alat, dan acara yang berfokus pada pengamanan web.

Salah satu sumber daya OWASP yang paling berharga adalah **OWASP Top 10**. Daftar ini telah diterbitkan sejak tahun 2003 untuk menyebarkan kesadaran tentang kerentanan web yang paling sering ditargetkan. OWASP Top 10 terutama berlaku untuk perangkat lunak baru atau yang dibuat khusus (*custom made*). Banyak organisasi terbesar di dunia merujuk daftar ini selama pengembangan aplikasi untuk memastikan program mereka mengatasi kesalahan keamanan umum. 

> **Pro tip:** Daftar OWASP Top 10 diperbarui setiap beberapa tahun seiring berkembangnya teknologi. Peringkat didasarkan pada seberapa sering kerentanan ditemukan dan tingkat risiko yang ditimbulkannya. Auditor juga menggunakan daftar ini sebagai salah satu referensi saat memeriksa kepatuhan regulasi.

### 10 Kerentanan Umum dalam OWASP Top 10
Berbeda dengan daftar CVE® yang membantu mengidentifikasi perbaikan untuk program yang sudah ada, OWASP Top 10 memengaruhi bagaimana bisnis merancang perangkat lunak baru yang akan berada di jaringan mereka. Berikut adalah kategori kerentanan yang secara rutin masuk dalam peringkat mereka:

* **Broken access control**: Kegagalan pada mekanisme yang membatasi apa yang dapat dilakukan pengguna dalam aplikasi web. Hal ini dapat menyebabkan pengungkapan, modifikasi, atau penghancuran informasi yang tidak sah, serta memberikan akses ke aplikasi bisnis lainnya.
* **Cryptographic failures**: Terjadi ketika bisnis gagal mengenkripsi data sensitif (seperti PII) secara efektif. Misalnya, menggunakan algoritma *hashing* yang lemah seperti MD5 membuat aplikasi lebih berisiko mengalami kebocoran data.
* **Injection**: Terjadi ketika kode berbahaya (*malicious code*) disisipkan ke dalam aplikasi yang rentan (seperti formulir *login*). Ini dapat memberikan pintu belakang (*backdoor*) bagi penyerang untuk mencuri atau memodifikasi kredensial pengguna.
* **Insecure design**: Mengacu pada berbagai kontrol keamanan yang hilang atau diimplementasikan dengan buruk yang seharusnya diprogram ke dalam aplikasi sejak fase pengembangan agar tahan terhadap serangan.
* **Security misconfiguration**: Terjadi ketika pengaturan keamanan tidak diatur atau dipelihara dengan benar. Contoh umumnya adalah ketika bisnis menggunakan pengaturan *default* pada perangkat seperti server jaringan, yang gagal memenuhi tujuan keamanan organisasi.
* **Vulnerable and outdated components**: Berkaitan dengan penggunaan *libraries open-source* yang tidak lagi dipelihara oleh komunitas pengembang. Aplikasi yang menggunakan komponen rentan ini memiliki risiko eksploitasi yang lebih tinggi.
* **Identification and authentication failures**: Terjadi ketika aplikasi gagal mengenali siapa yang seharusnya memiliki akses dan apa yang berwenang mereka lakukan, seperti kegagalan pada sistem *login* yang menjaga privasi pengguna.
* **Software and data integrity failures**: Terjadi ketika pembaruan atau *patch* tidak ditinjau secara memadai sebelum diimplementasikan. Penyerang dapat mengeksploitasi kelemahan ini untuk mengirimkan perangkat lunak berbahaya, yang dapat memicu **supply chain attack** (seperti serangan siber SolarWinds pada tahun 2020).
* **Security logging and monitoring failures**: Kurangnya kemampuan untuk mencatat (*log*) dan melacak peristiwa (seperti upaya *login* pengguna), serta pemantauan dan respons insiden yang tidak memadai.
* **Server-side request forgery (SSRF)**: Terjadi ketika penyerang memanipulasi operasi normal server untuk membaca atau memperbarui sumber daya lain di server tersebut. Ini dimungkinkan ketika sebuah aplikasi di server memiliki kerentanan yang membawa kode berbahaya ke *host server* untuk mengambil data yang tidak sah.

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
* **Saat ini**: Informasi sering kali diakses dari luar jaringan organisasi karena disimpan di **cloud**. Data dapat diakses dari mana saja di dunia. Seseorang bisa berada di satu negara, terbang ke negara lain, dan terus bekerja semuanya terjadi di luar jaringan tradisional organisasi.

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

# Glosarium Modul 3

* **Advanced persistent threat (APT)**: Kondisi di mana seorang *threat actor* berhasil mempertahankan akses tidak sah ke dalam sebuah sistem untuk jangka waktu yang lama.
* **Attack surface**: Semua potensi kerentanan (*vulnerabilities*) yang dapat dieksploitasi oleh *threat actor*.
* **Attack tree**: Diagram yang memetakan ancaman (*threats*) terhadap aset-aset organisasi.
* **Attack vector**: Jalur atau cara yang digunakan penyerang untuk menembus pertahanan keamanan.
* **Bug bounty**: Program yang mendorong *freelance hackers* (peretas lepas) untuk menemukan dan melaporkan kerentanan dengan imbalan hadiah.
* **Common Vulnerabilities and Exposures (CVE®) list**: Kamus yang dapat diakses secara publik berisi daftar kerentanan (*vulnerabilities*) dan eksposur (*exposures*) yang telah diketahui.
* **Common Vulnerability Scoring System (CVSS)**: Sistem pengukuran yang memberikan skor pada tingkat keparahan sebuah kerentanan.
* **CVE Numbering Authority (CNA)**: Organisasi yang secara sukarela menganalisis dan mendistribusikan informasi mengenai CVE yang memenuhi syarat.
* **Defense in depth**: Pendekatan berlapis dalam manajemen kerentanan untuk mengurangi risiko (sering disebut sebagai pendekatan kastil).
* **Exploit**: Cara atau metode untuk mengambil keuntungan dari sebuah kerentanan.
* **Exposure**: Kesalahan atau kekeliruan yang dapat dieksploitasi oleh sebuah ancaman.
* **Hacker**: Siapa pun yang menggunakan komputer untuk mendapatkan akses ke sistem komputer, jaringan, atau data.
* **MITRE**: Kumpulan pusat penelitian dan pengembangan nirlaba.
* **Security hardening**: Proses memperkuat sistem untuk mengurangi kerentanan dan mempersempit *attack surface*-nya.
* **Threat actor**: Individu atau kelompok apa pun yang menimbulkan risiko keamanan.
* **Vulnerability**: Kelemahan yang dapat dieksploitasi oleh sebuah ancaman.
* **Vulnerability assessment**: Proses tinjauan internal terhadap sistem keamanan perusahaan untuk mengidentifikasi kelemahan.
* **Vulnerability management**: Proses berkelanjutan untuk menemukan dan menambal (*patching*) kerentanan.
* **Vulnerability scanner**: Perangkat lunak yang secara otomatis membandingkan kerentanan dan eksposur umum yang telah diketahui dengan teknologi yang terdapat di jaringan.
* **Zero-day**: Eksploitasi yang sebelumnya tidak diketahui, sehingga pengembang memiliki "nol hari" untuk memperbaikinya sebelum serangan terjadi.

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20Protect%20organizational%20assets/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Threats%20to%20asset%20security/README.md)

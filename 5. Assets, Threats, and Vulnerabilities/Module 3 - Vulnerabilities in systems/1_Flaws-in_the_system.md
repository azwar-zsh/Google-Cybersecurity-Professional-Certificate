# Kerentanan dan Keamanan Pipeline CI/CD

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
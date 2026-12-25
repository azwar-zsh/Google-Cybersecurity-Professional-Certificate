# Module 1 - Security Domain

## 8 Domain Keamanan CISSP
Terdapat delapan domain (kategori) keamanan yang diidentifikasi oleh CISSP. Tim keamanan menggunakannya untuk mengatur tugas sehari-hari, mengidentifikasi celah keamanan, dan menetapkan **postur keamanan** (*security posture*). 
*Postur keamanan* adalah kemampuan organisasi untuk mengelola pertahanan terhadap aset dan data penting serta bereaksi terhadap perubahan.
Berikut adalah fokus dari empat domain pertama:

### 1. Security and Risk Management (Keamanan dan Manajemen Risiko)
Domain ini berfokus pada beberapa area utama:
*   **Menentukan Tujuan dan Sasaran Keamanan:** Bertujuan mengurangi risiko terhadap aset dan data penting seperti PII (*Personally Identifiable Information*).
*   **Mitigasi Risiko (*Risk Mitigation*):** Memiliki prosedur dan aturan yang tepat untuk mengurangi dampak risiko (seperti pelanggaran data) dengan cepat.
*   **Kepatuhan (*Compliance*):** Metode utama untuk mengembangkan kebijakan keamanan internal, memenuhi persyaratan peraturan, dan standar independen.
*   **Kelangsungan Bisnis (*Business Continuity*):** Kemampuan organisasi mempertahankan produktivitas sehari-hari dengan menetapkan rencana pemulihan bencana (*disaster recovery plan*).
*   **Peraturan Hukum (*Legal Regulations*):** Mengikuti aturan dan standar perilaku etis untuk meminimalkan kelalaian, penyalahgunaan, atau penipuan.

### 2. Asset Security (Keamanan Aset)
Domain ini difokuskan pada pengamanan aset digital dan fisik.
*   Terkait dengan penyimpanan, pemeliharaan, retensi, dan penghancuran data.
*   Aset penting seperti PII atau SPII (*Sensitive PII*) harus ditangani dan dilindungi dengan aman (baik di komputer, jaringan, atau saat dikumpulkan secara fisik).
*   Mengetahui data apa yang dimiliki dan siapa yang memiliki akses ke sana sangat penting untuk postur keamanan yang kuat.
*   **Contoh Tugas:** Sebagai analis keamanan, Anda mungkin diminta untuk mengawasi penghancuran *hard drive* secara fisik agar data di dalamnya tidak jatuh ke tangan penyerang (*threat actor*).

### 3. Security Architecture and Engineering (Arsitektur dan Rekayasa Keamanan)
Domain ini berfokus pada optimalisasi keamanan data dengan memastikan alat, sistem, dan proses yang efektif tersedia.
*   **Tanggung Jawab Bersama (*Shared Responsibility*):** Konsep inti di mana *semua* individu dalam organisasi mengambil peran aktif dalam menurunkan risiko dan menjaga keamanan fisik maupun virtual.
*   Dengan kebijakan yang mendorong pengguna untuk mengenali dan melaporkan masalah keamanan, banyak masalah dapat ditangani dengan cepat.

### 4. Communication and Network Security (Komunikasi dan Keamanan Jaringan)
Domain ini berfokus pada pengelolaan dan pengamanan jaringan fisik maupun komunikasi nirkabel (*wireless*).
*   Menjaga data dan komunikasi organisasi tetap aman baik secara lokal (*on-premise*), di *cloud*, atau saat terhubung dari jarak jauh (*remote*).
*   **Contoh Kasus:** Karyawan yang bekerja jarak jauh (*remote*) rentan saat menggunakan koneksi Bluetooth atau Wi-Fi publik yang tidak aman. Tim keamanan dapat membatasi akses ke saluran komunikasi berisiko ini di tingkat organisasi agar karyawan tidak melakukan praktik yang tidak aman.

### 5. Identity and Access Management / IAM (Manajemen Identitas dan Akses)
Domain ini berfokus pada akses dan otorisasi untuk menjaga data tetap aman dengan memastikan pengguna mengikuti kebijakan yang ditetapkan untuk mengontrol dan mengelola aset.
*   **Tujuan Utama:** Menjaga sistem dan data organisasi seaman mungkin dengan memastikan akses pengguna terbatas pada apa yang dibutuhkan karyawan untuk bekerja, yang bertujuan mengurangi risiko keseluruhan.
*   **Contoh Kasus:** Jika semua orang di perusahaan menggunakan *login* administrator yang sama, tidak ada cara untuk melacak siapa yang memiliki akses ke data apa, dan tidak mungkin memisahkan aktivitas pengguna yang valid dari pelaku ancaman saat terjadi pelanggaran.
*   **4 Komponen Utama IAM:**
    *   **Identification (Identifikasi):** Pengguna memverifikasi siapa mereka dengan memberikan nama pengguna, kartu akses, atau data biometrik seperti sidik jari.
    *   **Authentication (Autentikasi):** Proses verifikasi untuk membuktikan identitas seseorang, seperti memasukkan kata sandi atau PIN.
    *   **Authorization (Otorisasi):** Terjadi setelah identitas dikonfirmasi dan terkait dengan tingkat akses yang bergantung pada peran dalam organisasi.
    *   **Accountability (Akuntabilitas):** Pemantauan dan pencatatan tindakan pengguna, seperti upaya *login*, untuk membuktikan sistem dan data digunakan dengan benar.

### 6. Security Assessment and Testing (Penilaian dan Pengujian Keamanan)
Domain ini berfokus pada melakukan pengujian kontrol keamanan, pengumpulan dan analisis data, dan melakukan audit keamanan untuk memantau risiko, ancaman, dan kerentanan.
*   **Evaluasi Kontrol:** Melibatkan pemeriksaan tujuan dan sasaran organisasi, serta mengevaluasi apakah kontrol yang digunakan benar-benar mencapai tujuan tersebut untuk mengidentifikasi cara mitigasi yang lebih baik.
*   **Tindakan Analis:** Analis mungkin menggunakan evaluasi ini dan laporan penilaian keamanan untuk meningkatkan kontrol yang ada atau menerapkan kontrol baru.
*   **Contoh Penerapan:** Penerapan kontrol baru mungkin memerlukan penggunaan otentikasi multi-faktor (MFA) untuk melindungi organisasi dengan lebih baik.

### 7. Security Operations (Operasi Keamanan)
Domain ini difokuskan pada melakukan investigasi dan menerapkan langkah-langkah pencegahan.
*   **Urgensi Tinggi:** Investigasi dimulai setelah insiden keamanan diidentifikasi dan membutuhkan rasa urgensi yang tinggi untuk meminimalkan potensi risiko. Jika ada serangan aktif, mengurangi serangan dan mencegah eskalasi sangat penting untuk melindungi informasi pribadi.
*   **Forensik Digital (*Digital Forensics*):** Setelah ancaman dinetralkan, pengumpulan bukti digital dan fisik untuk penyelidikan forensik digital akan dilakukan guna mengidentifikasi kapan, bagaimana, dan mengapa pelanggaran terjadi.
*   **Tujuan Investigasi:** Membantu tim keamanan menentukan area untuk perbaikan dan tindakan pencegahan di masa depan.

### 8. Software Development Security (Keamanan Pengembangan Perangkat Lunak)
Domain ini berfokus pada penggunaan praktik pengkodean yang aman (*secure coding practices*) sebagai pedoman untuk membuat aplikasi dan layanan yang aman.
*   **SDLC (Software Development Life Cycle):** SDLC adalah proses efisien yang digunakan untuk membangun produk dan fitur perangkat lunak dengan cepat, di mana keamanan harus diintegrasikan sepenuhnya ke dalam produk.
*   **Contoh Integrasi Keamanan:** Melakukan tinjauan desain yang aman selama fase desain, tinjauan kode aman selama fase pengembangan dan pengujian, serta pengujian penetrasi (*penetration testing*) selama fase penerapan dan implementasi.
*   **Manfaat:** Memastikan bahwa keamanan tertanam di setiap langkah untuk menjaga perangkat lunak tetap aman, melindungi data sensitif, dan mengurangi risiko yang tidak perlu.

## Ancaman, Risiko, dan Kerentanan
Sebagai analis keamanan tingkat pemula, salah satu peran Anda adalah menangani aset digital dan fisik organisasi. **Aset (*Assets*)** adalah segala sesuatu yang dianggap memiliki nilai bagi organisasi (seperti ruang kantor fisik, komputer, *Personally Identifiable Information* / PII pelanggan, dan *Intellectual Property* / kekayaan intelektual seperti paten atau hak cipta). 
Sayangnya, organisasi beroperasi di lingkungan yang penuh dengan ancaman, risiko, dan kerentanan terhadap aset-aset tersebut.

### 1. Ancaman (*Threats*)
Ancaman adalah keadaan atau peristiwa apa pun yang dapat berdampak negatif pada aset. 
*   **Contoh Ancaman Utama:** *Social Engineering* (rekayasa sosial), yaitu teknik manipulasi yang mengeksploitasi kesalahan manusia untuk mendapatkan informasi pribadi, hak akses, atau barang berharga.
*   **Phishing:** Ini adalah salah satu metode *social engineering* yang paling umum, menggunakan tautan berbahaya (*malicious link*) di dalam email yang seolah-olah berasal dari sumber yang sah. Tujuannya adalah untuk mencuri data sensitif seperti *username*, kata sandi, atau informasi perbankan.

### 2. Risiko (*Risks*)
Risiko berbeda dengan ancaman. Risiko adalah segala sesuatu yang dapat memengaruhi kerahasiaan (*confidentiality*), integritas (*integrity*), atau ketersediaan (*availability*) suatu aset. Singkatnya, risiko adalah **kemungkinan** terjadinya sebuah ancaman.
*   **Contoh Risiko:** Kurangnya protokol pencadangan (*backup protocols*) untuk memastikan informasi dapat dipulihkan jika terjadi insiden keamanan atau kecelakaan.

Organisasi biasanya menilai tingkat risiko aset berdasarkan kemungkinan ancaman dan nilai aset tersebut:
1.  **Risiko Rendah (*Low Risk*):** Aset berupa informasi publik yang, jika dikompromikan, tidak akan merusak reputasi atau keuangan organisasi (contoh: konten situs web publik atau data penelitian yang sudah dipublikasikan).
2.  **Risiko Menengah (*Medium Risk*):** Informasi non-publik yang dapat menyebabkan kerusakan finansial, reputasi, atau operasional jika bocor (contoh: rilis awal laporan pendapatan kuartalan yang dapat memengaruhi harga saham).
3.  **Risiko Tinggi (*High Risk*):** Informasi yang dilindungi oleh undang-undang atau peraturan, yang dampaknya akan sangat parah bagi organisasi jika dikompromikan (contoh: kebocoran SPII, PII, atau kekayaan intelektual).

### 3. Kerentanan (*Vulnerabilities*)
Kerentanan adalah kelemahan yang dapat dieksploitasi atau dimanfaatkan oleh ancaman. Perlu diingat bahwa **harus ada ancaman dan kerentanan** agar sebuah risiko bisa terjadi.
*   **Contoh Kerentanan Teknis:** *Firewall*, perangkat lunak (*software*), atau aplikasi yang sudah usang (*outdated*); kata sandi yang lemah; atau data rahasia yang tidak dilindungi.
*   **Manusia sebagai Kerentanan:** Tindakan orang-orang (klien, vendor eksternal, atau karyawan) dapat sangat memengaruhi keamanan jaringan internal organisasi.

### 4. Peran Analis dan Upaya Mitigasi
Menjaga keamanan harus menjadi upaya bersama (*unified effort*). Analis tingkat pemula sangat berperan dalam mengidentifikasi dan mengurangi kerentanan melalui langkah-langkah berikut:
*   **Edukasi Pengguna:** Mendidik dan memberdayakan orang agar lebih sadar akan keamanan (*security awareness*), misalnya mengajari cara mengidentifikasi email *phishing*.
*   **Keamanan Fisik:** Menggunakan kartu akses (*access cards*) untuk membatasi ruang fisik hanya bagi karyawan dan mencegah pengunjung luar yang tidak berkepentingan.
*   **Pemantauan Aktif:** Memantau dan mendokumentasikan akses karyawan ke aset penting secara aktif.
*   **Budaya Keamanan:** Mendorong karyawan untuk selalu melaporkan aktivitas yang mencurigakan.

## Ransomware, Lapisan Web, dan Dampak Keamanan
Dalam materi ini, kita akan membahas jenis *malware* yang disebut *ransomware*. Kemudian, kita juga akan membahas tiga lapisan web dan tiga dampak utama dari ancaman, risiko, dan kerentanan pada operasi organisasi.

### 1. Ransomware
*Ransomware* adalah serangan berbahaya di mana penyerang (*threat actor*) mengenkripsi data organisasi, kemudian meminta pembayaran (tebusan) untuk memulihkan akses.
*   **Dampak Awal:** Setelah disebarkan, *ransomware* dapat membekukan sistem jaringan, membuat perangkat tidak dapat digunakan, dan mengunci data rahasia sehingga tidak dapat diakses.
*   **Kunci Dekripsi (*Decryption Key*):** Penyerang menuntut tebusan sebelum memberikan kunci dekripsi (berfungsi seperti kata sandi) agar organisasi dapat kembali menjalankan operasi bisnis normal mereka.
*   **Web Gelap (*Dark Web*):** Negosiasi tebusan atau pembocoran data yang dicuri oleh penyerang umumnya dilakukan melalui jaringan web gelap.

### 2. Tiga Lapisan Web
Meskipun banyak orang menggunakan mesin pencari standar untuk menjelajah internet, itu hanyalah sebagian kecil dari keseluruhan web. Web sebenarnya terdiri dari tiga lapisan:
*   **Surface Web (Web Permukaan):** Lapisan yang paling banyak digunakan. Berisi konten yang bebas diakses menggunakan *browser* web standar.
*   **Deep Web (Web Dalam):** Lapisan yang membutuhkan otorisasi (izin) untuk mengaksesnya. Contohnya adalah intranet organisasi yang hanya dapat diakses oleh karyawan yang memiliki akses yang sah.
*   **Dark Web (Web Gelap):** Lapisan yang hanya dapat diakses dengan menggunakan perangkat lunak khusus. Lapisan ini sering memiliki konotasi negatif karena sangat disukai oleh penjahat siber berkat kerahasiaan (*anonymity*) yang ditawarkannya.

### 3. Tiga Dampak Utama dari Ancaman, Risiko, dan Kerentanan
Ketika aset organisasi dikompromikan (misalnya oleh serangan *malware*), terdapat tiga dampak utama yang dapat dialami:

**A. Dampak Finansial (*Financial Impact*)**
Konsekuensi keuangan dari sebuah serangan bisa sangat signifikan. Ini mencakup terhentinya produksi dan layanan, biaya untuk memperbaiki masalah teknis, serta denda tambahan jika insiden tersebut terjadi akibat ketidakpatuhan terhadap hukum dan peraturan keamanan.

**B. Pencurian Identitas (*Identity Theft*)**
Menyimpan data sensitif (seperti informasi pribadi pelanggan, karyawan, dan vendor luar) menghadirkan risiko besar bagi organisasi. Data sensitif seperti Informasi Identitas Pribadi (PII) dapat dicuri lalu dijual atau dibocorkan di *dark web*. Di sana, para penyerang dapat bertransaksi tanpa takut akan konsekuensi hukum karena tingginya tingkat kerahasiaan.

**C. Kerusakan Reputasi (*Reputational Damage*)**
Basis pelanggan yang solid sangat penting untuk mendukung misi dan tujuan keuangan organisasi. Kerentanan yang dieksploitasi dapat menyebabkan hilangnya kepercayaan, sehingga pelanggan beralih ke pesaing. Selain itu, liputan media yang buruk (*bad press*) dapat menyebabkan kerusakan permanen pada reputasi organisasi. Kebocoran data pelanggan juga hampir selalu diikuti oleh hukuman hukum dan denda.

## NIST Risk Management Framework (RMF)
Institut Standar dan Teknologi Nasional (NIST) menyediakan banyak *framework* (kerangka kerja) yang digunakan oleh profesional keamanan untuk mengelola risiko, ancaman, dan kerentanan. Salah satu yang sangat penting adalah **NIST Risk Management Framework (RMF)**. 
Sebagai analis tingkat pemula (*entry-level*), Anda mungkin tidak terlibat langsung dalam semua langkah ini. Namun, memiliki pemahaman dasar yang kuat tentang cara mengurangi dan mengelola risiko menggunakan RMF dapat membedakan Anda dari kandidat lain saat mencari pekerjaan di bidang keamanan.

### 7 Langkah dalam NIST RMF

**1. Prepare (Mempersiapkan)**
*   Langkah ini mengacu pada kegiatan yang diperlukan untuk mengelola risiko keamanan dan privasi sebelum terjadinya pelanggaran (*breach*). 
*   Analis tingkat pemula biasanya menggunakan langkah ini untuk memantau risiko dan mengidentifikasi *security controls* (kontrol keamanan) yang dapat digunakan untuk mengurangi risiko tersebut.

**2. Categorize (Mengkategorikan)**
*   Langkah ini digunakan untuk mengembangkan proses dan tugas manajemen risiko. 
*   Profesional keamanan mengembangkan tugas tersebut dengan memikirkan bagaimana kerahasiaan (*confidentiality*), integritas (*integrity*), dan ketersediaan (*availability*) sistem serta informasi dapat dipengaruhi oleh suatu risiko. 
*   Analis harus memahami cara mengikuti proses yang ditetapkan organisasi untuk mengurangi risiko terhadap aset penting, seperti informasi pelanggan pribadi.

**3. Select (Memilih)**
*   Berfokus pada memilih, menyesuaikan, dan mendokumentasikan kontrol keamanan yang melindungi organisasi. 
*   Contoh penerapannya adalah menjaga pedoman tetap terbaru atau membantu mengelola dokumentasi lain yang memungkinkan tim mengatasi masalah dengan lebih efisien.

**4. Implement (Menerapkan)**
*   Menerapkan rencana keamanan dan privasi di dalam organisasi. Memiliki rencana yang baik sangat penting untuk meminimalkan dampak dari risiko keamanan yang sedang berlangsung. 
*   Contoh: Jika Anda melihat pola di mana karyawan terus-menerus membutuhkan *reset* kata sandi, menerapkan perubahan pada persyaratan kata sandi dapat membantu menyelesaikan masalah ini.

**5. Assess (Menilai)**
*   Menentukan apakah kontrol keamanan yang telah ditetapkan sudah diterapkan dengan benar. 
*   Penting untuk meluangkan waktu menganalisis apakah protokol, prosedur, dan kontrol yang ada benar-benar memenuhi kebutuhan organisasi agar dapat beroperasi seefisien mungkin. 
*   Pada langkah ini, analis mengidentifikasi kelemahan potensial dan menentukan apakah alat, prosedur, atau protokol organisasi harus diubah untuk mengelola risiko dengan lebih baik.

**6. Authorize (Mengotorisasi)**
*   Berarti bertanggung jawab atas risiko keamanan dan privasi yang mungkin ada di dalam organisasi. 
*   Bagi seorang analis, langkah ini dapat melibatkan pembuatan laporan, pengembangan rencana tindakan, dan penetapan pencapaian (*milestones*) proyek yang selaras dengan tujuan keamanan organisasi Anda.

**7. Monitor (Memantau)**
*   Menyadari dan mengamati bagaimana sistem beroperasi sehari-hari. Menilai dan memelihara operasi teknis adalah tugas harian analis.
*   Bagian dari mempertahankan tingkat risiko yang rendah adalah mengetahui bagaimana sistem saat ini mendukung tujuan keamanan organisasi. Jika sistem yang ada tidak memenuhi tujuan tersebut, perubahan mungkin diperlukan. 
*   Analis perlu memastikan bahwa prosedur tersebut bekerja sebagaimana mestinya untuk meminimalkan risiko bagi organisasi dan orang-orang yang dilayaninya.

# Glosarium Modul 1

*   **Assess (Menilai):** Langkah kelima dari NIST RMF yang berarti menentukan apakah kontrol yang telah ditetapkan sudah diterapkan dengan benar.
*   **Authorize (Mengotorisasi):** Langkah keenam dari NIST RMF yang mengacu pada tanggung jawab atas risiko keamanan dan privasi yang mungkin ada di dalam suatu organisasi.
*   **Business continuity (Kelangsungan bisnis):** Kemampuan organisasi untuk mempertahankan produktivitas sehari-hari dengan menetapkan rencana pemulihan bencana (*disaster recovery plans*).
*   **Categorize (Mengkategorikan):** Langkah kedua dari NIST RMF yang digunakan untuk mengembangkan proses dan tugas manajemen risiko.
*   **External threat (Ancaman eksternal):** Apa pun yang berasal dari luar organisasi yang berpotensi membahayakan aset organisasi.
*   **Implement (Menerapkan):** Langkah keempat dari NIST RMF yang berarti menerapkan rencana keamanan dan privasi di dalam organisasi.
*   **Internal threat (Ancaman internal):** Karyawan saat ini atau mantan karyawan, vendor eksternal, atau mitra tepercaya yang menimbulkan risiko keamanan bagi organisasi.
*   **Monitor (Memantau):** Langkah ketujuh dari NIST RMF yang berarti menyadari dan mengamati bagaimana sistem beroperasi sehari-hari.
*   **Prepare (Mempersiapkan):** Langkah pertama dari NIST RMF yang berkaitan dengan aktivitas yang diperlukan untuk mengelola risiko keamanan dan privasi sebelum terjadinya pelanggaran (*breach*).
*   **Ransomware:** Serangan berbahaya di mana penyerang (*threat actors*) mengenkripsi data organisasi dan menuntut pembayaran (tebusan) untuk memulihkan akses.
*   **Risk (Risiko):** Segala sesuatu yang dapat berdampak pada kerahasiaan (*confidentiality*), integritas (*integrity*), atau ketersediaan (*availability*) suatu aset.
*   **Risk mitigation (Mitigasi risiko):** Proses memiliki prosedur dan aturan yang tepat untuk dengan cepat mengurangi dampak dari suatu risiko, seperti pelanggaran data.
*   **Security posture (Postur keamanan):** Kemampuan organisasi untuk mengelola pertahanannya terhadap aset dan data penting serta bereaksi terhadap perubahan ancaman.
*   **Select (Memilih):** Langkah ketiga dari NIST RMF yang berarti memilih, menyesuaikan, dan mendokumentasikan kontrol keamanan yang melindungi organisasi.
*   **Shared responsibility (Tanggung jawab bersama):** Gagasan bahwa *semua* individu di dalam organisasi mengambil peran aktif dalam menurunkan risiko dan menjaga keamanan fisik maupun virtual.
*   **Social engineering (Rekayasa sosial):** Teknik manipulasi yang mengeksploitasi kesalahan manusia untuk mendapatkan informasi pribadi, akses, atau barang berharga.
*   **Vulnerability (Kerentanan):** Sebuah kelemahan yang dapat dieksploitasi atau dimanfaatkan oleh suatu ancaman.

---

[⬅️ Sebelumnya: Course 1 - Module 4](../../1.%20Foundations%20of%20Cybersecurity/Module%204%20-%20Cybersecurity%20tools%20and%20programming%20languages/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Security%20Frameworks%20and%20Control/README.md)

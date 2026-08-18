# Kontrol Akses, Siklus Hidup Data, dan Regulasi Privasi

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
# Threat Modeling (Pemodelan Ancaman)

## Mengantisipasi Serangan dengan Threat Modeling
Mempersiapkan diri dari serangan adalah tugas krusial yang menjadi tanggung jawab seluruh tim keamanan. Karena setiap target—mulai dari bisnis kecil hingga utilitas publik—memiliki aset dan pertahanan yang unik, mengantisipasi serangan adalah kunci utama. Dalam dunia keamanan, hal ini dilakukan melalui aktivitas yang disebut **threat modeling** (pemodelan ancaman). 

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


# Module 2 - Security Frameworks and Control

## 1. Apa itu Kerangka Kerja Keamanan (*Security Framework*)?
*   **Definisi:** Kerangka kerja keamanan adalah pedoman yang digunakan untuk membangun rencana guna membantu mengurangi risiko dan ancaman terhadap data serta privasi, seperti serangan *social engineering* (manipulasi sosial) dan *ransomware*.
*   **Cakupan Fisik dan Virtual:** Keamanan melibatkan lebih dari sekadar ruang virtual; aspek fisik juga menjadi bagian penting. Sebagai contoh, akses masuk ke dalam gedung sering kali memerlukan penggunaan kartu kunci atau lencana (*badge*).
*   **Fungsi Lain:** Kerangka kerja juga menyediakan panduan tentang cara mencegah, mendeteksi, dan menanggapi pelanggaran keamanan (*security breaches*).

### Manusia sebagai Faktor Risiko Utama
*   Faktor manusia sering kali menjadi tantangan atau ancaman terbesar dalam keamanan, terutama dalam menghadapi serangan manipulasi sosial seperti *phishing* yang menargetkan para karyawan.
*   Oleh karena itu, kerangka kerja dapat dimanfaatkan untuk membuat rencana guna **meningkatkan kesadaran karyawan (*employee awareness*)** dan mendidik mereka cara melindungi organisasi, rekan kerja, dan diri mereka sendiri.
*   **Pentingnya Edukasi:** Memberikan pelatihan kepada karyawan untuk mengenali tanda bahaya (*red flags*) atau potensi ancaman sangat krusial, disertai dengan prosedur yang jelas untuk melaporkan serta mengatasi masalah keamanan dengan cepat.

### Peran Analis Keamanan
*   Sebagai seorang analis, sangat penting bagi Anda untuk memahami dan menerapkan rencana yang telah ditetapkan organisasi.
*   Tujuannya adalah untuk menjaga keselamatan organisasi, para karyawannya, serta orang-orang yang dilayaninya dari serangan manipulasi sosial, pelanggaran, dan berbagai insiden keamanan berbahaya lainnya.

## Apa itu Kontrol Keamanan (*Security Controls*)?
Kontrol keamanan adalah perlindungan (*safeguards*) yang dirancang khusus untuk mengurangi risiko keamanan tertentu. 

Tiga jenis kontrol keamanan umum meliputi:

*   **Enkripsi (*Encryption*):** 
    Proses konversi data dari format yang dapat dibaca (*plaintext*) ke format yang dikodekan (*ciphertext*). *Ciphertext* adalah pesan mentah terenkripsi yang tidak dapat dibaca oleh manusia maupun komputer sampai didekripsi kembali menjadi *plaintext*. Enkripsi sangat krusial untuk menjaga kerahasiaan (*confidentiality*) data sensitif, seperti informasi akun pelanggan atau nomor jaminan sosial (SSN).
*   **Otentikasi (*Authentication*):** 
    Proses memverifikasi siapa atau apa seseorang/perangkat itu.
    *   *Bentuk Dasar:* Masuk (*login*) ke situs web menggunakan kombinasi nama pengguna (*username*) dan kata sandi (*password*).
    *   *Otentikasi Multi-Faktor (MFA):* Metode yang lebih aman yang mengharuskan pengguna menyertakan bukti tambahan selain kata sandi, seperti kode keamanan atau **biometrik**.
    *   *Biometrik:* Karakteristik fisik unik untuk verifikasi identitas (misal: sidik jari, pemindaian retina/mata, suara, atau pemindaian telapak tangan).
    *   *Ancaman Terkait:* Serangan manipulasi sosial (*social engineering*) seperti *vishing* (eksploitasi komunikasi suara elektronik) dapat digunakan untuk meniru suara seseorang demi mencuri identitas dan melakukan kejahatan.
*   **Otorisasi (*Authorization*):** 
    Konsep pemberian hak akses ke sumber daya tertentu di dalam suatu sistem. Otorisasi memverifikasi apakah pihak yang telah terotentikasi memiliki izin yang sah untuk membuka atau menggunakan aset tersebut.
    *   *Contoh:* Seorang analis keamanan pemerintah yang diberikan wewenang khusus untuk mengakses data rahasia internal atau *deep web* yang tidak boleh diakses oleh publik.

# The CIA triad: Confidentiality, integrity, and availability

Saat bekerja sebagai analis keamanan tingkat pemula (*entry-level security analyst*), tanggung jawab utama Anda adalah membantu melindungi aset dan data sensitif organisasi dari pelaku ancaman (*threat actors*). **CIA Triad** adalah model keamanan inti yang membantu menginformasikan bagaimana organisasi mempertimbangkan risiko ketika menyiapkan sistem dan kebijakan keamanan.

## 1. Tiga Komponen Inti CIA Triad

### A. Confidentiality (Kerahasiaan)
*   **Definisi:** Memastikan bahwa hanya pengguna yang berwenang (*authorized users*) yang dapat mengakses aset atau data tertentu.
*   **Prinsip Kunci:** Data sensitif harus diberikan berdasarkan prinsip *need-to-know* (kebutuhan untuk mengetahui), sehingga hanya pihak yang berhak menangani data tersebut yang memiliki hak akses.

### B. Integrity (Integritas)
*   **Definisi:** Memastikan bahwa data tersebut benar, autentik, dan dapat diandalkan (*reliable*), serta tidak dimodifikasi secara tidak sah.
*   **Peran Analis:** Menentukan integritas data dan menganalisis cara penggunaannya akan membantu analis memutuskan apakah suatu data dapat dipercaya atau tidak.

### C. Availability (Ketersediaan)
*   **Definisi:** Memastikan bahwa data dan layanan dapat diakses secara tepat waktu oleh pihak yang memiliki izin ketika dibutuhkan.
*   **Peran Analis:** Data yang tidak dapat diakses tidak akan berguna dan dapat menghambat operasional pekerjaan. Analis bertanggung jawab memastikan bahwa sistem, jaringan, dan aplikasi berfungsi normal untuk menyediakan akses yang andal.

## 2. Contoh Penerapan CIA Triad (Studi Kasus Perbankan)

Sebuah institusi finansial/bank mengelola data pribadi dalam jumlah besar, sehingga penerapan ketiga prinsip ini sangat krusial:

*   **Penerapan Confidentiality:** Bank wajib menjaga kerahasiaan informasi identitas pribadi dan data keuangan nasabah agar tidak bocor ke pihak luar.
*   **Penerapan Integrity:** Jika pola transaksi belanja atau lokasi pembelian nasabah berubah drastis secara tiba-tiba, bank dapat menonaktifkan sementara akses akun sampai berhasil memverifikasi bahwa transaksi dilakukan oleh pemilik asli, bukan penyerang.
*   **Penerapan Availability:** Bank berupaya memastikan nasabah dapat mengakses informasi akun melalui portal web dengan mudah dan andal, sembari menerapkan proses validasi keamanan untuk meminimalkan kerusakan jika akun dicurigai terkompromi (*compromised*).

# NIST frameworks
Organisasi menggunakan *framework* sebagai titik awal untuk mengembangkan rencana keamanan. Tujuan utamanya adalah untuk mengurangi:
*   **Risiko (*Risk*)** terhadap data dan aset sensitif.
*   **Ancaman (*Threats*)**.
*   **Kerentanan (*Vulnerabilities*)**.

Saat ini, ada berbagai organisasi di seluruh dunia yang membuat *framework* keamanan untuk membantu profesional *cybersecurity* menyusun rencana tersebut.

## NIST (National Institute of Standards and Technology)
NIST adalah organisasi yang berbasis di Amerika Serikat. Meskipun berasal dari AS, panduan *cybersecurity* yang mereka berikan dapat membantu analis di seluruh dunia untuk menerapkan praktik keamanan siber yang penting. *Framework* dari NIST dapat digunakan oleh berbagai jenis organisasi, mulai dari bisnis berorientasi laba, nirlaba (*non-profit*), hingga lembaga pemerintah.

### A. NIST CSF (Cybersecurity Framework)
NIST CSF adalah *framework* sukarela yang berisi standar, pedoman, dan *best practices* (praktik terbaik) untuk mengelola risiko keamanan siber. *Framework* ini sangat penting dan dihormati secara luas, terlepas dari di perusahaan mana Anda bekerja. NIST CSF memiliki 5 fungsi inti (*Core Functions*), berikut adalah contoh penerapannya ketika menghadapi sebuah insiden:
*   **Identify (Mengidentifikasi):** Mengidentifikasi *workstation* (komputer kerja) yang terkompromi/terinfeksi dan menemukan bahwa ada perangkat asing (tidak dikenal) yang terhubung ke komputer tersebut.
*   **Protect (Melindungi):** Memblokir perangkat asing tersebut dari jarak jauh (*remote*) untuk menghentikan potensi ancaman dan melindungi organisasi. Langkah perlindungan lainnya adalah memisahkan atau menghapus *workstation* yang terinfeksi untuk mencegah penyebaran kerusakan.
*   **Detect (Mendeteksi):** Menggunakan *tools* (alat pendeteksi) untuk memantau perilaku tambahan dari *threat actor* (penyerang) dan mendeteksi perangkat asing tersebut.
*   **Respond (Merespons):** Menyelidiki insiden untuk mengetahui siapa yang memakai perangkat tersebut, bagaimana serangannya terjadi, apa saja yang terdampak, dan dari mana asal serangannya. Misalnya: menemukan fakta bahwa insiden ini terjadi karena ada karyawan yang men-*charge* ponsel terinfeksi melalui *port* USB di laptop kerja mereka.
*   **Recover (Memulihkan):** Melakukan upaya terbaik untuk memulihkan file atau data apa pun yang terdampak dan memperbaiki kerusakan yang diakibatkan oleh ancaman pada *workstation* tersebut.

Kelima fungsi inti ini memberikan arahan dan panduan khusus bagi para profesional keamanan untuk membuat rencana penanganan insiden yang tepat dan cepat. Tujuannya adalah untuk menurunkan risiko, melindungi organisasi dari ancaman, dan mengurangi potensi kerentanan.

### B. NIST SP 800-53 (Special Publication)
Selain CSF, NIST juga mengembangkan publikasi khusus yang difokuskan untuk perlindungan pemerintah federal Amerika Serikat, yang disebut **NIST SP 800-53**.
*   Publikasi ini menyediakan *framework* terpadu untuk melindungi keamanan sistem informasi di dalam pemerintahan federal, termasuk sistem dari perusahaan swasta yang digunakan oleh pemerintah.
*   NIST SP 800-53 berisi *security controls* (kontrol keamanan) yang digunakan khusus untuk mempertahankan **CIA Triad** (Confidentiality, Integrity, Availability) pada sistem yang dipakai pemerintah.
*   Pemahaman tentang *framework* dan kontrol ini sangat penting bagi profesional keamanan, terutama jika Anda berminat untuk bekerja di lingkungan pemerintah federal AS di masa depan.


## 5 Fungsi Inti NIST CSF
NIST CSF (*Cybersecurity Framework*) berfokus pada lima fungsi inti: **Identify, Protect, Detect, Respond,** dan **Recover**. Fungsi-fungsi ini membantu organisasi mengelola risiko keamanan siber, menerapkan strategi manajemen risiko (*risk management*), dan belajar dari kesalahan di masa lalu. 

Dalam operasi keamanan (*security operations*), kelima fungsi ini adalah kunci untuk memastikan organisasi terlindungi dari potensi ancaman (*threats*), risiko (*risks*), dan kerentanan (*vulnerabilities*).

### 1. Identify (Mengidentifikasi)
Fungsi ini berkaitan erat dengan manajemen risiko keamanan siber dan pemahaman tentang bagaimana risiko tersebut memengaruhi orang, sistem, dan aset organisasi.
*   **Contoh Tugas Analis:** Anda mungkin ditugaskan untuk memantau (*monitoring*) sistem dan perangkat yang ada di dalam jaringan internal organisasi (*internal network*) untuk mengidentifikasi potensi celah atau masalah keamanan.

### 2. Protect (Melindungi)
Ini adalah strategi proaktif yang digunakan untuk melindungi organisasi. Perlindungan ini dilakukan melalui penerapan kebijakan (*policies*), prosedur, pelatihan (*training*), dan penggunaan alat keamanan (*security tools*) untuk meminimalkan ancaman.
*   **Contoh Tugas Analis:** Saat tim menghadapi jenis serangan baru yang belum pernah terjadi sebelumnya, Anda harus mempelajari data historis serangan tersebut dan melakukan pembaruan/perbaikan pada kebijakan dan prosedur agar organisasi lebih siap.

### 3. Detect (Mendeteksi)
Fungsi ini berarti mampu mengidentifikasi potensi insiden keamanan secara tepat waktu, serta meningkatkan kemampuan pemantauan agar deteksi menjadi lebih cepat dan efisien.
*   **Contoh Tugas Analis:** Anda diminta untuk meninjau konfigurasi *security tools* baru. Tujuannya adalah untuk memastikan alat tersebut mampu menandai (*flag*) tingkat risiko (rendah, sedang, atau tinggi) dan secara otomatis memberikan peringatan (*alert*) kepada tim keamanan jika ada aktivitas mencurigakan.

### 4. Respond (Merespons)
Fungsi ini memastikan bahwa organisasi memiliki prosedur yang tepat untuk menahan (*contain*), menetralkan, dan menganalisis insiden keamanan yang sedang terjadi, serta menerapkan perbaikan setelahnya.
*   **Contoh Tugas Analis:** Anda bekerja sama dengan tim untuk mengumpulkan dan menyusun data guna mendokumentasikan insiden (*incident documentation*). Setelah itu, Anda memberikan saran perbaikan pada proses keamanan agar insiden serupa tidak terulang lagi.

### 5. Recover (Memulihkan)
Ini adalah proses reaktif untuk mengembalikan sistem, jaringan, atau layanan yang terdampak insiden agar kembali beroperasi normal.
*   **Contoh Tugas Analis:** Sebagai analis tingkat pemula, Anda dapat membantu tim keamanan memulihkan sistem, data, dan aset penting (seperti data keuangan atau dokumen hukum) yang telah terkompromi akibat insiden seperti pelanggaran data (*data breach*).

# Audit Keamanan dan Prinsip OWASP

## 1. Audit Keamanan Internal (*Internal Security Audit*)
Audit keamanan adalah tinjauan terhadap kontrol keamanan, kebijakan, dan prosedur organisasi untuk memastikannya sesuai dengan standar yang diharapkan. Ada dua jenis audit: internal dan eksternal. Sebagai analis tingkat pemula, Anda kemungkinan besar akan terlibat dalam **audit keamanan internal**.

**Tujuan Audit Internal:**
*   Meningkatkan postur keamanan (*security posture*) organisasi.
*   Menghindari denda dari lembaga pemerintah akibat ketidakpatuhan (*non-compliance*).
*   Mengidentifikasi risiko organisasi, menilai kontrol yang ada, dan memperbaiki masalah kepatuhan.

### 5 Elemen Utama Audit Keamanan Internal
Proses audit internal terdiri dari lima elemen, yang dibagi menjadi tahap perencanaan awal dan penilaian akhir:

**A. Tahap Perencanaan Awal**
1.  **Menetapkan Ruang Lingkup dan Tujuan (*Scope & Goals*):**
    *   **Ruang Lingkup (*Scope*):** Kriteria spesifik dari audit. Meliputi identifikasi orang, aset, kebijakan, prosedur, dan teknologi yang memengaruhi postur keamanan.
    *   **Tujuan (*Goals*):** Target keamanan yang ingin dicapai organisasi, misalnya menerapkan NIST CSF, memastikan kepatuhan kebijakan, dan memperkuat kontrol sistem.
2.  **Melakukan Penilaian Risiko (*Risk Assessment*):**
    *   Fokus pada mengidentifikasi potensi ancaman (*threats*), risiko (*risks*), dan kerentanan (*vulnerabilities*).
    *   Contoh: Menemukan bahwa manajemen aset digital/fisik kurang baik, atau akses ke data sensitif di jaringan internal butuh kontrol yang lebih ketat.

**B. Tahap Penilaian dan Hasil**

3.  **Menyelesaikan Penilaian Kontrol (*Control Assessment*):**
    Meninjau aset organisasi dan mengevaluasi potensi risiko untuk memastikan bahwa proses internal berjalan efektif. Analis biasanya mengklasifikasikan kontrol menjadi tiga kategori:
    *   **Kontrol Administratif (*Administrative Controls*):** Sisi "manusia" dari keamanan, seperti kebijakan dan prosedur (contoh: kebijakan kata sandi yang kuat).
    *   **Kontrol Teknis (*Technical Controls*):** Solusi *hardware* dan *software* pelindung (contoh: enkripsi, *Firewall*, atau *Intrusion Detection System*/IDS).
    *   **Kontrol Fisik (*Physical Controls*):** Langkah pencegahan akses fisik (contoh: kamera pengawas/CCTV dan kunci pintu).
4.  **Menilai Kepatuhan (*Compliance Assessment*):**
    Menentukan apakah organisasi telah mematuhi undang-undang atau regulasi keamanan data. Contohnya: jika perusahaan beroperasi di Eropa dan menerima kartu kredit, mereka harus patuh pada **GDPR** dan **PCI DSS**.
5.  **Mengomunikasikan Hasil (*Communicate Results*):**
    Menyusun laporan untuk *stakeholder* (pemangku kepentingan). Laporan ini merangkum *scope* dan *goals*, daftar risiko (serta urgensinya), regulasi yang harus dipatuhi, dan rekomendasi perbaikan untuk mencapai postur keamanan yang diinginkan.


## 2. Prinsip Keamanan (Security Principles) - OWASP
Selain *framework* dan kontrol, ada pedoman dasar yang membantu meminimalkan ancaman. Berikut adalah beberapa prinsip keamanan dari **OWASP** (*Open Web Application Security Project*) yang wajib diketahui:

1.  **Minimize Attack Surface (Meminimalkan Area Permukaan Serangan)**
    *   *Attack surface* adalah semua potensi celah yang bisa dieksploitasi penyerang (seperti email *phishing* atau *password* lemah).
    *   Cara meminimalkannya: Nonaktifkan fitur *software* yang tidak dipakai, batasi akses, dan terapkan syarat kata sandi yang kompleks.
2.  **Principle of Least Privilege (Prinsip Hak Istimewa Terendah)**
    *   Berikan pengguna hak akses **paling minimal** yang hanya diperlukan untuk melakukan tugas sehari-hari mereka.
    *   Tujuannya: Jika akun tersebut diretas (*compromised*), penyerang hanya mendapat akses terbatas, sehingga kerusakan bisa ditekan.
3.  **Defense in Depth (Pertahanan Berlapis)**
    *   Organisasi harus memiliki beberapa lapis kontrol keamanan untuk menangani risiko dengan cara yang berbeda.
    *   Contoh: Selain *password*, gunakan *Multi-Factor Authentication* (MFA). Tambahkan juga *Firewall*, IDS, dan manajemen izin agar penyerang harus melewati banyak rintangan.
4.  **Separation of Duties (Pemisahan Tugas)**
    *   Mencegah satu individu memiliki terlalu banyak wewenang sehingga bisa menyalahgunakan sistem (mencegah *fraud* internal).
    *   Contoh: Karyawan yang menyetujui pengeluaran gaji tidak boleh orang yang sama dengan yang memproses/menyiapkan gajinya.
5.  **Keep Security Simple (Jaga Keamanan Tetap Sederhana)**
    *   Hindari solusi keamanan yang terlalu rumit dan tidak perlu. Semakin kompleks sistemnya, semakin sulit bagi tim untuk berkolaborasi dan mengelolanya.
6.  **Fix Security Issues Correctly (Perbaiki Masalah Keamanan dengan Benar)**
    *   Saat insiden terjadi, cari **akar penyebabnya** (*root cause*).
    *   Setelah celah diperbaiki, lakukan **pengujian** (*testing*) untuk memastikan perbaikan tersebut benar-benar berhasil (misal: jika masalahnya adalah *password* Wi-Fi yang lemah, terapkan dan uji kebijakan *password* baru yang lebih ketat).

# Glosarium Modul 2

*   **Asset (Aset):** Sesuatu yang dianggap memiliki nilai bagi sebuah organisasi (misalnya data, perangkat keras, atau perangkat lunak).
*   **Attack vectors (Vektor serangan):** Jalur atau rute yang digunakan penyerang (*attacker*) untuk menembus pertahanan keamanan.
*   **Authentication (Autentikasi):** Proses memverifikasi identitas seseorang (memastikan bahwa seseorang benar-benar seperti yang ia klaim).
*   **Authorization (Otorisasi):** Konsep pemberian hak akses kepada pengguna untuk membuka sumber daya (*resources*) tertentu di dalam sebuah sistem.
*   **Availability (Ketersediaan):** Gagasan bahwa data harus selalu dapat diakses oleh mereka yang memiliki wewenang (*authorized users*) untuk mengaksesnya.
*   **Biometrics (Biometrik):** Karakteristik fisik unik (seperti sidik jari atau pengenalan wajah) yang dapat digunakan untuk memverifikasi identitas seseorang.
*   **Confidentiality (Kerahasiaan):** Gagasan bahwa hanya pengguna yang berwenang yang dapat mengakses aset atau data tertentu.
*   **Confidentiality, Integrity, Availability (CIA) Triad:** Sebuah model (terdiri dari Kerahasiaan, Integritas, Ketersediaan) yang membantu organisasi mempertimbangkan risiko saat menyiapkan sistem dan kebijakan keamanan.
*   **Detect (Mendeteksi):** Salah satu fungsi inti NIST yang berkaitan dengan mengidentifikasi potensi insiden keamanan secara tepat waktu dan meningkatkan kemampuan pemantauan agar deteksi lebih cepat dan efisien.
*   **Encryption (Enkripsi):** Proses mengubah data dari format yang dapat dibaca (teks biasa/ *plaintext*) menjadi format yang disandikan (*encoded format*).
*   **Govern (Tata Kelola):** Fungsi inti NIST yang berfokus pada memastikan organisasi menetapkan, mengawasi, dan meningkatkan strategi keamanan siber, kebijakan, peran, serta proses manajemen risikonya agar sejalan dengan tujuan bisnis dan regulasi.
*   **Identify (Mengidentifikasi):** Fungsi inti NIST yang berkaitan dengan manajemen risiko keamanan siber dan pemahaman tentang dampak risiko tersebut terhadap orang dan aset organisasi.
*   **Integrity (Integritas):** Gagasan bahwa data tersebut benar, autentik/asli, tidak dimodifikasi secara ilegal, dan dapat diandalkan.
*   **National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF):** Sebuah *framework* (kerangka kerja) sukarela yang terdiri dari standar, pedoman, dan praktik terbaik (*best practices*) untuk mengelola risiko keamanan siber.
*   **National Institute of Standards and Technology (NIST) Special Publication (S.P.) 800-53:** Kerangka kerja terpadu untuk melindungi keamanan sistem informasi di dalam pemerintah federal Amerika Serikat.
*   **Open Web Application Security Project (OWASP):** Organisasi nirlaba global yang berfokus pada peningkatan keamanan perangkat lunak (*software security*).
*   **Protect (Melindungi):** Fungsi inti NIST yang digunakan untuk melindungi organisasi melalui penerapan kebijakan, prosedur, pelatihan, dan penggunaan alat (*tools*) yang membantu meminimalkan ancaman keamanan siber.
*   **Recover (Memulihkan):** Fungsi inti NIST yang berkaitan dengan proses mengembalikan sistem yang terdampak insiden agar kembali beroperasi normal.
*   **Respond (Merespons):** Fungsi inti NIST yang memastikan organisasi menggunakan prosedur yang tepat untuk menahan (*contain*), menetralkan, dan menganalisis insiden keamanan, serta menerapkan perbaikan pada proses keamanan setelahnya.
*   **Risk (Risiko):** Segala sesuatu yang dapat berdampak buruk pada kerahasiaan, integritas, atau ketersediaan dari sebuah aset.
*   **Security audit (Audit keamanan):** Tinjauan atau evaluasi terhadap kontrol keamanan, kebijakan, dan prosedur organisasi untuk memastikannya sesuai dengan standar atau ekspektasi tertentu.
*   **Security controls (Kontrol keamanan):** Perlindungan, pengamanan, atau langkah-langkah yang dirancang khusus untuk mengurangi risiko keamanan tertentu.
*   **Security frameworks (Kerangka kerja keamanan):** Pedoman atau panduan yang digunakan untuk membangun rencana guna membantu meminimalkan risiko dan ancaman terhadap data maupun privasi.
*   **Security posture (Postur keamanan):** Kemampuan dan status keseluruhan suatu organisasi dalam mengelola pertahanan aset dan data pentingnya, serta seberapa baik mereka bereaksi terhadap perubahan ancaman.
*   **Threat (Ancaman):** Keadaan, situasi, atau peristiwa apa pun yang dapat berdampak negatif pada aset organisasi.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Security%20Domain/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Introductin%20to%20Cybersecurity%20Tools/README.md)

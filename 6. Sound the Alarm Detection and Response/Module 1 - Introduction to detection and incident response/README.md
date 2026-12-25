# Module 1 - Introduction to detection and incident response

## Kerangka Kerja Respons Insiden
Kerangka kerja respons insiden (*incident response framework*) memberikan struktur yang dibutuhkan organisasi untuk menangani insiden keamanan secara efektif, konsisten, dan terstandarisasi. Dalam konteks ini, fokus utama kita adalah pada **NIST CSF** (*Cybersecurity Framework*). 

Sebagai pengingat, lima fungsi inti dari NIST CSF adalah: *Identify, Protect, Detect, Respond,* dan *Recover*. Sebagai seorang analis keamanan, Anda akan sangat terlibat dalam tiga tahap terakhir: mendeteksi insiden, meresponsnya, dan menerapkan tindakan pemulihan (*recovery*).

Selain NIST CSF, terdapat pula **Siklus Hidup Respons Insiden NIST** (*NIST Incident Response Lifecycle*) yang memiliki sub-langkah lebih spesifik yang didedikasikan untuk penanganan insiden:
1. **Preparation** (Persiapan)
2. **Detection and Analysis** (Deteksi dan Analisis)
3. **Containment, Eradication, and Recovery** (Penahanan, Pemberantasan, dan Pemulihan)
4. **Post-Incident Activity** (Aktivitas Pasca-Insiden)

Penting untuk dicatat bahwa siklus hidup insiden bukanlah proses linier, melainkan sebuah **siklus**. Langkah-langkah di dalamnya dapat tumpang tindih (*overlap*) seiring dengan ditemukannya bukti atau informasi baru selama penyelidikan berlangsung.

## Perbedaan Event dan Incident
Sebelum menyelami proses deteksi dan respons, kita harus memahami perbedaan mendasar antara *event* (peristiwa) dan *incident* (insiden). Menurut NIST, insiden adalah kejadian yang membahayakan kerahasiaan, integritas, atau ketersediaan informasi, atau merupakan pelanggaran terhadap kebijakan keamanan dan prosedur yang berlaku.

* **Event (Peristiwa)**: Kejadian apa pun yang dapat diamati (*observable*) pada jaringan, sistem, atau perangkat. 
  * *Contoh:* Seorang pengguna lupa kata sandi emailnya, lalu meminta *reset password* dan berhasil mengubahnya. Sistem akan mencatat (*log*) permintaan ini sebagai bukti bahwa sesuatu telah terjadi, namun tidak ada kebijakan keamanan yang dilanggar.
* **Incident (Insiden)**: Sebuah *event* yang berimplikasi pada pelanggaran keamanan atau ancaman.
  * *Contoh:* Alih-alih pemilik sah, seorang *threat actor* (aktor jahat) yang berhasil memulai permintaan perubahan kata sandi dan mengambil alih akun tersebut. Ini adalah *event* (karena tercatat di log sistem) sekaligus *insiden keamanan* (karena melanggar kebijakan dan mengakses akun secara ilegal).

**Prinsip Utama:** Semua insiden keamanan adalah sebuah *event*, tetapi **tidak semua *event* adalah insiden keamanan**.

## Investigasi dan Dokumentasi Insiden
Sama seperti seorang detektif yang menangani tempat kejadian perkara dengan hati-hati, seorang analis keamanan harus mendokumentasikan bukti dan temuan mereka selama investigasi. Investigasi insiden bertujuan untuk mengungkap **5 W** dari sebuah insiden:
* **Who**: Siapa yang memicu insiden?
* **What**: Apa yang sebenarnya terjadi?
* **When**: Kapan insiden itu terjadi?
* **Where**: Di mana insiden itu terjadi (sistem/jaringan mana)?
* **Why**: Mengapa insiden itu terjadi (apa motif atau akar masalahnya)?

Melacak informasi ini sangat krusial, tidak hanya selama investigasi berlangsung, tetapi juga saat penutupan kasus ketika Anda harus menulis laporan akhir (*final report*). 

Untuk mengelola semua informasi ini, analis keamanan menggunakan **analyst journal** (jurnal pengendali insiden). Jurnal ini adalah bentuk dokumentasi terpusat yang digunakan dalam respons insiden untuk mencatat detail, temuan, dan langkah-langkah yang diambil secara *real-time*, sehingga informasi selalu mudah diakses dan direferensikan kapan pun Anda membutuhkannya.

# Tim Respons Insiden Keamanan (CSIRT)

## Pentingnya Kolaborasi dalam Respons Insiden
Respons yang sukses terhadap sebuah insiden keamanan tidak pernah terjadi secara terisolasi. Penanganan insiden membutuhkan kerja sama tim yang terdiri dari berbagai profesional keamanan maupun non-keamanan, di mana setiap orang menggunakan keahlian mereka yang beragam untuk mencapai tujuan bersama. 

## Apa itu CSIRT?
**CSIRT** (*Computer Security Incident Response Team*) adalah kelompok profesional keamanan khusus yang terlatih dalam manajemen dan respons insiden. 

Tujuan utama dari CSIRT adalah:
* Mengelola insiden secara efektif dan efisien.
* Menyediakan layanan dan sumber daya yang dibutuhkan untuk proses respons dan pemulihan (*recovery*).
* Mencegah terjadinya insiden yang sama di masa depan.

## Kolaborasi Lintas Fungsi
Keamanan adalah tanggung jawab bersama (*shared responsibility*). Oleh karena itu, CSIRT harus bekerja secara lintas fungsi dengan departemen lain di organisasi untuk berbagi informasi yang relevan dan mengambil tindakan yang tepat.

Sebagai contoh:
* **Tim Hukum (*Legal Team*)**: Jika sebuah insiden mengakibatkan pelanggaran data sensitif (seperti dokumen keuangan atau *Personally Identifiable Information* / PII), CSIRT harus segera berkonsultasi dengan tim hukum.
* **Tim Hubungan Masyarakat (*PR Team*)**: Beberapa regulasi kepatuhan mengharuskan organisasi untuk mengungkapkan insiden keamanan kepada publik dalam jangka waktu tertentu. CSIRT harus berkolaborasi dengan tim PR untuk mengoordinasikan upaya pengungkapan publik ini agar pesan yang disampaikan tepat dan tidak memperburuk reputasi perusahaan.

## Peran dan Fungsi dalam CSIRT
Bagaimana tepatnya CSIRT berfungsi? Berikut adalah beberapa peran kunci dalam tim:

* **Security Analyst (Analis Keamanan)**: Tugas utama analis adalah menyelidiki peringatan keamanan (*security alerts*) untuk menentukan apakah sebuah insiden benar-benar terjadi. Jika terdeteksi, analis akan menilai tingkat kritisitas insiden tersebut. Insiden dengan tingkat keparahan rendah dapat langsung diatasi oleh analis tanpa perlu eskalasi.
* **Technical Lead (Pemimpin Teknis)**: Jika insiden dinilai sangat kritis, analis akan melakukan eskalasi kepada *Technical Lead*. Peran ini memberikan kepemimpinan teknis dan memandu penanganan insiden keamanan melewati seluruh siklus hidupnya. Di beberapa organisasi, peran ini juga dikenal sebagai *Ops Lead*.
* **Incident Coordinator (Koordinator Insiden)**: Bertugas melacak dan mengelola aktivitas CSIRT serta tim lain yang terlibat dalam upaya respons. Koordinator memastikan bahwa prosedur respons insiden diikuti dengan benar dan seluruh tim secara teratur mendapatkan pembaruan (*updates*) mengenai status insiden.

## Variasi Nama dan Struktur Tim
Tidak semua CSIRT memiliki nama atau struktur yang sama. Tergantung pada kebijakan dan struktur organisasi, tim ini juga dapat disebut sebagai:
* **IHT** (*Incident Handling Team*)
* **SIRT** (*Security Incident Response Team*)

Fokus tim juga bisa bervariasi. Beberapa tim mungkin didedikasikan secara khusus untuk manajemen krisis, sementara yang lain mungkin digabungkan secara langsung dengan **SOC** (*Security Operations Center*). 

Terlepas dari perbedaan judul, nama, atau fokus spesifik tim, mereka semua memiliki satu tujuan yang sama: **manajemen dan respons insiden** yang efektif untuk melindungi aset organisasi.

## Security Operations Center (SOC)
**SOC** (*Security Operations Center*) adalah unit organisasi yang didedikasikan untuk memantau jaringan, sistem, dan perangkat dari ancaman atau serangan keamanan. SOC sering kali menjadi unit terpisah atau berada di dalam struktur CSIRT. 

SOC terlibat erat dalam aktivitas **Blue Team**, yaitu tim profesional keamanan yang bertanggung jawab untuk bertahan dari semua ancaman dan serangan keamanan di organisasi. Aktivitas ini mencakup pemantauan jaringan, analisis, dan respons terhadap insiden.

### Organisasi dan Tingkatan dalam SOC
SOC terdiri dari analis SOC, pemimpin SOC, dan manajer SOC. Analis SOC dikelompokkan ke dalam tiga tingkatan (*tiers*) berdasarkan pengalaman dan tanggung jawab mereka:

* **Tier 1 SOC Analyst (Level 1 / L1)**: Analis dengan tingkat pengalaman awal yang bertanggung jawab untuk memantau, meninjau, dan memprioritaskan peringatan berdasarkan tingkat keparahan. Mereka juga bertugas membuat dan menutup tiket peringatan menggunakan sistem tiket, serta melakukan eskalasi tiket ke Tier 2 atau Tier 3.
* **Tier 2 SOC Analyst (Level 2 / L2)**: Analis yang lebih berpengalaman. Mereka bertanggung jawab menerima tiket yang dieskalasi dari L1 untuk melakukan investigasi yang lebih mendalam, mengonfigurasi dan menyempurnakan alat keamanan, serta melapor kepada SOC Lead.
* **Tier 3 SOC Lead (Level 3 / L3)**: Profesional yang sangat berpengalaman. Mereka bertanggung jawab mengelola operasional tim, mengeksplorasi metode deteksi dengan teknik lanjutan (seperti analisis malware dan forensik), serta melapor kepada SOC Manager.
* **SOC Manager**: Posisi puncak dalam struktur SOC. Manajer bertanggung jawab untuk merekrut, melatih, dan mengevaluasi anggota tim, membuat metrik kinerja, mengembangkan laporan terkait insiden, kepatuhan, dan audit, serta mengomunikasikan temuan kepada manajemen eksekutif.

### Peran Khusus Lainnya dalam SOC
Selain tingkatan di atas, SOC juga sering memiliki peran spesialis, antara lain:
* **Forensic Investigators (Investigator Forensik)**: Biasanya diisi oleh analis L2 atau L3 yang bertugas mengumpulkan, menyimpan, dan menganalisis bukti digital terkait insiden keamanan untuk menentukan apa yang sebenarnya terjadi.
* **Threat Hunters (Pemburu Ancaman)**: Biasanya diisi oleh analis L3 yang bekerja secara proaktif untuk mendeteksi, menganalisis, dan bertahan dari ancaman keamanan siber yang baru dan canggih menggunakan intelijen ancaman (*threat intelligence*).

## Pentingnya Memiliki Rencana Formal
Ketika sebuah insiden keamanan terjadi baik itu pelanggaran data (*data breach*), serangan DDoS, atau *ransomware* tim respons insiden harus siap untuk bereaksi dengan cepat, efisien, dan efektif. Insiden semacam ini berpotensi menyebabkan kerusakan yang sangat signifikan pada organisasi. Selain dampak operasional, berbagai peraturan dan regulasi sering kali mengharuskan organisasi untuk melaporkan insiden dalam jangka waktu tertentu.

Oleh karena itu, sangat penting bagi organisasi untuk memiliki **rencana respons insiden** (*incident response plan*) yang formal. Rencana ini memastikan adanya proses yang matang, siap, dan konsisten untuk menangani insiden segera setelah kejadian tersebut terdeteksi.

## Struktur dan Elemen Rencana
Sebagai pengingat, rencana keamanan secara umum terdiri dari tiga elemen dasar: kebijakan (*policies*), standar (*standards*), dan prosedur (*procedures*). Rencana respons insiden secara spesifik adalah dokumen yang menguraikan **prosedur** operasional yang harus diambil pada setiap langkah penanganan insiden.

Setiap organisasi akan menyesuaikan rencananya untuk memenuhi kebutuhan unik mereka, berdasarkan misi, ukuran, budaya, industri, dan struktur perusahaan. Misalnya, organisasi yang lebih kecil mungkin memilih untuk menggabungkan rencana respons insiden ke dalam dokumen rencana keamanan umum mereka, sementara organisasi yang lebih besar mungkin menjadikannya sebagai dokumen yang terpisah dan sangat spesifik.

Meskipun bentuknya bisa berbeda-beda, ada beberapa elemen umum yang harus ada di dalam sebuah rencana insiden:
* **Prosedur respons insiden**: Petunjuk langkah demi langkah yang detail tentang cara menanggapi dan mengelola insiden.
* **Informasi sistem**: Referensi teknis yang krusial saat investigasi, seperti diagram jaringan, diagram aliran data, sistem *logging*, dan informasi inventaris aset.
* **Dokumen pendukung**: Dokumen lain yang diperlukan saat krisis terjadi, seperti daftar kontak darurat (*contact lists*), formulir pelaporan, dan templat komunikasi.

## Pengujian dan Pemeliharaan Rencana
Rencana respons insiden bukanlah dokumen yang sempurna dan tidak boleh dibiarkan statis. Selalu ada ruang untuk penyesuaian dan peningkatan seiring dengan berubahnya lanskap ancaman. Proses dan prosedur insiden harus ditinjau serta diuji secara teratur.

Pengujian ini biasanya dilakukan melalui latihan seperti **tabletop exercises** (latihan simulasi di atas meja) atau simulasi insiden secara langsung. Latihan-latihan ini memiliki beberapa tujuan penting:
1. Memastikan bahwa semua anggota tim benar-benar familiar dengan peran mereka dan rencana respons yang telah dibuat.
2. Memungkinkan organisasi untuk mengidentifikasi celah (*gaps*) atau kelemahan dalam proses mereka, sehingga rencana dapat terus disempurnakan sebelum insiden yang sebenarnya terjadi.
3. Memenuhi kewajiban kepatuhan, karena beberapa industri dan regulasi mewajibkan organisasi untuk menyelesaikan jenis latihan keamanan tertentu secara berkala.

# Kotak Alat Analis Keamanan (Security Analyst's Toolbox)

## Peran Analis dalam Deteksi Insiden
Sebagai seorang *security analyst*, Anda akan memainkan peran yang sangat penting dan berada di garis depan dalam mendeteksi insiden serta ancaman secara aktif. Untuk melakukan pekerjaan ini dengan baik, Anda tidak hanya mengandalkan pengetahuan teoretis yang telah dipelajari, tetapi juga membutuhkan berbagai alat dan teknologi untuk mendukung penyelidikan Anda.

Bayangkan seorang tukang kayu yang hebat. Mereka tidak hanya menggunakan palu untuk membuat perabot; mereka membutuhkan pita pengukur untuk mengukur dimensi, gergaji untuk memotong kayu, dan amplas untuk menghaluskan permukaan. Demikian pula, seorang analis keamanan tidak bisa hanya mengandalkan satu alat tunggal untuk memantau, mendeteksi, dan menganalisis peristiwa keamanan. Anda membutuhkan "kotak alat" (*toolbox*) yang lengkap untuk menangani berbagai situasi.

## Kategori Alat Keamanan
Dalam pekerjaan sehari-hari, alat-alat yang digunakan oleh analis keamanan umumnya dapat dikelompokkan ke dalam tiga kategori utama:

* **Detection and management tools (Alat deteksi dan manajemen)**: Digunakan untuk memantau aktivitas sistem dan mengidentifikasi *events* (peristiwa) atau anomali yang memerlukan investigasi lebih lanjut.
* **Documentation tools (Alat dokumentasi)**: Digunakan untuk mengumpulkan, mencatat, dan menyusun bukti (*evidence*) selama investigasi berlangsung. Salah satu alat dokumentasi paling fundamental yang akan terus Anda gunakan adalah **incident handler's journal** (jurnal pengendali insiden) untuk mencatat detail, langkah-langkah, dan temuan insiden.
* **Investigation tools (Alat investigasi)**: Digunakan untuk menganalisis peristiwa atau bukti secara lebih mendalam dan teknis. Salah satu contoh alat investigasi jaringan yang umum adalah **packet sniffer**, yang berfungsi untuk menangkap dan memeriksa paket data yang lalu lalang di jaringan.

## Terus Memperluas Kotak Alat
Bidang keamanan siber sangat dinamis. Teknologi keamanan baru terus bermunculan, taktik ancaman terus berevolusi, dan para penyerang menjadi semakin tersembunyi (*stealthy*) untuk menghindari deteksi. 

Agar tetap efektif dalam mendeteksi ancaman, seorang analis keamanan harus memiliki pola pikir pembelajar sepanjang hayat dan terus memperluas kotak alat keamanan mereka. Kemampuan untuk beradaptasi dan mempelajari alat-alat baru adalah salah satu hal yang membuat bidang keamanan siber sangat menarik, karena akan selalu ada sesuatu yang baru untuk dipelajari dan dikuasai.

## Dokumentasi dalam Respons Insiden
Dalam respons insiden, dokumentasi adalah segala bentuk konten yang direkam dan digunakan untuk tujuan tertentu. Dokumentasi dapat berupa instruksi audio, digital, tulisan tangan, hingga video. Tujuan utamanya adalah untuk memberikan instruksi dan panduan mengenai topik tertentu.

Karena tidak ada standar industri yang baku untuk dokumentasi, setiap organisasi biasanya menetapkan dan menyesuaikan praktik dokumentasinya sendiri sesuai dengan kebutuhan dan persyaratan hukum mereka. Beberapa jenis dokumentasi yang sering digunakan dalam keamanan siber meliputi:
* Buku pedoman (*playbooks*)
* Jurnal pengendali insiden (*incident handler's journal*)
* Kebijakan (*policies*)
* Rencana (*plans*)
* Laporan akhir (*final reports*)

## Dokumentasi yang Efektif vs Tidak Efektif
Bayangkan Anda membeli sebuah produk dan tidak tahu cara menyalakannya, lalu Anda membaca manual produk untuk mencari petunjuk. Jika manual tersebut jelas, Anda berhasil memecahkan masalah Anda. Namun, jika instruksinya membingungkan, visualnya tidak jelas, atau tata letaknya berantakan, Anda tidak akan mendapatkan bantuan yang Anda butuhkan. Itulah contoh dokumentasi yang tidak efektif.

Dalam keamanan siber, dokumentasi yang efektif sangat krusial karena berfungsi untuk **mengurangi ketidakpastian dan kebingungan**. Hal ini menjadi sangat penting selama insiden keamanan berlangsung, di mana ketegangan sedang tinggi dan respons yang cepat serta mendesak sangat diperlukan. Sebagai profesional keamanan, Anda akan menggunakan dan membuat dokumentasi secara teratur. Oleh karena itu, dokumentasi yang Anda hasilkan harus memenuhi tiga kriteria utama:
* Jelas (*Clear*)
* Konsisten (*Consistent*)
* Akurat (*Accurate*)

Dengan dokumentasi yang baik, Anda dan tim Anda dapat merespons insiden dengan cepat dan tegas.

## Alat Dokumentasi (Documentation Tools)
Ada berbagai alat yang dapat digunakan oleh analis keamanan untuk mendokumentasikan dan melacak insiden, antara lain:
* **Pengolah kata dan aplikasi catatan**: Google Docs, OneNote, Evernote, dan Notepad++.
* **Sistem tiket (*Ticketing systems*)**: Jira, yang sering digunakan untuk mendokumentasikan sekaligus melacak status insiden.
* **Alat pendukung lainnya**: Google Sheets, perekam audio, kamera, dan catatan tulisan tangan.

## Sistem Deteksi dan Pencegahan Intrusi (IDS & IPS)
Untuk memahami cara kerja sistem keamanan jaringan, bayangkan Anda memasang sistem keamanan di rumah. Anda menempatkan sensor penyusup di setiap titik masuk (seperti pintu dan jendela). Sensor ini mengirimkan gelombang suara, dan jika ada objek yang memotongnya, gelombang akan memantul kembali dan memicu peringatan (*alert*) ke ponsel Anda bahwa ada intrusi. 

Di sisi lain, bayangkan sebuah etalase perhiasan di sebuah toko. Ketika sensor mendeteksi kaca jendela pecah, sistem tidak hanya membunyikan alarm, tetapi juga secara otomatis menjatuhkan pintu gulungan baja untuk menutup etalase dan mencegah pencuri masuk lebih jauh. Konsep inilah yang menjadi dasar perbedaan antara deteksi dan pencegahan dalam keamanan siber.

## Intrusion Detection System (IDS)
**Intrusion Detection System (IDS)** bekerja sangat mirip dengan sensor intrusi rumah. IDS adalah aplikasi yang memantau aktivitas sistem dan jaringan secara terus-menerus untuk mencari aktivitas yang abnormal. 

Cara kerja IDS:
* Mengumpulkan dan menganalisis informasi sistem serta lalu lintas jaringan.
* Mencari pola atau anomali yang mengindikasikan kemungkinan intrusi atau pelanggaran kebijakan.
* Jika ada sesuatu yang tidak biasa terdeteksi, IDS akan menghasilkan dan mengirimkan **peringatan (*alerts*)** ke saluran dan personel keamanan yang sesuai. 
* *Catatan:* IDS secara pasif hanya **mendeteksi** dan **memberi peringatan**, tetapi tidak secara otomatis mengambil tindakan untuk menghentikan serangan.

## Intrusion Prevention System (IPS)
**Intrusion Prevention System (IPS)** memiliki semua kemampuan pemantauan yang dimiliki oleh IDS, namun dengan fungsi tambahan yang lebih proaktif. 

Sama seperti etalase perhiasan dengan pintu gulungan bajanya, IPS memantau aktivitas sistem untuk mendeteksi intrusi, tetapi ia juga dapat **mengambil tindakan otomatis untuk menghentikan** ancaman tersebut sebelum menyebabkan kerusakan lebih lanjut. Tindakan ini bisa berupa memblokir alamat IP penyerang, menjatuhkan paket jaringan yang berbahaya, atau memutuskan koneksi yang mencurigakan.

## Alat IDS/IPS Populer
Di lapangan, banyak alat keamanan yang memiliki kemampuan untuk menjalankan fungsi IDS dan IPS secara bersamaan (sering disebut sebagai IDPS). Beberapa alat yang paling populer dan sering digunakan meliputi:
* **Snort**
* **Zeek**
* **Kismet**
* **Sagan**
* **Suricata**

## Manajemen Peringatan (Alert Management)
Ketika IDS atau IPS mendeteksi ancaman, mereka akan menghasilkan banyak peringatan (*alerts*). Pertanyaannya adalah, ke mana semua pemberitahuan ini pergi dan bagaimana cara analis keamanan mengelolanya agar tidak kewalahan? 

Untuk menjawab ini, organisasi menggunakan platform terpusat yang disebut **Security Information and Event Management (SIEM)**. SIEM berfungsi untuk mengumpulkan, mengkorelasikan, dan mengelola semua peringatan dari berbagai sistem keamanan (termasuk IDS/IPS, *firewall*, dan *endpoint*) agar analis dapat melakukan investigasi dan respons insiden dengan lebih efisien.

## Memahami SIEM dengan Analogi Dashboard Mobil
Dalam jaringan sebuah organisasi, terdapat ribuan perangkat dan sistem yang berbeda, mulai dari *firewall*, *database*, hingga aplikasi. Memantau semuanya secara manual adalah hal yang hampir mustahil. Di sinilah peran **SIEM** (*Security Information and Event Management*). 

Untuk memahami cara kerja SIEM, bayangkan sebuah mobil. Mobil memiliki banyak komponen seperti ban, lampu, dan mesin internal. Alih-alih memeriksa setiap komponen satu per satu secara fisik, pengemudi cukup melihat **dashboard** mobil. Jika tekanan ban rendah, tegangan baterai lemah, atau pintu belum tertutup rapat, lampu peringatan di dashboard akan langsung menyala. 

SIEM bekerja dengan prinsip yang sama. Alat ini menelan (*ingest*) aliran data dari seluruh sistem dalam jaringan dan menganalisisnya untuk memberikan gambaran *real-time* tentang potensi ancaman, sehingga profesional keamanan tidak perlu memeriksa setiap perangkat secara terpisah.

## Proses Kerja SIEM
SIEM memberikan gambaran tingkat tinggi tentang apa yang terjadi di jaringan melalui beberapa tahapan pemrosesan data:

* **Pengumpulan Data (*Collection*)**: SIEM mengumpulkan data yang biasanya berbentuk *log* (catatan dari semua peristiwa yang terjadi pada suatu sumber). Data ini ditarik dari berbagai sumber seperti IDS/IPS, *database*, *firewall*, dan aplikasi.
* **Agregasi (*Aggregation*)**: Setelah dikumpulkan, semua data mentah dari berbagai sumber yang berbeda tersebut dipusatkan ke dalam satu tempat.
* **Normalisasi (*Normalization*)**: Karena tidak semua data mentah relevan untuk analisis keamanan, SIEM melakukan normalisasi. Proses ini membersihkan data dengan menghapus atribut non-esensial dan menyisakan hanya informasi yang relevan. Normalisasi juga menciptakan konsistensi format dalam catatan *log*, yang sangat membantu analis saat mencari informasi spesifik selama investigasi insiden.
* **Analisis (*Analysis*)**: Data yang telah dinormalisasi kemudian dianalisis berdasarkan aturan (*rules*) yang telah dikonfigurasi. Jika terdeteksi kemungkinan insiden keamanan, SIEM akan mengkategorikannya dan melaporkannya sebagai peringatan (*alerts*) untuk ditinjau lebih lanjut oleh analis keamanan.

## SOAR: Otomatisasi Respons Keamanan
Selain SIEM, terdapat alat manajemen keamanan lain yang sangat penting, yaitu **SOAR** (*Security Orchestration, Automation, and Response*). SOAR adalah kumpulan aplikasi, alat, dan alur kerja (*workflows*) yang memanfaatkan otomatisasi untuk merespons peristiwa keamanan.

**Perbedaan Utama SIEM dan SOAR:**
* **SIEM** berfokus pada pengumpulan, analisis, dan pelaporan peristiwa keamanan agar dapat ditinjau secara manual oleh analis keamanan.
* **SOAR** mengambil langkah lebih jauh dengan **mengotomatiskan** proses analisis dan respons terhadap peristiwa serta insiden keamanan tersebut.

Selain untuk otomatisasi respons, SOAR juga sangat berguna untuk **manajemen kasus** (*case management*). Beberapa insiden yang saling berkaitan dapat dikelompokkan menjadi sebuah kasus, dan SOAR menyediakan cara bagi analis untuk melihat dan mengelola semua insiden tersebut dalam satu platform yang terpusat. 

Dengan menggabungkan kemampuan pelaporan dari SIEM dan otomatisasi dari SOAR, analis keamanan dapat melihat apa yang terjadi di jaringan dan merespons ancaman apa pun dengan jauh lebih efisien.

# Glosarium Modul 1

* **Computer security incident response teams (CSIRT)**: Kelompok khusus profesional keamanan yang terlatih dalam manajemen, koordinasi, dan respons terhadap insiden keamanan.
* **Documentation (Dokumentasi)**: Segala bentuk konten yang direkam (bisa berupa audio, digital, tulisan tangan, atau video) yang digunakan untuk tujuan, instruksi, atau panduan tertentu.
* **Endpoint detection and response (EDR)**: Aplikasi keamanan yang secara khusus memantau *endpoint* (perangkat titik akhir seperti laptop, desktop, atau server) untuk mendeteksi dan merespons aktivitas berbahaya.
* **Event (Peristiwa)**: Kejadian apa pun yang dapat diamati (*observable occurrence*) pada sebuah jaringan, sistem, atau perangkat. (Catatan: Semua insiden adalah *event*, tetapi tidak semua *event* adalah insiden).
* **False negative**: Kondisi di mana sistem keamanan gagal mendeksi ancaman yang sebenarnya ada, sehingga ancaman tersebut lolos tanpa memicu peringatan.
* **False positive**: Peringatan (*alert*) yang secara keliru mendeteksi adanya ancaman atau serangan, padahal aktivitas yang terjadi sebenarnya aman atau normal.
* **Incident (Insiden)**: Kejadian yang benar-benar atau segera membahayakan kerahasiaan, integritas, atau ketersediaan informasi/sistem tanpa otoritas yang sah; atau merupakan pelanggaran (maupun ancaman pelanggaran) terhadap hukum, kebijakan keamanan, prosedur keamanan, atau kebijakan penggunaan yang dapat diterima.
* **Incident handler’s journal**: Jurnal pengendali insiden; sebuah bentuk dokumentasi terstruktur yang digunakan oleh analis selama proses respons insiden untuk mencatat detail, temuan, dan langkah-langkah investigasi.
* **Incident response plan**: Dokumen formal yang menguraikan prosedur langkah demi langkah yang harus diambil oleh organisasi pada setiap tahap respons insiden.
* **Intrusion detection system (IDS)**: Aplikasi yang memantau aktivitas sistem dan jaringan, lalu memberikan peringatan (*alerts*) kepada personel keamanan jika mendeteksi kemungkinan intrusi.
* **Intrusion prevention system (IPS)**: Aplikasi yang memiliki kemampuan pemantauan seperti IDS, namun juga dapat mengambil tindakan otomatis secara proaktif untuk menghentikan aktivitas intrusif tersebut.
* **NIST Incident Response Lifecycle**: Kerangka kerja respons insiden dari NIST yang terdiri dari empat fase utama: Persiapan (*Preparation*); Deteksi dan Analisis (*Detection and Analysis*); Penahanan, Pemberantasan, dan Pemulihan (*Containment, Eradication, and Recovery*); serta Aktivitas pasca-insiden (*Post-incident activity*).
* **Playbook**: Buku pedoman atau manual yang memberikan rincian instruksi tentang tindakan operasional spesifik yang harus dilakukan saat menghadapi skenario keamanan tertentu.
* **Security information and event management (SIEM)**: Aplikasi terpusat yang mengumpulkan, menggabungkan, menormalisasi, dan menganalisis data *log* dari berbagai sumber untuk memantau aktivitas kritis dan mendeteksi potensi ancaman dalam suatu organisasi.
* **Security operations center (SOC)**: Unit organisasi khusus yang didedikasikan untuk memantau jaringan, sistem, dan perangkat secara terus-menerus guna mendeteksi dan merespons ancaman atau serangan keamanan.
* **Security orchestration, automation, and response (SOAR)**: Kumpulan aplikasi, alat, dan alur kerja (*workflows*) yang memanfaatkan otomatisasi untuk merespons peristiwa keamanan dan mengelola kasus insiden secara efisien.
* **True negative**: Kondisi di mana sistem dengan benar tidak membunyikan peringatan karena memang tidak ada aktivitas berbahaya atau ancaman yang terjadi di jaringan.
* **True positive**: Peringatan (*alert*) yang dengan tepat dan benar mendeteksi adanya serangan atau ancaman yang sesungguhnya.

---

[⬅️ Sebelumnya: Course 5 - Module 4](../../5.%20Assets%2C%20Threats%2C%20and%20Vulnerabilities/Module%204%20-%20Threats%20to%20asset%20security/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Network%20monitoring%20and%20analysis/README.md)

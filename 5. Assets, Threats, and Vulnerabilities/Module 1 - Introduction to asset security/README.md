# Module 1 - Introduction to asset security

## Pentingnya Komunikasi dan Tiga Istilah Dasar
Ketika terjadi insiden keamanan (*security events*), Anda perlu bekerja sama dengan erat bersama tim Anda. Menyelesaikan masalah dengan cepat membutuhkan komunikasi yang jelas. Sebelumnya, Anda telah mempelajari tiga istilah dasar keamanan:
* **Risk (Risiko)**: Apa pun yang dapat memengaruhi kerahasiaan (*confidentiality*), integritas (*integrity*), atau ketersediaan (*availability*) dari sebuah aset.
* **Threat (Ancaman)**: Keadaan atau peristiwa apa pun yang dapat berdampak negatif pada aset.
* **Vulnerability (Kerentanan)**: Kelemahan yang dapat dieksploitasi oleh sebuah ancaman.

Meskipun dalam kehidupan sehari-hari kata-kata ini sering digunakan secara bergantian, dalam dunia keamanan siber, ketiganya mendeskripsikan konsep yang sangat spesifik saat merespons dan merencanakan insiden keamanan.

## Security Risk (Risiko Keamanan)
Rencana keamanan sangat bergantung pada bagaimana sebuah organisasi mendefinisikan risiko. Karena setiap organisasi memiliki aset berharga yang berbeda-beda, cara mereka menafsirkan dan menangani risiko juga akan berbeda.

Salah satu cara untuk menafsirkan risiko adalah dengan mempertimbangkan potensi efek negatif yang dapat ditimbulkan oleh suatu peristiwa pada bisnis. Konsep ini dapat disajikan dengan perhitungan sederhana:

**Likelihood (Kemungkinan) x Impact (Dampak) = Risk (Risiko)**

Sebagai analogi, Anda memiliki risiko terlambat saat mengendarai mobil ke tempat kerja. Peristiwa negatif ini lebih mungkin terjadi (*likelihood*) jika Anda mengalami ban bocor di jalan. Dampaknya (*impact*) bisa sangat serius, seperti kehilangan pekerjaan. Semua faktor ini memengaruhi bagaimana Anda merencanakan perjalanan setiap hari, dan hal yang sama berlaku untuk cara bisnis menangani risiko keamanan.

Secara umum, menghitung risiko di bidang ini bertujuan untuk:
* Mencegah peristiwa yang mahal dan mengganggu operasional.
* Mengidentifikasi perbaikan yang dapat dilakukan pada sistem dan proses.
* Menentukan risiko mana yang masih dapat ditoleransi oleh perusahaan.
* Memprioritaskan aset-aset kritis yang memerlukan perhatian lebih.

Dampak bisnis dari sebuah peristiwa negatif akan selalu bergantung pada aset dan situasinya. Fokus utama Anda sebagai profesional keamanan adalah berfokus pada sisi *likelihood* (kemungkinan) dari persamaan tersebut, yaitu dengan menangani faktor-faktor yang meningkatkan peluang terjadinya masalah.

## Risk Factors (Faktor Risiko)
Ada dua faktor risiko luas yang akan Anda hadapi di lapangan, yaitu **Threats** dan **Vulnerabilities**. Risiko sebuah aset untuk dirusak atau dirugikan sangat bergantung pada apakah sebuah ancaman berhasil memanfaatkan kerentanan yang ada.

Mari kita terapkan ini pada risiko terlambat ke tempat kerja. *Threat*-nya adalah paku yang menusuk ban Anda, karena ban memiliki *vulnerability* (rentan) terhadap benda tajam. Dalam hal perencanaan keamanan, Anda ingin mengurangi kemungkinan (*likelihood*) risiko ini dengan cara mengemudi di jalan yang bersih dari paku.

## Kategori Threat (Ancaman)
*Threats* adalah keadaan atau peristiwa yang dapat berdampak negatif pada aset. Meskipun ada banyak jenis ancaman, mereka umumnya dikategorikan menjadi dua jenis:
* **Intentional (Sengaja)**: Contohnya adalah *malicious hacker* (peretas jahat) yang mendapatkan akses ke informasi sensitif dengan menargetkan aplikasi yang salah konfigurasi (*misconfigured*).
* **Unintentional (Tidak Sengaja)**: Contohnya adalah seorang karyawan yang menahan pintu tetap terbuka untuk orang yang tidak dikenal, sehingga tanpa sadar memberikan mereka akses ke area terbatas.

Keduanya dapat menyebabkan insiden yang harus segera ditanggapi.

## Kategori Vulnerability (Kerentanan)
*Vulnerabilities* adalah kelemahan yang dapat dieksploitasi oleh ancaman. Ada berbagai macam kerentanan, tetapi mereka dapat dikelompokkan menjadi dua kategori utama:
* **Technical (Teknis)**: Contohnya adalah perangkat lunak yang salah konfigurasi (*misconfigured software*) yang dapat memberikan akses data penting kepada orang yang tidak berwenang.
* **Human (Manusia)**: Contohnya adalah karyawan yang pelupa dan menghilangkan kartu aksesnya di tempat parkir.

Baik kerentanan teknis maupun manusia, keduanya dapat berujung pada terjadinya risiko keamanan jika dieksploitasi oleh ancaman.

## Mengapa Asset Management itu Penting?
**Asset management** adalah proses melacak aset dan risiko yang memengaruhnya. Prinsip dasar dari proses ini sangat sederhana: *you can only protect what you know you have* (Anda hanya bisa melindungi apa yang Anda tahu bahwa Anda miliki).

Menjaga aset tetap aman membutuhkan sistem yang dapat diterapkan (*workable system*) agar bisnis dapat berjalan lancar. Sebagai contoh, sebuah bank harus memiliki uang tunai yang tersedia setiap hari untuk melayani nasabahnya. Peralatan, perangkat, dan proses harus ada untuk memastikan uang tersebut tersedia dan aman dari akses yang tidak sah.

Organisasi melindungi berbagai jenis aset, yang secara umum meliputi:
* **Digital assets**: Seperti data pelanggan atau catatan keuangan.
* **Information systems**: Sistem yang memproses data, seperti jaringan (*networks*) atau perangkat lunak (*software*).
* **Physical assets**: Aset fisik yang dapat mencakup fasilitas, peralatan, atau persediaan.
* **Intangible assets**: Aset tidak berwujud seperti reputasi *brand* atau kekayaan intelektual (*intellectual property*).

## Konsep Asset Classification
Terlepas dari jenisnya, setiap aset harus diklasifikasikan dan dicatat. **Asset classification** adalah praktik memberi label pada aset berdasarkan tingkat sensitivitas dan pentingnya aset tersebut bagi organisasi. 

Untuk menentukan sensitivitas dan nilai sebuah aset, sebuah organisasi biasanya harus mengetahui empat hal berikut:
1. Apa yang mereka miliki (*What you have*)
2. Di mana lokasinya (*Where it is*)
3. Siapa pemiliknya (*Who owns it*)
4. Seberapa penting aset tersebut (*How important it is*)

Klasifikasi aset membantu organisasi untuk menerapkan strategi manajemen risiko yang efektif, memprioritaskan sumber daya keamanan, mengurangi biaya IT, dan tetap mematuhi regulasi hukum yang berlaku.

## Tingkatan Klasifikasi Umum (Common Classification Levels)
Skema klasifikasi yang paling umum digunakan di berbagai organisasi terdiri dari empat tingkat:

* **Restricted**: Ini adalah tingkat tertinggi. Kategori ini dikhususkan untuk aset yang sangat sensitif, seperti informasi yang bersifat *need-to-know* (hanya boleh diketahui oleh pihak-pihak tertentu yang berkepentingan).
* **Confidential**: Merujuk pada aset yang jika bocor atau diungkapkan dapat memberikan dampak negatif yang signifikan bagi organisasi.
* **Internal-only**: Mendeskripsikan aset yang hanya tersedia untuk karyawan dan mitra bisnis internal.
* **Public**: Tingkat klasifikasi terendah. Aset-aset ini tidak akan memberikan konsekuensi negatif apa pun bagi organisasi jika dirilis atau diketahui oleh publik.

> **Catatan:** Meskipun banyak organisasi mengadopsi skema klasifikasi di atas, bisa ada variasi pada tingkat tertingginya. Sebagai contoh, organisasi pemerintah sering kali melabeli aset paling sensitif mereka sebagai *confidential* alih-alih *restricted*.

## Tantangan dalam Mengklasifikasikan Informasi
Mengidentifikasi pemilik (*owner*) dari aset fisik seperti gedung mungkin sangat mudah. Namun, mengidentifikasi pemilik untuk jenis aset lain, terutama **informasi**, bisa menjadi sangat rumit.

* **Tantangan Kepemilikan (Ownership):** Sebuah perusahaan mungkin memberikan laptop kepada karyawan agar mereka bisa bekerja secara *remote*. Anda mungkin berasumsi bahwa perusahaan adalah pemilik aset dalam situasi ini. Namun, bagaimana jika karyawan tersebut menggunakan laptop itu untuk urusan pribadi, seperti menyimpan foto-foto pribadinya?
* **Nilai Klasifikasi Ganda:** Kekhawatiran lain adalah informasi dapat memiliki beberapa nilai klasifikasi secara bersamaan. Sebagai contoh, bayangkan sebuah surat fisik yang dialamatkan kepada Anda melalui pos. Surat tersebut berisi beberapa informasi *public* yang aman untuk dibagikan (seperti nama Anda), tetapi juga berisi informasi yang cukup *confidential* yang lebih Anda sukai jika hanya tersedia untuk orang-orang tertentu (seperti alamat rumah atau nomor rekening Anda).

# Memahami Tiga Status Data dan Keamanan Informasi (InfoSec)

## Nilai Sebuah Aset: Data
Sebelumnya kita telah membahas tentang manajemen aset dan bagaimana tim keamanan mengklasifikasikan aset berdasarkan nilainya. Saat ini, hal yang paling berharga dari sebuah aset organisasi seringkali adalah **informasi**, yang sebagian besar berada dalam bentuk digital atau yang kita sebut sebagai **data**. 

Data adalah informasi yang diterjemahkan, diproses, atau disimpan oleh komputer. Di dunia yang semakin terhubung ini, miliaran perangkat saling bertukar data setiap saat. Dibandingkan dengan aset fisik, aset digital memiliki tantangan keamanannya sendiri. Prinsip utamanya adalah: melindungi data sangat bergantung pada **di mana data itu berada** dan **apa yang sedang dilakukannya**.

## Tiga Status Data (The Three States of Data)
Tim keamanan melindungi data dalam tiga keadaan (*states*) yang berbeda:

### 1. Data in Use (Data yang Sedang Digunakan)
Ini adalah data yang sedang diakses secara aktif oleh satu atau lebih pengguna. 
* **Contoh:** Bayangkan Anda sedang duduk di taman dengan laptop dan membuka email Anda. Segera setelah Anda masuk (*log in*) dan kotak masuk Anda terbuka di layar, data tersebut dianggap sedang digunakan (*in use*).

### 2. Data in Transit (Data yang Sedang Transit)
Ini adalah data yang sedang bergerak dari satu titik ke titik lainnya melalui jaringan.
* **Contoh:** Saat Anda membalas email teman dan mengklik tombol "kirim", data pesan tersebut berpindah dari perangkat Anda ke server email, lalu ke perangkat penerima. Selama proses pengiriman ini, data berstatus *in transit*.

### 3. Data at Rest (Data yang Diam / Disimpan)
Ini adalah data yang saat ini tidak sedang diakses atau dipindahkan. Dalam keadaan ini, data biasanya disimpan pada perangkat fisik atau media penyimpanan.
* **Contoh:** Setelah Anda selesai memeriksa email, Anda menutup laptop dan berjalan menuju kafe. Selama laptop tersebut mati dan tersimpan di dalam tas, data di dalamnya berstatus *at rest*.

## Keamanan Informasi (InfoSec)
**Information Security** atau **InfoSec** adalah praktik menjaga data di ketiga status tersebut agar tetap aman dan jauh dari jangkauan pengguna yang tidak sah (*unauthorized users*). 

Keamanan informasi yang lemah adalah masalah serius yang dapat mengakibatkan:
* Pencurian identitas (*identity theft*)
* Kerugian finansial
* Kerusakan reputasi organisasi

Dampak dari insiden ini tidak hanya membahayakan organisasi, tetapi juga mitra bisnis dan pelanggan mereka.

## Tantangan Data at Rest di Era Cloud
Seiring berkembangnya dunia digital, pemahaman kita tentang *data at rest* juga harus disesuaikan. Saat ini, perangkat fisik seperti *smartphone* sering kali secara otomatis mencadangkan dan menyimpan data di **cloud**. 

Hal ini berarti bahwa informasi di ponsel Anda **tidak selalu berstatus *at rest*** (diam) hanya karena ponsel tersebut diletakkan di atas meja; data tersebut mungkin sedang disinkronkan atau diproses di server *cloud*. Sebagai seorang analis keamanan, Anda harus selalu waspada terhadap kerentanan baru karena dunia kita menjadi semakin terhubung. Memahami ketiga status data ini sangat penting untuk menganalisis risiko serta menentukan rencana manajemen aset yang tepat untuk berbagai situasi.

## Definisi Cloud Computing
Salah satu perkembangan teknologi paling signifikan abad ini adalah kemunculan *cloud computing*. Menurut *National Cyber Security Centre* milik Inggris, *cloud computing* didefinisikan sebagai: 

> *"An on-demand, massively scalable service, hosted on shared infrastructure, accessible via the internet."* 
> (Layanan on-demand yang sangat scalable, di-hosting pada infrastruktur bersama, dan dapat diakses melalui internet).

Belakangan ini, banyak bisnis mulai memindahkan data mereka ke *cloud*. Adopsi layanan berbasis *cloud* ini memang memudahkan operasional, namun di sisi lain juga memperumit cara menjaga keamanan informasi secara online. Hal ini sekaligus menciptakan tantangan sekaligus peluang baru bagi para profesional keamanan siber.

## Mengapa Bisnis Beralih ke Cloud?
Di masa lalu, memulai bisnis *online* adalah proses yang rumit dan mahal karena perusahaan harus membangun dan memelihara solusi internal mereka sendiri. Kini, berkat ketersediaan teknologi *cloud*, siapa pun dapat berpartisipasi di pasar digital dengan jauh lebih mudah. 

Alat-alat baru ini memungkinkan perusahaan untuk melakukan *scale* (penskalaan) dan beradaptasi dengan cepat, sekaligus menurunkan biaya operasional. Meskipun memiliki banyak manfaat, pergeseran ke layanan berbasis *cloud* juga memperkenalkan berbagai tantangan *cybersecurity* baru yang dapat membahayakan aset perusahaan.

## Kategori Cloud-Based Services
Istilah *cloud-based services* merujuk pada berbagai solusi bisnis berbasis web atau *on-demand*. Tergantung pada kebutuhan dan anggaran perusahaan, layanannya bisa berkisar dari *hosting* situs web, lingkungan pengembangan aplikasi, hingga seluruh infrastruktur *back-end*. 

Ada tiga kategori utama dari layanan berbasis *cloud*:

* **Software as a Service (SaaS)**
  Merujuk pada aplikasi *front-end* yang diakses pengguna melalui *web browser*. Penyedia layanan (*service providers*) yang akan meng-*host*, mengelola, dan memelihara semua sistem *back-end* untuk aplikasi tersebut. 
  *Contoh:* Gmail™, Slack, dan Zoom.

* **Platform as a Service (PaaS)**
  Merujuk pada alat pengembangan aplikasi *back-end* yang dapat diakses klien secara *online*. *Developer* menggunakan sumber daya ini untuk menulis kode, membangun, mengelola, dan *deploy* aplikasi mereka sendiri. Sementara itu, penyedia layanan *cloud* yang meng-*host* dan memelihara *hardware* serta *software back-end* yang digunakan aplikasi tersebut. 
  *Contoh:* Google App Engine™, Heroku®, dan VMware Cloud Foundry.

* **Infrastructure as a Service (IaaS)**
  Pelanggan IaaS diberikan akses jarak jauh ke berbagai sistem *back-end* yang di-*host* oleh penyedia layanan *cloud*. Ini mencakup server pemrosesan data, penyimpanan (*storage*), sumber daya jaringan, dan lainnya. Sumber daya ini umumnya dilisensikan sesuai kebutuhan (*as needed*), menjadikannya alternatif yang lebih hemat biaya dibandingkan membeli dan memelihara server *on-premises* (di lokasi fisik perusahaan).

Beberapa organisasi terbesar di dunia yang menyediakan layanan berbasis *cloud* ini antara lain **Google Cloud Platform** dan **Microsoft Azure**.

## Memahami Cloud Security
*Cloud security* adalah sub-bidang *cybersecurity* yang berkembang pesat dan secara spesifik berfokus pada perlindungan data, aplikasi, dan infrastruktur di *cloud*.

### Model Tradisional vs Cloud
Dalam model tradisional, organisasi memiliki seluruh infrastruktur IT mereka secara *on-premises* (di lokasi fisik). Melindungi sistem tersebut sepenuhnya menjadi tanggung jawab tim keamanan internal di lingkungan tersebut. Namun, tanggung jawab ini tidak lagi terdefinisi dengan jelas ketika sebagian atau seluruh lingkungan operasional berpindah ke *cloud*.

### Shared Responsibility Model
Dalam *cloud security*, konsep pembagian tugas ini dikenal sebagai **shared responsibility model** (model tanggung jawab bersama). 

Sebagai contoh, klien PaaS membayar untuk mengakses sumber daya yang mereka butuhkan guna membangun aplikasi mereka. Oleh karena itu, wajar jika mereka bertanggung jawab untuk mengamankan aplikasi yang mereka buat. Di sisi lain, tanggung jawab untuk menjaga keamanan server yang mereka akses harus menjadi milik penyedia layanan *cloud*, karena ada klien lain yang menggunakan sistem server yang sama.

Secara umum, klien bertanggung jawab untuk mengamankan apa pun yang berada langsung di bawah kendali mereka, seperti:
* *Identity and access management* (Manajemen identitas dan akses)
* *Resource configuration* (Konfigurasi sumber daya)
* *Data handling* (Penanganan data)

*Catatan:* Jumlah tanggung jawab yang didelegasikan ke penyedia layanan akan bervariasi tergantung pada jenis layanan yang digunakan (SaaS, PaaS, atau IaaS).

## Tantangan Utama dalam Cloud Security
Semua penyedia layanan berusaha keras untuk mengirimkan produk yang aman kepada pelanggan mereka. Namun, karena data disimpan di *cloud* dan diakses melalui internet, muncul beberapa tantangan besar:

1. **Misconfiguration (Salah Konfigurasi)**
   Ini adalah salah satu kekhawatiran terbesar. Pelanggan layanan *cloud* bertanggung jawab untuk mengonfigurasi lingkungan keamanan mereka sendiri. Sering kali, mereka menggunakan konfigurasi bawaan (*out-of-the-box configurations*) yang gagal memenuhi tujuan keamanan spesifik mereka. *Misconfiguration* ini sangat rentan memicu *cloud-native breaches* (pelanggaran keamanan yang berasal dari lingkungan cloud).
2. **Monitoring Access (Pemantauan Akses)**
   Memantau siapa saja yang mengakses data bisa menjadi sulit tergantung pada klien dan tingkat layanan yang digunakan.
3. **Regulatory Standards (Standar Regulasi)**
   Memenuhi standar regulasi juga menjadi perhatian utama, terutama di industri yang diwajibkan oleh hukum untuk mengikuti persyaratan spesifik seperti **HIPAA**, **PCI DSS**, dan **GDPR**.

## Peluang Karir
Karena semakin banyak bisnis yang mengadopsi layanan berbasis *cloud*, kebutuhan akan profesional *cloud security* untuk menangani risiko yang terus bertambah juga semakin tinggi. Menurut *Burning Glass*, sebuah firma analitik pasar tenaga kerja terkemuka, keahlian *cloud security* kini berada di peringkat salah satu *skill* yang paling banyak dicari (*most in-demand skills*) di industri *cybersecurity*.

# Rencana Keamanan, Kepatuhan, dan NIST CSF

## Keamanan sebagai Budaya
Keamanan adalah tentang **orang, proses, dan teknologi** (*people, process, and technology*). Melindungi aset melampaui tanggung jawab satu orang atau satu departemen IT saja. Keamanan adalah sebuah **budaya** seperangkat nilai bersama yang mencakup semua tingkatan organisasi, mulai dari karyawan, vendor, hingga pelanggan.

Melindungi aset digital dan fisik mengharuskan semua orang untuk berpartisipasi, dan ini bisa menjadi tantangan. Untuk itulah **rencana keamanan** (*security plans*) dibuat. Rencana datang dalam berbagai bentuk dan ukuran, tetapi semuanya memiliki tujuan yang sama: bersiap menghadapi risiko ketika risiko itu benar-benar terjadi.

Mempertimbangkan beragam latar belakang dan perspektif dari semua orang yang terlibat memastikan bahwa tidak ada yang terlewatkan ketika terjadi kesalahan.

## Kategori dan Faktor Risiko
Sebagian besar rencana keamanan mengatasi risiko dengan memecahnya menurut kategori dan faktor. Beberapa kategori risiko umum meliputi:
* Kerusakan (*damage*)
* Pengungkapan (*disclosure*)
* Hilangnya informasi (*loss of information*)

Semua ini dapat disebabkan oleh faktor-faktor seperti kerusakan fisik atau malfungsi perangkat, serangan, dan kesalahan manusia (*human error*).

Sebagai contoh, seorang guru sekolah baru mungkin diminta untuk menandatangani kontrak sebelum hari pertama mengajar. Perjanjian ini dapat memperingatkan terhadap beberapa risiko umum yang terkait dengan kesalahan manusia, seperti menggunakan email pribadi untuk mengirim informasi sensitif. Rencana keamanan mungkin mengharuskan semua karyawan baru menandatangani perjanjian ini, yang secara efektif menyebarkan nilai-nilai keamanan dan memastikan semua orang selaras.

## Tiga Elemen Rencana Keamanan
Rencana keamanan terdiri dari tiga elemen dasar: **kebijakan**, **standar**, dan **prosedur**. Ketiga elemen ini adalah bagaimana perusahaan mengomunikasikan rencana keamanan mereka. Meskipun kata-kata ini sering digunakan secara bergantian di luar konteks keamanan, masing-masing memiliki makna dan fungsi yang sangat spesifik.

### Kebijakan (Policies)
**Kebijakan keamanan** (*security policies*) adalah seperangkat aturan yang mengurangi risiko dan melindungi informasi. Kebijakan adalah fondasi dari setiap rencana keamanan. Kebijakan memberikan panduan kepada semua orang di dalam maupun di luar organisasi dengan menjawab pertanyaan seperti: "Apa yang kita lindungi?" dan "Mengapa?"

Kebijakan berfokus pada sisi **strategis** dengan mengidentifikasi ruang lingkup, tujuan, dan keterbatasan rencana keamanan. Sebagai contoh, karyawan yang baru dipekerjakan di banyak perusahaan diharuskan untuk menandatangani **Acceptable Use Policy (AUP)**, yang menguraikan cara-cara aman agar karyawan dapat mengakses sistem perusahaan.

### Standar (Standards)
**Standar** memiliki fungsi **taktis**, karena menyangkut seberapa baik kita melindungi aset. Standar adalah referensi yang menginformasikan cara menetapkan kebijakan. Cara yang baik untuk memikirkan standar adalah bahwa mereka menciptakan **titik referensi** (*reference point*).

Sebagai contoh, banyak perusahaan menggunakan standar manajemen kata sandi yang diidentifikasi dalam **NIST Special Publication 800-63B** untuk meningkatkan kebijakan keamanan mereka, misalnya dengan menetapkan bahwa kata sandi karyawan harus minimal delapan karakter.

### Prosedur (Procedures)
**Prosedur** adalah petunjuk langkah demi langkah untuk melakukan tugas keamanan tertentu. Organisasi biasanya menyimpan beberapa dokumen prosedur yang digunakan di seluruh perusahaan, seperti bagaimana karyawan dapat memilih kata sandi yang aman, atau bagaimana mereka dapat mengatur ulang kata sandi dengan aman jika terkunci dari akunnya.

Berbagi prosedur yang jelas dan dapat ditindaklanjuti menciptakan **akuntabilitas, konsistensi, dan efisiensi** di seluruh organisasi.

## Kepatuhan (Compliance)
Memiliki rencana hanyalah salah satu bagian dari mengamankan aset. Bagian lainnya adalah memastikan semua orang mengikutinya. Dalam keamanan, hal ini disebut sebagai **kepatuhan** (*compliance*). Kepatuhan adalah proses mematuhi standar internal dan peraturan eksternal.

Perusahaan kecil maupun organisasi besar di seluruh dunia menempatkan kepatuhan keamanan di bagian atas daftar prioritas mereka. Beberapa alasan mengapa kepatuhan sangat penting meliputi:
* Menjaga kepercayaan, reputasi, keamanan, dan integritas data.
* Menghindari denda, hukuman, dan tuntutan hukum.

Hal ini terutama berlaku untuk perusahaan di industri yang sangat diatur (*highly regulated*), seperti perawatan kesehatan, energi, dan keuangan. Tidak mematuhi peraturan dapat menyebabkan efek keuangan dan reputasi jangka panjang yang berdampak serius pada bisnis.

**Peraturan** (*regulations*) adalah aturan yang ditetapkan oleh pemerintah atau otoritas lain untuk mengontrol cara sesuatu dilakukan. Seperti kebijakan, peraturan ada untuk melindungi orang dan informasi mereka, tetapi dalam skala yang lebih besar.

## NIST Cybersecurity Framework (CSF)
Karena banyaknya peraturan yang ada di seluruh dunia, kepatuhan dapat menjadi proses yang sangat kompleks. Sebagai referensi, kita akan fokus pada **NIST Cybersecurity Framework** (Kerangka Keamanan Siber NIST) yang berbasis di AS.

Salah satu peran utama **NIST** (National Institute of Standards and Technology) adalah menyediakan perusahaan dengan seperangkat kerangka kerja dan standar keamanan yang mencerminkan peraturan terkait keamanan utama. CSF adalah kerangka kerja **sukarela** yang terdiri dari standar, pedoman, dan praktik terbaik untuk mengelola risiko keamanan siber. Kerangka kerja ini dikembangkan untuk membantu bisnis mengamankan salah satu aset terpenting mereka: informasi.

CSF terdiri dari tiga komponen utama: **inti** (*core*), **tingkatan** (*tiers*), dan **profil** (*profiles*).

### Inti (Core)
Inti pada dasarnya adalah versi sederhana dari fungsi atau tugas dalam rencana keamanan. Inti CSF mengidentifikasi lima fungsi luas:

| Fungsi | Penjelasan Singkat |
|--------|-------------------|
| **Identify** | Mengidentifikasi aset dan risiko (manajemen aset, penilaian risiko) |
| **Protect** | Menerapkan perlindungan terhadap aset |
| **Detect** | Mendeteksi insiden keamanan |
| **Respond** | Merespons insiden keamanan |
| **Recover** | Memulihkan sistem setelah insiden |

Pikirkan kategori inti ini sebagai **daftar periksa keamanan** (*security checklist*).

### Tingkatan (Tiers)
Tingkatan memberi tim keamanan cara untuk mengukur kinerja di masing-masing dari lima fungsi inti. Tingkatannya berkisar dari Level 1 hingga Level 4:
* **Level 1 (Passive)**: Menunjukkan fungsi mencapai standar minimum.
* **Level 4 (Adaptive)**: Menunjukkan bahwa suatu fungsi sedang dilakukan pada standar yang patut dicontoh.

Tingkatan CSF bukanlah proposisi "ya atau tidak". Tingkatan dirancang untuk menunjukkan kepada organisasi apa yang sudah bekerja dan apa yang belum sesuai dengan rencana keamanan mereka.

### Profil (Profiles)
Profil memberikan wawasan tentang keadaan rencana keamanan saat ini. Salah satu cara untuk memikirkan profil adalah seperti **foto yang menangkap momen dalam waktu**. Membandingkan foto dari subjek yang sama yang diambil pada waktu yang berbeda dapat memberikan wawasan yang berguna sama seperti membandingkan profil NIST dari waktu ke waktu untuk melihat bagaimana praktik keamanan organisasi telah berkembang.

Praktik keamanan yang baik lebih dari sekadar menghindari denda dan serangan. Ini menunjukkan bahwa Anda peduli dengan orang dan informasi mereka.

# Glosarium Modul 1

* **Asset (Aset)**: Item atau hal apa pun yang dianggap memiliki nilai bagi sebuah organisasi.
* **Asset classification (Klasifikasi aset)**: Praktik pemberian label pada aset berdasarkan tingkat sensitivitas dan tingkat kepentingannya bagi organisasi.
* **Asset inventory (Inventaris aset)**: Katalog atau daftar lengkap dari aset-aset yang perlu dilindungi.
* **Asset management (Manajemen aset)**: Proses melacak aset serta mengidentifikasi risiko-risiko yang dapat memengaruhnya.
* **Compliance (Kepatuhan)**: Proses mematuhi standar internal perusahaan dan regulasi atau peraturan eksternal yang berlaku.
* **Data**: Informasi yang diterjemahkan, diproses, atau disimpan oleh komputer.
* **Data at rest**: Data yang sedang tidak diakses dan biasanya tersimpan diam di media penyimpanan.
* **Data in transit**: Data yang sedang bergerak atau berpindah dari satu titik ke titik lainnya melalui jaringan.
* **Data in use**: Data yang sedang diakses secara aktif oleh satu atau lebih pengguna.
* **Information security (InfoSec)**: Praktik menjaga keamanan data di semua statusnya (baik saat *in use*, *in transit*, maupun *at rest*) agar terhindar dari pengguna yang tidak sah (*unauthorized users*).
* **National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF)**: Sebuah kerangka kerja sukarela (*voluntary framework*) yang terdiri dari standar, pedoman, dan praktik terbaik (*best practices*) untuk mengelola risiko keamanan siber.
* **Policy (Kebijakan)**: Serangkaian aturan dasar yang dibuat untuk mengurangi risiko dan melindungi informasi.
* **Procedures (Prosedur)**: Instruksi langkah demi langkah yang detail untuk melakukan tugas keamanan tertentu.
* **Regulations (Regulasi/Peraturan)**: Aturan yang ditetapkan oleh pemerintah atau otoritas berwenang lainnya untuk mengontrol bagaimana sesuatu harus dilakukan.
* **Risk (Risiko)**: Apa pun yang berpotensi memengaruhi kerahasiaan (*confidentiality*), integritas (*integrity*), atau ketersediaan (*availability*) dari sebuah aset.
* **Standards (Standar)**: Titik referensi atau pedoman teknis yang menginformasikan bagaimana sebuah kebijakan (*policy*) harus ditetapkan dan dijalankan.
* **Threat (Ancaman)**: Keadaan atau peristiwa apa pun yang dapat memberikan dampak negatif pada aset.
* **Vulnerability (Kerentanan)**: Sebuah kelemahan (*weakness*) pada sistem atau aset yang dapat dieksploitasi oleh sebuah ancaman (*threat*).

---

[⬅️ Sebelumnya: Course 4 - Module 4](../../4.%20Tools%20of%20the%20Trade%20Linux%20and%20SQL/Module%204%20-%20Databases%20and%20SQL/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Protect%20organizational%20assets/README.md)

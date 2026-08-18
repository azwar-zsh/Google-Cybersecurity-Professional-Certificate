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
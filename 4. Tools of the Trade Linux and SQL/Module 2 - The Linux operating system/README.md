# Module 2 - The Linux operating system

## Sejarah Singkat Linux
Linux adalah sistem operasi *open-source* yang saat ini menjadi OS paling banyak digunakan dalam industri keamanan. Menariknya, Linux sebenarnya tercipta dari penggabungan dua proyek berbeda pada awal 1990-an oleh dua orang yang bekerja secara terpisah untuk meningkatkan teknik komputasi:

* **Linus Torvalds**: Pada saat itu, sistem operasi UNIX sudah ada dan digunakan. Torvalds ingin memperbaikinya, menjadikannya *open-source*, dan dapat diakses oleh siapa saja. Inovasi revolusioner yang ia bawa adalah pengenalan **Linux kernel** (inti dari sistem operasi).
* **Richard Stallman**: Di waktu yang hampir bersamaan, Stallman mulai mengerjakan **GNU**, sebuah sistem operasi berbasis UNIX lainnya. Stallman memiliki visi yang sama dengan Torvalds, yaitu menciptakan perangkat lunak yang gratis dan terbuka untuk semua orang. Setelah mengerjakan GNU selama beberapa tahun, satu elemen yang hilang dari perangkat lunaknya adalah *kernel*.

Pada akhirnya, gabungan dari inovasi Torvalds (kernel) dan Stallman (GNU) melahirkan apa yang sekarang kita kenal sebagai **Linux**.

## Apa yang Membuat Linux Sangat Unik?
Ada beberapa faktor yang membuat Linux sangat istimewa dan diadopsi secara luas oleh komunitas pengembang (*developer*) di seluruh dunia:

* **Open-Source**: Siapa pun bisa mendapatkan akses penuh ke sistem operasi dan melihat kode sumbernya (*source code*).
* **GNU Public License**: Linux dan banyak program bawaannya dilisensikan di bawah ketentuan Lisensi Publik GNU. Lisensi ini memberikan kebebasan bagi siapa saja untuk menggunakan, membagikan, dan memodifikasi kode tersebut secara bebas.
* **Kolaborasi Komunitas**: Berkat filosofi *open-source* dan serangkaian fitur yang *powerful*, seluruh komunitas pengembang dapat berkolaborasi dalam berbagai proyek untuk memajukan dunia komputasi bersama-sama.
* **Distributions (Distro)**: Karena kontribusi komunitas yang sangat besar, terciptalah berbagai variasi atau *distributions* (distro) dari Linux. Saat ini, ada lebih dari 600 distro Linux yang berbeda, yang masing-masing dibuat agar sesuai dengan kebutuhan spesifik penggunanya.

## Penggunaan Linux untuk Security Analyst
Sebagai seorang *security analyst*, Anda akan menemukan bahwa Linux digunakan di berbagai organisasi, terutama dalam banyak program dan alat keamanan. Berikut adalah beberapa cara Anda akan menggunakan Linux dalam pekerjaan sehari-hari:

* **Analisis Log**: Anda akan sering memeriksa berbagai jenis *log* untuk mengidentifikasi apa yang sedang terjadi di dalam sistem. Misalnya, Anda mungkin akan menelusuri *error logs* (log kesalahan) saat sedang menyelidiki sebuah insiden atau masalah pada sistem.
* **Identity and Access Management (IAM)**: Linux sering digunakan untuk memverifikasi akses dan otorisasi pengguna. Dalam dunia keamanan, mengelola hak akses adalah kunci utama untuk memastikan sistem tetap aman.
* **Menggunakan Distro Khusus (Specialized Distributions)**: Sebagai analis, Anda mungkin akan bekerja dengan distro Linux yang memang dirancang khusus untuk tugas-tugas keamanan tertentu, seperti:
  * **Digital Forensics**: Menggunakan distro yang sudah dibekali dengan alat forensik digital untuk menyelidiki secara mendalam apa yang sebenarnya terjadi saat ada peringatan insiden (*event alerts*).
  * **Penetration Testing**: Menggunakan distro khusus untuk *offensive security* (keamanan ofensif) guna mencari *vulnerabilities* (kerentanan) di dalam sistem.

## Arsitektur Linux
Memahami arsitektur Linux sangat penting bagi seorang *security analyst*. Ketika Anda memahami bagaimana sebuah sistem diorganisir, akan lebih mudah untuk memahami bagaimana sistem tersebut berfungsi.

Permintaan untuk menyelesaikan sebuah tugas dimulai dari **user**, kemudian mengalir melalui **applications**, **shell**, **Filesystem Hierarchy Standard (FHS)**, **kernel**, dan terakhir **hardware**.

## User
**User** adalah orang yang berinteraksi dengan komputer. Merekalah yang menginisiasi dan mengelola tugas-tugas di komputer. Linux adalah sistem *multi-user*, yang berarti beberapa pengguna dapat menggunakan sumber daya yang sama secara bersamaan.

## Applications
**Application** adalah program yang melakukan tugas tertentu. Ada banyak aplikasi di komputer Anda, dan beberapa di antaranya biasanya sudah ter-*install* secara *pre-installed*, seperti kalkulator atau kalender. Aplikasi lain mungkin perlu Anda instal sendiri, seperti beberapa *web browser* atau *email client*.

Di Linux, Anda akan sering menggunakan **package manager** untuk menginstal aplikasi. *Package manager* adalah alat yang membantu pengguna menginstal, mengelola, dan menghapus *packages* atau aplikasi. Sebuah **package** adalah potongan perangkat lunak yang dapat digabungkan dengan *packages* lain untuk membentuk sebuah aplikasi.

## Shell
**Shell** adalah *command-line interpreter* (penerjemah baris perintah). Semua yang dimasukkan ke dalam *shell* berbasis teks. *Shell* memungkinkan pengguna untuk memberikan perintah ke *kernel* dan menerima respons darinya.

Anda bisa membayangkan *shell* sebagai penerjemah antara Anda dan komputer Anda. *Shell* menerjemahkan perintah yang Anda ketik sehingga komputer dapat menjalankan tugas yang Anda inginkan.

## Filesystem Hierarchy Standard (FHS)
**Filesystem Hierarchy Standard (FHS)** adalah komponen dari sistem operasi Linux yang mengorganisir data. FHS menentukan lokasi di mana data disimpan di dalam sistem operasi.

Sebuah **directory** adalah file yang mengorganisir di mana file-file lain disimpan. *Directory* terkadang disebut sebagai "*folders*" (folder), dan mereka dapat berisi file atau *directory* lain. FHS mendefinisikan bagaimana *directory*, isi *directory*, dan penyimpanan lainnya diorganisir sehingga sistem operasi tahu di mana menemukan data tertentu.

## Kernel
**Kernel** adalah komponen dari sistem operasi Linux yang mengelola proses dan memori. *Kernel* berkomunikasi dengan aplikasi untuk mengarahkan (*route*) perintah.

Linux *kernel* unik untuk sistem operasi Linux dan sangat penting untuk mengalokasikan sumber daya (*resources*) dalam sistem. *Kernel* mengontrol semua fungsi utama dari *hardware*, yang dapat membantu menyelesaikan tugas dengan lebih efisien.

## Hardware
**Hardware** adalah komponen fisik dari sebuah komputer. Anda mungkin sudah familiar dengan beberapa komponen *hardware* seperti *hard drive* atau CPU. *Hardware* dikategorikan sebagai *peripheral* atau *internal*.

### Peripheral Devices
**Peripheral devices** adalah komponen *hardware* yang terhubung dan dikendalikan oleh sistem komputer. Mereka bukan komponen inti yang dibutuhkan untuk menjalankan sistem komputer. *Peripheral devices* dapat ditambahkan atau dilepas secara bebas. Contohnya termasuk monitor, printer, keyboard, dan mouse.

### Internal Hardware
**Internal hardware** adalah komponen yang dibutuhkan untuk menjalankan komputer. *Internal hardware* mencakup papan sirkuit utama (*main circuit board*) dan semua komponen yang terhubung padanya. Papan sirkuit utama ini juga disebut sebagai **motherboard**.

Komponen *internal hardware* meliputi:

* **Central Processing Unit (CPU)**: Prosesor utama komputer yang digunakan untuk melakukan tugas komputasi umum. CPU mengeksekusi instruksi yang diberikan oleh program, yang memungkinkan program-program tersebut berjalan.

* **Random Access Memory (RAM)**: Komponen *hardware* yang digunakan untuk memori jangka pendek (*short-term memory*). Di sinilah data disimpan sementara saat Anda melakukan tugas di komputer. Misalnya, jika Anda sedang menulis laporan, data yang dibutuhkan untuk itu disimpan di RAM. Setelah selesai dan program ditutup, data ini dihapus dari RAM. Informasi di RAM tidak dapat diakses setelah komputer dimatikan. CPU mengambil data dari RAM untuk menjalankan program.

* **Hard Drive**: Komponen *hardware* yang digunakan untuk memori jangka panjang (*long-term memory*). Di sinilah program dan file disimpan agar dapat diakses komputer nanti. Informasi di *hard drive* tetap dapat diakses bahkan setelah komputer dimatikan dan dinyalakan kembali. Sebuah komputer dapat memiliki beberapa *hard drive*.

# Memahami Linux Distributions (Distro)

## Apa itu Distro Linux?
Linux adalah sistem operasi yang sangat dapat disesuaikan (*customizable*). Tidak seperti sistem operasi lain, ada banyak versi berbeda dari Linux yang tersedia untuk Anda gunakan. Versi-versi Linux yang berbeda ini disebut **distributions** (distribusi), atau yang lebih sering dikenal sebagai **distro** atau "rasa" Linux.

Sangat penting bagi Anda untuk memahami distro yang sedang Anda gunakan, karena ini menentukan alat (*tools*) dan aplikasi apa saja yang tersedia untuk Anda. Sebagai contoh, **Debian** adalah distro yang memiliki kumpulan *tools* yang berbeda dibandingkan dengan distro **Ubuntu**.

## Analogi: Distro Linux sebagai Kendaraan
Untuk memahami konsep distro, mari kita gunakan analogi kendaraan. Bayangkan OS sebagai sebuah kendaraan, dan **kernel** sebagai mesinnya. Sama seperti mesin yang membuat kendaraan bisa berjalan, *kernel* adalah komponen paling penting dari OS Linux.

Karena *kernel* Linux bersifat *open source*, siapa pun dapat mengambil *kernel* tersebut dan memodifikasinya untuk membangun distro baru. Ini mirip seperti produsen kendaraan yang mengambil satu jenis mesin dan menciptakan berbagai jenis kendaraan dari mesin tersebut: truk, mobil, van, *convertible*, bus, pesawat terbang, dan sebagainya.

Berbagai jenis kendaraan ini dapat dibandingkan dengan distro Linux yang berbeda:
* **Bus** digunakan untuk mengangkut banyak orang.
* **Truk** digunakan untuk mengangkut barang dalam jumlah besar melintasi jarak yang sangat jauh.
* **Pesawat** mengangkut penumpang atau barang melalui udara.

Sama seperti setiap kendaraan yang melayani tujuannya masing-masing, distro Linux yang berbeda juga digunakan untuk alasan yang berbeda.

Selain itu, semua kendaraan memiliki komponen yang membedakan mereka satu sama lain. Pesawat memiliki panel kontrol dengan tombol-tombol, mobil biasa memiliki empat ban, tetapi truk bisa memiliki lebih banyak ban. Demikian pula, distro Linux yang berbeda memiliki program *pre-installed* (prainstal) yang berbeda, antarmuka pengguna (*user interface*) yang berbeda, dan banyak lagi. 

Banyak dari perbedaan ini didasarkan pada apa yang dibutuhkan pengguna Linux, tetapi beberapa distro juga dipilih berdasarkan preferensi pribadi mirip seperti seseorang yang memilih mobil *sport* sebagai kendaraannya.

## Komponen dalam Sebuah Distro
Salah satu keuntungan besar menggunakan Linux sebagai OS adalah fleksibilitasnya untuk disesuaikan. Secara umum, sebuah distribusi Linux mencakup:
* **Linux kernel**
* **Utilities** (utilitas)
* **Sistem manajemen paket** (*package management system*)
* **Installer** (penginstal)

Karena Linux bersifat *open source*, siapa pun dapat berkontribusi untuk menambahkan kode sumbernya. Itulah bagaimana distro-distro baru terus bermunculan dan berkembang.

## Distro Induk (Parent Distributions)
Semua distro sebenarnya berasal dari distro lain, tetapi ada beberapa yang dianggap sebagai **distribusi induk** (*parent distributions*). Berikut adalah beberapa contoh hubungan induk dan turunan dalam dunia Linux:

* **Red Hat** adalah induk dari **CentOS**.
* **Slackware** adalah induk dari **SUSE**.
* Baik **Ubuntu** maupun **KALI LINUX** berasal dari **Debian**.

## Distribusi Linux untuk Security Analyst

## KALI LINUX ™
**KALI LINUX ™** adalah distribusi Linux *open-source* yang sangat banyak digunakan dalam industri keamanan. KALI LINUX ™ berbasis **Debian** dan sudah *pre-installed* dengan banyak *tools* yang berguna untuk **penetration testing** (pengujian penetrasi) dan **digital forensics** (forensik digital).

* **Penetration test** adalah serangan simulasi yang membantu mengidentifikasi *vulnerabilities* (kerentanan) dalam sistem, jaringan, situs web, aplikasi, dan proses.
* **Digital forensics** adalah praktik mengumpulkan dan menganalisis data untuk menentukan apa yang terjadi setelah sebuah serangan.

Kedua aktivitas ini adalah kegiatan kunci dalam industri keamanan. Namun, KALI LINUX ™ bukan satu-satunya distribusi Linux yang digunakan dalam *cybersecurity*.

## Ubuntu
**Ubuntu** adalah distribusi *open-source* yang *user-friendly* (mudah digunakan) dan banyak digunakan di industri keamanan maupun industri lainnya. Ubuntu memiliki dua antarmuka, yaitu **CLI** (*Command-Line Interface*) dan **GUI** (*Graphical User Interface*).

Ubuntu juga diturunkan dari Debian (*Debian-derived*) dan sudah menyertakan aplikasi-aplikasi umum secara *default*. Pengguna juga dapat mengunduh lebih banyak aplikasi melalui **package manager**, termasuk *tools* yang berfokus pada keamanan. Karena penggunaannya yang luas, Ubuntu memiliki sumber daya komunitas (*community resources*) yang sangat besar untuk mendukung penggunanya.

Ubuntu juga banyak digunakan untuk **cloud computing**. Karena banyak organisasi yang bermigrasi ke *cloud servers*, pekerjaan *cybersecurity* mungkin akan lebih sering melibatkan turunan Ubuntu (*Ubuntu derivatives*).

## Parrot
**Parrot** adalah distribusi *open-source* yang umum digunakan untuk keamanan. Mirip dengan KALI LINUX ™, Parrot hadir dengan *tools* yang sudah *pre-installed* untuk **penetration testing** dan **digital forensics**. Seperti KALI LINUX ™ dan Ubuntu, Parrot juga berbasis Debian.

Parrot juga dianggap sebagai distribusi Linux yang *user-friendly*. Hal ini karena Parrot memiliki **GUI** yang banyak orang anggap mudah dinavigasi, selain juga memiliki **CLI**.

## Red Hat Enterprise Linux
**Red Hat Enterprise Linux** adalah distribusi Linux berbasis *subscription* (berlangganan) yang dibangun untuk penggunaan *enterprise* (perusahaan). 

Red Hat **tidak gratis**, yang merupakan perbedaan besar dari distribusi-distribusi yang disebutkan sebelumnya. Karena dibangun dan didukung untuk penggunaan *enterprise*, Red Hat juga menawarkan **tim dukungan khusus** (*dedicated support team*) yang dapat dihubungi pelanggan ketika mengalami masalah.

## AlmaLinux
**AlmaLinux** adalah distribusi Linux yang digerakkan oleh komunitas (*community-driven*) dan diciptakan sebagai pengganti stabil untuk **CentOS**.

CentOS sendiri adalah distribusi *open-source* yang sangat terkait dengan Red Hat, dan rilis stabil terakhirnya, **CentOS 8**, terjadi pada Desember 2021. CentOS menggunakan kode sumber (*source code*) yang dipublikasikan oleh Red Hat untuk menyediakan platform yang serupa.

AlmaLinux dirancang sebagai **drop-in replacement** (pengganti langsung) untuk CentOS 8. Ini memastikan bahwa aplikasi dan konfigurasi yang sebelumnya berjalan di CentOS akan tetap berfungsi di AlmaLinux.

## Apa itu Package?
**Package** adalah potongan perangkat lunak (*software*) yang dapat digabungkan dengan *packages* lain untuk membentuk sebuah aplikasi. Beberapa *package* mungkin cukup besar untuk membentuk aplikasi dengan sendirinya.

*Packages* berisi file-file yang diperlukan agar sebuah aplikasi dapat diinstal. File-file ini termasuk **dependencies**, yaitu file-file tambahan (*supplemental files*) yang digunakan untuk menjalankan aplikasi.

## Package Manager
**Package managers** dapat membantu menyelesaikan masalah dengan *dependencies* dan melakukan tugas manajemen lainnya. *Package manager* adalah alat yang membantu pengguna menginstal, mengelola, dan menghapus *packages* atau aplikasi. Linux menggunakan beberapa *package managers*.

> **Catatan:** Penting untuk menggunakan versi terbaru dari sebuah *package* kapan pun memungkinkan. Versi terbaru memiliki perbaikan bug (*bug fixes*) dan patch keamanan (*security patches*) yang paling mutakhir. Ini membantu menjaga sistem Anda tetap lebih aman.

## Jenis-Jenis Package Manager
Banyak distribusi Linux yang umum digunakan diturunkan dari distribusi induk (*parent distribution*) yang sama. Misalnya, KALI LINUX ™, Ubuntu, dan Parrot semuanya berasal dari Debian. CentOS berasal dari Red Hat.

Pengetahuan ini berguna saat menginstal aplikasi karena *package managers* tertentu bekerja dengan distribusi tertentu. Misalnya, **Red Hat Package Manager (RPM)** dapat digunakan untuk distribusi Linux yang diturunkan dari Red Hat, dan *package managers* seperti **dpkg** dapat digunakan untuk distribusi Linux yang diturunkan dari Debian.

*Package managers* yang berbeda biasanya menggunakan ekstensi file yang berbeda pula. Misalnya:
* **RPM** memiliki file yang menggunakan ekstensi `.rpm`, seperti `Package-Version-Release_Architecture.rpm`.
* **dpkg** memiliki file yang menggunakan ekstensi `.deb`, seperti `Package_Version-Release_Architecture.deb`.

## Package Management Tools
Selain *package managers* seperti RPM dan dpkg, ada juga **package management tools** yang memungkinkan Anda bekerja dengan *packages* secara mudah melalui *shell*. 

*Package management tools* terkadang digunakan sebagai pengganti *package managers* karena mereka memungkinkan pengguna untuk melakukan tugas-tugas dasar dengan lebih mudah, seperti menginstal *package* baru. Dua alat yang menonjol adalah **Advanced Package Tool (APT)** dan **Yellowdog Updater Modified (YUM)**.

### Advanced Package Tool (APT)
**APT** adalah alat yang digunakan dengan distribusi yang diturunkan dari Debian. APT dijalankan dari *command-line interface* (CLI) untuk mengelola, mencari, dan menginstal *packages*.

### Yellowdog Updater Modified (YUM)
**YUM** adalah alat yang digunakan dengan distribusi yang diturunkan dari Red Hat. YUM dijalankan dari *command-line interface* (CLI) untuk mengelola, mencari, dan menginstal *packages*. YUM bekerja dengan file `.rpm`.

# Berkomunikasi Melalui Shell di Linux

## Apa itu Shell?
Seperti yang telah Anda jelajahi sebelumnya, **shell** adalah *command-line interpreter* (penerjemah baris perintah). Anda dapat membayangkan *shell* sebagai penerjemah antara Anda dan sistem komputer. *Shell* memungkinkan Anda untuk memberikan perintah (*commands*) ke komputer dan menerima respons darinya.

Ketika Anda memasukkan sebuah perintah ke dalam *shell*, *shell* akan mengeksekusi banyak proses internal untuk menafsirkan perintah Anda, mengirimkannya ke **kernel**, dan mengembalikan hasil Anda.

## Jenis-Jenis Shell di Linux
Ada banyak jenis *shell* Linux yang berbeda, antara lain:

* **Bourne-Again Shell (bash)**
* **C Shell (csh)**
* **Korn Shell (ksh)**
* **Enhanced C shell (tcsh)**
* **Z Shell (zsh)**

Semua *shell* Linux menggunakan perintah Linux yang umum (*common Linux commands*), tetapi mereka dapat berbeda dalam fitur-fitur lainnya. Sebagai contoh, **ksh** dan **bash** menggunakan tanda dolar (`$`) untuk menunjukkan tempat pengguna mengetikkan perintah mereka. *Shell* lain, seperti **zsh**, menggunakan tanda persen (`%`) untuk tujuan ini.

## Bash
**Bash** adalah *shell* default di sebagian besar distribusi Linux. Bash dianggap sebagai *shell* yang *user-friendly* (mudah digunakan). Anda dapat menggunakan bash untuk perintah Linux dasar maupun untuk proyek-proyek yang lebih besar.

Bash juga merupakan *shell* yang paling populer dalam profesi *cybersecurity*. Anda akan menggunakan bash sepanjang kursus ini saat Anda belajar dan mempraktikkan perintah Linux.

# Glosarium Modul 2

* **Application**: Sebuah program yang dirancang untuk melakukan tugas tertentu (*specific task*).
* **Bash**: *Shell* default yang digunakan pada sebagian besar distribusi Linux.
* **CentOS**: Distribusi *open-source* yang memiliki hubungan erat dengan Red Hat.
* **Central Processing Unit (CPU)**: Prosesor utama komputer yang digunakan untuk melakukan tugas-tugas komputasi umum.
* **Command**: Sebuah instruksi yang memberitahu komputer untuk melakukan sesuatu.
* **Digital forensics**: Praktik mengumpulkan dan menganalisis data untuk menentukan apa yang sebenarnya terjadi setelah sebuah serangan siber.
* **Directory**: Sebuah *file* yang berfungsi untuk mengorganisir di mana *file-file* lain disimpan (sering juga disebut sebagai folder).
* **Distributions**: Versi-versi yang berbeda dari sistem operasi Linux (sering disebut sebagai distro).
* **File path**: Lokasi spesifik dari sebuah *file* atau *directory* di dalam sistem.
* **Filesystem Hierarchy Standard (FHS)**: Komponen dari OS Linux yang bertugas mengorganisir data dan menentukan struktur direktori.
* **Graphical user interface (GUI)**: Antarmuka pengguna yang menggunakan elemen visual seperti ikon di layar untuk mengelola berbagai tugas di komputer.
* **Hard drive**: Komponen *hardware* yang digunakan sebagai memori jangka panjang (*long-term memory*) untuk menyimpan data secara permanen.
* **Hardware**: Komponen fisik dari sebuah komputer.
* **Internal hardware**: Komponen-komponen inti yang mutlak diperlukan agar komputer dapat berjalan (seperti *motherboard*, CPU, dan RAM).
* **Kali Linux ™**: Distribusi Linux *open-source* yang sangat luas digunakan dalam industri keamanan siber (khususnya untuk *penetration testing* dan forensik).
* **Kernel**: Komponen inti dari OS Linux yang bertugas mengelola proses dan memori sistem.
* **Linux**: Sistem operasi *open-source* yang sangat populer dan banyak digunakan di dunia *cybersecurity*.
* **Package**: Potongan perangkat lunak (*software*) yang dapat digabungkan dengan *packages* lain untuk membentuk sebuah aplikasi utuh.
* **Package manager**: Alat (*tool*) yang membantu pengguna untuk menginstal, mengelola, dan menghapus *packages* atau aplikasi di dalam sistem.
* **Parrot**: Distribusi *open-source* yang umum digunakan untuk keperluan keamanan dan privasi.
* **Penetration test (pen test)**: Serangan simulasi yang dilakukan untuk membantu mengidentifikasi *vulnerabilities* (kerentanan) dalam sistem, jaringan, situs web, aplikasi, dan proses.
* **Peripheral devices**: Komponen *hardware* tambahan yang terhubung dan dikendalikan oleh sistem komputer (seperti *mouse*, *keyboard*, monitor), namun bukan komponen inti.
* **Random Access Memory (RAM)**: Komponen *hardware* yang digunakan sebagai memori jangka pendek (*short-term memory*) untuk menyimpan data sementara saat komputer menyala.
* **Red Hat® Enterprise Linux® (Red Hat)**: Distribusi Linux berbasis *subscription* (berlangganan) yang dibangun khusus untuk penggunaan tingkat *enterprise* (perusahaan besar).
* **Shell**: Penerjemah baris perintah (*command-line interpreter*) yang memungkinkan pengguna berkomunikasi dengan sistem operasi melalui teks.
* **Standard error**: Pesan kesalahan (*error message*) yang dikembalikan oleh OS melalui *shell* ketika sebuah perintah gagal dieksekusi.
* **Standard input**: Informasi atau perintah yang diterima oleh OS melalui *command line* (biasanya dari *keyboard* pengguna).
* **Standard output**: Informasi atau hasil yang dikembalikan oleh OS melalui *shell* setelah sebuah perintah berhasil dieksekusi.
* **String data**: Data yang terdiri dari urutan karakter yang berurutan (seperti teks atau kata).
* **Ubuntu**: Distribusi *open-source* yang *user-friendly* (mudah digunakan) dan banyak dipakai baik di industri keamanan maupun industri lainnya.
* **User**: Orang yang berinteraksi dengan dan mengoperasikan komputer.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Introduction%20to%20operating%20systems/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Linux%20commands%20in%20the%20Bash%20shell/README.md)

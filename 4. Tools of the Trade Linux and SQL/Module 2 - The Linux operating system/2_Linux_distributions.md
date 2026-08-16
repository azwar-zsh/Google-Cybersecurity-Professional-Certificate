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

Banyak dari perbedaan ini didasarkan pada apa yang dibutuhkan pengguna Linux, tetapi beberapa distro juga dipilih berdasarkan preferensi pribadi—mirip seperti seseorang yang memilih mobil *sport* sebagai kendaraannya.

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


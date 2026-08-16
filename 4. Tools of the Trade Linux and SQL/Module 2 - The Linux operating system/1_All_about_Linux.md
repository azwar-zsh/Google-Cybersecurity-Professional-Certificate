# Mengenal Linux dan Perannya dalam Keamanan Siber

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
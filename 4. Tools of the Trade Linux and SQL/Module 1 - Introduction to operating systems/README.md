# Module 1 - Introduction to operating systems

## Apa itu Sistem Operasi?
Perangkat seperti komputer, *smartphone*, dan tablet semuanya memiliki sistem operasi. Jika Anda menggunakan komputer desktop atau laptop, Anda mungkin sudah familiar dengan Windows atau macOS. *Smartphone* dan tablet biasanya berjalan pada sistem operasi seluler seperti Android dan iOS. 

Satu sistem operasi populer lainnya yang sangat penting untuk diketahui adalah **Linux**. Linux banyak digunakan dalam industri keamanan, dan sebagai seorang profesional keamanan, kemungkinan besar Anda akan sering berinteraksi dengan OS Linux.

Secara sederhana, sistem operasi (OS) adalah antarmuka antara *hardware* (perangkat keras) komputer dan pengguna. OS bertanggung jawab untuk membuat komputer berjalan seefisien mungkin sambil tetap mudah digunakan. 

*(Catatan: Hardware mengacu pada komponen fisik dari sebuah komputer).*

## Evolusi Sistem Operasi
Antarmuka OS yang kita andalkan setiap hari saat ini adalah sesuatu yang tidak dimiliki oleh komputer-komputer awal. Pada tahun 1950-an, tantangan terbesar dengan komputer awal adalah lamanya waktu yang dibutuhkan untuk menjalankan sebuah program. Pada saat itu, komputer tidak dapat menjalankan banyak program secara bersamaan. Sebaliknya, pengguna harus menunggu program selesai berjalan, mengatur ulang (*reset*) komputer, dan memuat program baru. Bayangkan jika Anda harus menghidupkan dan mematikan komputer setiap kali ingin membuka aplikasi baru!

Sejak saat itu, sistem operasi telah berevolusi pesat. Berkat sistem operasi dan evolusinya, komputer saat ini berjalan jauh lebih efisien. Komputer modern dapat:
* Menjalankan beberapa aplikasi sekaligus (*multitasking*).
* Mengakses perangkat eksternal seperti printer, keyboard, dan mouse.

Selain itu, OS juga membantu manusia dan komputer berkomunikasi satu sama lain. Komputer berkomunikasi dalam bahasa **biner** (*binary*), yang hanya terdiri dari 0 dan 1. OS menyediakan antarmuka untuk menjembatani kesenjangan komunikasi tersebut, memungkinkan Anda berinteraksi dengan komputer dengan cara yang kompleks.

## Keamanan Sistem Operasi (OS Security)
Sistem operasi sangat penting untuk penggunaan komputer, dan demikian juga, keamanan OS sangat penting untuk keamanan komputer secara keseluruhan. Keamanan OS melibatkan pengamanan *file*, akses data, dan otentikasi pengguna (*user authentication*) untuk membantu melindungi dan mencegah ancaman seperti virus, *worm*, dan *malware*.

Mengetahui cara kerja sistem operasi sangat penting untuk menyelesaikan berbagai tugas terkait keamanan. Sebagai seorang *security analyst*, Anda mungkin akan bertanggung jawab untuk:
* Mengonfigurasi dan menjaga keamanan sistem dengan mengelola akses pengguna.
* Mengelola dan mengonfigurasi *firewall*.
* Menetapkan kebijakan keamanan (*security policies*).
* Mengaktifkan perlindungan virus.
* Melakukan audit, akuntansi, dan pencatatan (*logging*) untuk mendeteksi perilaku yang tidak biasa.

## Sistem Operasi Umum di Industri Keamanan
Memahami berbagai jenis sistem operasi (OS) sangat penting dalam industri keamanan. Berikut adalah perbandingan dari beberapa OS yang paling sering digunakan saat ini:

* **Windows dan macOS**: Keduanya umum digunakan baik di komputer pribadi maupun lingkungan *enterprise*. Windows (dirilis tahun 1985) adalah *closed-source operating system*, yang berarti kode sumbernya tidak dibagikan secara bebas ke publik. Sementara itu, macOS (dirilis tahun 1984) bersifat *partially open-source*; komponen inti seperti *kernel*-nya bersifat *open-source*, namun masih memiliki komponen *closed-source* lainnya.
* **Linux**: Versi pertamanya dirilis pada tahun 1991. Linux adalah *completely open-source operating system*, artinya siapa saja dapat mengakses dan memodifikasi kode sumbernya. Sifat *open-source* ini memungkinkan kolaborasi masif antar *developer* di komunitas Linux. Linux sangat krusial di industri *cybersecurity* karena memiliki beberapa *distributions* (distro) yang dirancang khusus untuk keperluan keamanan dan *penetration testing*.
* **ChromeOS**: Diluncurkan pada tahun 2011 dan sangat sering digunakan di bidang pendidikan. ChromeOS bersifat *partially open-source* dan dikembangkan dari Chromium OS (yang sepenuhnya *open-source*).
* **Android dan iOS**: Keduanya adalah *mobile operating systems* yang dirancang khusus untuk perangkat seluler seperti ponsel, tablet, dan *smartwatch*. Android (2008) bersifat *open-source*, sedangkan iOS (2007) bersifat *partially open-source*.

## Kerentanan Sistem Operasi (OS Vulnerabilities)
Masalah keamanan adalah hal yang tidak bisa dihindari di semua sistem operasi. Bagian paling fundamental dari melindungi sebuah OS adalah menjaga sistem dan semua komponennya agar selalu *up-to-date*. 

### Risiko Legacy Operating Systems
**Legacy OS** adalah sistem operasi yang sudah usang (*outdated*) tetapi masih terus digunakan oleh suatu organisasi. 

Beberapa organisasi terpaksa mempertahankan *legacy OS* karena *software* atau peralatan khusus yang mereka andalkan tidak kompatibel dengan OS versi terbaru. Hal ini sangat umum terjadi di industri yang menggunakan banyak mesin atau peralatan fisik yang memerlukan **embedded software** (perangkat lunak yang ditanamkan langsung di dalam komponen perangkat keras).

Risiko utama dari *legacy OS* adalah sistem tersebut tidak lagi mendapatkan dukungan (*support*) atau pembaruan keamanan (*security patches*) dari vendor. Akibatnya, *legacy OS* menjadi sangat rentan terhadap ancaman dan eksploitasi baru yang muncul.

### Sumber Pemantauan Kerentanan
Meskipun OS terus diperbarui, mereka tetap bisa rentan terhadap serangan. Seorang *security analyst* harus proaktif memantau kerentanan melalui sumber-sumber resmi berikut:

* **Microsoft Security Response Center (MSRC)**: Daftar kerentanan yang diketahui memengaruhi produk dan layanan Microsoft.
* **Apple Security Updates**: Daftar pembaruan keamanan dan informasi untuk OS Apple (termasuk macOS dan iOS) serta produk lainnya.
* **Common Vulnerabilities and Exposures (CVE) Report for Ubuntu**: Daftar kerentanan yang memengaruhi Ubuntu (salah satu distribusi Linux yang spesifik).
* **Google Cloud Security Bulletin**: Daftar kerentanan yang memengaruhi produk dan layanan Google Cloud.

# Cara Kerja Sistem Operasi (Booting dan Komunikasi Hardware)

## Peran Utama Sistem Operasi (OS)
Sama seperti mobil yang tidak dapat bergerak tanpa mesinnya, komputer tidak dapat bekerja tanpa sistem operasinya. Tugas utama OS adalah membantu program komputer lain berjalan secara efisien. OS melakukan ini dengan mengurus semua detail teknis yang rumit terkait pengendalian *hardware* komputer, sehingga pengguna tidak perlu melakukannya. 

Bayangkan ketika seseorang mengendarai mobil. Pengemudi hanya perlu menekan pedal gas agar mobil bergerak maju, tanpa harus memikirkan semua mekanisme mekanis yang membuat mobil tersebut bergerak. OS bekerja dengan prinsip yang sama untuk komputer.

## Proses Booting
Ketika Anda menekan tombol daya, Anda berinteraksi dengan *hardware* untuk mem-*boot* komputer dan memunculkan sistem operasi. 

Proses *booting* mengaktifkan *microchip* khusus yang disebut **BIOS**. Pada banyak komputer yang dibangun setelah tahun 2007, chip ini digantikan oleh **UEFI**. Baik BIOS maupun UEFI berisi instruksi *booting* yang bertanggung jawab untuk memuat program khusus yang disebut **bootloader**. Setelah itu, *bootloader* bertanggung jawab untuk memulai sistem operasi.

**Konteks Keamanan:**
Memahami proses *booting* sangat penting bagi seorang analis keamanan karena kerentanan (*vulnerabilities*) dapat terjadi pada tahap ini. Sering kali, BIOS tidak dipindai oleh *software antivirus*, sehingga dapat menjadi target yang rentan terhadap infeksi *malware*.

## Alur Komunikasi: Pengguna, Aplikasi, OS, dan Hardware
Untuk menyelesaikan suatu tugas, pengguna menggunakan **aplikasi** (program yang melakukan tugas tertentu). Alur komunikasinya adalah sebagai berikut:
1. Aplikasi mengirimkan permintaan pengguna ke sistem operasi.
2. Sistem operasi menafsirkan permintaan ini dan mengarahkannya ke komponen *hardware* komputer yang sesuai.
3. *Hardware* memproses permintaan tersebut dan mengirimkan informasinya kembali ke sistem operasi.
4. Sistem operasi kemudian meneruskan informasi tersebut kembali ke aplikasi untuk ditampilkan kepada pengguna.

### Contoh Sederhana: Menggunakan Kalkulator
* Anda menggunakan *mouse* untuk mengklik aplikasi kalkulator.
* Saat Anda mengetik angka yang ingin dihitung, aplikasi berkomunikasi dengan sistem operasi.
* Sistem operasi mengirimkan perintah perhitungan ke komponen *hardware* pemroses, yaitu **CPU** (*Central Processing Unit*).
* Setelah CPU selesai melakukan perhitungan, ia mengirimkan jawabannya kembali ke sistem operasi.
* Sistem operasi kemudian menampilkan hasil akhir tersebut di aplikasi kalkulator Anda.


## Proses Booting Komputer
Ketika Anda menyalakan (*boot*) komputer, *microchip* **BIOS** atau **UEFI** akan diaktifkan.
* **BIOS** (*Basic Input/Output System*): *Microchip* yang berisi instruksi pemuatan untuk komputer dan umum ditemukan pada sistem lama.
* **UEFI** (*Unified Extensible Firmware Interface*): *Microchip* yang berisi instruksi pemuatan untuk komputer dan menggantikan BIOS pada sistem modern.

Keduanya menjalankan fungsi yang sama untuk proses *booting*. BIOS menjadi standar hingga tahun 2007, kemudian penggunaan UEFI meningkat. Saat ini, sebagian besar komputer baru menggunakan chip UEFI karena menyediakan fitur keamanan yang lebih baik (*enhanced security features*).

Chip BIOS atau UEFI berisi berbagai instruksi pemuatan yang harus diikuti komputer. Salah satu contohnya adalah instruksi untuk memverifikasi kesehatan *hardware* komputer. Instruksi terakhir dari BIOS atau UEFI akan mengaktifkan **bootloader**. *Bootloader* adalah program perangkat lunak yang bertugas mem-*boot* sistem operasi. Setelah sistem operasi selesai di-*boot*, komputer Anda siap untuk digunakan.

## Menyelesaikan Sebuah Tugas (Alur 4 Bagian)
Setelah komputer melalui proses *booting*, menyelesaikan tugas di komputer adalah proses empat bagian: **User -> Application -> Operating System -> Hardware**.

1. **User (Pengguna)**: Bagian pertama dari proses. Pengguna memulai proses dengan memiliki sesuatu yang ingin dicapai di komputer.
2. **Application (Aplikasi)**: Program perangkat lunak yang berinteraksi dengan pengguna untuk menyelesaikan tugas. Misalnya, aplikasi kalkulator untuk menghitung atau aplikasi pengolah kata untuk menulis laporan.
3. **Operating System (Sistem Operasi)**: Menerima permintaan pengguna dari aplikasi. Tugas OS adalah menafsirkan permintaan tersebut dan mengarahkan alurnya. OS kemudian mengirimkannya ke komponen *hardware* yang sesuai untuk menyelesaikan tugas.
4. **Hardware (Perangkat Keras)**: Tempat di mana semua pemrosesan dilakukan. Misalnya, **CPU** menghitung jawaban, atau **hard drive** menangani tugas penyimpanan file.

Setelah pekerjaan selesai dilakukan oleh *hardware*, *hardware* mengirimkan output kembali melalui sistem operasi ke aplikasi agar hasilnya dapat ditampilkan kepada pengguna.

## Analogi Cara Kerja OS di Balik Layar
Proses penggunaan sistem operasi mirip dengan memesan makanan di restoran:
* **Memesan makanan** mirip dengan menggunakan aplikasi. Anda membuat permintaan spesifik, seperti "sup kecil, sangat panas" atau "cetak tiga salinan dokumen ini secara dua sisi".
* **Menerima makanan** mirip dengan *hardware* yang mengirimkan output. Anda menerima makanan yang dipesan atau dokumen yang ingin dicetak.
* **Dapur** mirip dengan OS. Anda tidak tahu apa yang terjadi di dalam dapur, tetapi dapur sangat penting dalam menafsirkan permintaan dan memastikan Anda menerima apa yang Anda pesan. Meskipun kerja OS tidak transparan bagi Anda, OS sangat penting untuk menyelesaikan tugas Anda.

## Contoh: Mengunduh File dari Browser Internet
Berikut adalah contoh bagaimana OS, aplikasi, dan *hardware* bekerja sama saat mengunduh file:
1. Pengguna memutuskan ingin mengunduh file yang ditemukan secara online, lalu mengklik tombol unduh di dekat file tersebut dalam aplikasi browser internet.
2. Browser internet mengomunikasikan tindakan ini ke OS.
3. OS mengirimkan permintaan untuk mengunduh file tersebut ke *hardware* yang sesuai untuk diproses.
4. *Hardware* mulai mengunduh file, dan OS mengirimkan informasi ini ke aplikasi browser internet. Browser kemudian memberi tahu pengguna ketika file telah selesai diunduh.

## Apa itu Virtual Machine (VM)?
**Virtual Machine (VM)** adalah versi virtual dari komputer fisik, dan merupakan salah satu contoh dari **virtualization** (virtualisasi). Virtualisasi adalah proses menggunakan *software* untuk membuat representasi virtual dari berbagai mesin fisik. Istilah "virtual" di sini merujuk pada mesin yang tidak ada secara fisik, tetapi beroperasi layaknya mesin asli karena *software*-nya mensimulasikan *hardware* fisik.

Sistem virtual tidak menggunakan *hardware* fisik yang khusus (*dedicated*). Sebaliknya, mereka menggunakan versi *software-defined* dari *hardware* tersebut. Artinya, sebuah VM memiliki *virtual CPU*, *virtual storage*, dan *hardware* virtual lainnya. Pada dasarnya, sistem virtual ini hanyalah sekumpulan kode.

Anda dapat menjalankan beberapa VM sekaligus menggunakan *hardware* fisik dari satu komputer. Proses ini melibatkan pembagian sumber daya komputer *host* untuk dibagikan ke semua komponen fisik dan virtual. Sebagai contoh, *Random Access Memory* (RAM) adalah komponen *hardware* yang digunakan untuk memori jangka pendek. Jika sebuah komputer memiliki RAM 16GB, komputer tersebut dapat meng-*hosting* tiga VM sehingga komputer fisik dan masing-masing VM mendapatkan jatah 4GB RAM. Setiap VM ini juga akan memiliki sistem operasinya sendiri dan berfungsi layaknya komputer biasa.

## Manfaat VM dari Sisi Keamanan (Security)
Salah satu manfaat utama virtualisasi adalah kemampuannya menyediakan lingkungan yang terisolasi, atau **sandbox**, pada mesin *host* fisik. Ketika sebuah komputer memiliki beberapa VM, VM-VM tersebut berstatus sebagai "*guest*" (tamu) dari komputer tersebut. Secara spesifik, mereka terisolasi dari komputer *host* dan dari VM *guest* lainnya.

Isolasi ini memberikan lapisan keamanan yang sangat baik karena VM dapat dipisahkan dari sistem lain. Misalnya, jika satu VM terinfeksi *malware*, penanganannya jauh lebih aman karena *malware* tersebut terkurung di dalam VM dan tidak menyebar ke mesin lain. Seorang profesional keamanan bahkan dapat dengan sengaja memasukkan *malware* ke dalam VM untuk memeriksa dan menganalisis perilaku *malware* tersebut di lingkungan yang lebih aman.

Namun, perlu dicatat bahwa meskipun menggunakan VM sangat berguna untuk menyelidiksi mesin yang berpotensi terinfeksi atau menjalankan *malware* di lingkungan yang dibatasi (*constrained environment*), tetap ada risiko yang mengintai. Program jahat terkadang bisa lolos dari virtualisasi (*VM escape*) dan mengakses mesin *host*. Oleh karena itu, Anda tidak boleh sepenuhnya mempercayai sistem yang tervirtualisasi begitu saja.

## Efisiensi Penggunaan VM
Menggunakan VM juga merupakan cara yang efisien dan nyaman untuk melakukan tugas-tugas keamanan. Anda dapat membuka beberapa VM sekaligus dan beralih di antaranya dengan mudah. Hal ini memungkinkan Anda untuk merampingkan tugas-tugas keamanan, seperti menguji dan menjelajahi berbagai aplikasi.

Untuk memahami efisiensi ini, bayangkan sebuah bus kota. Satu bus kota memiliki banyak ruang dan merupakan cara yang efisien untuk mengangkut banyak orang secara bersamaan. Jika bus kota tidak ada, semua orang di dalam bus tersebut harus mengendarai mobil mereka masing-masing. Ini jelas akan membuang lebih banyak bahan bakar, mobil, dan sumber daya lainnya. Sama halnya dengan VM; banyak VM dapat di-*hosting* pada satu mesin fisik yang sama, sehingga Anda tidak perlu membeli dan menyediakan mesin fisik terpisah hanya untuk melakukan tugas-tugas tertentu.

## Mengelola VM dengan Hypervisor
VM dikelola menggunakan *software* yang disebut **hypervisor**. *Hypervisor* membantu pengguna mengelola beberapa VM sekaligus serta menghubungkan *hardware* virtual dan fisik. *Hypervisor* juga berperan dalam mengalokasikan sumber daya bersama dari mesin *host* fisik ke satu atau lebih VM.

Salah satu *hypervisor* yang penting untuk Anda ketahui adalah **Kernel-based Virtual Machine (KVM)**. KVM adalah *hypervisor open-source* yang didukung oleh sebagian besar distribusi Linux utama. KVM sudah dibangun langsung ke dalam *Linux kernel*, yang berarti KVM dapat digunakan untuk membuat VM di mesin apa pun yang menjalankan sistem operasi Linux tanpa perlu menginstal *software* tambahan.

## Bentuk Virtualisasi Lainnya
Selain *Virtual Machine*, ada bentuk virtualisasi lain yang bahkan tidak menggunakan sistem operasi. Misalnya, beberapa *virtual server* dapat dibuat dari satu server fisik tunggal. Selain itu, **virtual networks** (jaringan virtual) juga dapat dibuat untuk menggunakan *hardware* dari jaringan fisik secara lebih efisien.

# Perbandingan CLI dan GUI dalam Keamanan Siber

## CLI vs GUI
Sebuah **Graphical User Interface (GUI)** adalah antarmuka pengguna yang menggunakan ikon di layar untuk mengelola berbagai tugas di komputer. Sementara itu, **Command-Line Interface (CLI)** adalah antarmuka pengguna berbasis teks yang menggunakan perintah untuk berinteraksi dengan komputer.

### Tampilan (Display)
Salah satu perbedaan yang mencolok antara kedua antarmuka ini adalah bagaimana mereka terlihat di layar. GUI memiliki grafis dan ikon, seperti ikon di desktop atau taskbar untuk meluncurkan program. Sebaliknya, CLI hanya memiliki teks dan terlihat mirip dengan baris kode.

### Fungsi (Function)
Kedua antarmuka ini juga berbeda dalam cara mereka berfungsi. GUI adalah antarmuka yang hanya memungkinkan Anda membuat satu permintaan pada satu waktu. Namun, CLI memungkinkan Anda untuk membuat beberapa permintaan sekaligus dalam satu waktu.

## Keunggulan CLI dalam Cybersecurity
Pilihan antara menggunakan GUI atau CLI sebagian didasarkan pada preferensi pribadi, tetapi seorang analis keamanan harus mampu menggunakan kedua antarmuka tersebut. Menggunakan CLI dapat memberikan keuntungan tertentu.

### Efisiensi
Beberapa orang lebih memilih CLI karena dapat digunakan lebih cepat ketika Anda sudah tahu cara mengelola antarmuka ini. Untuk pengguna baru, GUI mungkin lebih efisien karena lebih mudah dinavigasi bagi pemula.

Karena CLI dapat menerima beberapa permintaan sekaligus, antarmuka ini lebih powerful ketika Anda perlu melakukan banyak tugas secara efisien. Sebagai contoh, jika Anda harus membuat beberapa file baru di sistem Anda, Anda dapat melakukan tugas ini dengan cepat di CLI. Jika Anda menggunakan GUI, ini bisa memakan waktu jauh lebih lama karena Anda harus mengulangi langkah yang sama untuk setiap file baru.

### History File
Bagi analis keamanan, menggunakan CLI Linux sangat membantu karena mencatat **history file** dari semua perintah dan tindakan di CLI. Jika Anda menggunakan GUI, tindakan Anda tidak selalu tersimpan dalam history file.

Sebagai contoh, Anda mungkin berada dalam situasi di mana Anda merespons sebuah insiden menggunakan playbook. Instruksi playbook mengharuskan Anda menjalankan serangkaian perintah yang berbeda. Jika Anda menggunakan CLI, Anda dapat kembali ke history dan memastikan semua perintah telah digunakan dengan benar. Ini bisa sangat membantu jika ada masalah saat menggunakan playbook dan Anda harus meninjau langkah-langkah yang Anda lakukan di command line.

Selain itu, jika Anda mencurigai seorang penyerang telah mengompromikan sistem Anda, Anda mungkin dapat melacak tindakan mereka menggunakan history file tersebut.

# Glosarium Modul 1

* **Application**: Sebuah program yang dirancang untuk melakukan tugas tertentu (*specific task*).
* **Basic Input/Output System (BIOS)**: *Microchip* yang berisi instruksi pemuatan (*loading instructions*) untuk komputer, dan sangat umum ditemukan pada sistem-sistem lama.
* **Bootloader**: Program perangkat lunak (*software*) yang bertanggung jawab untuk mem-*boot* (memulai) sistem operasi.
* **Command-line interface (CLI)**: Antarmuka pengguna berbasis teks yang menggunakan baris perintah (*commands*) untuk berinteraksi dengan komputer.
* **Graphical user interface (GUI)**: Antarmuka pengguna yang menggunakan elemen visual seperti ikon di layar untuk mengelola berbagai tugas di komputer.
* **Hardware**: Komponen fisik dari sebuah komputer.
* **Legacy operating system**: Sistem operasi yang sudah usang (*outdated*) atau lawas, tetapi masih terus digunakan oleh organisasi atau pengguna.
* **Operating system (OS)**: Antarmuka utama yang menjembatani perangkat keras (*hardware*) komputer dengan pengguna.
* **Random Access Memory (RAM)**: Komponen *hardware* yang berfungsi sebagai memori jangka pendek (*short-term memory*) pada komputer.
* **Unified Extensible Firmware Interface (UEFI)**: *Microchip* yang berisi instruksi pemuatan untuk komputer, yang dirancang untuk menggantikan peran BIOS pada sistem yang lebih modern.
* **User interface**: Program atau antarmuka yang memungkinkan pengguna untuk mengontrol fungsi-fungsi dari sistem operasi.
* **Virtual machine (VM)**: Versi virtual dari sebuah komputer fisik yang dijalankan menggunakan perangkat lunak.

---

[⬅️ Sebelumnya: Course 3 - Module 4](../../3.%20Connect%20and%20Protect%20Networks%20and%20Network%20Security/Module%204%20-%20Security%20hardening/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20The%20Linux%20operating%20system/README.md)

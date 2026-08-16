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


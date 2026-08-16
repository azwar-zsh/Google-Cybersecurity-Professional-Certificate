# Pengenalan Sistem Operasi (Operating Systems)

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

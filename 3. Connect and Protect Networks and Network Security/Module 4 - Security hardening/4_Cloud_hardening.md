# Pengerasan Jaringan Cloud (Cloud Network Hardening)

## Mengapa Jaringan Cloud Perlu Diamankan?
Belakangan ini, banyak organisasi yang memindahkan dan menggunakan layanan jaringan mereka ke *cloud*. Oleh karena itu, sebagai seorang *security analyst*, Anda tidak hanya bertugas mengamankan jaringan lokal (*local network*), tetapi juga wajib mengamankan jaringan *cloud*.

**Jaringan cloud** adalah kumpulan server atau komputer yang menyimpan sumber daya dan data di pusat data jarak jauh (*remote data centers*) yang dapat diakses melalui internet. Jaringan ini digunakan untuk meng-*hosting* data dan aplikasi perusahaan menggunakan *cloud computing*, yang menyediakan penyimpanan sesuai permintaan (*on-demand storage*), daya pemrosesan, dan analisis data. 

Sama halnya seperti server web biasa, server *cloud* juga membutuhkan perawatan yang tepat melalui berbagai prosedur *security hardening* (pengerasan keamanan). Perlu diingat bahwa meskipun server *cloud* di-*hosting* oleh penyedia layanan (*cloud service provider*), penyedia tersebut **tidak dapat sepenuhnya mencegah intrusi** di dalam *cloud*—terutama intrusi yang dilakukan oleh *malicious actors* (aktor jahat), baik dari internal maupun eksternal organisasi.

## Perbedaan Utama dengan Pengerasan Jaringan Tradisional
Salah satu perbedaan utama antara *cloud network hardening* dan pengerasan jaringan tradisional adalah penggunaan **server baseline image** (citra dasar server) untuk semua *instance* server yang disimpan di *cloud*. 

Dengan memiliki *baseline image*, Anda dapat membandingkan data di server *cloud* saat ini dengan gambar dasar tersebut untuk memastikan tidak ada perubahan yang tidak terverifikasi (*unverified changes*). Jika ditemukan perbedaan, perubahan yang tidak terverifikasi tersebut bisa menjadi indikator kuat bahwa telah terjadi intrusi di jaringan *cloud* Anda.

## Pemisahan Data dan Aplikasi
Mirip dengan praktik *OS hardening*, data dan aplikasi pada jaringan *cloud* harus disimpan secara terpisah tergantung pada kategori layanannya. Beberapa contoh pemisahan yang harus dilakukan meliputi:
* Aplikasi lawas (*legacy apps*) harus dipisahkan dari aplikasi yang lebih baru.
* Perangkat lunak yang berhubungan dengan fungsi internal organisasi harus dipisahkan dari aplikasi *front-end* yang diakses langsung oleh pengguna.

## Konsep Shared Responsibility (Tanggung Jawab Bersama)
Meskipun penyedia layanan *cloud* memiliki tanggung jawab atas keamanan infrastruktur dasar mereka, organisasi yang menggunakan layanan tersebut tetap harus mengambil langkah-langkah keamanan proaktif. Keamanan di *cloud* menganut prinsip **shared responsibility** (tanggung jawab bersama). Organisasi tetap bertanggung jawab penuh untuk memastikan bahwa operasi, data, dan aplikasi mereka di dalam *cloud* telah dikonfigurasi dan diamankan dengan benar.

## Pertimbangan Keamanan Cloud (Cloud Security Considerations)
*Cloud computing* adalah model yang memungkinkan akses jaringan yang nyaman dan *on-demand* ke kumpulan sumber daya komputasi yang dapat dikonfigurasi. Meskipun menawarkan kemudahan *deployment*, kecepatan, penghematan biaya, dan skalabilitas, cloud menghadirkan tantangan keamanan unik yang harus disadari oleh seorang *cybersecurity analyst*.

* **Identity Access Management (IAM)**: Kumpulan proses dan teknologi untuk mengelola identitas digital dan mengotorisasi bagaimana pengguna menggunakan sumber daya cloud. Masalah umum adalah konfigurasi *user roles* yang terlalu longgar, yang meningkatkan risiko dengan memberikan akses ke operasi cloud kritis kepada pengguna yang tidak berwenang.
* **Configuration**: Ekosistem cloud yang meluas menambah kompleksitas manajemen jaringan. Setiap layanan cloud membutuhkan konfigurasi yang presisi untuk menjaga standar keamanan dan kepatuhan. Kelalaian, terutama selama migrasi cloud, dapat mengekspos jaringan ke kerentanan. *Misconfigured cloud services* adalah sumber umum dari kebocoran keamanan.
* **Attack Surface**: Setiap layanan atau aplikasi membawa risikonya sendiri dan memperluas *attack surface* organisasi secara keseluruhan. Banyak layanan berarti banyak *entry points* yang bisa digunakan untuk menyuntikkan *malware*. Namun, perlu dicatat bahwa *Cloud Service Providers* (CSP) sering kali memiliki opsi keamanan yang lebih baik dan telah melalui pengawasan (*scrutiny*) yang lebih ketat dibandingkan jaringan *on-premise* tradisional.
* **Zero-day Attacks**: Eksploitasi yang sebelumnya tidak diketahui. CSP biasanya lebih cepat mengetahui dan menambal (*patching*) *hypervisor* atau memigrasikan *workload* ke *virtual machines* lain dibandingkan tim IT tradisional, sehingga pelanggan tidak terdampak serangan.
* **Visibility and Tracking**: Di jaringan *on-premise*, administrator bisa mengendus (*sniff*) setiap paket data. Di cloud, visibilitas ini ditawarkan melalui *flow logs* dan alat seperti *packet mirroring*. CSP tidak mengizinkan organisasi untuk memantau lalu lintas secara langsung di server CSP, tetapi mereka membayar audit pihak ketiga (*third-party audits*) untuk memverifikasi keamanan dan mengidentifikasi potensi kerentanan atau kepatuhan.
* **Things Change Fast**: CSP terus memperbarui teknologi mereka dengan cepat. Organisasi harus memperbarui proses IT dan konfigurasi koneksi mereka agar selaras dengan perubahan dari CSP. Setiap layanan tambahan menambah kompleksitas pada profil keamanan dan membutuhkan personel keamanan untuk memantaunya.

## Shared Responsibility Model (Model Tanggung Jawab Bersama)
Prinsip keamanan cloud yang umum diterima adalah **shared responsibility model**. Model ini memastikan bahwa CSP dan pengguna sepakat di mana tanggung jawab keamanan mereka dimulai dan berakhir.

* **Tanggung Jawab CSP**: Keamanan *dari* cloud (*security of the cloud*), termasuk infrastruktur fisik *data center*, *hypervisor*, dan sistem operasi *host*.
* **Tanggung Jawab Pelanggan**: Keamanan *di dalam* cloud (*security in the cloud*), termasuk aset, proses, data yang disimpan, dan konfigurasi aplikasi.

Masalah sering terjadi ketika organisasi berasumsi bahwa CSP menangani semua keamanan, padahal konfigurasi aplikasi dan layanan adalah tanggung jawab organisasi itu sendiri.

## Cloud Security Hardening (Pengerasan Keamanan Cloud)
Ada berbagai teknik dan alat yang dapat digunakan untuk mengamankan infrastruktur dan sumber daya jaringan cloud:

* **Identity Access Management (IAM)**: Mengelola identitas digital dan mengotorisasi penggunaan sumber daya cloud oleh pengguna.
* **Hypervisors**: Mengabstraksi perangkat keras *host* dari lingkungan perangkat lunak. 
  * **Type 1**: Berjalan langsung di atas perangkat keras (contoh: VMware ESXi). Ini yang umum digunakan oleh CSP.
  * **Type 2**: Berjalan di atas perangkat lunak *host* (contoh: VirtualBox).
  * CSP bertanggung jawab mengelola *hypervisor*. Kerentanan atau salah konfigurasi dapat menyebabkan **VM escape**, yaitu eksploitasi di mana aktor jahat mendapatkan akses ke *hypervisor* utama, komputer *host*, dan VM lainnya. Sebagai pelanggan, Anda jarang berurusan dengan *hypervisor* secara langsung.
* **Baselining**: Menetapkan titik referensi tetap (*fixed reference point*) untuk konfigurasi lingkungan cloud. *Baseline* digunakan untuk membandingkan perubahan yang dilakukan. Contohnya: membatasi akses ke portal admin, mengaktifkan manajemen *password*, enkripsi file, dan layanan deteksi ancaman untuk *database* SQL.
* **Cryptography**: Mengamankan data yang diproses dan disimpan di cloud menggunakan enkripsi dan manajemen kunci. Enkripsi mengacak informasi menjadi *ciphertext* yang tidak dapat dibaca tanpa kunci enkripsi. Keamanan enkripsi modern bergantung pada kerahasiaan kunci, bukan kerahasiaan algoritma.
* **Cryptographic Erasure (Crypto-shredding)**: Metode menghapus data di cloud dengan cara menghancurkan kunci enkripsi yang digunakan untuk mendekripsi data tersebut. Karena metode penghancuran data tradisional kurang efektif di cloud, menghancurkan semua salinan kunci membuat data tidak dapat dipecahkan (*undecipherable*) selamanya.
* **Key Management**: Enkripsi modern sangat bergantung pada menjaga keamanan kunci enkripsi. Beberapa langkah dan alat yang bisa digunakan meliputi:
  * **Trusted Platform Module (TPM)**: Chip komputer yang dapat menyimpan *password*, sertifikat, dan kunci enkripsi dengan aman.
  * **Cloud Hardware Security Module (CloudHSM)**: Perangkat komputasi yang menyediakan penyimpanan aman untuk kunci kriptografi dan memproses operasi kriptografi.
  * Hampir semua CSP mengizinkan pelanggan untuk menyediakan kunci enkripsi mereka sendiri. Jika pelanggan menggunakan kunci mereka sendiri, mereka bertanggung jawab penuh atas kerahasiaannya. CSP sangat terbatas dalam membantu jika kunci pelanggan hilang atau dikompromikan.
  * Organisasi dapat menilai risiko dengan meninjau audit dan kontrol keamanan CSP (misalnya, FEDRAMP untuk kontraktor federal).
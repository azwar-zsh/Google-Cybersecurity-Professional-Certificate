# Module 3 - Introductin to Cybersecurity Tools

## Data Log dan SIEM
Sebagai analis keamanan, salah satu tanggung jawab Anda adalah menganalisis data log untuk mengurangi dan mengelola ancaman (*threats*), risiko (*risks*), dan kerentanan (*vulnerabilities*).

### 1. Apa itu Log?
**Log** adalah catatan peristiwa yang terjadi di dalam sistem dan jaringan organisasi. 
Terdapat tiga sumber log umum yang sering digunakan oleh analis keamanan:
*   **Log Firewall (*Firewall Logs*):** Catatan koneksi yang dicoba atau berhasil dibuat untuk lalu lintas masuk (*inbound traffic*) dari internet. Log ini juga mencatat permintaan keluar (*outbound requests*) menuju internet dari dalam jaringan.
*   **Log Jaringan (*Network Logs*):** Catatan semua komputer dan perangkat yang masuk dan keluar dari jaringan. Log ini juga merekam koneksi antara perangkat dan layanan yang ada di jaringan.
*   **Log Server (*Server Logs*):** Catatan peristiwa yang berkaitan dengan layanan seperti situs web, email, atau berbagi file (*file sharing*). Log ini mencakup tindakan seperti proses *login*, penggunaan kata sandi (*password*), dan permintaan nama pengguna (*username*).

Dengan memantau log-log ini, tim keamanan dapat mengidentifikasi kerentanan dan potensi pelanggaran data (*data breaches*). Pemahaman tentang log ini sangat penting karena alat keamanan seperti SIEM sangat bergantung pada log.


### 2. SIEM (Security Information and Event Management)
**Alat SIEM** adalah aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas penting di dalam suatu organisasi. 

### Fitur dan Manfaat SIEM:
*   Memberikan visibilitas secara *real-time*.
*   Melakukan pemantauan dan analisis peristiwa (*event monitoring and analysis*).
*   Memberikan peringatan otomatis (*automated alerts*) jika ada aktivitas mencurigakan.
*   Menyimpan semua data log di satu lokasi terpusat (*centralized location*).

Karena alat SIEM secara otomatis mengindeks dan menyaring log, ini sangat meminimalkan jumlah log yang harus ditinjau dan dianalisis secara manual oleh profesional keamanan. Hasilnya, alat ini meningkatkan efisiensi dan menghemat banyak waktu.

### Pentingnya Konfigurasi SIEM
Meskipun sangat canggih, alat SIEM tidak bisa dibiarkan begitu saja setelah diinstal. Alat ini harus dikonfigurasi dan disesuaikan untuk memenuhi kebutuhan keamanan unik dari masing-masing organisasi. Selain itu, seiring dengan munculnya ancaman dan kerentanan baru, organisasi harus terus menyesuaikan dan memperbarui alat SIEM mereka untuk memastikan ancaman tersebut dapat dideteksi dan ditangani dengan cepat.

## Dasbor SIEM (SIEM Dashboards)

Selain digunakan untuk mengumpulkan dan menganalisis data *log*, alat SIEM (*Security Information and Event Management*) juga memiliki fungsi penting lainnya, yaitu untuk membuat **dasbor (*dashboards*)**.

### 1. Fungsi Dasbor SIEM
Sama seperti aplikasi cuaca di ponsel Anda yang menyajikan informasi suhu, kecepatan angin, dan grafik perkiraan cuaca agar mudah dipahami, dasbor SIEM bekerja dengan cara yang serupa. Dasbor SIEM membantu analis keamanan untuk:
*   Mengakses informasi keamanan organisasi secara cepat dan mudah dalam format visual seperti bagan (*charts*), grafik (*graphs*), atau tabel.
*   Membuat keputusan yang cepat dan tepat berdasarkan data yang disajikan.

### 2. Contoh Penggunaan Dasbor SIEM
Ketika seorang analis keamanan menerima peringatan (*alert*) tentang upaya *login* yang mencurigakan, mereka dapat menggunakan dasbor SIEM untuk menyelidikinya.
*   **Kasus:** Analis menemukan adanya 500 upaya *login* untuk akun pengguna (misalnya, akun Ymara) hanya dalam rentang waktu lima menit.
*   **Investigasi:** Melalui dasbor, analis dapat melihat bahwa upaya tersebut berasal dari lokasi geografis yang tidak biasa dan terjadi di luar jam kerja normal pengguna tersebut.
*   **Kesimpulan Visual:** Representasi visual di dasbor (seperti garis waktu/ *timeline* upaya *login*, lokasi, dan waktu aktivitas secara presisi) memungkinkan analis untuk dengan cepat menyimpulkan bahwa aktivitas tersebut memang mencurigakan.

### 3. Metrik dan Kustomisasi Dasbor
Selain memberikan ringkasan komprehensif terkait keamanan, dasbor SIEM juga menyediakan **metrik (*metrics*)** kepada para pemangku kepentingan (*stakeholders*).
*   **Apa itu Metrik?** Metrik adalah atribut teknis utama seperti waktu respons (*response time*), ketersediaan (*availability*), dan tingkat kegagalan (*failure rate*) yang digunakan untuk menilai kinerja sebuah aplikasi perangkat lunak.
*   **Kustomisasi:** Dasbor SIEM dapat disesuaikan (*customized*) agar menampilkan metrik atau data tertentu yang paling relevan bagi berbagai peran di dalam organisasi.
*   **Contoh Kustomisasi:** Seorang analis keamanan dapat membuat dasbor khusus yang menampilkan metrik untuk memantau operasi bisnis sehari-hari, seperti volume lalu lintas jaringan yang masuk dan keluar (*inbound and outbound network traffic*).

## Masa Kini dan Masa Depan Alat SIEM
### 1. Solusi SIEM Saat Ini
*   **Fungsi Utama:** Alat SIEM mengumpulkan dan menganalisis data log untuk memantau aktivitas penting di dalam organisasi.
*   **Pemantauan Real-time:** SIEM menawarkan pemantauan dan pelacakan *real-time* dari log peristiwa keamanan (*security event logs*). Data ini kemudian digunakan untuk melakukan analisis menyeluruh terhadap potensi ancaman, risiko, atau kerentanan.
*   **Dasbor (*Dashboards*):** SIEM memiliki banyak pilihan dasbor yang membantu tim keamanan siber mengelola dan memantau data organisasi.
*   **Keterbatasan Saat Ini:** Saat ini, alat SIEM masih membutuhkan interaksi manusia (analis) untuk melakukan analisis terhadap berbagai peristiwa keamanan tersebut.

### 2. Masa Depan Alat SIEM
Seiring berkembangnya dunia keamanan siber, kebutuhan akan fungsionalitas *cloud* (komputasi awan) semakin meningkat. Alat SIEM terus beradaptasi untuk berfungsi di lingkungan *cloud*:
*   **Cloud-hosted SIEM:** Dioperasikan oleh vendor pihak ketiga yang bertanggung jawab untuk memelihara dan mengelola infrastrukturnya. Alat ini diakses melalui internet dan menjadi solusi ideal bagi organisasi yang tidak ingin repot membangun infrastruktur mereka sendiri.
*   **Cloud-native SIEM:** Mirip dengan *cloud-hosted* (dikelola vendor & diakses via internet), tetapi alat ini dirancang sejak awal untuk memanfaatkan kemampuan komputasi awan secara maksimal, seperti ketersediaan (*availability*), fleksibilitas (*flexibility*), dan skalabilitas (*scalability*).

### Evolusi Menghadapi Teknologi Baru
*   **Internet of Things (IoT):** Perkembangan perangkat yang saling terhubung ke internet (IoT) akan memperbesar area permukaan serangan (*attack surface*). Semakin banyak perangkat yang terhubung, semakin besar jumlah data yang berpotensi dieksploitasi oleh penyerang.
*   **AI dan Machine Learning (ML):** Seiring kemajuan *Artificial Intelligence* (AI) dan *Machine Learning* (ML), kemampuan SIEM akan terus ditingkatkan, terutama untuk mengidentifikasi ancaman, memperbaiki visualisasi dasbor, dan mengoptimalkan fungsi penyimpanan data.

### 3. SOAR (Security Orchestration, Automation, and Response)
Penerapan otomatisasi (*automation*) akan membantu tim keamanan merespons insiden dengan lebih cepat.
*   **Apa itu SOAR?** SOAR adalah kumpulan aplikasi, *tools*, dan alur kerja (*workflows*) yang menggunakan otomatisasi untuk merespons peristiwa keamanan. SOAR dapat melakukan banyak tindakan mitigasi tanpa harus menunggu perintah/respons dari manusia.
*   **Manfaat SOAR:** Penanganan insiden keamanan umum menjadi jauh lebih lancar (*streamlined*) dengan minim intervensi manual. Hal ini membebaskan analis keamanan agar bisa fokus menangani insiden yang lebih kompleks dan langka (yang tidak bisa diotomatisasi oleh SOAR).

# Explore security information and event management (SIEM) tools

### 1. Jenis-jenis Alat SIEM (Berdasarkan Hosting/Infrastruktur)
*   **Self-hosted SIEM:** 
    Mengharuskan organisasi untuk menginstal, mengoperasikan, dan memelihara alat tersebut menggunakan infrastruktur fisik mereka sendiri (seperti kapasitas *server*). Aplikasi ini dikelola langsung oleh departemen TI internal organisasi. Jenis ini sangat ideal jika organisasi diwajibkan untuk mempertahankan kontrol fisik secara penuh atas data rahasia.
*   **Cloud-hosted SIEM:** 
    Dikelola dan dipelihara sepenuhnya oleh penyedia (*vendor*) SIEM, sehingga dapat diakses dengan mudah melalui internet. Solusi ini ideal untuk organisasi yang tidak ingin berinvestasi dalam membangun dan memelihara infrastruktur fisik mereka sendiri.
*   **Hybrid SIEM:** 
    Kombinasi antara alat SIEM *self-hosted* dan *cloud-hosted*. Organisasi memilih solusi *hybrid* ini untuk memanfaatkan fleksibilitas *cloud* sekaligus tetap mempertahankan kontrol fisik atas data-data yang sangat rahasia.

### 2. Contoh Alat SIEM Terkemuka di Industri
*   **Splunk Enterprise:** 
    Alat SIEM berjenis *self-hosted* yang digunakan untuk menyimpan, menganalisis, dan mencari data log organisasi. Tujuannya adalah untuk memberikan informasi keamanan dan peringatan (*alerts*) secara *real-time*.
*   **Splunk Cloud:** 
    Alat SIEM berjenis *cloud-hosted* yang digunakan untuk mengumpulkan, mencari, dan memantau data log. Alat ini sangat berguna bagi organisasi yang menjalankan lingkungan *hybrid* atau sepenuhnya *cloud* (*cloud-only*), di mana sebagian atau seluruh layanannya berada di *cloud*.
*   **Google Chronicle:** 
    Alat SIEM berjenis *cloud-native* yang dirancang untuk menyimpan, menganalisis, dan mencari data (termasuk pemantauan log dan pengumpulan data). Sama seperti *cloud-hosted*, alat ini dikelola penuh oleh vendor. Namun, bedanya adalah alat *cloud-native* dirancang secara spesifik dari awal untuk memaksimalkan seluruh kemampuan *cloud computing*, seperti ketersediaan (*availability*), fleksibilitas (*flexibility*), dan skalabilitas (*scalability*).

## Alat Open-Source vs Proprietary

Dalam dunia keamanan siber, para profesional menggunakan berbagai alat (*security tools*) untuk memantau dan mengidentifikasi potensi ancaman, risiko, dan kerentanan. Secara umum, alat-alat ini dibagi menjadi dua kategori utama: **Open-Source** dan **Proprietary**.


### 1. Alat Open-Source (*Open-Source Tools*)
Alat *open-source* adalah perangkat lunak yang kode sumbernya (*source code*) terbuka untuk publik. 
*   **Karakteristik:** Biasanya gratis untuk digunakan dan cukup ramah pengguna (*user-friendly*).
*   **Kolaboratif & Aman:** Karena dibangun secara kolaboratif oleh publik, alat ini sering kali menjadi lebih aman. Siapa pun dapat melihat, memodifikasi, dan meningkatkan materi proyek tersebut selama mereka mematuhi lisensinya.
*   **Kustomisasi:** Memungkinkan tingkat kustomisasi yang tinggi, sehingga pengguna dapat membangun berbagai layanan baru dari paket *software* dasar yang sama.
*   **Aksesibilitas:** *Source code* dan materi pelatihannya tersedia secara bebas di internet.

### 2. Alat Proprietary (*Proprietary Tools*)
Berbeda dengan *open-source*, alat *proprietary* dikembangkan dan dimiliki secara eksklusif oleh individu atau perusahaan tertentu.
*   **Berbayar:** Pengguna biasanya harus membayar biaya lisensi/penggunaan dan biaya pelatihan.
*   **Akses Terbatas:** Hanya pemilik atau pembuatnya yang dapat mengakses dan memodifikasi *source code*.
*   **Ketergantungan pada Vendor:** Pengguna harus menunggu pembaruan (*updates*) resmi dari perusahaan perangkat lunak tersebut, dan terkadang pembaruan ini memerlukan biaya tambahan.
*   **Modifikasi Terbatas:** Pengguna hanya diizinkan untuk memodifikasi sejumlah fitur yang sangat terbatas sesuai kebutuhan organisasi mereka.
*   **Contoh:** Splunk® dan Google SecOps (Chronicle) SIEM.

### 3. Miskonsepsi Umum
Banyak yang salah mengira bahwa alat *open-source* kurang efektif atau tidak seaman alat *proprietary*. Faktanya:
*   Banyak alat *open-source* yang telah digunakan selama bertahun-tahun dan kini menjadi standar industri (*industry standards*).
*   Meskipun penyerang (*threat actors*) sering mencoba mencari celah di alat *open-source*, keterbukaan kode ini justru membuatnya **lebih sulit** untuk disalahgunakan. 
*   Karena *source code* terekspos secara luas, para profesional dan pengguna yang berniat baik dapat dengan cepat menemukan masalah atau celah keamanan dan langsung memperbaikinya (*patching*) saat itu juga.

### 4. Contoh Alat Open-Source Populer di Keamanan Siber
### A. Linux
*   Linux adalah sistem operasi (*operating system*) *open-source* yang sangat luas digunakan. 
*   Sistem operasi ini bertugas sebagai perantara antara perangkat keras (*hardware*) komputer dan aplikasi perangkat lunak (*software*).
*   Linux memungkinkan Anda untuk menyesuaikan sistem sesuai kebutuhan melalui antarmuka baris perintah (*command-line interface* atau CLI). Terdapat banyak versi (distribusi) Linux yang dirancang untuk tugas-tugas spesifik.

### B. Suricata
*   Suricata adalah perangkat lunak analisis jaringan dan deteksi ancaman (*network analysis and threat detection software*) yang bersifat *open-source*.
*   Fungsinya adalah untuk menginspeksi lalu lintas jaringan (*network traffic*), mengidentifikasi perilaku mencurigakan di berbagai pengguna/komputer/alamat IP, dan menghasilkan data log jaringan.
*   Dikembangkan oleh Open Information Security Foundation (OISF) untuk memastikan alat ini tetap gratis dan tersedia untuk publik. 
*   Suricata banyak digunakan di sektor publik maupun swasta, serta mudah diintegrasikan dengan berbagai alat SIEM.

## Menganalisis Dasbor SIEM (Splunk dan Chronicle)
### 1. Splunk
Splunk menawarkan dua opsi alat SIEM: **Splunk® Enterprise** dan **Splunk® Cloud**. Keduanya membantu tim keamanan mengelola infrastruktur internal dengan mengumpulkan, mencari, memantau, dan menganalisis data log dari berbagai sumber. Tujuannya adalah untuk mendapatkan visibilitas penuh (*full visibility*) terhadap operasi sehari-hari organisasi. Berikut adalah beberapa dasbor Splunk beserta fungsinya:

**Security Posture Dashboard**
Dasbor ini dirancang untuk pusat operasi keamanan (*Security Operations Centers* / SOCs). Dasbor ini menampilkan peristiwa keamanan penting dan tren dalam 24 jam terakhir. Analis dapat menggunakannya untuk memantau dan menyelidiki potensi ancaman secara *real-time*, seperti aktivitas jaringan mencurigakan dari alamat IP tertentu.

**Executive Summary Dashboard**
Dasbor ini menganalisis dan memantau kesehatan organisasi secara keseluruhan dari waktu ke waktu. Analis keamanan sering menggunakannya untuk memberikan wawasan tingkat tinggi (*high-level insights*) kepada pemangku kepentingan (*stakeholders*), seperti ringkasan tren insiden keamanan selama periode waktu tertentu.

**Incident Review Dashboard**
Dasbor ini memungkinkan analis untuk mengidentifikasi pola mencurigakan dari sebuah insiden. Dasbor ini sangat membantu karena menyediakan garis waktu visual (*visual timeline*) dari kejadian-kejadian sebelum insiden, serta menyoroti item-item berisiko tinggi yang membutuhkan peninjauan segera.

**Risk Analysis Dashboard**
Dasbor ini membantu analis mengidentifikasi tingkat risiko untuk setiap objek risiko, seperti pengguna (*user*), komputer, atau alamat IP tertentu. Analis menggunakannya untuk melihat perubahan perilaku (contoh: *login* di luar jam kerja normal atau lalu lintas jaringan yang sangat tinggi) dan memprioritaskan upaya mitigasi risiko pada aset kritis.

### 2. Chronicle
Chronicle adalah alat SIEM *cloud-native* dari Google yang menyimpan, menganalisis, dan mencari data log. Alat ini memungkinkan Anda untuk mengumpulkan dan menganalisis data log berdasarkan aset spesifik (*specific asset*), nama domain (*domain name*), pengguna (*user*), dan alamat IP (*IP address*). Berikut adalah beberapa dasbor Chronicle beserta fungsinya:

**Enterprise Insights Dashboard**
Dasbor ini menyoroti peringatan (*alerts*) terbaru dan mengidentifikasi nama domain mencurigakan yang dikenal sebagai *Indicators of Compromise* (IOC). Setiap hasil dilengkapi dengan skor keyakinan (*confidence score*) dan tingkat keparahan (*severity level*). Analis menggunakannya untuk memantau akses ke aset penting dari perangkat atau lokasi yang tidak biasa.

**Data Ingestion and Health Dashboard**
Dasbor ini menampilkan jumlah log peristiwa, sumber log, dan tingkat keberhasilan data yang diproses ke dalam Chronicle. Dasbor ini digunakan untuk memastikan bahwa sumber log telah dikonfigurasi dengan benar dan data diterima tanpa kesalahan (*errors*).

**IOC Matches Dashboard**
Dasbor ini menunjukkan ancaman dan kerentanan tertinggi bagi organisasi. Profesional keamanan menggunakannya untuk mengamati tren nama domain, alamat IP, dan IOC perangkat dari waktu ke waktu, sehingga fokus tim dapat diarahkan pada ancaman dengan prioritas tertinggi (seperti melacak aktivitas lanjutan dari pengguna dengan lokasi geografis yang mencurigakan).

**Main Dashboard**
Dasbor utama ini menampilkan ringkasan tingkat tinggi terkait konsumsi data, peringatan, dan aktivitas peristiwa. Analis dapat mengakses garis waktu (*timeline*) peristiwa keamanan (misal: lonjakan percobaan *login* yang gagal) untuk mengidentifikasi tren ancaman di berbagai lokasi, perangkat, dan log.

**Rule Detections Dashboard**
Dasbor ini menyediakan statistik terkait insiden dengan tingkat kemunculan (*occurrences*) dan keparahan tertinggi. Analis menggunakannya untuk melihat daftar peringatan yang dipicu oleh aturan deteksi tertentu (misalnya aturan peringatan saat pengguna membuka lampiran email berbahaya) guna mengelola insiden berulang dan menetapkan taktik mitigasi.

**User Sign In Overview Dashboard**
Dasbor ini memberikan informasi tentang perilaku akses pengguna di seluruh organisasi. Analis menggunakannya untuk melihat daftar semua peristiwa *sign-in* dan mengidentifikasi aktivitas tidak wajar, seperti pengguna yang *login* dari beberapa lokasi berbeda pada waktu yang bersamaan.

# Glosarium Modul 3
*   **Chronicle:** Alat *cloud-native* yang dirancang untuk menyimpan (*retain*), menganalisis, dan mencari data.
*   **Incident response (Respons insiden):** Upaya cepat sebuah organisasi untuk mengidentifikasi serangan, menahan (*contain*) kerusakan, dan memperbaiki dampak dari pelanggaran keamanan (*security breach*).
*   **Log:** Catatan peristiwa yang terjadi di dalam sistem organisasi.
*   **Metrics (Metrik):** Atribut teknis utama seperti waktu respons (*response time*), ketersediaan (*availability*), dan tingkat kegagalan (*failure rate*)yang digunakan untuk menilai kinerja sebuah aplikasi perangkat lunak.
*   **Operating system / OS (Sistem operasi):** Antarmuka (*interface*) yang menjembatani antara perangkat keras (*hardware*) komputer dan penggunanya.
*   **Playbook:** Sebuah buku pedoman atau manual yang memberikan panduan dan detail tentang tindakan operasional apa pun (biasanya untuk panduan respons insiden).
*   **Security information and event management (SIEM):** Sebuah aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas penting di dalam suatu organisasi.
*   **Security orchestration, automation, and response (SOAR):** Kumpulan aplikasi, alat (*tools*), dan alur kerja (*workflows*) yang menggunakan otomatisasi untuk merespons peristiwa keamanan.
*   **SIEM tools (Alat SIEM):** Platform perangkat lunak yang mengumpulkan, menganalisis, dan mengorelasikan data keamanan dari berbagai sumber di seluruh infrastruktur TI. Alat ini membantu mengidentifikasi dan merespons ancaman keamanan secara *real-time*, menyelidiki insiden keamanan, serta memastikan kepatuhan terhadap peraturan keamanan.
*   **Splunk Cloud:** Alat SIEM berjenis *cloud-hosted* yang digunakan untuk mengumpulkan, mencari, dan memantau data log.
*   **Splunk Enterprise:** Alat SIEM berjenis *self-hosted* yang digunakan untuk menyimpan, menganalisis, dan mencari data log organisasi guna memberikan informasi keamanan dan peringatan (*alerts*) secara *real-time*.

---

[⬅️ Sebelumnya: Module 2](../Module%202%20-%20Security%20Frameworks%20and%20Control/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 4 ➡️](../Module%204%20-%20Use%20playbooks%20to%20respond%20to%20incidents/README.md)

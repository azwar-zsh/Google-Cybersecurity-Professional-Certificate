# Module 4 - Network traffic and logs using IDS and SIEM tools

## Events dan Log
Setiap perangkat di jaringan secara terus-menerus menghasilkan data dalam bentuk ***events*** (peristiwa), yaitu kejadian apa pun yang dapat diamati pada sistem, jaringan, atau perangkat. Data ini memberikan visibilitas penuh ke dalam lingkungan IT kita. Catatan dari *events* ini disimpan dalam apa yang kita kenal sebagai **log** (atau *log file*). Hampir setiap perangkat atau sistem yang terhubung mampu menghasilkan log.

## Mengapa Log Sangat Penting?
Log merekam rincian krusial tentang apa, di mana, dan kapan suatu peristiwa terjadi. Informasi ini mencakup tanggal, waktu, lokasi, tindakan yang dilakukan, serta nama pengguna atau sistem yang mengeksekusi tindakan tersebut. Bagi analis keamanan, log sangat berguna untuk:
* Memecahkan masalah (*troubleshooting*) terkait kinerja sistem.
* Melakukan pemantauan keamanan secara proaktif.
* Membangun cerita dan garis waktu (*timeline*) di sekitar berbagai kejadian untuk memahami apa yang sebenarnya terjadi selama sebuah insiden.

## Log Analysis dan Tantangan Volume Data
***Log analysis*** (analisis log) adalah proses memeriksa log untuk mengidentifikasi peristiwa yang menarik atau mencurigakan. Karena hampir semua sistem menghasilkan log, volume data yang dihasilkan bisa sangat masif. 

Oleh karena itu, kita harus selektif dalam menentukan apa yang perlu di-*log* agar pencatatan tetap efisien. Misalnya, aplikasi web bisa menghasilkan volume pesan log yang sangat tinggi, tetapi tidak semua datanya relevan untuk penyelidikan keamanan. Mencatat data yang tidak perlu justru dapat memperlambat proses investigasi. Mengecualikan data tertentu dari proses *logging* akan sangat menghemat waktu analis saat harus menyaring data untuk mencari anomali.

## Pengumpulan dan Pemrosesan Log
Mengumpulkan log dari ratusan perangkat secara manual tentu tidak mungkin. Di sinilah alat dan teknologi khusus berperan:
* **Log Forwarder**: Perangkat lunak yang bertugas mengumpulkan log dari berbagai sumber dan secara otomatis meneruskannya (*forward*) ke repositori log terpusat untuk disimpan.
* **SIEM (Security Information and Event Management)**: Seperti yang telah dibahas sebelumnya, SIEM memberikan gambaran tingkat tinggi tentang jaringan. SIEM memproses volume log yang besar secara *real-time* melalui tiga tahap: mengumpulkan data dari berbagai sumber, mengagregasi (memusatkannya di satu tempat), dan **menormalisasi** data (mengubah format log yang beragam dari berbagai perangkat menjadi satu format standar yang mudah dibaca). Hal ini memungkinkan analis untuk mencari dan menganalisis data log dengan cepat.

## Jenis-Jenis Log dalam Sebuah Lingkungan
Karena beragamnya perangkat yang ada, terdapat beberapa sumber data log utama di sebuah lingkungan jaringan:
* **Network logs (Log jaringan)**: Dihasilkan oleh perangkat jaringan seperti *proxy*, *router*, *switch*, dan *firewall*.
* **System logs (Log sistem)**: Dihasilkan oleh sistem operasi.
* **Application logs (Log aplikasi)**: Terkait dengan aktivitas perangkat lunak atau aplikasi spesifik.
* **Security logs (Log keamanan)**: Dihasilkan oleh alat keamanan seperti IDS atau IPS.
* **Authentication logs (Log otentikasi)**: Merekam setiap upaya *login* atau akses pengguna.

## Contoh Membaca Log Jaringan
Mari kita bedah contoh sederhana dari sebuah *network log* yang dihasilkan oleh *router*. Dalam satu baris entri log, kita bisa menemukan beberapa bidang (*fields*) penting:
* **Action (Tindakan)**: Misalnya bernilai `ALLOW`, yang berarti pengaturan *firewall* pada router mengizinkan akses.
* **Source (Sumber) & Destination (Tujuan)**: Mencantumkan alamat IP sumber dan tujuan akses (misalnya, mengizinkan IP tertentu mengakses `google.com`).
* **Timestamp (Stempel Waktu)**: Ini adalah salah satu bidang paling penting dalam log. *Timestamp* memberikan tanggal dan waktu yang tepat dari suatu tindakan, yang sangat krusial untuk menghubungkan beberapa peristiwa dan membangun *timeline* insiden yang akurat.

Dengan memahami cara membaca bidang-bidang dasar ini, Anda telah mengambil langkah pertama dalam menganalisis log jaringan untuk keperluan investigasi keamanan!

## Analogi Struk Belanja (*Receipt*) dan Log
Bayangkan ketika Anda membeli barang di toko, Anda akan menerima struk belanja (*receipt*) sebagai catatan transaksi. Struk ini merinci informasi penting seperti tanggal, waktu, nama kasir, barang yang dibeli, hingga metode pembayaran. Meskipun format struk dari bengkel mobil akan sangat berbeda dengan struk restoran, keduanya tetap memuat detail esensial yang relevan dengan transaksi tersebut.

**Log** dalam keamanan siber bekerja dengan cara yang sangat mirip. Jika struk mencatat pembelian, log mencatat peristiwa (*events*) atau aktivitas yang terjadi di dalam jaringan maupun sistem. Sebagai seorang analis keamanan, tugas Anda adalah menafsirkan log-log tersebut. 

Log dihasilkan dari berbagai sumber data (seperti perangkat jaringan, sistem operasi, dll.) dan memiliki format yang beragam. Ada yang dirancang agar mudah dibaca manusia (*human-readable*), ada yang khusus untuk mesin (*machine-readable*), serta ada yang sangat panjang/detail (*verbose*) atau pendek. Namun, secara umum semua log memuat informasi inti seperti:
* **Timestamp** (stempel waktu kejadian)
* Karakteristik sistem (seperti alamat IP)
* Deskripsi peristiwa (tindakan apa yang diambil dan siapa yang melakukannya)

## 4 Format Log yang Umum Digunakan
Berikut adalah beberapa format log standar yang akan sering Anda temui dan analisis di lapangan:

### 1. Syslog
Syslog berfungsi ganda: sebagai **protokol** untuk mengangkut dan menulis log, sekaligus sebagai **format log** itu sendiri. Sebuah entri Syslog umumnya terdiri dari tiga bagian utama:
* **Header**: Berisi bidang data dasar seperti *Timestamp*, *Hostname* (nama host), nama aplikasi, dan *Message ID*.
* **Structured Data**: Berisi informasi tambahan yang disusun dalam bentuk *key-value pairs* (pasangan kunci-nilai). Contoh: `EventSource` (kunci) = `Application` (nilai).
* **Message**: Berisi pesan log yang mendetail tentang peristiwa tersebut (misalnya: "Ini adalah entri log!").

### 2. JSON (*JavaScript Object Notation*)
JSON adalah format berbasis teks yang sangat populer karena kesederhanaan dan keterbacaannya yang mudah. JSON menyusun data menggunakan *key-value pairs*.
* Data dibungkus di dalam **kurung kurawal** (*curly braces* `{}`) yang menandakan awal dan akhir sebuah objek.
* Setiap kunci (*key*) dan nilai (*value*) dipisahkan oleh tanda titik dua (`:`). 
* *Contoh:* `{"Alert": "Malware"}` (di mana "Alert" adalah kunci dan "Malware" adalah nilainya).

### 3. XML (*Extensible Markup Language*)
XML adalah bahasa dan format yang digunakan untuk menyimpan dan mengirimkan data. Berbeda dengan JSON yang menggunakan *key-value pairs*, XML menggunakan sistem **tag** (*angle brackets* `< >`) untuk menyusun dan membatasi data.
* *Contoh bidang data:* `<FirstName>`, `<LastName>`, `<EmployeeID>`, dan `<DateJoined>` yang dibatasi oleh tag pembuka dan penutup.

### 4. CSV (*Comma Separated Values*)
CSV adalah format tabular sederhana yang menggunakan pemisah (*delimiter*) seperti **koma** untuk memisahkan setiap nilai data. Dalam format ini, terdapat banyak bidang data berbeda yang berderet dan masing-masing dipisahkan oleh tanda koma.

## Kesimpulan: Membangun Konteks dari Log
Memahami keragaman format log di atas adalah langkah yang krusial. Dengan mengetahui cara membaca dan mengekstrak data dari berbagai format (Syslog, JSON, XML, CSV), Anda dapat mengevaluasi log dengan lebih baik untuk membangun konteks yang utuh di sekitar sebuah deteksi keamanan. 

Selanjutnya, pemahaman tentang log ini akan menjadi dasar untuk mempelajari bagaimana *signature* IDS (*Intrusion Detection System*) digunakan untuk mendeteksi, mencatat, dan memberikan peringatan atas aktivitas yang mencurigakan di dalam jaringan.

# Telemetri, IDS, dan Analisis Signature

## Telemetri, Log, dan Jenis-Jenis IDS
Dalam proses deteksi ancaman, data adalah kunci. Data ini bisa berasal dari **log** (catatan peristiwa yang terjadi pada sistem) maupun **telemetri** (pengumpulan dan transmisi data itu sendiri untuk dianalisis, contohnya adalah *packet capture*). Bagi profesional keamanan, keduanya adalah sumber bukti utama untuk menjawab pertanyaan selama investigasi.

Untuk memantau ancaman, organisasi menggunakan **Intrusion Detection System (IDS)**. Berdasarkan penempatannya, IDS dibagi menjadi dua jenis utama:

* **Host-based IDS (HIDS)**: Dipasang sebagai agen pada satu *host* atau *endpoint* tertentu (seperti laptop, server, atau smartphone). *Endpoint* adalah titik masuk ke dalam jaringan dan merupakan target utama aktor jahat. HIDS memantau aktivitas spesifik di dalam perangkat tersebut, mencatatnya sebagai log, dan menghasilkan peringatan jika ada aktivitas mencurigakan.
* **Network-based IDS (NIDS)**: Bekerja mirip dengan *packet sniffer*. NIDS mengumpulkan dan menganalisis lalu lintas serta data jaringan pada titik-titik strategis. Umumnya, beberapa sensor NIDS disebar di berbagai titik dalam jaringan untuk mendapatkan visibilitas yang memadai, misalnya untuk memantau lalu lintas yang masuk dan keluar dari internet.

Salah satu metode deteksi yang paling umum digunakan oleh IDS adalah **analisis signature** (berbasis tanda tangan). *Signature* menentukan seperangkat aturan yang dirujuk oleh IDS. Jika aktivitas jaringan cocok dengan aturan tersebut (misalnya, terdeteksi tiga kali percobaan *login* gagal berturut-turut), IDS akan mencatatnya dan mengirimkan peringatan (*alert*). Log dari IDS ini kemudian dapat diteruskan ke repositori terpusat seperti SIEM untuk dianalisis lebih lanjut.

## Anatomi Aturan Deteksi (NIDS Signature)
Sebagai analis keamanan, Anda mungkin ditugaskan untuk menulis, menyesuaikan, atau menguji *signature*. Meskipun bahasa aturan bisa berbeda tergantung pada alat NIDS yang digunakan, secara umum sebuah aturan NIDS terdiri dari tiga komponen utama:

1. **Action (Tindakan)**: Menentukan apa yang harus dilakukan IDS jika kriteria aturan terpenuhi. Tindakan yang umum meliputi *alert* (mengirim peringatan), *pass* (mengizinkan), atau *reject* (menolak/memblokir).
2. **Header**: Mendefinisikan parameter lalu lintas jaringan yang dipantau. Ini mencakup protokol, alamat IP sumber dan tujuan, *port* sumber dan tujuan, serta arah lalu lintas (biasanya dilambangkan dengan panah `->`). 
   * *Contoh:* `tcp 10.120.170.17 any -> 133.113.202.181 80` (Mendeteksi protokol TCP dari IP sumber dengan port apa pun, yang menuju ke IP tujuan pada port 80).
3. **Rule Options (Opsi Aturan)**: Parameter tambahan untuk mempersempit dan menyesuaikan deteksi, seperti mencocokkan *payload* (muatan data) yang berbahaya. Opsi ini biasanya ditulis di dalam tanda kurung `()` dan dipisahkan oleh titik koma `;`.
   * **msg**: Teks pesan yang akan ditampilkan saat peringatan dipicu.
   * **sid (Signature ID)**: ID unik yang dilampirkan pada setiap *signature*.
   * **rev (Revision)**: Nomor versi revisi. Setiap kali aturan diperbarui, angka ini akan berubah.

## Studi Kasus: Membaca Signature pada Suricata
**Suricata** adalah alat IDS berbasis *signature open-source* yang populer. Alat ini sering kali dilengkapi dengan *signature* pra-tulis yang berfungsi sebagai *template*, namun analis juga dapat menambahkan aturan kustom (*custom rules*). File konfigurasi dan aturan Suricata umumnya terletak di direktori `/etc/suricata/`, tepatnya di dalam folder `rules/`.

Mari kita bedah contoh aturan kustom untuk koneksi HTTP di Suricata:
`alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"GET on wire"; flow:established; content:"GET";)`

* **Komentar**: Baris yang diawali dengan tanda pagar (`#`) adalah komentar untuk memberikan konteks dan akan diabaikan oleh sistem.
* **Action & Header**: Aturan ini akan memicu `alert` (peringatan) pada protokol `http` yang berasal dari `$HOME_NET` (jaringan internal) menuju ke `$EXTERNAL_NET` (jaringan eksternal).
* **Rule Options**:
  * `msg:"GET on wire"`: Mencetak pesan ini saat peringatan dipicu.
  * `flow:established`: Memastikan bahwa koneksi jaringan telah berhasil dibuat (dua arah) sebelum aturan ini dievaluasi.
  * `content:"GET"`: Memeriksa *payload* paket. Aturan ini hanya akan cocok jika paket berisi teks "GET", yang merupakan metode permintaan HTTP untuk mengambil data dari server.

Setiap lingkungan jaringan itu unik. Agar IDS efektif dan tidak menghasilkan terlalu banyak positif palsu (*false positives*), seorang analis harus rutin menguji, memodifikasi, dan menyesuaikan *signature* ini.

## Memahami Output Log Suricata (EVE JSON)
Suricata mengeluarkan peringatan dan peristiwa dalam format yang dikenal sebagai **EVE JSON** (*Extensible Event Format* + *JavaScript Object Notation*). Format ini menggunakan pasangan *key-value* (kunci-nilai) yang sangat menyederhanakan proses pencarian dan ekstraksi teks selama investigasi. 

Suricata menghasilkan dua jenis data log utama yang membantu analis membangun alur cerita insiden:

1. **Alert Logs (Log Peringatan)**: 
   Berisi informasi yang sangat relevan dengan investigasi keamanan. Log ini dihasilkan ketika sebuah *signature* berhasil memicu peringatan. Di dalamnya terdapat detail seperti alamat IP, protokol, pesan *signature*, hingga ID dari aturan yang dipicu (misalnya, indikasi deteksi *malware*).
2. **Network Telemetry Logs (Log Telemetri Jaringan)**: 
   Berisi informasi tentang arus lalu lintas jaringan secara umum (misalnya, catatan koneksi ke *port* tertentu atau detail permintaan HTTP). Meskipun tidak selalu berkaitan langsung dengan ancaman keamanan, log ini sangat penting untuk merekam apa yang sebenarnya terjadi di jaringan. 
   * *Contoh pada log HTTP:* Terdapat rincian seperti *hostname* (situs web yang diakses), *user-agent* (perangkat lunak/browser yang digunakan, misal: Mozilla 5.0), dan *content-type* (jenis data yang dikembalikan, misal: text/html).

# Operasi SIEM dan Teknik Pencarian Log (Splunk & Chronicle)

## Peran SIEM dan Tiga Proses Inti
Sebagai seorang analis keamanan, Anda harus dapat mengakses data yang relevan dengan cepat, baik untuk melakukan triase peringatan (*triaging alerts*), memantau sistem, maupun menganalisis data log selama investigasi insiden. Alat utama untuk melakukan semua ini adalah **SIEM** (*Security Information and Event Management*). SIEM adalah aplikasi yang mengumpulkan, menganalisis, dan melaporkan data keamanan dari berbagai sumber di seluruh lingkungan organisasi.

Agar data yang berasal dari berbagai perangkat dengan format yang berbeda-beda dapat dibaca dan dianalisis dengan mudah, SIEM melakukan tiga proses inti:
1. **Collect and Process (Mengumpulkan dan Memproses)**: SIEM menelan (*ingest*) sejumlah besar data mentah yang dihasilkan oleh perangkat dan sistem dari seluruh lingkungan jaringan.
2. **Normalize (Normalisasi)**: Data mentah diproses dan "dibersihkan" sehingga diformat secara konsisten. Hanya informasi peristiwa (*event*) yang relevan yang disertakan, menghilangkan atribut yang tidak perlu.
3. **Index (Pengindeksan)**: Data yang telah dinormalisasi kemudian diindeks agar dapat diakses dan dicari dengan cepat melalui mesin pencari SIEM.

Di industri saat ini, dua platform SIEM yang sangat populer adalah **Splunk** (yang menyimpan data dalam indeks untuk pencarian dan visualisasi) dan **Chronicle** (SIEM berbasis Google Cloud yang menormalisasi data untuk pencarian skala besar).

## Strategi Pencarian yang Efektif
Database SIEM dapat menyimpan data dalam jumlah masif, bahkan hingga bertahun-tahun ke belakang. Oleh karena itu, membuat *query* (kueri/pencarian) yang spesifik sangatlah penting. 

Jika Anda hanya mencari dengan kata kunci luas seperti "login gagal", mesin pencari akan memindai seluruh data yang diindeks dan mengembalikan ribuan hasil. Hal ini akan memperlambat waktu respons mesin pencari. Namun, jika Anda menentukan parameter tambahan seperti **ID peristiwa (*Event ID*)** dan **rentang tanggal/waktu**, Anda dapat mempersempit pencarian untuk mendapatkan hasil yang jauh lebih cepat dan tepat sasaran.

---

## Praktik Pencarian di Splunk (Menggunakan SPL)
Splunk menggunakan bahasa kueri proprietary yang disebut **SPL** (*Search Processing Language*). SPL memiliki berbagai opsi untuk mengoptimalkan hasil pencarian. 

Mari kita bedah contoh pencarian *raw log* (log mentah) di Splunk Cloud untuk mencari peristiwa kesalahan (*error*) atau kegagalan (*failure*) pada toko online fiksi bernama "Buttercup Games".

**Contoh Query:**
```spl
index=buttercupgames error OR fail*
```

**Bedah Komponen Query:**
* `index=buttercupgames`: Menentukan indeks spesifik tempat data berada.
* `error OR fail`: Istilah pencarian utama. Operator Boolean **OR** memastikan mesin pencari akan mengambil peristiwa yang mengandung kata "error" ATAU "fail".
* `*` (**Wildcard**): Tanda bintang di akhir `fail*` berfungsi sebagai *wildcard*. Ini akan mencari semua kemungkinan akhiran kata, seperti "fail", "failed", atau "failure". Ini sangat membantu karena sistem yang berbeda mungkin melabeli kegagalan dengan istilah yang berbeda.

### Elemen Antarmuka (UI) Splunk
* **Time Picker (Pemilih Waktu)**: Digunakan untuk membatasi rentang waktu pencarian (misalnya, hanya mencari data dari 30 hari terakhir). Semakin spesifik waktunya, semakin baik.
* **Timeline (Garis Waktu)**: Representasi visual dari jumlah peristiwa selama periode tertentu. Ini sangat membantu untuk mengidentifikasi pola, seperti lonjakan (*spike*) aktivitas yang mencurigakan.
* **Event Viewer (Penampil Peristiwa)**: Daftar peristiwa yang cocok dengan pencarian, lengkap dengan *timestamp* dan data *raw log*. Istilah pencarian Anda akan disorot (*highlighted*) di setiap peristiwa.

### Memfilter dan Mengecualikan Data
Anda dapat menyempurnakan pencarian secara dinamis. Misalnya, jika Anda melihat bahwa sebagian besar *error* berasal dari host `www1` dan Anda ingin melihat host lain, Anda dapat mengecualikannya. 
Dengan mengklik bidang host dan memilih *exclude*, Splunk akan memperbarui *query* Anda menjadi:
```spl
... host!=www1
```
Tanda `!=` berarti "tidak sama dengan". Hasil pencarian baru sekarang akan menyembunyikan `www1` dan hanya menampilkan peristiwa dari host lain seperti `www2` dan `www3`.

> **Catatan Kinerja:** Pencarian *raw log* (seperti contoh di atas) memiliki kinerja yang lebih lambat karena Splunk harus mengekstrak bidang data log *selama* proses pencarian berlangsung. Analis biasanya menggunakan perintah SPL tambahan untuk mengoptimalkan kecepatan ini.

## Praktik Pencarian di Chronicle (Menggunakan UDM)
Chronicle memungkinkan Anda mencari dan memfilter data log menggunakan berbagai bidang seperti *hostname*, domain, IP, URL, email, *username*, atau *hash* file. Chronicle juga menggunakan bahasa komputer bernama **YARA-L** untuk membuat aturan deteksi ancaman (misalnya, mendeteksi eksfiltrasi data).

### UDM vs. Raw Log
Saat mencari di Chronicle, Anda memiliki dua metode utama:
1. **UDM (Unified Data Model)**: Metode pencarian *default* yang mencari melalui data yang **sudah dinormalisasi**. UDM menyatukan berbagai format log ke dalam sekumpulan bidang (*fields*) umum yang standar.
2. **Raw Log Search**: Mencari melalui log mentah yang belum dinormalisasi. Ini berguna jika Anda perlu menemukan data spesifik yang belum dipetakan ke dalam UDM, atau untuk memecahkan masalah (*troubleshooting*) penyerapan data.

### Contoh Query UDM: Mencari Login yang Diblokir
Melalui *Structured Query Builder* di Chronicle, kita dapat mencari peristiwa otentikasi yang gagal menggunakan format UDM:

**Contoh Query:**
```text
metadata.event_type = "USER_LOGIN" AND security_result.action = "BLOCK"
```

**Bedah Komponen Query:**
* `metadata.event_type = "USER_LOGIN"`: Memberitahu Chronicle untuk mencari peristiwa dengan jenis aktivitas otentikasi login pengguna.
* `AND`: Operator logika yang mengharuskan kedua kondisi (kiri dan kanan) harus terpenuhi.
* `security_result.action = "BLOCK"`: Menentukan tindakan keamanan yang diambil. Dalam hal ini, "BLOCK" berarti login tersebut diblokir atau gagal.

### Elemen Antarmuka (UI) Chronicle
* **Visualisasi Grafik Batang**: Menampilkan garis waktu peristiwa login yang gagal, membantu analis melihat pola aktivitas dari waktu ke waktu secara sekilas.
* **Daftar Peristiwa & Aset**: Menampilkan *timestamp* dan nama aset (perangkat) yang terlibat. Misalnya, melihat bahwa pengguna bernama "alice" mengalami login yang gagal.
* **Drill-down ke Raw Log**: Dengan mengklik sebuah peristiwa di daftar UDM, Anda dapat membuka *raw log* aslinya untuk menafsirkan detail teknis yang lebih mendalam selama investigasi.
* **Quick Filters (Filter Cepat)**: Panel di sebelah kiri yang menampilkan bidang atau nilai tambahan (seperti `target.ip`). Dengan mengklik salah satu nilai IP, Anda dapat langsung memfilter hasil pencarian hanya untuk IP tersebut, menghemat waktu tanpa harus mengetik *query* manual.

# Glosarium Modul 4

* **Anomaly-based analysis**: Metode deteksi yang berfokus pada identifikasi perilaku tidak normal atau menyimpang dari pola aktivitas jaringan maupun sistem yang seharusnya.
* **Array**: Sebuah tipe data (sering ditemukan dalam format log seperti JSON) yang menyimpan kumpulan data dalam daftar berurutan yang dipisahkan oleh koma.
* **Common Event Format (CEF)**: Format log standar yang menggunakan *key-value pairs* (pasangan kunci-nilai) untuk menyusun data, sehingga memudahkan identifikasi bidang (*fields*) dan nilai yang sesuai.
* **Configuration file**: File khusus yang digunakan untuk mengatur dan mengonfigurasi parameter operasional sebuah aplikasi atau alat keamanan (seperti file aturan pada Suricata).
* **Endpoint**: Perangkat titik akhir apa pun (seperti laptop, desktop, smartphone, atau server) yang terhubung ke dalam sebuah jaringan.
* **Endpoint detection and response (EDR)**: Aplikasi keamanan yang secara khusus memantau aktivitas di tingkat *endpoint* untuk mendeteksi, menyelidiki, dan merespons aktivitas berbahaya.
* **False positive**: Sebuah peringatan (*alert*) yang secara keliru mendeteksi adanya ancaman atau serangan, padahal aktivitas yang terjadi sebenarnya aman atau normal.
* **Host-based intrusion detection system (HIDS)**: Aplikasi IDS yang diinstal secara langsung pada sebuah *host* (perangkat) untuk memantau aktivitas internal, file sistem, dan lalu lintas yang masuk/keluar dari perangkat tersebut.
* **Intrusion detection systems (IDS)**: Aplikasi yang memantau aktivitas sistem atau jaringan secara terus-menerus dan memberikan peringatan (*alerts*) kepada analis jika mendeteksi kemungkinan intrusi.
* **Key-value pair**: Struktur data yang mewakili dua item yang saling terhubung, yaitu sebuah kunci (*key*) dan nilai (*value*) yang sesuai (contoh: `"Alert": "Malware"`).
* **Log**: Catatan sistematis dari peristiwa (*events*) atau aktivitas yang terjadi di dalam sistem dan jaringan organisasi.
* **Log analysis**: Proses memeriksa dan membedah data log untuk mengidentifikasi peristiwa yang menarik, mencurigakan, atau relevan dengan investigasi keamanan.
* **Log management**: Siklus hidup pengelolaan log secara menyeluruh, mulai dari proses pengumpulan, penyimpanan, analisis, hingga pemusnahan data log yang sudah tidak diperlukan.
* **Logging**: Tindakan atau proses perekaman peristiwa yang terjadi pada sistem komputer dan jaringan ke dalam sebuah file log.
* **Network-based intrusion detection system (NIDS)**: Aplikasi IDS yang ditempatkan pada titik strategis di jaringan untuk mengumpulkan, memantau, dan menganalisis lalu lintas serta data jaringan yang melintas.
* **Object**: Tipe data (umumnya dalam format JSON) yang membungkus dan menyimpan data dalam bentuk daftar *key-value pairs* yang dipisahkan oleh koma, biasanya di dalam kurung kurawal.
* **Search Processing Language (SPL)**: Bahasa kueri *proprietary* (khusus) yang digunakan oleh platform SIEM Splunk untuk mencari, memfilter, dan menganalisis data log secara efisien.
* **Security information and event management (SIEM)**: Aplikasi atau platform terpusat yang mengumpulkan, menormalisasi, dan menganalisis data log dari berbagai sumber untuk memantau aktivitas kritis dan mendeteksi ancaman di seluruh organisasi.
* **Signature**: Pola spesifik atau "sidik jari" yang dikaitkan dengan aktivitas berbahaya atau serangan yang sudah diketahui sebelumnya.
* **Signature analysis**: Metode deteksi yang mencari dan mencocokkan pola aktivitas jaringan atau sistem dengan *signature* ancaman yang sudah ada di dalam *database* alat keamanan.
* **Suricata**: Alat analisis jaringan *open-source* yang populer yang dapat berfungsi sebagai IDS, IPS (*Intrusion Prevention System*), dan alat analisis keamanan jaringan.
* **Telemetry**: Pengumpulan dan transmisi data mentah (seperti metrik atau lalu lintas jaringan) dari berbagai perangkat untuk keperluan analisis lebih lanjut.
* **Wildcard**: Karakter khusus (seperti tanda bintang `*`) yang digunakan dalam pencarian atau kueri yang dapat mewakili atau diganti dengan karakter lain apa pun untuk memperluas hasil pencarian.
* **YARA-L**: Bahasa komputer atau bahasa aturan yang digunakan (khususnya di platform SIEM seperti Google Chronicle) untuk membuat aturan deteksi dan mencari pola melalui data log yang telah diserap (*ingested*).
* **Zero-day**: Eksploitasi atau serangan yang menargetkan kerentanan perangkat lunak yang sebelumnya tidak diketahui oleh pengembang maupun publik, sehingga belum memiliki tambalan (*patch*) resmi.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Incident%20investigation%20and%20response/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 7 - Module 1 ➡️](../../7.%20Automate%20Cybersecurity%20Tasks%20with%20Python/Module%201%20-%20Introduction%20to%20Python/README.md)

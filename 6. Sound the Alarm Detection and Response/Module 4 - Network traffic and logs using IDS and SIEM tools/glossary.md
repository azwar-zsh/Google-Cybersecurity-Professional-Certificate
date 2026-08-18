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
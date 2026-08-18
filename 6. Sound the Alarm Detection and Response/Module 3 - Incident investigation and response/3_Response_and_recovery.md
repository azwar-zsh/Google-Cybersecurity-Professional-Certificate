# Triase Peringatan (Alert Triage)

## Analogi Triase di Rumah Sakit
Bayangkan departemen gawat darurat di sebuah rumah sakit yang menerima banyak pasien setiap hari. Tidak semua pasien dapat ditangani sekaligus karena sumber daya yang terbatas. Rumah sakit menggunakan proses **triase** (*triage*) untuk mengkategorikan pasien berdasarkan urgensi kondisi mereka. Pasien dengan kondisi mengancam jiwa (seperti serangan jantung) akan ditangani segera, sementara kondisi yang tidak mengancam jiwa (seperti jari patah) mungkin harus menunggu.

## Triase dalam Keamanan Siber
Konsep yang sama diterapkan dalam keamanan siber. Analis keamanan sering kali dibanjiri dengan ribuan peringatan (*alerts*) dalam satu hari. **Triase peringatan** adalah proses memprioritaskan insiden sesuai dengan tingkat kepentingan atau urgensinya sebelum dilakukan eskalasi.

Tidak semua insiden memiliki bobot yang sama. Insiden diurutkan berdasarkan ancaman yang ditimbulkannya terhadap **kerahasiaan, integritas, dan ketersediaan (CIA)** sistem.
* **Contoh Prioritas Tinggi:** Serangan *ransomware*. Ini membutuhkan respons segera karena dapat menyebabkan kerusakan finansial, reputasi, dan operasional yang masif.
* **Contoh Prioritas Rendah:** Karyawan yang menerima email *phishing* tetapi tidak mengklik tautan berbahaya.

## Kapan dan Bagaimana Triase Dilakukan?
Triase dimulai segera setelah insiden terdeteksi dan peringatan dikirim oleh alat pemantauan (seperti SIEM atau IDS). Proses triase umumnya mengikuti langkah-langkah berikut:

1. **Menerima dan Menilai Peringatan**: Langkah pertama adalah menentukan apakah peringatan tersebut adalah **positif palsu** (*false positive*) atau terkait dengan insiden yang sudah ada. Jika valid, peringatan akan diprioritaskan.
2. **Menetapkan Prioritas**: Berdasarkan kebijakan dan pedoman organisasi, tentukan tingkat urgensi peringatan. Tingkat prioritas ini akan menentukan bagaimana tim keamanan merespons.
3. **Menyelidiki dan Mengumpulkan Bukti**: Lakukan analisis mendalam terhadap peringatan dan kumpulkan bukti terkait, seperti log sistem. Pastikan analisis menyeluruh dilakukan agar keputusan yang diambil berbasis data, bukan asumsi.

## Pentingnya Konteks dalam Investigasi
Saat menyelidiki peringatan, analis harus menambahkan konteks untuk menghindari kesimpulan yang salah. Misalnya, jika ada peringatan "upaya login gagal", jangan langsung berasumsi itu serangan. Ajukan pertanyaan investigasi:
* Apakah ada sesuatu yang luar biasa dari peringatan ini?
* Apakah terjadi beberapa kali percobaan login gagal secara beruntun?
* Apakah login terjadi di luar jam kerja normal?
* Apakah login berasal dari luar jaringan atau lokasi yang tidak biasa?

Dengan menambahkan konteks ini, analis dapat membedakan antara kesalahan pengguna biasa dan aktivitas berbahaya yang sesungguhnya.

## Fase Containment, Eradication, dan Recovery
Dalam *Incident Response Lifecycle* (Siklus Hidup Respons Insiden), fase ketiga berfokus pada langkah-langkah praktis untuk menangani insiden yang sedang berlangsung. Fase ini mencakup tiga langkah utama yang sangat saling terkait: **Containment** (Penahanan), **Eradication** (Pemberantasan), dan **Recovery** (Pemulihan). 

Keberhasilan pada tahap penahanan akan mempermudah tahap pemberantasan, yang pada akhirnya memuluskan jalan untuk pemulihan. Secara strategis, fase ini terintegrasi langsung dengan fungsi inti dari **NIST Cybersecurity Framework**, yaitu *Respond* (Merespons) dan *Recover* (Memulihkan).

## Tiga Langkah Utama dalam Penanganan Insiden

### 1. Containment (Penahanan)
Setelah sebuah insiden berhasil dideteksi, langkah pertama yang harus dilakukan adalah membatasinya. *Containment* adalah tindakan untuk membatasi ruang lingkup dan mencegah kerusakan tambahan yang disebabkan oleh insiden tersebut. 

Strategi penahanan biasanya telah diuraikan secara rinci di dalam *incident response plan* (rencana respons insiden) dan akan berbeda tergantung pada jenis insiden yang dihadapi.
* **Contoh Tindakan:** Jika terjadi insiden *malware* pada satu komputer, strategi penahanan yang umum adalah mengisolasi sistem yang terdampak dengan cara memutuskannya dari jaringan. Tindakan ini mencegah *malware* menyebar ke komputer lain, sehingga membatasi kerusakan hanya pada satu sistem yang dikompromikan. Penahanan adalah langkah krusial pertama untuk mulai menghilangkan ancaman dari lingkungan.

### 2. Eradication (Pemberantasan)
Setelah insiden berhasil dikendalikan dan ditahan, tim keamanan akan bekerja untuk menghapus semua jejak insiden melalui tahap *eradication*. Tahap ini melibatkan penghapusan tuntas dan menyeluruh terhadap elemen-elemen insiden dari semua sistem yang terdampak.
* **Contoh Tindakan:** Melakukan pengujian kerentanan (*vulnerability testing*) dan menerapkan *patch* (tambalan) pada celah keamanan yang dieksploitasi oleh ancaman tersebut agar tidak bisa digunakan lagi.

### 3. Recovery (Pemulihan)
Langkah terakhir dalam fase ini adalah *recovery*, yaitu proses mengembalikan sistem yang terdampak kembali ke operasi normal. Sebuah insiden sering kali mengganggu operasional bisnis dan layanan utama, sehingga fokus utama di sini adalah memulihkan layanan tersebut secepat dan seaman mungkin.
* **Contoh Tindakan:** Melakukan *reimaging* (pencitraan ulang/pemasangan ulang sistem operasi) pada sistem yang terpengaruh, mengatur ulang (*reset*) kata sandi pengguna, serta menyesuaikan konfigurasi jaringan seperti memperbarui aturan *firewall* untuk mencegah terulangnya insiden yang sama.

## Sifat Siklus Hidup yang Berulang (Cyclical)
Penting untuk selalu diingat bahwa *Incident Response Lifecycle* bersifat **siklus (cyclical)**, bukan garis lurus. Dalam kenyataannya, beberapa insiden bisa terjadi secara bersamaan atau saling berkaitan satu sama lain. Oleh karena itu, setelah masuk ke tahap pemulihan, tim keamanan mungkin harus kembali ke fase-fase sebelumnya (seperti deteksi atau analisis) jika ditemukan bukti baru atau jika diperlukan penyelidikan tambahan.
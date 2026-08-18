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


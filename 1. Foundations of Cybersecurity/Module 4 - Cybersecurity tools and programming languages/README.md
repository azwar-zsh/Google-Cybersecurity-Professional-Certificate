# Module 4 - Cybersecurity tools and programming languages
Sebagai seorang analis keamanan tingkat pemula (*entry-level security analyst*), Anda akan memiliki berbagai alat (*toolkit*) untuk mengidentifikasi, menilai, dan mengurangi potensi risiko serta ancaman terhadap organisasi.

## Log
*   **Definisi:** Catatan peristiwa (*record of events*) yang terjadi di dalam sistem organisasi.
*   **Contoh:** Catatan aktivitas karyawan saat masuk (*login*) ke komputer atau saat mengakses layanan berbasis web.
*   **Fungsi:** Membantu profesional keamanan mengidentifikasi kerentanan (*vulnerabilities*) dan potensi pelanggaran keamanan (*security breaches*).


## Alat SIEM (Security Information and Event Management)
*   **Definisi:** Aplikasi yang mengumpulkan dan menganalisis data log secara *real-time* untuk memantau aktivitas penting dalam organisasi serta memberikan peringatan (*alerting*) untuk jenis risiko dan ancaman tertentu.
*   **Contoh Alat SIEM:**
    *   **Splunk Enterprise:** Platform analisis data berbasis *self-hosted* yang digunakan untuk menyimpan, menganalisis, dan mencari data log organisasi.
    *   **Google Chronicle:** Alat SIEM berbasis *cloud-native* yang memungkinkan penyimpanan, pencarian, dan analisis data keamanan dengan pembaruan fitur yang cepat.
*   **Peran Analis:** Menggunakan SIEM untuk menganalisis peristiwa yang difilter, mengenali pola insiden, dan secara proaktif mencari ancaman (*threat hunting*).

## Buku Pedoman (Playbook)
*   **Definisi:** Manual atau pedoman operasional terdokumentasi yang memberikan rincian tindakan terstruktur mengenai cara menangani tugas atau insiden keamanan dari awal hingga akhir.
*   **Fungsi:** Memandu analis mengenai cara merespons insiden keamanan (sebelum, selama, dan setelah insiden terjadi), tinjauan kepatuhan (*compliance review*), hingga manajemen akses (*access management*).

## Penganalisis Protokol Jaringan (Network Protocol Analyzer / Packet Sniffer)
*   **Definisi:** Alat yang dirancang untuk menangkap (*capture*) dan menganalisis lalu lintas data (*data traffic*) di dalam jaringan.
*   **Contoh Alat:**
    *   **tcpdump**
    *   **Wireshark**

## Pemrograman (Python & SQL) dan Sistem Operasi Linux

Selain alat seperti SIEM, buku pedoman (playbook), dan packet sniffer, analis keamanan juga menggunakan bahasa pemrograman dan sistem operasi untuk menyelesaikan berbagai tugas penting.

### Peran Pemrograman dalam Keamanan Siber
Pemrograman adalah proses membuat serangkaian instruksi khusus agar komputer menjalankan tugas tertentu.
*   **Otomatisasi & Efisiensi:** Membantu menyelesaikan proses dan tugas-tugas berulang dengan akurasi dan efisiensi tinggi.
*   **Mengurangi Risiko:** Meminimalkan risiko kesalahan manusia (*human error*) serta menghemat waktu kerja dibanding pengerjaan manual.


### Sistem Operasi Linux
*   **Definisi:** Sistem operasi *open-source* (tersedia untuk umum) yang mengandalkan antarmuka baris perintah (*command line interface*) sebagai antarmuka pengguna utamanya.
*   **Karakteristik:** Linux bukan bahasa pemrograman, melainkan sistem operasi yang memungkinkan eksekusi perintah berbasis teks antara pengguna dan sistem.
*   **Penggunaan oleh Analis:** Digunakan untuk memeriksa dan menganalisis berkas log (misalnya meninjau *error logs* saat menyelidiki lonjakan lalu lintas jaringan yang tidak wajar).

### Structured Query Language (SQL)
*   **Definisi:** Bahasa pemrograman yang digunakan untuk membuat, berinteraksi, dan meminta (*query*) informasi dari basis data (*database*).
*   **Fungsi Basis Data:** Kumpulan data/informasi yang terorganisir yang dapat memuat jutaan titik data.
*   **Penggunaan oleh Analis:** Analis tingkat pemula menggunakan SQL untuk menyaring (*filter*) jutaan titik data guna mengambil informasi atau data spesifik terkait insiden keamanan.

### Python
*   **Definisi:** Bahasa pemrograman serbaguna yang umum digunakan dalam dunia keamanan siber.
*   **Penggunaan oleh Analis:** Digunakan untuk mengotomatiskan tugas-tugas yang berulang, memakan waktu, serta membutuhkan tingkat akurasi dan detail yang tinggi.


# Glosarium Modul 4

*   **Antivirus software:** Program perangkat lunak yang digunakan untuk mencegah, mendeteksi, dan menghilangkan *malware* serta virus.
*   **Database:** Kumpulan informasi atau data yang terorganisir.
*   **Data point:** Suatu bagian atau potongan informasi spesifik.
*   **Intrusion detection system (IDS):** Aplikasi yang memantau aktivitas sistem dan memberikan peringatan atas potensi intrusi/penyusupan.
*   **Linux:** Sistem operasi sumber terbuka (*open-source*).
*   **Log:** Catatan peristiwa yang terjadi di dalam sistem organisasi.
*   **Network protocol analyzer (packet sniffer):** Alat yang dirancang untuk menangkap dan menganalisis lalu lintas data di dalam jaringan.
*   **Order of volatility:** Urutan yang menguraikan prioritas data yang harus diamankan/dilestarikan dari yang paling mudah hilang hingga yang paling bertahan lama.
*   **Programming:** Proses yang dapat digunakan untuk membuat serangkaian instruksi khusus bagi komputer untuk menjalankan tugas.
*   **Protecting and preserving evidence:** Proses penanganan bukti digital yang rapuh dan mudah menguap (*volatile*) secara tepat dan benar.
*   **Security information and event management (SIEM):** Aplikasi yang mengumpulkan dan menganalisis data log untuk memantau aktivitas penting dalam suatu organisasi.
*   **SQL (Structured Query Language):** Bahasa kueri yang digunakan untuk membuat, berinteraksi, dan meminta informasi dari basis data (*database*).

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Protect%20against%20threats%2C%20risks%2C%20and%20vulnerabilities/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 2 - Module 1 ➡️](../../2.%20Play%20It%20Safe%20-%20Manage%20Security%20Risks/Module%201%20-%20Security%20Domain/README.md)

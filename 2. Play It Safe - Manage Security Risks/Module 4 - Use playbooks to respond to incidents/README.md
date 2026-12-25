# Module 4 - Use playbooks to respond to incidents

Buku pedoman (*playbook*) adalah manual yang memberikan rincian tentang tindakan operasional apa pun serta mengklarifikasi alat apa yang harus digunakan dalam merespons insiden keamanan. Buku pedoman memastikan tindakan yang diambil konsisten, cepat, efisien, dan akurat, terlepas dari siapa personel yang menangani kasus tersebut.

Beberapa jenis buku pedoman meliputi pedoman untuk peringatan keamanan (*security alerts*), khusus tim (*team-specific*), tujuan khusus produk (*product-specific*), dan respons insiden (*incident response*).

### Respons Insiden (Incident Response)
Respons insiden adalah upaya cepat organisasi untuk mengidentifikasi serangan, menahan kerusakan, dan memperbaiki dampak atau efek dari pelanggaran keamanan.

### 6 Fase dalam Pedoman Respons Insiden

### Persiapan (Preparation)
*   Mempersiapkan organisasi untuk mengurangi kemungkinan, risiko, dan dampak insiden dengan mendokumentasikan prosedur, menetapkan rencana kepegawaian, dan mengedukasi pengguna.
*   Menetapkan dasar respons insiden yang sukses, termasuk membuat rencana dan prosedur yang menguraikan peran serta tanggung jawab setiap anggota tim keamanan.

### Deteksi dan Analisis (Detection and Analysis)
*   Mendeteksi dan menganalisis peristiwa menggunakan proses dan teknologi yang telah ditentukan.
*   Membantu analis keamanan memastikan apakah pelanggaran telah terjadi serta menganalisis perkiraan skala atau besarnya dampak insiden.

### Penahanan (Containment)
*   Mencegah kerusakan lebih lanjut dan mengurangi dampak langsung dari insiden keamanan.
*   Merupakan prioritas tinggi bagi organisasi untuk meminimalkan kerusakan serta mencegah risiko berkelanjutan terhadap aset dan data penting.

### Pemberantasan dan Pemulihan (Eradication and Recovery)
*   Menghilangkan seluruh artefak insiden dengan menghapus kode berbahaya (*malicious code*) dan mengatasi kerentanan.
*   Mengembalikan lingkungan yang terkena dampak ke keadaan aman dan operasional normal (dikenal juga sebagai pemulihan TI / *IT recovery*).

### Aktivitas Pasca-Insiden (Post-Incident Activity)
*   Mendokumentasikan insiden secara lengkap, memberikan laporan kepada pimpinan organisasi, dan menerapkan pelajaran yang dipetik (*lessons learned*) agar lebih siap menghadapi insiden di masa depan.
*   Melakukan analisis akar masalah (*root cause analysis*) jika diperlukan dan menerapkan pembaruan sistem guna meningkatkan postur keamanan secara menyeluruh.

### Koordinasi (Coordination)
*   Melaporkan insiden dan berbagi informasi di sepanjang proses respons insiden berdasarkan standar yang ditetapkan organisasi.
*   Memastikan organisasi memenuhi persyaratan kepatuhan (*compliance*) serta memungkinkan respons dan resolusi yang terkoordinasi secara baik.

### Integrasi SIEM dan Playbook
Alat SIEM mengumpulkan dan menganalisis data untuk mendeteksi ancaman serta menghasilkan peringatan (*alerts*). Saat analis keamanan menerima peringatan SIEM, mereka menggunakan buku pedoman yang sesuai untuk memandu alur proses respons secara terstruktur dan efisien.

## Jenis-Jenis Buku Pedoman (Types of Playbooks)

Buku pedoman (*playbooks*) sering kali mencakup insiden dan kerentanan spesifik, seperti *ransomware*, *vishing*, *Business Email Compromise* (BEC), serta jenis serangan lainnya. Meskipun pedoman respons insiden dan kerentanan sangat umum digunakan, organisasi juga mengembangkan berbagai jenis buku pedoman lainnya.

Setiap organisasi memiliki seperangkat alat pedoman, metodologi, protokol, dan prosedur yang berbeda untuk dipatuhi. Individu yang terlibat dalam setiap langkah respons juga bervariasi bergantung pada negara tempat organisasi beroperasi. Sebagai contoh, persyaratan pemberitahuan insiden dari hukum, regulasi pemerintah, dan standar kepatuhan memengaruhi isi buku pedoman, serta dapat berubah berdasarkan asal lokasi insiden dan jenis data yang terkena dampak.

### Pedoman Respons Insiden dan Kerentanan (Incident & Vulnerability Response Playbooks)

Pedoman respons insiden dan kerentanan umumnya digunakan oleh profesional keamanan siber tingkat pemula (*entry-level*). Pedoman ini dikembangkan berdasarkan sasaran yang digariskan dalam **rencana kelangsungan bisnis (*business continuity plan*)** organisasi. Rencana kelangsungan bisnis adalah jalur yang ditetapkan agar bisnis dapat pulih dan terus beroperasi secara normal meskipun terjadi gangguan seperti pelanggaran keamanan (*security breach*).

Kedua jenis buku pedoman ini memiliki kemiripan karena keduanya memuat daftar langkah yang telah ditentukan sebelumnya (*predefined*) dan selalu diperbarui untuk dijalankan saat merespons insiden.

### Manfaat dan Pentingnya Mengikuti Buku Pedoman:
*   **Kepatuhan Standar:** Memastikan profesional keamanan mematuhi standar hukum, regulasi, dan protokol organisasi.
*   **Meminimalkan Kesalahan:** Mengurangi kesalahan operasional (*minimize errors*) dan memastikan tindakan penting diselesaikan dalam jangka waktu tertentu.
*   **Menjaga Integritas Bukti Forensik:** Mengikuti prosedur sangat krusial saat menangani tugas forensik, karena kesalahan penanganan data dapat merusak data forensik dan membuatnya tidak dapat digunakan.
*   **Rasa Urgensi (*Sense of Urgency*):** Tingkat risiko bergantung pada potensi kerusakan aset organisasi (rumus dasar: risiko sebanding dengan kemungkinan terjadinya ancaman).

### Langkah-Langkah Umum dalam Pedoman Respons Insiden dan Kerentanan
*   **Preparation (Persiapan):** Mempersiapkan prosedur, kebijakan, dan sumber daya sebelum insiden terjadi.
*   **Detection (Deteksi):** Mengidentifikasi adanya tanda-tanda peristiwa atau anomali keamanan.
*   **Analysis (Analisis):** Menganalisis sifat, ruang lingkup, dan tingkat keparahan insiden.
*   **Containment (Penahanan):** Mengisolasi dan membatasi penyebaran insiden untuk mencegah kerusakan lebih lanjut.
*   **Eradication (Pemberantasan):** Menghapus ancaman, artefak berbahaya, dan memulihkan kerentanan yang ada.
*   **Recovery from an incident (Pemulihan):** Mengembalikan sistem dan layanan ke kondisi operasi normal.
*   **Post-Incident Activities (Aktivitas Pasca-Insiden):** Mendokumentasikan investigasi dan menarik pelajaran (*lessons learned*).
*   **Coordination (Koordinasi):** Mengoordinasikan seluruh upaya dan komunikasi selama tahap investigasi serta respons berlangsung.

# Penanganan Peringatan SIEM Menggunakan Buku Pedoman (Playbook)

Alat SIEM dan buku pedoman (*playbook*) bekerja bersama untuk mengurangi ancaman, risiko, dan kerentanan organisasi. Pedoman respons insiden membantu profesional keamanan memitigasi masalah dengan rasa urgensi yang tinggi, menjaga akurasi, memberikan struktur kerja, memastikan kepatuhan (*compliance*), serta menguraikan proses komunikasi dan dokumentasi.

Organisasi dapat memiliki buku pedoman khusus untuk berbagai jenis serangan spesifik, seperti *ransomware*, *malware*, hingga *Distributed Denial of Service* (DDoS).

## Langkah-Langkah Buku Pedoman Saat Mengatasi Peringatan SIEM

### Menilai Peringatan (*Assess the Alert*)
*   Menentukan apakah peringatan tersebut benar-benar valid (*true positive*) dengan mengidentifikasi penyebab peringatan dihasilkan oleh SIEM.
*   Proses ini dilakukan dengan menganalisis data log dan metrik terkait.

### Menahan Insiden (*Containment*)
*   Menggunakan tindakan dan alat tertentu untuk menahan penyebaran ancaman serta mengurangi kerusakan lebih lanjut.
*   *Contoh:* Mengisolasi atau memutuskan koneksi sistem jaringan yang terinfeksi agar malware tidak menyebar ke bagian jaringan lainnya.

### Pemberantasan dan Pemulihan (*Eradication & Recovery*)
*   Menghilangkan seluruh jejak atau artefak insiden dan mengembalikan sistem yang terkena dampak ke kondisi operasi normal.
*   *Contoh:* Memulihkan sistem operasi yang terdampak dan mengembalikan data menggunakan salinan cadangan yang bersih (*clean backup*) yang dibuat sebelum terjadinya insiden malware.

### Aktivitas Pasca-Insiden dan Koordinasi (*Post-Incident Activities & Coordination*)
*   Menyusun laporan akhir untuk mengomunikasikan detail insiden keamanan kepada para pemangku kepentingan (*stakeholders*).
*   Melaporkan insiden kepada pihak berwenang atau penegak hukum yang sesuai (seperti FBI atau lembaga penyelidik kejahatan siber lainnya).

## Karakteristik Buku Pedoman
*   **Proses yang Konsisten:** Menyediakan panduan langkah demi langkah yang seragam bagi tim keamanan.
*   **Dokumen Hidup (*Living Document*):** Buku pedoman terus diperbarui, dimodifikasi, dan ditingkatkan seiring munculnya ancaman baru serta hasil evaluasi (*lessons learned*) dari insiden keamanan masa lalu demi memperkuat postur keamanan organisasi.

## Penggunaan Playbook bersama Alat SIEM dan SOAR

Buku pedoman (*playbooks*) digunakan oleh tim keamanan siber saat terjadi insiden untuk memastikan serangkaian tindakan yang konsisten dijalankan sesuai prosedur yang telah ditentukan, terlepas dari siapa personel yang menangani kasus tersebut.
*Playbooks* bisa sangat terperinci dan dapat memuat diagram alur (*flow charts*) serta tabel untuk memperjelas tindakan apa yang harus diambil dan urutan pelaksanaannya. *Playbooks* juga digunakan untuk prosedur pemulihan saat terjadi serangan *ransomware*. Berbagai jenis insiden keamanan memiliki buku pedoman masing-masing yang merinci siapa yang harus bertindak, tindakan apa yang diambil, dan kapan tindakan tersebut dilakukan.

## Playbook dan Alat SIEM
*Playbooks* umumnya digunakan berdampingan dengan alat SIEM (*Security Information and Event Management*).
*   **Contoh Interaksi:** Jika perilaku pengguna yang tidak biasa (*unusual user behavior*) ditandai oleh alat SIEM, *playbook* menyediakan instruksi langkah demi langkah bagi analis tentang cara mengatasi masalah tersebut.


## Playbook dan Alat SOAR
*Playbooks* juga digunakan bersama alat SOAR (*Security Orchestration, Automation, and Response*).
*   **Definisi & Fungsi SOAR:** SOAR mirip dengan SIEM dalam hal pemantauan ancaman (*threat monitoring*). SOAR adalah perangkat lunak yang digunakan untuk mengotomatiskan tugas-tugas repetitif yang dihasilkan oleh alat seperti SIEM atau *Managed Detection and Response* (MDR).
*   **Contoh Otomatisasi:** Jika seorang pengguna mencoba masuk (*login*) ke komputer terlalu sering dengan kata sandi yang salah, sistem SOAR akan secara otomatis memblokir akun tersebut untuk menghentikan potensi intrusi.
*   **Peran Analis:** Setelah tindakan otomatisasi dijalankan oleh SOAR, analis merujuk pada *playbook* untuk mengambil langkah-langkah lanjutan guna menyelesaikan masalah tersebut.

# Glosarium Modul 4

*   **Incident response:** Upaya cepat suatu organisasi untuk mengidentifikasi serangan, menahan kerusakan, dan memulihkan/memperbaiki dampak dari pelanggaran keamanan.
*   **Playbook:** Buku panduan atau manual yang memberikan perincian mengenai tindakan operasional apa pun.

---

[⬅️ Sebelumnya: Module 3](../Module%203%20-%20Introductin%20to%20Cybersecurity%20Tools/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Course 3 - Module 1 ➡️](../../3.%20Connect%20and%20Protect%20Networks%20and%20Network%20Security/Module%201%20-%20Network%20architecture/README.md)

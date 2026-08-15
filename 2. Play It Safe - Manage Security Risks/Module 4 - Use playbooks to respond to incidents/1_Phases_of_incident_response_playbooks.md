# Buku Pedoman Respons Insiden (Incident Response Playbook)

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
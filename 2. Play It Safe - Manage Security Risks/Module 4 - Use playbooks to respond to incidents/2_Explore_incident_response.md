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
# Eskalasi Insiden Keamanan

## Apa itu Eskalasi Insiden?
**Eskalasi insiden keamanan** adalah proses mengidentifikasi potensi insiden keamanan, melakukan *triaging*, dan (jika sesuai) menyerahkannya kepada anggota tim atau departemen yang lebih berpengalaman. Penting untuk dipahami bahwa tidak setiap insiden perlu ditingkatkan. 

Sebagai analis tingkat pemula (*entry-level*), kemungkinan besar Anda tidak akan menangani insiden keamanan secara independen. Namun, Anda memegang peranan krusial untuk mengetahui cara mengevaluasi situasi dan meningkatkan insiden ke individu atau tim yang tepat bila diperlukan.

## Keterampilan Kunci untuk Eskalasi
Ada dua keterampilan utama yang akan membantu Anda mengidentifikasi insiden keamanan yang perlu ditingkatkan:
* **Perhatian terhadap detail (*Attention to detail*)**: Membantu Anda dengan cepat mengenali kejanggalan atau anomali pada jaringan maupun sistem organisasi.
* **Kemampuan mengikuti pedoman**: Memahami dan mengikuti proses atau kebijakan eskalasi organisasi agar masalah dapat dilaporkan dan ditangani dengan cara yang benar.

## Peran dalam Organisasi dan Dampak Eskalasi
Dalam organisasi yang lebih besar, tim keamanan terdiri dari berbagai tingkatan dan fungsi, mulai dari **CISO (Chief Information Security Officer)**, tim teknik, tim hubungan masyarakat, hingga tim hukum. Peran masing-masing anggota tim akan bergantung pada sifat dan ruang lingkup insiden yang terjadi.

Sebagai analis *entry-level*, Anda ibarat langkah pertama dalam sebuah jalur perakitan (*assembly line*). Jika langkah awal dilakukan secara tidak benar atau terlewat sama sekali, langkah-langkah selanjutnya akan terdampak negatif. Keputusan Anda untuk segera melaporkan masalah sangat penting karena insiden kecil yang diabaikan terlalu lama dapat berkembang menjadi masalah besar yang merugikan finansial, membocorkan data pelanggan sensitif, atau merusak reputasi perusahaan.

## Hukum Notifikasi Pelanggaran (*Breach Notification Laws*)
Banyak negara memiliki undang-undang notifikasi pelanggaran. Hukum ini mewajibkan perusahaan dan entitas pemerintah untuk memberi tahu individu atau pihak terkait jika terjadi pelanggaran keamanan yang melibatkan **PII (Personally Identifiable Information)**. 

PII mencakup informasi sensitif seperti:
* Nomor identitas pribadi (misalnya nomor jaminan sosial atau nomor SIM).
* Rekam medis.
* Alamat pribadi.
* Informasi pelanggan sensitif lainnya.

Sebagai analis keamanan, Anda perlu menyadari keberadaan berbagai hukum keamanan ini, terutama karena peraturan tersebut sering diperbarui secara berkala.

## Masalah Keamanan Tingkat Rendah (*Low-Level Security Issues*)
Masalah keamanan tingkat rendah adalah risiko keamanan yang tidak mengakibatkan paparan PII. Contoh umum meliputi:
* Karyawan memiliki satu kali upaya *login* yang gagal pada akunnya.
* Karyawan mengunduh perangkat lunak (*software*) yang tidak disetujui ke laptop kerja.

Meskipun masalah ini tidak dianggap sebagai tantangan keamanan yang signifikan, mereka **harus tetap diinvestigasi** lebih lanjut untuk memastikan apakah perlu dieskalasi. Konteks sangat penting di sini; misalnya, salah memasukkan kata sandi dua hingga tiga kali mungkin wajar, tetapi jika terjadi 15 kali dalam 30 menit, itu bisa menjadi indikasi serangan *brute-force*. 

Selain itu, mengunduh *game* atau *software* dari internet yang ternyata terinfeksi **malware** (perangkat lunak yang dirancang untuk merusak) dapat membawa dampak serius. Jika malware masuk ke jaringan organisasi, hal itu dapat menyebabkan kerugian finansial dan hilangnya kepercayaan pelanggan.

## Proses Eskalasi
Setiap perusahaan memiliki protokol, prosedur, dan kebijakan eskalasi yang unik. Kebijakan ini biasanya merinci:
* Siapa yang harus diberi tahu ketika peringatan keamanan (*security alert*) diterima.
* Siapa yang harus dihubungi jika penanggung jawab pertama tidak tersedia.
* Metode spesifik untuk melakukan eskalasi, apakah melalui meja IT (*IT desk*), alat manajemen insiden, atau komunikasi langsung antar anggota tim keamanan.
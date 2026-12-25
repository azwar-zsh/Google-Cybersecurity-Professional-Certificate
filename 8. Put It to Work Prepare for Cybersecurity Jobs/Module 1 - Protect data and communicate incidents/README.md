# Module 1 - Protect data and communicate incidents

## Membangun *Security Mindset* (Pola Pikir Keamanan)
Sepanjang karir di bidang keamanan siber, memiliki ***security mindset*** adalah fondasi yang sangat krusial. *Security mindset* adalah kemampuan untuk mengevaluasi risiko serta terus-menerus mencari dan mengidentifikasi potensi atau pelanggaran aktual pada sistem, aplikasi, maupun data. 

Pola pikir ini tidak hanya menuntut Anda untuk mengetahui *apa* yang Anda bela, tetapi juga *siapa* atau *aset apa* yang Anda lindungi dari berbagai ancaman, risiko, dan kerentanan. Sebagai contoh, serangan *social engineering* seperti *phishing* dirancang untuk membahayakan aset organisasi demi mendapatkan akses ke informasi sensitif. Dengan *security mindset*, Anda akan terbiasa untuk selalu mengikuti perkembangan ancaman terbaru, yang pada gilirannya dapat memunculkan ide-ide baru untuk melindungi data perusahaan.

Sebagai profesional keamanan, tingkat kewaspadaan Anda harus selalu tinggi. Anda harus menanamkan pemikiran bahwa **"setiap klik mouse berpotensi menyebabkan pelanggaran keamanan."** Kewaspadaan ini membantu Anda mempersiapkan skenario terburuk, bahkan jika skenario tersebut tidak pernah terjadi. 

Pola pikir ini memungkinkan analis, baik tingkat pemula maupun lanjut, untuk melindungi berbagai tingkatan aset mulai dari aset tingkat rendah seperti jaringan WiFi tamu, hingga aset yang sangat kritis seperti kekayaan intelektual (*intellectual property*), rahasia dagang, *PII (Personally Identifiable Information)*, dan informasi keuangan. Memiliki *security mindset* yang kuat juga akan menjadi nilai tambah yang membedakan Anda dari kandidat lain saat wawancara kerja.

## Klasifikasi Data (*Data Classification*)
Untuk melindungi operasi bisnis dan aset organisasi dari ancaman siber, profesional keamanan harus mengelompokkan data ke dalam beberapa klasifikasi. Klasifikasi ini membantu menentukan tingkat perlindungan yang tepat untuk setiap jenis data. Berikut adalah empat jenis klasifikasi data yang paling umum:

**1. *Public Data* (Data Publik)**
Ini adalah data yang sudah dapat diakses oleh publik dan menimbulkan risiko yang sangat minim bagi organisasi jika dilihat atau dibagikan oleh orang lain. Meskipun terbuka, data ini tetap memerlukan langkah-langkah keamanan dasar untuk melindunginya dari potensi ancaman. Contohnya meliputi siaran pers, deskripsi pekerjaan, dan materi pemasaran.

**2. *Private Data* (Data Privat)**
Klasifikasi ini memiliki tingkat keamanan yang lebih tinggi. Data privat adalah informasi yang harus dijaga dari jangkauan publik. Jika seseorang mendapatkan akses tidak sah ke data ini, hal tersebut berpotensi menimbulkan risiko serius bagi organisasi. Contohnya mencakup alamat email perusahaan, nomor identifikasi karyawan, dan data penelitian organisasi.

**3. *Sensitive Data* (Data Sensitif)**
Informasi ini harus dilindungi dari siapa pun yang tidak memiliki akses resmi. Akses tidak sah ke data sensitif dapat menyebabkan kerusakan signifikan pada keuangan dan reputasi organisasi. Kategori ini mencakup *PII (Personally Identifiable Information)*, *SPII (Sensitive PII)*, dan *PHI (Protected Health Information)*. Contoh nyatanya adalah nomor rekening bank, *username* dan *password*, nomor jaminan sosial, nomor paspor, dan rekam medis.

**4. *Confidential Data* (Data Rahasia)**
Jenis data ini sangat penting untuk kelangsungan operasi bisnis organisasi dan biasanya memiliki batasan ketat mengenai siapa saja yang boleh mengaksesnya. Akses ke data rahasia sering kali mengharuskan penandatanganan **NDA (*Non-Disclosure Agreement*)**, yaitu kontrak hukum yang mengikat dua pihak atau lebih untuk melindungi kerahasiaan informasi. Contohnya meliputi informasi proprietari seperti rahasia dagang, catatan keuangan, dan data pemerintah yang sensitif.

## Klasifikasi Aset (*Asset Classification*)
Klasifikasi aset adalah proses pelabelan aset berdasarkan tingkat sensitivitas dan kepentingannya bagi organisasi. Rentang klasifikasi ini dibagi dari aset tingkat rendah (*low-level*) hingga tingkat tinggi (*high-level*):

* **Aset Tingkat Rendah (*Low-level assets*)**: Aset ini biasanya berupa *public data* yang sudah tersedia untuk publik. Jika dikompromikan, aset ini tidak akan memberikan dampak negatif yang berarti bagi organisasi. Contoh aset tingkat rendah adalah alamat situs web perusahaan.
* **Aset Tingkat Tinggi (*High-level assets*)**: Aset ini mencakup *sensitive data* dan *confidential data*. Kebocoran data ini ke publik dapat memberikan dampak negatif yang sangat signifikan, yang berujung pada hilangnya keunggulan kompetitif perusahaan, rusaknya reputasi, dan hilangnya kepercayaan pelanggan. Contoh aset tingkat tinggi adalah email internal perusahaan yang membahas rahasia dagang.

Dengan memahami klasifikasi data dan aset ini, Anda dapat lebih mudah menentukan prioritas insiden dan strategi pertahanan yang tepat saat menghadapi ancaman siber di dunia nyata.

# Perlindungan Aset, Kolaborasi, dan Perencanaan Pemulihan

## Dampak Insiden dan Pentingnya Kolaborasi
Insiden keamanan dapat memberikan dampak yang sangat besar terhadap data dan aset penting organisasi. Jika data dan aset berhasil dikompromikan, organisasi dapat menghadapi kesulitan finansial, denda regulasi, hingga hilangnya kredibilitas di mata pelanggan atau mitra bisnis di industri yang sama. Oleh karena itu, peran profesional keamanan dalam melindungi aset perusahaan sangatlah krusial.

Menariknya, keamanan siber adalah bidang yang sangat kolaboratif; tidak ada profesional keamanan yang bisa bekerja sendirian. Berbagai individu di seluruh organisasi memiliki kepentingan (*stakeholders*) terhadap fungsi keamanan yang berbeda-beda. Beberapa anggota tim mungkin berfokus melindungi data finansial yang sensitif, yang lain menjaga keamanan *username* dan *password*, ada yang mengamankan vendor pihak ketiga, dan ada pula yang berfokus pada perlindungan *PII (Personally Identifiable Information)* karyawan. Memahami bahwa aset yang Anda lindungi memengaruhi berbagai tingkat organisasi adalah bagian besar dari membangun *security mindset* yang kuat.

## Menjaga Kepercayaan Pelanggan dan Eskalasi Masalah
Salah satu perhatian terpenting bagi organisasi adalah perlindungan data pelanggan. Pelanggan mempercayakan data mereka seperti nomor kartu kredit, nomor jaminan sosial, email, dan kata sandi kepada organisasi dengan harapan akan selalu dilindungi. Sebagai profesional keamanan, Anda harus menangani data sensitif ini dengan sangat hati-hati dan memperhatikan detail terkecil untuk mencegah pelanggaran data (*data breach*).

Dalam pekerjaan sehari-hari, lebih baik selalu bertindak preventif (*better safe than sorry*). Ini berarti Anda harus peka terhadap detail dan tidak ragu untuk melakukan eskalasi masalah kepada atasan atau tim yang sesuai. Ingatlah bahwa tidak ada masalah yang terlalu kecil atau terlalu besar untuk dilaporkan:
* **Contoh masalah yang tampak kecil:** Karyawan menginstal aplikasi di perangkat kerja tanpa izin dari *help desk*. Hal ini harus dieskalasi karena aplikasi tersebut bisa saja memiliki kerentanan yang mengancam keamanan organisasi.
* **Contoh masalah besar:** Menemukan kode berbahaya (*malicious code*) yang dieksekusi di dalam log sistem. Hal ini dapat menyebabkan *downtime* operasional, kerugian finansial yang parah, atau hilangnya aset tingkat tinggi.

Jika Anda tidak yakin dengan dampak potensial dari suatu peristiwa (*event*), selalu berhati-hati dan laporkan. Keputusan yang Anda buat tidak hanya memengaruhi perusahaan, tetapi juga pelanggan dan anggota tim di seluruh organisasi.

## Persiapan Menghadapi Insiden: BCP dan DRP
Meskipun tim keamanan telah bekerja keras, terkadang insiden tetap terjadi. Untuk meminimalkan dampaknya terhadap operasi bisnis, organisasi perlu membuat perencanaan yang matang. Proses persiapan ini umumnya terdiri dari empat langkah berurutan:
1. **Identifikasi aset** yang harus dilindungi di dalam organisasi.
2. **Menentukan potensi ancaman** yang dapat berdampak negatif pada aset tersebut.
3. **Menerapkan alat dan proses** untuk mendeteksi ancaman terhadap aset.
4. **Membuat rencana kelangsungan bisnis dan pemulihan bencana** (biasanya dibuat oleh tim IT atau fungsi bisnis yang relevan).

### Business Continuity Plan (BCP)
*Business Continuity Plan* (Rencana Kelangsungan Bisnis) adalah dokumen yang menguraikan prosedur untuk mempertahankan operasi bisnis selama dan setelah terjadinya gangguan signifikan. Rencana ini dibuat bersamaan dengan rencana pemulihan bencana untuk meminimalkan kerusakan akibat serangan yang berhasil menembus pertahanan. 

Ada empat langkah esensial dalam menyusun BCP:
* **Melakukan analisis dampak bisnis (*Business Impact Analysis*)**: Berfokus pada evaluasi kemungkinan efek yang ditimbulkan jika fungsi-fungsi bisnis terganggu.
* **Mengidentifikasi, mendokumentasikan, dan menerapkan langkah pemulihan**: Membuat langkah-langkah yang dapat ditindaklanjuti (*actionable steps*) untuk merespons peristiwa keamanan dan memulihkan fungsi bisnis yang kritis.
* **Mengorganisir tim kelangsungan bisnis**: Mengumpulkan anggota dari berbagai departemen (seperti *cybersecurity*, IT, HR, komunikasi, dan operasional) untuk bersiap mengeksekusi rencana jika dibutuhkan.
* **Melakukan pelatihan untuk tim**: Mempertimbangkan berbagai skenario risiko dan bersiap menghadapi ancaman keamanan melalui latihan simulasi.

### Disaster Recovery Plan (DRP)
*Disaster Recovery Plan* (Rencana Pemulihan Bencana) memungkinkan tim keamanan untuk menguraikan langkah-langkah teknis yang diperlukan guna meminimalkan dampak insiden keamanan (misalnya, serangan *ransomware* yang menghentikan tim manufaktur mengakses data tertentu) serta membantu menyelesaikan ancaman tersebut. 

Langkah-langkah dalam membuat dan menerapkan DRP biasanya meliputi:
* Menerapkan strategi pemulihan untuk memulihkan perangkat lunak (*software*).
* Menerapkan strategi pemulihan untuk mengembalikan fungsionalitas perangkat keras (*hardware*).
* Mengidentifikasi aplikasi dan data yang mungkin terdampak setelah insiden keamanan terjadi.

# Glosarium Modul 1

* **Business continuity plan (BCP)**: Dokumen yang menguraikan prosedur untuk mempertahankan operasi bisnis selama dan setelah terjadinya gangguan signifikan. Tujuannya adalah memastikan bisnis tetap bisa berjalan meskipun ada insiden.
* **Confidential data (Data rahasia)**: Data yang sangat penting untuk kelangsungan operasi bisnis organisasi dan biasanya memiliki batasan ketat mengenai siapa saja yang boleh mengaksesnya. Akses sering kali mengharuskan penandatanganan NDA (*Non-Disclosure Agreement*).
* **Disaster recovery plan (Rencana pemulihan bencana)**: Rencana yang memungkinkan tim keamanan organisasi menguraikan langkah-langkah yang diperlukan untuk meminimalkan dampak dari sebuah insiden keamanan dan membantu menyelesaikan ancaman tersebut.
* **Private data (Data privat)**: Informasi yang harus dijaga dari jangkauan publik. Jika seseorang mendapatkan akses tidak sah ke data ini, hal tersebut berpotensi menimbulkan risiko serius bagi organisasi.
* **Public data (Data publik)**: Data yang sudah dapat diakses oleh publik dan menimbulkan risiko yang sangat minim bagi organisasi jika dilihat atau dibagikan oleh orang lain. Meskipun terbuka, data ini tetap memerlukan langkah keamanan dasar.
* **Security mindset (Pola pikir keamanan)**: Kemampuan untuk mengevaluasi risiko serta terus-menerus mencari dan mengidentifikasi potensi atau pelanggaran aktual pada sistem, aplikasi, maupun data.
* **Sensitive data (Data sensitif)**: Jenis data yang harus dilindungi dari siapa pun yang tidak memiliki akses resmi. Kategori ini mencakup *PII (Personally Identifiable Information)*, *SPII (Sensitive PII)*, dan *PHI (Protected Health Information)*.

---

[⬅️ Sebelumnya: Course 7 - Module 4](../../7.%20Automate%20Cybersecurity%20Tasks%20with%20Python/Module%204%20-%20Python%20in%20practice/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 2 ➡️](../Module%202%20-%20Escalate%20incidents/README.md)

# Module 2 - Escalate incidents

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

# Klasifikasi Insiden dan Peran dalam Eskalasi

## Jenis-Jenis Klasifikasi Insiden
Sebagai anggota tim keamanan organisasi, Anda akan menghadapi berbagai jenis insiden saat bekerja. Memahami apa saja jenis insiden tersebut dan bagaimana cara meningkatkannya (*escalate*) adalah keterampilan yang sangat penting. Ada tiga jenis klasifikasi insiden utama yang perlu diperhatikan:

### Infeksi Malware
Infeksi *malware* adalah jenis insiden yang terjadi ketika perangkat lunak berbahaya yang dirancang untuk mengganggu sistem berhasil menyusup ke komputer atau jaringan organisasi. Infeksi ini dapat datang dalam berbagai bentuk, mulai dari yang sederhana hingga yang sangat kompleks.

Contoh infeksi *malware* yang relatif sederhana adalah serangan *phishing*, sedangkan serangan *ransomware* dianggap jauh lebih kompleks. Dampak dari infeksi *malware* bisa sangat merugikan; jaringan sistem dapat berjalan dengan kecepatan yang sangat lambat, atau penyerang bahkan dapat mencegah organisasi mengakses data penting mereka kecuali organisasi membayar uang tebusan untuk membuka kunci data tersebut. Jenis insiden ini sangat berdampak karena banyaknya data sensitif yang disimpan di jaringan dan komputer organisasi.

### Akses Tidak Sah (Unauthorized Access)
Akses tidak sah adalah jenis insiden yang terjadi ketika seseorang memperoleh akses digital atau fisik ke sistem atau aplikasi tanpa izin. Salah satu metode umum yang digunakan penyerang untuk mendapatkan akses tidak sah adalah serangan *brute force*, yaitu teknik coba-coba (*trial-and-error*) untuk mengkompromikan kata sandi, kredensial *login*, atau kunci enkripsi.

Semua insiden akses tidak sah penting untuk ditingkatkan. Namun, tingkat urgensi eskalasinya bergantung pada seberapa penting sistem tersebut terhadap operasi bisnis organisasi. Semakin kritis sistemnya terhadap jalannya bisnis, semakin mendesak pula eskalasinya.

### Penggunaan Tidak Tepat (Inappropriate Use)
Penggunaan tidak tepat adalah jenis insiden yang terjadi ketika karyawan organisasi melanggar kebijakan penggunaan yang dapat diterima (*acceptable use policy*). Jenis insiden ini bisa sedikit rumit karena ada dua kemungkinan:

* **Tidak disengaja**: Misalnya, karyawan mencoba mengakses lisensi perangkat lunak untuk penggunaan pribadi atau menggunakan sistem perusahaan untuk mengakses data teman/rekan kerja tanpa menyadari bahwa mereka melanggar kebijakan. Hal ini juga bisa terjadi jika kebijakan tidak didefinisikan dengan benar atau tidak dikomunikasikan dengan baik kepada karyawan.
* **Disengaja**: Karyawan secara sadar melanggar kebijakan untuk tujuan tertentu.

Menentukan apakah insiden penggunaan tidak tepat itu disengaja atau tidak bisa menjadi keputusan yang sulit. Oleh karena itu, insiden jenis ini **harus selalu ditingkatkan ke supervisor** agar dapat dievaluasi lebih lanjut.

## Peran dan Tanggung Jawab dalam Eskalasi
Dalam proses eskalasi insiden, terdapat berbagai peran tim yang terlibat. Perlu diingat bahwa tidak semua organisasi sama; beberapa peran dan tanggung jawab mungkin menggunakan terminologi atau definisi yang berbeda. Berikut adalah peran-peran utama yang umum ditemui:

### Data Owners (Pemilik Data)
*Data owner* adalah orang yang memutuskan siapa yang dapat mengakses, mengedit, menggunakan, atau menghancurkan informasi mereka. Mereka memiliki kontrol administratif atas perangkat keras atau perangkat lunak informasi tertentu dan bertanggung jawab atas klasifikasi, perlindungan, akses, serta penggunaan data perusahaan. 
* **Kapan dieskalasi ke mereka?** Misalnya, ketika seorang karyawan mendapatkan akses tidak sah ke perangkat lunak yang sebenarnya tidak mereka butuhkan untuk bekerja, insiden tersebut akan ditingkatkan ke *data owner* dari perangkat lunak tersebut.

### Data Controllers (Pengendali Data)
*Data controllers* menentukan prosedur dan tujuan untuk memproses data. Peran ini sebagian besar berfokus pada pengumpulan informasi pribadi pelanggan dan menentukan bagaimana data tersebut digunakan. Mereka juga memastikan bahwa data digunakan, disimpan, dan diproses sesuai dengan peraturan keamanan dan privasi yang relevan.
* **Kapan dieskalasi ke mereka?** Jika informasi pelanggan yang sensitif berisiko terkena dampak, insiden tersebut akan ditingkatkan ke *data controllers*.

### Data Processors (Pemroses Data)
*Data processors* melapor langsung ke *data controller* dan bertanggung jawab untuk memproses data atas nama *data controller*. Pemroses data biasanya merupakan vendor pihak ketiga dan sering kali bertugas mengimplementasikan langkah-langkah keamanan untuk membantu melindungi data.
* **Kapan dieskalasi ke mereka?** Masalah pemrosesan data biasanya ditingkatkan ke individu yang mengawasi organisasi pihak ketiga yang bertanggung jawab atas pemrosesan data tersebut.

### Data Custodians (Wali Data)
*Data custodians* bertugas memberikan dan mencabut akses ke perangkat lunak atau perangkat keras. Tanggung jawab mereka meliputi:
* Mengimplementasikan kontrol keamanan untuk data yang mereka kelola.
* Memberikan dan mencabut akses ke data tersebut.
* Membuat kebijakan mengenai bagaimana data disimpan dan ditransmisikan.
* Memberikan saran tentang potensi ancaman terhadap data.
* Memantau data secara berkala.
* **Kapan mereka diberi tahu?** *Data custodians* akan diberi tahu ketika kontrol keamanan data perlu diperkuat atau telah dikompromikan.

### Data Protection Officers (DPOs)
*Data Protection Officers* bertanggung jawab untuk memantau kepatuhan internal terhadap prosedur perlindungan data organisasi. Mereka memberikan saran kepada tim keamanan mengenai kewajiban yang dipersyaratkan oleh standar dan prosedur perlindungan data organisasi, serta melakukan penilaian untuk menentukan apakah langkah-langkah keamanan yang ada sudah melindungi data dengan baik.
* **Kapan mereka diberi tahu?** DPOs akan diberi tahu ketika standar atau protokol yang telah ditetapkan dilanggar.

# Dampak Eskalasi dan Kebijakan Eskalasi

## Dampak Insiden yang Tidak Dieskalasi
Apa yang terjadi jika sebuah insiden tidak ditingkatkan (*escalated*) dalam waktu yang lama? Bahkan insiden terkecil sekalipun dapat memiliki dampak besar terhadap organisasi jika tidak diperhatikan.

Bayangkan skenario ini: Anda melihat aktivitas log yang tidak biasa di aplikasi yang baru-baru ini dilarang dari organisasi. Anda mencatatnya untuk dilaporkan nanti, tetapi lupa dan tidak pernah menyebutkannya. Seminggu kemudian, terjadi pelanggaran data (*data breach*) yang berdampak pada salah satu lokasi manufaktur organisasi. Semua operasi di lokasi tersebut tertunda, menyebabkan perusahaan kehilangan uang dan waktu yang berharga. Setelah diselidiki, ternyata pelanggaran tersebut bermula dari aktivitas mencurigakan di aplikasi terlarang yang Anda lihat sebelumnya. Pelajaran dari skenario ini adalah insiden sederhana dapat berkembang menjadi masalah yang jauh lebih besar jika tidak ditingkatkan dengan benar.

Tingkat kekritisan (*criticality*) insiden juga bisa berubah. Awalnya, insiden mungkin ditingkatkan dengan tingkat kritisitas menengah jika analis belum memiliki informasi yang cukup untuk menentukan jumlah kerusakan. Namun, setelah ditinjau oleh penangan insiden yang berpengalaman, tingkat tersebut dapat dinaikkan menjadi tinggi atau diturunkan menjadi rendah.

## Menentukan Urgensi Berdasarkan Aset
Cara terbaik untuk menentukan urgensi sebuah insiden keamanan adalah dengan melihat **aset** yang terdampak oleh insiden tersebut.

* **Insiden tingkat rendah**: Misalnya, karyawan yang lupa kata sandi dan gagal login berulang kali. Insiden ini perlu ditangani, tetapi dampaknya kemungkinan minimal.
* **Insiden tingkat tinggi**: Misalnya, penyerang mendapatkan akses tidak sah ke aplikasi manufaktur atau *database* yang menyimpan *PII (Personally Identifiable Information)*. Dampaknya jauh lebih besar karena penyerang dapat mengganggu proses bisnis atau mengekspos data pelanggan pribadi.

## Kebijakan Eskalasi (*Escalation Policy*)
Setiap organisasi memiliki prosesnya sendiri untuk menangani insiden keamanan, yang dikenal sebagai **kebijakan eskalasi**. Kebijakan ini adalah serangkaian tindakan yang menguraikan siapa yang harus diberi tahu ketika peringatan insiden terjadi dan bagaimana insiden tersebut harus ditangani.

Di tempat kerja, tantangan tak terduga bisa terjadi, misalnya jika atasan langsung Anda sedang berada di luar kantor. Insiden tetap perlu ditingkatkan ke seseorang. Oleh karena itu, memahami kebijakan eskalasi organisasi Anda sangatlah penting. Anda tidak perlu menghafalnya, tetapi sebaiknya **simpan atau tandai (bookmark)** kebijakan tersebut di perangkat kerja Anda agar selalu dapat diakses saat dibutuhkan.

Perhatian terhadap detail sangat penting. Detail kecil dalam kebijakan dapat menjadi pembeda antara meningkatkan insiden ke orang yang benar atau salah, serta membantu Anda memprioritaskan urgensi insiden.

## Peran Anda dan Pengambilan Keputusan
Keamanan adalah lingkungan yang serba cepat (*fast-paced*) di mana aktor jahat terus mencoba mengkompromikan sistem dan data organisasi. Keputusan Anda sebagai analis keamanan sangat penting. Bagian besar dari peran Anda sebagai analis tingkat pemula adalah membuat keputusan tentang peristiwa keamanan mana yang harus ditingkatkan sebelum menjadi insiden keamanan besar.

**Percayalah pada insting Anda dan jangan ragu bertanya.** Kepercayaan diri adalah atribut penting bagi analis keamanan, terutama dalam proses eskalasi. Pelajari kebijakan eskalasi organisasi Anda dengan sengaja untuk membangun kepercayaan diri dalam membuat keputusan yang tepat. Namun, tetaplah bertanya jika perlu, karena itu menunjukkan komitmen Anda untuk terus belajar cara melakukan pekerjaan dengan benar.

## Prioritas: Tidak Semua Insiden Sama
Bagian penting dari eskalasi adalah mengenali aset dan data mana yang paling penting bagi organisasi Anda. Anda dapat mengetahuinya dengan membaca materi *onboarding*, bertanya kepada supervisor secara langsung, atau meninjau kebijakan keamanan perusahaan.

Mengidentifikasi jenis insiden membantu Anda memprioritaskan dan melakukan eskalasi dengan cepat:
* **Infeksi Malware**: Terjadi ketika perangkat lunak berbahaya yang dirancang untuk mengganggu sistem menyusup ke komputer atau jaringan organisasi.
* **Akses Tidak Sah (*Unauthorized Access*)**: Terjadi ketika individu mendapatkan akses digital atau fisik ke sistem, data, atau aplikasi tanpa izin.
* **Penggunaan Tidak Tepat (*Improper Usage*)**: Terjadi ketika karyawan organisasi melanggar kebijakan penggunaan yang dapat diterima.

Ingatlah bahwa insiden yang berdampak langsung pada aset penting untuk operasi bisnis harus selalu diprioritaskan. Contoh: Insiden di mana akses tidak sah diperoleh ke aplikasi manufaktur harus diprioritaskan lebih tinggi daripada insiden di mana malware menginfeksi sistem lama (*legacy*) yang tidak berdampak pada operasi bisnis.

## Tips Cepat Eskalasi
Berikut adalah beberapa tips untuk membantu Anda menentukan kapan harus melakukan eskalasi:
* Kenali dan pahami kebijakan eskalasi organisasi tempat Anda bekerja.
* Ikuti kebijakan tersebut setiap saat.
* Jangan ragu untuk bertanya.

# Glosarium Modul 2

* **Data controller (Pengendali data)**: Orang atau pihak yang menentukan prosedur dan tujuan untuk memproses data. Peran ini berfokus pada bagaimana data pribadi pelanggan dikumpulkan dan digunakan, serta memastikan kepatuhan terhadap regulasi privasi.
* **Data processor (Pemroses data)**: Orang atau pihak yang bertanggung jawab untuk memproses data atas nama *data controller*. Biasanya ini adalah vendor pihak ketiga yang ditugaskan untuk mengimplementasikan langkah-langkah keamanan guna melindungi data.
* **Data protection officer (DPO)**: Individu yang bertanggung jawab untuk memantau kepatuhan (*compliance*) terhadap prosedur perlindungan data organisasi. DPO juga memberikan saran kepada tim keamanan mengenai kewajiban yang dipersyaratkan oleh standar perlindungan data.
* **Escalation policy (Kebijakan eskalasi)**: Serangkaian tindakan yang menguraikan siapa yang harus diberi tahu ketika peringatan insiden (*incident alert*) terjadi dan bagaimana insiden tersebut harus ditangani. Setiap organisasi memiliki kebijakan eskalasi yang unik.
* **Improper usage (Penggunaan tidak tepat)**: Jenis insiden yang terjadi ketika karyawan organisasi melanggar kebijakan penggunaan yang dapat diterima (*acceptable use policies*). Insiden ini bisa bersifat tidak disengaja maupun disengaja.
* **Incident escalation (Eskalasi insiden)**: Proses mengidentifikasi potensi insiden keamanan, melakukan *triaging* (menilai urgensi), dan menyerahkannya kepada anggota tim yang lebih berpengalaman untuk penanganan lebih lanjut.
* **Malware infection (Infeksi malware)**: Jenis insiden yang terjadi ketika perangkat lunak berbahaya (*malicious software*) yang dirancang untuk mengganggu sistem berhasil menyusup ke komputer atau jaringan organisasi.
* **Unauthorized access (Akses tidak sah)**: Jenis insiden yang terjadi ketika seseorang mendapatkan akses digital atau fisik ke sistem atau aplikasi tanpa izin. Contoh metode yang sering digunakan adalah serangan *brute force*.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20Protect%20data%20and%20communicate%20incidents/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Communicate%20effectively%20to%20influence%20stakeholders/README.md)

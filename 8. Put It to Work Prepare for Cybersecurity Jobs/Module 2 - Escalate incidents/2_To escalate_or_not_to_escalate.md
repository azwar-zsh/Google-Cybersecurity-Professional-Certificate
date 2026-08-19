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
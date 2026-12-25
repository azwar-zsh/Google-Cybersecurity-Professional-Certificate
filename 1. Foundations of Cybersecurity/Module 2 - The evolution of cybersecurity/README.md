# Module 2 - The evolution of cybersecurity

## Konsep Dasar Serangan
*   **Virus Komputer (*Computer Virus*):** Kode berbahaya yang ditulis untuk mengganggu operasi komputer serta menyebabkan kerusakan pada data dan perangkat lunak. Virus menempel pada program/dokumen lalu menyebar ke komputer lain dalam jaringan.
*   **Malware:** Istilah yang lebih luas untuk perangkat lunak yang dirancang khusus untuk membahayakan perangkat atau jaringan.

## Serangan Malware Awal yang Berpengaruh
### Virus Brain (1986)
*   **Latar Belakang:** Diciptakan oleh Alvi bersaudara dengan tujuan awal melacak salinan ilegal perangkat lunak medis dan mencegah pembajakan lisensi.
*   **Dampak:** Menginfeksi komputer pengguna software bajakan dan menyebar melalui disk fisik (*floppy disk*) yang dimasukkan ke komputer tersebut secara global dalam beberapa bulan.
*   **Pelajaran:** Menyadarkan industri komputasi akan pentingnya perencanaan perlindungan untuk menjaga keamanan dan kelangsungan operasional bisnis.

### Worm Morris (1988)
*   **Latar Belakang:** Dikembangkan oleh Robert Morris untuk mengukur ukuran internet dengan merayapi web (*web crawling*) dan memasang program ke komputer lain guna menghitung jumlah perangkat yang terhubung.
*   **Dampak:** Program mengalami kegagalan logika dalam melacak perangkat yang sudah terinfeksi, sehingga menginstal ulang dirinya terus-menerus hingga memori habis dan sistem macet (*crash*). Menginfeksi sekitar 6.000 komputer (~10% internet saat itu) dan menimbulkan kerugian jutaan dolar.
*   **Pelajaran & Respons Industri:** Memicu dibentuknya **CERTs® (*Computer Emergency Response Teams*)** untuk menangani insiden keamanan komputer secara terstruktur.

## Serangan Penting di Era Digital

### Serangan LoveLetter (2000) & Munculnya Social Engineering
*   **Latar Belakang:** Diciptakan oleh Onel De Guzman untuk mencuri kredensial *login* internet.
*   **Mekanisme Serangan:** Memanfaatkan email dengan subjek *"I Love You"* dan lampiran *"Surat Cinta Untuk Anda"*. Saat lampiran dibuka, malware memindai buku alamat pengguna, mengirimkan dirinya secara otomatis ke semua kontak, dan memasang program pencuri kata sandi.
*   **Dampak:** Menginfeksi 45 juta komputer di seluruh dunia dengan taksiran kerugian lebih dari $10 miliar.
*   **Konsep Kunci:**
    *   **Social Engineering (Rekayasa Sosial):** Teknik manipulasi yang mengeksploitasi kesalahan manusia (*human error*) demi mendapatkan informasi pribadi, akses, atau barang berharga.
    *   **Phishing:** Komunikasi digital manipulatif untuk mengelabui korban agar membocorkan data sensitif atau memasang perangkat lunak berbahaya.
*   **Pencegahan:** Mengadakan pelatihan kesadaran keamanan (*security awareness training*) secara berkala bagi karyawan guna mengenali tanda-tanda serangan manipulasi sosial.

### Pelanggaran Data Equifax (2017)
*   **Latar Belakang:** Penyusupan terhadap biro pelaporan kredit Equifax yang menjadi salah satu kebocoran data sensitif terbesar dalam sejarah.
*   **Dampak:** Lebih dari 143 juta catatan pelanggan (~40% populasi Amerika) dicuri, mencakup PII dan SPII seperti nomor jaminan sosial, tanggal lahir, nomor SIM, alamat rumah, dan nomor kartu kredit. Equifax membayar denda/penyelesaian lebih dari $575 juta kepada pemerintah AS.
*   **Penyebab Keamanan:** Kegagalan organisasi dalam melakukan tindakan penambalan (*patching*) dan perbaikan terhadap beberapa kerentanan yang sebenarnya sudah diketahui beberapa bulan sebelum insiden terjadi.
*   **Pelajaran:** Menjadi peringatan global mengenai risiko finansial masif akibat kelalaian tata kelola keamanan serta pentingnya langkah-langkah pencegahan secara proaktif.

# The eight CISSP security domains
Seiring dengan berkembangnya taktik pelaku ancaman, peran profesional keamanan juga terus beradaptasi. Konsep-konsep keamanan inti dikelompokkan ke dalam kategori yang disebut domain keamanan. Pada tahun 2022, CISSP mendefinisikan delapan domain untuk mengatur tugas dan pekerjaan para profesional keamanan.

## 1. Security and Risk Management (Keamanan dan Manajemen Risiko)
Domain ini berfokus pada penentuan tujuan dan sasaran keamanan, mitigasi risiko, kepatuhan (*compliance*), kelangsungan bisnis (*business continuity*), serta hukum dan regulasi.
*   **Contoh Penerapan:** Memperbarui kebijakan internal perusahaan terkait informasi kesehatan pribadi saat terjadi perubahan pada peraturan kepatuhan federal, seperti HIPAA (*Health Insurance Portability and Accountability Act*).

## 2. Asset Security (Keamanan Aset)
Domain ini berfokus pada pengamanan aset digital maupun fisik, termasuk penyimpanan (*storage*), pemeliharaan (*maintenance*), retensi, dan pemusnahan (*destruction*) data.
*   **Contoh Penerapan:** Memastikan peralatan perangkat keras lama dan seluruh informasi rahasia di dalamnya dibuang serta dimusnahkan secara aman dan benar.

## 3. Security Architecture and Engineering (Arsitektur dan Rekayasa Keamanan)
Domain ini berfokus pada optimalisasi keamanan data dengan memastikan ketersediaan alat, sistem, dan proses yang efektif.
*   **Contoh Penerapan:** Mengonfigurasi *firewall* (perangkat untuk memantau dan menyaring lalu lintas jaringan komputer yang masuk dan keluar). Konfigurasi *firewall* yang tepat mencegah serangan yang dapat mengganggu produktivitas.

## 4. Communication and Network Security (Komunikasi dan Keamanan Jaringan)
Domain ini berfokus pada pengelolaan dan pengamanan jaringan fisik serta komunikasi nirkabel (*wireless*).
*   **Contoh Penerapan:** Menganalisis perilaku pengguna misalnya mendeteksi jika ada pengguna yang terhubung ke *hotspot* nirkabel tidak aman kemudian membuat kebijakan jaringan untuk mencegah dan mengurangi paparan risiko serangan.


## 5. Identity and Access Management (Manajemen Identitas dan Akses / IAM)
Domain ini berfokus pada menjaga keamanan data dengan memastikan pengguna mematuhi kebijakan yang ditetapkan untuk mengontrol serta mengelola aset fisik (seperti ruang kantor) dan aset logis (seperti jaringan dan aplikasi).
*   **Aktivitas Utama:** Memvalidasi identitas karyawan dan mendokumentasikan peran hak akses untuk menjaga keamanan fisik maupun digital.
*   **Contoh Penerapan:** Mengatur akses kartu kunci (*keycard*) karyawan ke dalam gedung.

## 6. Security Assessment and Testing (Penilaian dan Pengujian Keamanan)
Domain ini berfokus pada pelaksanaan pengujian kontrol keamanan, pengumpulan dan analisis data, serta pelaksanaan audit keamanan untuk memantau risiko, ancaman, dan kerentanan.
*   **Aktivitas Utama:** Melakukan audit rutin terhadap izin pengguna guna memastikan setiap individu memiliki tingkat akses yang tepat.
*   **Contoh Penerapan:** Mengaudit izin akses ke data penggajian (*payroll*) secara berkala untuk memastikan tidak ada pihak yang tidak berwenang yang dapat melihat rincian gaji karyawan.

## 7. Security Operations (Operasi Keamanan)
Domain ini berfokus pada pelaksanaan investigasi insiden dan penerapan langkah-langkah pencegahan.
*   **Aktivitas Utama:** Merespons peringatan keamanan dan mengikuti kebijakan serta prosedur organisasi untuk menghentikan potensi ancaman secara cepat.
*   **Contoh Penerapan:** Menerima peringatan bahwa ada perangkat tak dikenal yang terhubung ke jaringan internal, lalu segera menindaklanjutinya sesuai prosedur untuk mencegah kompromi.

## 8. Software Development Security (Keamanan Pengembangan Perangkat Lunak)
Domain ini berfokus pada penerapan praktik pengodean aman (*secure coding practices*), yaitu pedoman yang direkomendasikan untuk membangun aplikasi dan layanan yang aman.
*   **Aktivitas Utama:** Bekerja sama dengan tim pengembang untuk memastikan praktik keamanan dimasukkan ke dalam seluruh siklus hidup pengembangan perangkat lunak (*Software Development Life Cycle* / SDLC).
*   **Contoh Penerapan:** Memberikan rekomendasi mengenai kebijakan kata sandi atau memastikan data pengguna diamankan dan dikelola dengan benar saat tim membuat aplikasi seluler baru.

# Glosarium Modul 2

*   **Adversarial artificial intelligence (AI):** Teknik yang memanipulasi teknologi kecerdasan buatan (*AI*) dan pembelajaran mesin (*machine learning*) untuk melancarkan serangan secara lebih efisien.
*   **Business Email Compromise (BEC):** Jenis serangan *phishing* di mana pelaku ancaman menyamar sebagai sumber tepercaya atau yang dikenal untuk memperoleh keuntungan finansial.
*   **CISSP:** *Certified Information Systems Security Professional* adalah sertifikasi keamanan informasi yang diakui secara global dan sangat diminati, yang diberikan oleh *International Information Systems Security Certification Consortium*.
*   **Computer virus:** Kode berbahaya (*malicious code*) yang ditulis untuk mengganggu pengoperasian komputer serta menyebabkan kerusakan pada data dan perangkat lunak.
*   **Cryptographic attack:** Serangan yang memengaruhi bentuk komunikasi yang aman antara pengirim dan penerima yang dituju.
*   **Hacker:** Setiap orang yang menggunakan komputer untuk memperoleh akses ke sistem komputer, jaringan, atau data.
*   **Malware:** Perangkat lunak yang dirancang untuk merusak perangkat atau jaringan.
*   **Password attack:** Upaya untuk mengakses perangkat, sistem, jaringan, atau data yang diamankan dengan kata sandi.
*   **Phishing:** Penggunaan komunikasi digital untuk mengelabui orang agar mengungkapkan data sensitif atau memasang perangkat lunak berbahaya.
*   **Physical attack:** Insiden keamanan yang tidak hanya memengaruhi lingkungan digital tetapi juga lingkungan fisik tempat insiden tersebut dilancarkan.
*   **Physical social engineering:** Serangan di mana pelaku ancaman menyamar sebagai karyawan, pelanggan, atau vendor untuk memperoleh akses tidak sah ke lokasi fisik.
*   **Social engineering:** Teknik manipulasi yang mengeksploitasi kesalahan manusia untuk mendapatkan informasi pribadi, akses, atau barang berharga.
*   **Social media phishing:** Jenis serangan di mana pelaku ancaman mengumpulkan informasi terperinci tentang target mereka di situs media sosial sebelum memulai serangan.
*   **Spear phishing:** Serangan email berbahaya yang menargetkan pengguna atau kelompok pengguna tertentu dan tampak berasal dari sumber tepercaya.
*   **Supply-chain attack:** Serangan yang menargetkan sistem, aplikasi, perangkat keras (*hardware*), dan/atau perangkat lunak (*software*) untuk menemukan kerentanan tempat *malware* dapat disusupkan.
*   **USB baiting:** Serangan di mana pelaku ancaman secara strategis meninggalkan *flashdisk* USB yang terinfeksi *malware* agar ditemukan dan dipasang oleh karyawan, sehingga menginfeksi jaringan tanpa disadari.
*   **Virus:** Merujuk pada "*computer virus*".
*   **Vishing:** Eksploitasi komunikasi suara elektronik untuk memperoleh informasi sensitif atau menyamar sebagai sumber yang dikenal.
*   **Watering hole attack:** Jenis serangan di mana pelaku ancaman membobol atau mengompromikan situs web yang sering dikunjungi oleh kelompok pengguna tertentu.

---

[⬅️ Sebelumnya: Module 1](../Module%201%20-%20World%20of%20cybersecurity/README.md) | [🏠 Daftar Course](../../README.md) | [Lanjut: Module 3 ➡️](../Module%203%20-%20Protect%20against%20threats%2C%20risks%2C%20and%20vulnerabilities/README.md)

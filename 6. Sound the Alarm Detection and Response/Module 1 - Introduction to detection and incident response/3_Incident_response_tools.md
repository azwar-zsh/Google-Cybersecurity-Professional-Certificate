# Kotak Alat Analis Keamanan (Security Analyst's Toolbox)

## Peran Analis dalam Deteksi Insiden
Sebagai seorang *security analyst*, Anda akan memainkan peran yang sangat penting dan berada di garis depan dalam mendeteksi insiden serta ancaman secara aktif. Untuk melakukan pekerjaan ini dengan baik, Anda tidak hanya mengandalkan pengetahuan teoretis yang telah dipelajari, tetapi juga membutuhkan berbagai alat dan teknologi untuk mendukung penyelidikan Anda.

Bayangkan seorang tukang kayu yang hebat. Mereka tidak hanya menggunakan palu untuk membuat perabot; mereka membutuhkan pita pengukur untuk mengukur dimensi, gergaji untuk memotong kayu, dan amplas untuk menghaluskan permukaan. Demikian pula, seorang analis keamanan tidak bisa hanya mengandalkan satu alat tunggal untuk memantau, mendeteksi, dan menganalisis peristiwa keamanan. Anda membutuhkan "kotak alat" (*toolbox*) yang lengkap untuk menangani berbagai situasi.

## Kategori Alat Keamanan
Dalam pekerjaan sehari-hari, alat-alat yang digunakan oleh analis keamanan umumnya dapat dikelompokkan ke dalam tiga kategori utama:

* **Detection and management tools (Alat deteksi dan manajemen)**: Digunakan untuk memantau aktivitas sistem dan mengidentifikasi *events* (peristiwa) atau anomali yang memerlukan investigasi lebih lanjut.
* **Documentation tools (Alat dokumentasi)**: Digunakan untuk mengumpulkan, mencatat, dan menyusun bukti (*evidence*) selama investigasi berlangsung. Salah satu alat dokumentasi paling fundamental yang akan terus Anda gunakan adalah **incident handler's journal** (jurnal pengendali insiden) untuk mencatat detail, langkah-langkah, dan temuan insiden.
* **Investigation tools (Alat investigasi)**: Digunakan untuk menganalisis peristiwa atau bukti secara lebih mendalam dan teknis. Salah satu contoh alat investigasi jaringan yang umum adalah **packet sniffer**, yang berfungsi untuk menangkap dan memeriksa paket data yang lalu lalang di jaringan.

## Terus Memperluas Kotak Alat
Bidang keamanan siber sangat dinamis. Teknologi keamanan baru terus bermunculan, taktik ancaman terus berevolusi, dan para penyerang menjadi semakin tersembunyi (*stealthy*) untuk menghindari deteksi. 

Agar tetap efektif dalam mendeteksi ancaman, seorang analis keamanan harus memiliki pola pikir pembelajar sepanjang hayat dan terus memperluas kotak alat keamanan mereka. Kemampuan untuk beradaptasi dan mempelajari alat-alat baru adalah salah satu hal yang membuat bidang keamanan siber sangat menarik, karena akan selalu ada sesuatu yang baru untuk dipelajari dan dikuasai.

## Dokumentasi dalam Respons Insiden
Dalam respons insiden, dokumentasi adalah segala bentuk konten yang direkam dan digunakan untuk tujuan tertentu. Dokumentasi dapat berupa instruksi audio, digital, tulisan tangan, hingga video. Tujuan utamanya adalah untuk memberikan instruksi dan panduan mengenai topik tertentu.

Karena tidak ada standar industri yang baku untuk dokumentasi, setiap organisasi biasanya menetapkan dan menyesuaikan praktik dokumentasinya sendiri sesuai dengan kebutuhan dan persyaratan hukum mereka. Beberapa jenis dokumentasi yang sering digunakan dalam keamanan siber meliputi:
* Buku pedoman (*playbooks*)
* Jurnal pengendali insiden (*incident handler's journal*)
* Kebijakan (*policies*)
* Rencana (*plans*)
* Laporan akhir (*final reports*)

## Dokumentasi yang Efektif vs Tidak Efektif
Bayangkan Anda membeli sebuah produk dan tidak tahu cara menyalakannya, lalu Anda membaca manual produk untuk mencari petunjuk. Jika manual tersebut jelas, Anda berhasil memecahkan masalah Anda. Namun, jika instruksinya membingungkan, visualnya tidak jelas, atau tata letaknya berantakan, Anda tidak akan mendapatkan bantuan yang Anda butuhkan. Itulah contoh dokumentasi yang tidak efektif.

Dalam keamanan siber, dokumentasi yang efektif sangat krusial karena berfungsi untuk **mengurangi ketidakpastian dan kebingungan**. Hal ini menjadi sangat penting selama insiden keamanan berlangsung, di mana ketegangan sedang tinggi dan respons yang cepat serta mendesak sangat diperlukan. Sebagai profesional keamanan, Anda akan menggunakan dan membuat dokumentasi secara teratur. Oleh karena itu, dokumentasi yang Anda hasilkan harus memenuhi tiga kriteria utama:
* Jelas (*Clear*)
* Konsisten (*Consistent*)
* Akurat (*Accurate*)

Dengan dokumentasi yang baik, Anda dan tim Anda dapat merespons insiden dengan cepat dan tegas.

## Alat Dokumentasi (Documentation Tools)
Ada berbagai alat yang dapat digunakan oleh analis keamanan untuk mendokumentasikan dan melacak insiden, antara lain:
* **Pengolah kata dan aplikasi catatan**: Google Docs, OneNote, Evernote, dan Notepad++.
* **Sistem tiket (*Ticketing systems*)**: Jira, yang sering digunakan untuk mendokumentasikan sekaligus melacak status insiden.
* **Alat pendukung lainnya**: Google Sheets, perekam audio, kamera, dan catatan tulisan tangan.

## Sistem Deteksi dan Pencegahan Intrusi (IDS & IPS)
Untuk memahami cara kerja sistem keamanan jaringan, bayangkan Anda memasang sistem keamanan di rumah. Anda menempatkan sensor penyusup di setiap titik masuk (seperti pintu dan jendela). Sensor ini mengirimkan gelombang suara, dan jika ada objek yang memotongnya, gelombang akan memantul kembali dan memicu peringatan (*alert*) ke ponsel Anda bahwa ada intrusi. 

Di sisi lain, bayangkan sebuah etalase perhiasan di sebuah toko. Ketika sensor mendeteksi kaca jendela pecah, sistem tidak hanya membunyikan alarm, tetapi juga secara otomatis menjatuhkan pintu gulungan baja untuk menutup etalase dan mencegah pencuri masuk lebih jauh. Konsep inilah yang menjadi dasar perbedaan antara deteksi dan pencegahan dalam keamanan siber.

## Intrusion Detection System (IDS)
**Intrusion Detection System (IDS)** bekerja sangat mirip dengan sensor intrusi rumah. IDS adalah aplikasi yang memantau aktivitas sistem dan jaringan secara terus-menerus untuk mencari aktivitas yang abnormal. 

Cara kerja IDS:
* Mengumpulkan dan menganalisis informasi sistem serta lalu lintas jaringan.
* Mencari pola atau anomali yang mengindikasikan kemungkinan intrusi atau pelanggaran kebijakan.
* Jika ada sesuatu yang tidak biasa terdeteksi, IDS akan menghasilkan dan mengirimkan **peringatan (*alerts*)** ke saluran dan personel keamanan yang sesuai. 
* *Catatan:* IDS secara pasif hanya **mendeteksi** dan **memberi peringatan**, tetapi tidak secara otomatis mengambil tindakan untuk menghentikan serangan.

## Intrusion Prevention System (IPS)
**Intrusion Prevention System (IPS)** memiliki semua kemampuan pemantauan yang dimiliki oleh IDS, namun dengan fungsi tambahan yang lebih proaktif. 

Sama seperti etalase perhiasan dengan pintu gulungan bajanya, IPS memantau aktivitas sistem untuk mendeteksi intrusi, tetapi ia juga dapat **mengambil tindakan otomatis untuk menghentikan** ancaman tersebut sebelum menyebabkan kerusakan lebih lanjut. Tindakan ini bisa berupa memblokir alamat IP penyerang, menjatuhkan paket jaringan yang berbahaya, atau memutuskan koneksi yang mencurigakan.

## Alat IDS/IPS Populer
Di lapangan, banyak alat keamanan yang memiliki kemampuan untuk menjalankan fungsi IDS dan IPS secara bersamaan (sering disebut sebagai IDPS). Beberapa alat yang paling populer dan sering digunakan meliputi:
* **Snort**
* **Zeek**
* **Kismet**
* **Sagan**
* **Suricata**

## Manajemen Peringatan (Alert Management)
Ketika IDS atau IPS mendeteksi ancaman, mereka akan menghasilkan banyak peringatan (*alerts*). Pertanyaannya adalah, ke mana semua pemberitahuan ini pergi dan bagaimana cara analis keamanan mengelolanya agar tidak kewalahan? 

Untuk menjawab ini, organisasi menggunakan platform terpusat yang disebut **Security Information and Event Management (SIEM)**. SIEM berfungsi untuk mengumpulkan, mengkorelasikan, dan mengelola semua peringatan dari berbagai sistem keamanan (termasuk IDS/IPS, *firewall*, dan *endpoint*) agar analis dapat melakukan investigasi dan respons insiden dengan lebih efisien.

## Memahami SIEM dengan Analogi Dashboard Mobil
Dalam jaringan sebuah organisasi, terdapat ribuan perangkat dan sistem yang berbeda, mulai dari *firewall*, *database*, hingga aplikasi. Memantau semuanya secara manual adalah hal yang hampir mustahil. Di sinilah peran **SIEM** (*Security Information and Event Management*). 

Untuk memahami cara kerja SIEM, bayangkan sebuah mobil. Mobil memiliki banyak komponen seperti ban, lampu, dan mesin internal. Alih-alih memeriksa setiap komponen satu per satu secara fisik, pengemudi cukup melihat **dashboard** mobil. Jika tekanan ban rendah, tegangan baterai lemah, atau pintu belum tertutup rapat, lampu peringatan di dashboard akan langsung menyala. 

SIEM bekerja dengan prinsip yang sama. Alat ini menelan (*ingest*) aliran data dari seluruh sistem dalam jaringan dan menganalisisnya untuk memberikan gambaran *real-time* tentang potensi ancaman, sehingga profesional keamanan tidak perlu memeriksa setiap perangkat secara terpisah.

## Proses Kerja SIEM
SIEM memberikan gambaran tingkat tinggi tentang apa yang terjadi di jaringan melalui beberapa tahapan pemrosesan data:

* **Pengumpulan Data (*Collection*)**: SIEM mengumpulkan data yang biasanya berbentuk *log* (catatan dari semua peristiwa yang terjadi pada suatu sumber). Data ini ditarik dari berbagai sumber seperti IDS/IPS, *database*, *firewall*, dan aplikasi.
* **Agregasi (*Aggregation*)**: Setelah dikumpulkan, semua data mentah dari berbagai sumber yang berbeda tersebut dipusatkan ke dalam satu tempat.
* **Normalisasi (*Normalization*)**: Karena tidak semua data mentah relevan untuk analisis keamanan, SIEM melakukan normalisasi. Proses ini membersihkan data dengan menghapus atribut non-esensial dan menyisakan hanya informasi yang relevan. Normalisasi juga menciptakan konsistensi format dalam catatan *log*, yang sangat membantu analis saat mencari informasi spesifik selama investigasi insiden.
* **Analisis (*Analysis*)**: Data yang telah dinormalisasi kemudian dianalisis berdasarkan aturan (*rules*) yang telah dikonfigurasi. Jika terdeteksi kemungkinan insiden keamanan, SIEM akan mengkategorikannya dan melaporkannya sebagai peringatan (*alerts*) untuk ditinjau lebih lanjut oleh analis keamanan.

## SOAR: Otomatisasi Respons Keamanan
Selain SIEM, terdapat alat manajemen keamanan lain yang sangat penting, yaitu **SOAR** (*Security Orchestration, Automation, and Response*). SOAR adalah kumpulan aplikasi, alat, dan alur kerja (*workflows*) yang memanfaatkan otomatisasi untuk merespons peristiwa keamanan.

**Perbedaan Utama SIEM dan SOAR:**
* **SIEM** berfokus pada pengumpulan, analisis, dan pelaporan peristiwa keamanan agar dapat ditinjau secara manual oleh analis keamanan.
* **SOAR** mengambil langkah lebih jauh dengan **mengotomatiskan** proses analisis dan respons terhadap peristiwa serta insiden keamanan tersebut.

Selain untuk otomatisasi respons, SOAR juga sangat berguna untuk **manajemen kasus** (*case management*). Beberapa insiden yang saling berkaitan dapat dikelompokkan menjadi sebuah kasus, dan SOAR menyediakan cara bagi analis untuk melihat dan mengelola semua insiden tersebut dalam satu platform yang terpusat. 

Dengan menggabungkan kemampuan pelaporan dari SIEM dan otomatisasi dari SOAR, analis keamanan dapat melihat apa yang terjadi di jaringan dan merespons ancaman apa pun dengan jauh lebih efisien.


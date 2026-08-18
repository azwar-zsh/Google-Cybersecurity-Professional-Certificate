# Manfaat Dokumentasi dalam Respons Insiden

## Mengapa Dokumentasi Sangat Penting?
Dalam operasi keamanan, mendokumentasikan setiap tindakan—seperti apa arti sebuah aturan deteksi saat diaktifkan, tingkat keparahan (*severity*) yang harus ditetapkan, potensi positif palsu (*false positives*), dan cara analis memvalidasi peringatan—adalah hal yang sangat krusial. Tanpa dokumentasi yang baik, sebuah tim operasi keamanan tidak akan pernah bisa berkembang atau berskala melampaui satu atau dua analis saja. 

Secara umum, ada tiga manfaat utama yang ditawarkan oleh dokumentasi yang efektif bagi sebuah organisasi:

### 1. Transparansi (*Transparency*)
Ketika sesuatu didokumentasikan, akan ada catatan resmi bahwa hal tersebut telah terjadi, yang berarti informasi relevan dapat diakses oleh pihak yang membutuhkan. Dokumentasi yang transparan sangat berguna sebagai sumber bukti yang sah untuk berbagai keperluan krusial, seperti:
* Klaim asuransi keamanan siber.
* Investigasi kepatuhan regulasi (*regulatory investigations*).
* Proses hukum (*legal proceedings*).

### 2. Standardisasi (*Standardization*)
Dokumentasi menyediakan seperangkat pedoman atau standar baku yang dapat diikuti oleh seluruh anggota organisasi untuk menyelesaikan tugas atau alur kerja (*workflows*). Contoh nyata dari standardisasi melalui dokumentasi adalah penetapan kebijakan, proses, dan prosedur keamanan organisasi. Hal ini sangat membantu dalam menjaga kualitas dan konsistensi pekerjaan karena ada aturan main yang jelas yang harus diikuti oleh semua orang.

### 3. Kejelasan (*Clarity*)
Dokumentasi yang efektif tidak hanya memberikan pemahaman yang jelas kepada anggota tim tentang peran dan tanggung jawab mereka, tetapi juga memberikan panduan teknis tentang cara menyelesaikan pekerjaan tersebut. Sebagai contoh, sebuah buku pedoman (*playbook*) yang memberikan instruksi terperinci akan mencegah ketidakpastian dan kebingungan di tengah tekanan tinggi saat respons insiden sedang berlangsung.

## Pemeliharaan dan Nilai Jangka Panjang
Bidang keamanan siber terus berubah; taktik serangan berevolusi dan persyaratan regulasi sering kali diperbarui. Oleh karena itu, sangat penting untuk secara rutin memelihara, meninjau, dan memperbarui dokumentasi agar tetap relevan dengan perubahan lanskap ancaman yang ada.

Sebagai seorang profesional keamanan, Anda mungkin harus membagi waktu antara tugas teknis dan tanggung jawab dokumentasi. Namun, meluangkan waktu untuk menuliskan tindakan dan temuan Anda akan sangat bermanfaat. Proses ini membantu Anda mengingat fakta dan informasi penting, serta memungkinkan Anda mengevaluasi dan menemukan celah (*gaps*) dari tindakan yang telah Anda ambil sebelumnya. Pada akhirnya, waktu yang Anda investasikan untuk mendokumentasikan insiden tidak hanya berharga untuk pengembangan diri Anda, tetapi juga untuk ketahanan keamanan seluruh organisasi.

## Apa itu Chain of Custody?
Dalam respons insiden, bukti digital harus dipertanggungjawabkan dan dilacak sepanjang siklus hidup insiden. Pelacakan ini menjadi sangat krusial jika bukti tersebut nantinya diminta sebagai bagian dari proses hukum. Untuk memastikan hal ini terjadi, tim keamanan menggunakan sebuah formulir dan proses yang disebut **Chain of Custody** (rantai penahanan). 

*Chain of custody* adalah proses mendokumentasikan kepemilikan dan kontrol atas suatu bukti selama siklus hidup insiden. Segera setelah bukti dikumpulkan, formulir rantai penahanan harus dibuat dan diisi dengan detail setiap kali bukti tersebut ditangani atau dipindahkan.

## Contoh Penerapan dalam Forensik Digital
Mari kita lihat contoh sederhana penggunaan *chain of custody* dalam **digital forensics** (forensik digital), yaitu praktik mengumpulkan dan menganalisis data untuk menentukan apa yang terjadi setelah sebuah serangan.

Bayangkan seorang analis bernama Aisha memverifikasi bahwa sebuah *hard drive* yang dikompromikan memerlukan pemeriksaan oleh tim forensik. Langkah-langkah yang diambil untuk menjaga integritas bukti adalah:
1. Aisha memastikan *hard drive* tersebut **write-protected** (dilindungi dari penulisan/modifikasi) sehingga data di dalamnya tidak dapat diedit atau dihapus.
2. Ia menghitung dan mencatat nilai **cryptographic hash** (fungsi hash kriptografi) dari salinan (*image*) *hard drive* tersebut. Nilai hash ini berfungsi sebagai sidik jari digital; jika ada satu byte saja yang diubah, nilai hash-nya akan berubah.
3. Aisha kemudian mentransfer *hard drive* tersebut ke Colin di departemen forensik, yang kemudian meneruskannya ke Nav, dan akhirnya ke manajer mereka, Arman.

Setiap kali *hard drive* berpindah tangan, perpindahan tersebut **harus dicatat** dalam formulir *chain of custody*. Jika ada upaya pengutak-atikan data pada *hard drive*, hal itu akan langsung terdeteksi karena nilai hash aslinya (yang didokumentasikan oleh Aisha di awal) tidak akan lagi cocok. Proses ini memastikan adanya jejak audit (*paper trail*) yang transparan mengenai siapa yang menangani bukti, serta kapan, di mana, dan mengapa bukti tersebut ditangani.

## Elemen Umum dalam Formulir Chain of Custody
Meskipun tidak ada templat standar industri yang baku untuk *chain of custody*, formulir log ini umumnya mengandung beberapa elemen penting berikut:
* **Deskripsi bukti**: Mencakup informasi pengenal apa pun terkait bukti tersebut, seperti lokasi fisik, nama *host*, alamat MAC, atau alamat IP.
* **Log penahanan (*Custody log*)**: Merinci nama-nama orang yang mentransfer dan menerima bukti.
* **Waktu dan tujuan**: Mencatat tanggal dan waktu bukti dikumpulkan atau ditransfer, serta tujuan dari transfer tersebut.

## Broken Chain of Custody (Rantai Penahanan yang Rusak)
Apa yang terjadi jika bukti dicatat secara tidak benar atau ada entri yang hilang? Kondisi ini dikenal sebagai **broken chain of custody** (rantai penahanan yang rusak), yang terjadi ketika ada inkonsistensi dalam pengumpulan dan pencatatan bukti.

Di pengadilan, dokumen *chain of custody* digunakan untuk menetapkan integritas, keandalan, dan keakuratan bukti. Jika seorang *threat actor* (aktor jahat) mengompromikan sistem, bukti yang valid harus tersedia untuk menentukan tindakan mereka sehingga tindakan hukum yang tepat dapat diambil. Namun, jika terjadi gangguan besar atau ketidaklengkapan dalam rantai penahanan, hal itu dapat meragukan integritas bukti tersebut. Akibatnya, bukti bisa dianggap tidak tepercaya dan **tidak dapat digunakan (tidak sah) di pengadilan**. 

Oleh karena itu, memelihara *chain of custody* yang ketat adalah metode fundamental untuk mempertahankan keabsahan bukti, memastikan bahwa aktor jahat dapat dimintai pertanggungjawaban secara hukum atas tindakan mereka.

## Analogi dan Definisi Playbook
Pernahkah Anda menggunakan rencana perjalanan (*itinerary*) saat berkunjung ke tempat baru? Rencana perjalanan membantu Anda tetap terorganisir, merinci kegiatan, dan memberikan gambaran yang jelas tentang perjalanan Anda. 

Dalam keamanan siber, **Playbook** (buku pedoman) berfungsi dengan cara yang sangat mirip. Playbook adalah manual yang memberikan rincian tentang tindakan operasional apa pun. Dokumen ini memberikan instruksi yang jelas kepada analis keamanan tentang langkah-langkah spesifik yang harus diambil ketika sebuah insiden terjadi, membimbing mereka sepanjang siklus hidup respons insiden.

## Mengapa Playbook Sangat Penting?
Menanggapi insiden keamanan sering kali merupakan situasi yang tidak dapat diprediksi, penuh tekanan, dan kacau. Di tengah kekacauan ini, tim keamanan dituntut untuk bertindak cepat dan efektif. 

Playbook menawarkan struktur dan urutan dengan menguraikan tindakan yang harus diambil untuk insiden tertentu (seperti *ransomware*, pelanggaran data, *malware*, atau serangan DDoS). Dengan mengikuti pedoman ini, tim keamanan dapat:
* Mengurangi dugaan dan ketidakpastian.
* Bertindak dengan cepat dan tanpa ragu-ragu.
* Menggunakan daftar periksa (*checklists*) untuk memastikan tidak ada langkah yang terlewat selama masa-masa stres.

Tanpa playbook, respons yang efektif dan cepat terhadap suatu insiden hampir mustahil untuk dilakukan. Sebagai contoh, sebuah playbook untuk deteksi DDoS mungkin menggunakan diagram *flowchart* yang dimulai dengan menentukan *Indicators of Compromise* (IoC) seperti lalu lintas masuk yang tidak diketahui, dilanjutkan dengan mengumpulkan *log*, dan diakhiri dengan menganalisis bukti.

## Tiga Jenis Playbook
Berdasarkan tingkat otomatisasinya, playbook dibagi menjadi tiga jenis utama:

1. **Non-automated Playbook (Manual)**: Membutuhkan tindakan langkah demi langkah yang dilakukan secara manual oleh seorang analis. Contoh flowchart DDoS di atas adalah bentuk playbook non-otomatis.
2. **Automated Playbook (Otomatis)**: Mengotomatiskan tugas-tugas dalam proses respons insiden, seperti mengkategorikan tingkat keparahan insiden atau mengumpulkan bukti secara otomatis. Alat seperti **SIEM** dan **SOAR** dapat dikonfigurasi untuk menjalankan playbook jenis ini, yang sangat membantu dalam mengurangi waktu penyelesaian (*resolution time*).
3. **Semi-automated Playbook (Semi-Otomatis)**: Menggabungkan tindakan manusia dengan otomatisasi. Tugas-tugas yang membosankan, rawan kesalahan (*error-prone*), atau memakan waktu akan diotomatiskan, sehingga analis dapat memprioritaskan waktu mereka untuk tugas-tugas lain yang membutuhkan pemikiran kritis. Ini adalah cara terbaik untuk meningkatkan produktivitas sekaligus mempercepat resolusi.

## Pemeliharaan dan Pembaruan Playbook
Ancaman siber terus berevolusi, sehingga playbook tidak bisa dibiarkan statis. Agar tetap efektif, playbook harus dipelihara dan diperbarui secara teratur. 

Waktu yang paling tepat untuk meninjau dan memperkenalkan perubahan pada playbook adalah selama fase **Post-incident activity** (aktivitas pasca-insiden), di mana tim dapat mengevaluasi apa yang berhasil, apa yang gagal, dan bagaimana prosedur dapat ditingkatkan untuk menghadapi insiden di masa depan.
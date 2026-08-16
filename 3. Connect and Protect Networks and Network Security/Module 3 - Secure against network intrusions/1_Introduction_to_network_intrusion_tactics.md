# Introduction to network intrusion tactics

## Mengapa Kita Membutuhkan Jaringan yang Aman?
Jaringan komputer terus-menerus berada dalam risiko serangan dari *malicious hackers* (peretas jahat). Penyerang dapat menyusup ke dalam jaringan menggunakan berbagai metode seperti *malware*, *spoofing*, atau *packet sniffing* (penyadapan paket). Selain pencurian data, operasional jaringan juga bisa dilumpuhkan melalui serangan seperti *packet flooding* (pembanjiran paket). 

## Dampak Fatal Serangan Siber
Melindungi jaringan dari berbagai jenis intrusi ini sangatlah krusial. Jika sebuah serangan berhasil menembus pertahanan, dampaknya bisa sangat bencana (*disastrous*) bagi sebuah organisasi:
* **Kebocoran Data:** Membocorkan informasi berharga atau rahasia perusahaan.
* **Kerusakan Reputasi:** Menurunkan kepercayaan publik dan merusak citra organisasi.
* **Retensi Pelanggan (*Customer Retention*):** Berdampak langsung pada hilangnya pelanggan.
* **Kerugian Finansial dan Waktu:** Proses mitigasi serangan (*attack mitigation*) akan menguras banyak uang dan waktu operasional organisasi.

## Studi Kasus: Serangan Home Depot (2014)
Sebagai contoh nyata dari kerusakan yang bisa ditimbulkan oleh serangan siber, kita bisa melihat insiden yang menimpa jaringan ritel perbaikan rumah asal Amerika Serikat, **Home Depot**, pada tahun 2014. 

Sekelompok peretas berhasil membobol dan menginfeksi server Home Depot dengan *malware*. Sebelum administrator jaringan berhasil menutup dan menghentikan serangan tersebut, para peretas telah berhasil mencuri informasi kartu kredit dan debit milik lebih dari **56 juta pelanggan**. 

## Network Interception Attacks
**Network interception attacks** (serangan intersepsi jaringan) bekerja dengan cara mencegat lalu lintas jaringan (*network traffic*) untuk mencuri informasi berharga atau mengganggu proses transmisi data.

*Malicious actors* (aktor jahat) dapat menggunakan alat berbasis *hardware* maupun *software* untuk menangkap dan memeriksa data yang sedang berpindah (*data in transit*). Proses penyadapan ini disebut sebagai **packet sniffing**. 

Selain melihat informasi yang bukan hak mereka, penyerang juga bisa memodifikasi lalu lintas jaringan yang mereka cegat. Mereka dapat menyisipkan kode berbahaya (*malicious code*), mengubah isi pesan, hingga melumpuhkan operasi jaringan. Sebagai contoh, seorang penyerang bisa mencegat transaksi transfer bank dan mengubah nomor rekening penerima dana ke rekening yang mereka kendalikan.

*(Catatan: Di modul selanjutnya, Anda akan mempelajari lebih dalam tentang malicious packet sniffing serta jenis network interception attacks lainnya seperti **on-path attacks** dan **replay attacks**).*

## Backdoor Attacks
Bayangkan sebuah gedung dengan keamanan fisik yang sangat ketat, lengkap dengan kamera, pemindaian biometrik, dan kode akses untuk memastikan tidak ada karyawan yang masuk atau keluar tanpa ketahuan. Namun, seorang karyawan bisa saja memintas (*bypass*) semua keamanan itu dengan menemukan pintu belakang (*backdoor*) yang tidak diawasi, memungkinkannya menyelinap keluar tanpa terlihat.

Dalam *cybersecurity*, **backdoor** adalah celah kelemahan yang sengaja ditinggalkan oleh *programmer* atau administrator sistem dan jaringan untuk memintas mekanisme kontrol akses normal. Tujuan awalnya adalah untuk memudahkan *programmer* melakukan *troubleshooting* atau tugas-tugas administrasi. 

Namun, *backdoor* juga bisa dipasang oleh penyerang setelah mereka berhasil membobol sebuah organisasi. Tujuannya adalah untuk memastikan mereka memiliki akses persisten (*persistent access*) ke dalam sistem kapan pun mereka mau.

Begitu *hacker* masuk ke jaringan yang tidak aman melalui *backdoor*, mereka dapat menyebabkan kerusakan yang sangat masif, seperti:
* Menginstal *malware*.
* Melakukan **Denial of Service (DoS) attack** (serangan yang menargetkan jaringan atau server dengan membanjirinya menggunakan lalu lintas jaringan hingga lumpuh).
* Mencuri informasi privat.
* Mengubah pengaturan keamanan lain yang membuat sistem semakin rentan terhadap serangan lanjutan.

## Dampak Serangan terhadap Organisasi (Possible Impacts)
Serangan jaringan dapat memberikan dampak negatif yang sangat signifikan bagi sebuah organisasi. Berikut adalah beberapa konsekuensi utama yang mungkin terjadi:

### 1. Finansial (Financial)
Ketika sistem dilumpuhkan (misalnya oleh serangan DoS atau taktik lainnya), perusahaan akan terhambat dalam melakukan tugas-tugas yang menghasilkan pendapatan. Tergantung pada ukuran organisasi, gangguan operasi ini bisa merugikan hingga jutaan dolar. 

Selain itu, biaya perbaikan (*reparation costs*) untuk membangun ulang infrastruktur *software* dan pembayaran tebusan dalam jumlah besar akibat *ransomware* akan sangat membebani finansial perusahaan. Jika aktor jahat berhasil mengakses informasi pribadi klien atau pelanggan, perusahaan juga bisa menghadapi tuntutan hukum (*litigation*) dan biaya penyelesaian (*settlement costs*) yang besar jika pelanggan menempuh jalur hukum.

### 2. Reputasi (Reputation)
Serangan siber juga dapat merusak reputasi organisasi. Jika publik mengetahui bahwa sebuah perusahaan telah mengalami serangan siber, masyarakat akan mulai meragukan dan mengkhawatirkan praktik keamanan dari organisasi tersebut. Hilangnya kepercayaan ini bisa membuat pelanggan berhenti memberikan data pribadi mereka dan memilih untuk beralih ke kompetitor.

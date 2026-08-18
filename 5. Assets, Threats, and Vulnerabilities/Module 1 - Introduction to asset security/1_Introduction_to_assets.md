# Memahami Risk, Threat, dan Vulnerability

## Pentingnya Komunikasi dan Tiga Istilah Dasar
Ketika terjadi insiden keamanan (*security events*), Anda perlu bekerja sama dengan erat bersama tim Anda. Menyelesaikan masalah dengan cepat membutuhkan komunikasi yang jelas. Sebelumnya, Anda telah mempelajari tiga istilah dasar keamanan:
* **Risk (Risiko)**: Apa pun yang dapat memengaruhi kerahasiaan (*confidentiality*), integritas (*integrity*), atau ketersediaan (*availability*) dari sebuah aset.
* **Threat (Ancaman)**: Keadaan atau peristiwa apa pun yang dapat berdampak negatif pada aset.
* **Vulnerability (Kerentanan)**: Kelemahan yang dapat dieksploitasi oleh sebuah ancaman.

Meskipun dalam kehidupan sehari-hari kata-kata ini sering digunakan secara bergantian, dalam dunia keamanan siber, ketiganya mendeskripsikan konsep yang sangat spesifik saat merespons dan merencanakan insiden keamanan.

## Security Risk (Risiko Keamanan)
Rencana keamanan sangat bergantung pada bagaimana sebuah organisasi mendefinisikan risiko. Karena setiap organisasi memiliki aset berharga yang berbeda-beda, cara mereka menafsirkan dan menangani risiko juga akan berbeda.

Salah satu cara untuk menafsirkan risiko adalah dengan mempertimbangkan potensi efek negatif yang dapat ditimbulkan oleh suatu peristiwa pada bisnis. Konsep ini dapat disajikan dengan perhitungan sederhana:

**Likelihood (Kemungkinan) x Impact (Dampak) = Risk (Risiko)**

Sebagai analogi, Anda memiliki risiko terlambat saat mengendarai mobil ke tempat kerja. Peristiwa negatif ini lebih mungkin terjadi (*likelihood*) jika Anda mengalami ban bocor di jalan. Dampaknya (*impact*) bisa sangat serius, seperti kehilangan pekerjaan. Semua faktor ini memengaruhi bagaimana Anda merencanakan perjalanan setiap hari, dan hal yang sama berlaku untuk cara bisnis menangani risiko keamanan.

Secara umum, menghitung risiko di bidang ini bertujuan untuk:
* Mencegah peristiwa yang mahal dan mengganggu operasional.
* Mengidentifikasi perbaikan yang dapat dilakukan pada sistem dan proses.
* Menentukan risiko mana yang masih dapat ditoleransi oleh perusahaan.
* Memprioritaskan aset-aset kritis yang memerlukan perhatian lebih.

Dampak bisnis dari sebuah peristiwa negatif akan selalu bergantung pada aset dan situasinya. Fokus utama Anda sebagai profesional keamanan adalah berfokus pada sisi *likelihood* (kemungkinan) dari persamaan tersebut, yaitu dengan menangani faktor-faktor yang meningkatkan peluang terjadinya masalah.

## Risk Factors (Faktor Risiko)
Ada dua faktor risiko luas yang akan Anda hadapi di lapangan, yaitu **Threats** dan **Vulnerabilities**. Risiko sebuah aset untuk dirusak atau dirugikan sangat bergantung pada apakah sebuah ancaman berhasil memanfaatkan kerentanan yang ada.

Mari kita terapkan ini pada risiko terlambat ke tempat kerja. *Threat*-nya adalah paku yang menusuk ban Anda, karena ban memiliki *vulnerability* (rentan) terhadap benda tajam. Dalam hal perencanaan keamanan, Anda ingin mengurangi kemungkinan (*likelihood*) risiko ini dengan cara mengemudi di jalan yang bersih dari paku.

## Kategori Threat (Ancaman)
*Threats* adalah keadaan atau peristiwa yang dapat berdampak negatif pada aset. Meskipun ada banyak jenis ancaman, mereka umumnya dikategorikan menjadi dua jenis:
* **Intentional (Sengaja)**: Contohnya adalah *malicious hacker* (peretas jahat) yang mendapatkan akses ke informasi sensitif dengan menargetkan aplikasi yang salah konfigurasi (*misconfigured*).
* **Unintentional (Tidak Sengaja)**: Contohnya adalah seorang karyawan yang menahan pintu tetap terbuka untuk orang yang tidak dikenal, sehingga tanpa sadar memberikan mereka akses ke area terbatas.

Keduanya dapat menyebabkan insiden yang harus segera ditanggapi.

## Kategori Vulnerability (Kerentanan)
*Vulnerabilities* adalah kelemahan yang dapat dieksploitasi oleh ancaman. Ada berbagai macam kerentanan, tetapi mereka dapat dikelompokkan menjadi dua kategori utama:
* **Technical (Teknis)**: Contohnya adalah perangkat lunak yang salah konfigurasi (*misconfigured software*) yang dapat memberikan akses data penting kepada orang yang tidak berwenang.
* **Human (Manusia)**: Contohnya adalah karyawan yang pelupa dan menghilangkan kartu aksesnya di tempat parkir.

Baik kerentanan teknis maupun manusia, keduanya dapat berujung pada terjadinya risiko keamanan jika dieksploitasi oleh ancaman.

## Mengapa Asset Management itu Penting?
**Asset management** adalah proses melacak aset dan risiko yang memengaruhnya. Prinsip dasar dari proses ini sangat sederhana: *you can only protect what you know you have* (Anda hanya bisa melindungi apa yang Anda tahu bahwa Anda miliki).

Menjaga aset tetap aman membutuhkan sistem yang dapat diterapkan (*workable system*) agar bisnis dapat berjalan lancar. Sebagai contoh, sebuah bank harus memiliki uang tunai yang tersedia setiap hari untuk melayani nasabahnya. Peralatan, perangkat, dan proses harus ada untuk memastikan uang tersebut tersedia dan aman dari akses yang tidak sah.

Organisasi melindungi berbagai jenis aset, yang secara umum meliputi:
* **Digital assets**: Seperti data pelanggan atau catatan keuangan.
* **Information systems**: Sistem yang memproses data, seperti jaringan (*networks*) atau perangkat lunak (*software*).
* **Physical assets**: Aset fisik yang dapat mencakup fasilitas, peralatan, atau persediaan.
* **Intangible assets**: Aset tidak berwujud seperti reputasi *brand* atau kekayaan intelektual (*intellectual property*).

## Konsep Asset Classification
Terlepas dari jenisnya, setiap aset harus diklasifikasikan dan dicatat. **Asset classification** adalah praktik memberi label pada aset berdasarkan tingkat sensitivitas dan pentingnya aset tersebut bagi organisasi. 

Untuk menentukan sensitivitas dan nilai sebuah aset, sebuah organisasi biasanya harus mengetahui empat hal berikut:
1. Apa yang mereka miliki (*What you have*)
2. Di mana lokasinya (*Where it is*)
3. Siapa pemiliknya (*Who owns it*)
4. Seberapa penting aset tersebut (*How important it is*)

Klasifikasi aset membantu organisasi untuk menerapkan strategi manajemen risiko yang efektif, memprioritaskan sumber daya keamanan, mengurangi biaya IT, dan tetap mematuhi regulasi hukum yang berlaku.

## Tingkatan Klasifikasi Umum (Common Classification Levels)
Skema klasifikasi yang paling umum digunakan di berbagai organisasi terdiri dari empat tingkat:

* **Restricted**: Ini adalah tingkat tertinggi. Kategori ini dikhususkan untuk aset yang sangat sensitif, seperti informasi yang bersifat *need-to-know* (hanya boleh diketahui oleh pihak-pihak tertentu yang berkepentingan).
* **Confidential**: Merujuk pada aset yang jika bocor atau diungkapkan dapat memberikan dampak negatif yang signifikan bagi organisasi.
* **Internal-only**: Mendeskripsikan aset yang hanya tersedia untuk karyawan dan mitra bisnis internal.
* **Public**: Tingkat klasifikasi terendah. Aset-aset ini tidak akan memberikan konsekuensi negatif apa pun bagi organisasi jika dirilis atau diketahui oleh publik.

> **Catatan:** Meskipun banyak organisasi mengadopsi skema klasifikasi di atas, bisa ada variasi pada tingkat tertingginya. Sebagai contoh, organisasi pemerintah sering kali melabeli aset paling sensitif mereka sebagai *confidential* alih-alih *restricted*.

## Tantangan dalam Mengklasifikasikan Informasi
Mengidentifikasi pemilik (*owner*) dari aset fisik seperti gedung mungkin sangat mudah. Namun, mengidentifikasi pemilik untuk jenis aset lain, terutama **informasi**, bisa menjadi sangat rumit.

* **Tantangan Kepemilikan (Ownership):** Sebuah perusahaan mungkin memberikan laptop kepada karyawan agar mereka bisa bekerja secara *remote*. Anda mungkin berasumsi bahwa perusahaan adalah pemilik aset dalam situasi ini. Namun, bagaimana jika karyawan tersebut menggunakan laptop itu untuk urusan pribadi, seperti menyimpan foto-foto pribadinya?
* **Nilai Klasifikasi Ganda:** Kekhawatiran lain adalah informasi dapat memiliki beberapa nilai klasifikasi secara bersamaan. Sebagai contoh, bayangkan sebuah surat fisik yang dialamatkan kepada Anda melalui pos. Surat tersebut berisi beberapa informasi *public* yang aman untuk dibagikan (seperti nama Anda), tetapi juga berisi informasi yang cukup *confidential* yang lebih Anda sukai jika hanya tersedia untuk orang-orang tertentu (seperti alamat rumah atau nomor rekening Anda).

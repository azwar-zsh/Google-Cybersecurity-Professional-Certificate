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


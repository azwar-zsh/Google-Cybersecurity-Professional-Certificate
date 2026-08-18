# SSO, MFA, dan Identity and Access Management (IAM)

## Pendekatan Autentikasi yang Lebih Baik: SSO dan MFA
Kebanyakan perusahaan menjaga data mereka di balik sistem autentikasi menggunakan *username* dan *password*. Namun, kredensial ini saja sering kali tidak cukup. Untuk mengatasi hal ini, dua teknologi yang memanfaatkan tiga faktor autentikasi (*knowledge*, *ownership*, dan *characteristic*) menjadi sangat populer: **Single Sign-On (SSO)** dan **Multi-Factor Authentication (MFA)**.

### Single Sign-On (SSO)
SSO adalah teknologi yang menggabungkan beberapa *login* yang berbeda menjadi satu. Perusahaan beralih ke SSO karena tiga alasan utama: meningkatkan pengalaman pengguna (tidak perlu mengingat banyak *password*), menurunkan biaya manajemen layanan, dan meningkatkan keamanan secara keseluruhan dengan mengurangi jumlah titik akses yang bisa ditargetkan penyerang. SSO sangat membantu mengatasi *password fatigue*, yaitu kecenderungan orang menggunakan *password* yang sama di berbagai layanan yang merupakan risiko keamanan besar.

Cara kerja SSO adalah dengan mengotomatiskan pembentukan kepercayaan antara pengguna dan penyedia layanan menggunakan pihak ketiga yang tepercaya. Hal ini dilakukan melalui pertukaran *encrypted access tokens* antara *identity provider* dan *service provider*. Implementasi SSO umumnya mengandalkan dua protokol autentikasi: 
* **LDAP** (*Lightweight Directory Access Protocol*): Sebagian besar digunakan untuk transmisi informasi *on-premises*.
* **SAML** (*Security Assertion Markup Language*): Sebagian besar digunakan untuk transmisi informasi *off-premises* seperti di *cloud*. 
Kedua protokol ini sering digunakan bersama-sama.

Meskipun bermanfaat, SSO memiliki batasan karena masih mengandalkan satu bentuk autentikasi. Jika *password* hilang atau dicuri, informasi di berbagai layanan bisa terekspos.

### Multi-Factor Authentication (MFA)
Untuk mengatasi kelemahan SSO, hadir MFA yang mengharuskan pengguna memverifikasi identitas mereka dalam dua atau lebih cara untuk mengakses sistem. Konsepnya mirip dengan penggunaan ATM, di mana Anda membutuhkan kartu debit (sesuatu yang Anda miliki) dan nomor PIN (sesuatu yang Anda tahu).

MFA membangun manfaat dari SSO dengan meminta pengguna memberikan bukti identitas berdasarkan faktor-faktor berikut:
* **Something a user knows**: Sesuatu yang diketahui pengguna, seperti *username* dan *password*.
* **Something a user has**: Sesuatu yang dimiliki pengguna, seperti *one-time passcode* (OTP) yang dikirim via SMS.
* **Something a user is**: Karakteristik fisik pengguna, seperti sidik jari atau pemindaian wajah (*biometrics*).

Mewajibkan beberapa bentuk identifikasi adalah langkah keamanan yang sangat efektif, terutama di lingkungan *cloud*, karena mengurangi risiko autentikasi pengguna yang salah dengan mensyaratkan identifikasi yang sulit ditiru atau di-*brute force*.

## Identity and Access Management (IAM)
Keamanan bukan sekadar menggabungkan proses dan teknologi, tetapi memastikan keduanya menciptakan lingkungan yang aman. Dua prinsip keamanan fundamental yang membatasi akses ke sumber daya organisasi adalah:
1. **Principle of least privilege**: Pengguna hanya diberikan tingkat akses dan otorisasi minimum yang diperlukan untuk menyelesaikan tugas.
2. **Separation of duties** (atau *segregation of duties*): Prinsip bahwa pengguna tidak boleh diberikan tingkat otorisasi yang memungkinkan mereka menyalahgunakan sistem. Tanggung jawab dibagi di antara beberapa orang agar tidak ada satu orang yang memiliki terlalu banyak kendali.

Untuk menerapkan prinsip-prinsip ini, banyak bisnis menggunakan model AAA (*Authentication, Authorization, and Accounting*). Namun, ada kerangka kerja utama lain yang disebut **Identity and Access Management (IAM)**. IAM adalah kumpulan proses dan teknologi yang membantu organisasi mengelola identitas digital di lingkungan mereka. Baik AAA maupun IAM dirancang untuk mengautentikasi pengguna, menentukan hak akses mereka, dan melacak aktivitas mereka.

Proses dalam IAM mencakup beberapa tahap penting:

### 1. Authenticating Users
Memastikan pengguna yang tepat mencoba mengakses sumber daya dengan meminta bukti identitas. Verifikasi ini umumnya dilakukan melalui kredensial *login*, serta alat seperti SSO dan MFA yang memanfaatkan faktor *knowledge*, *ownership*, dan *characteristic*.

### 2. User Provisioning
Sistem *back-end* perlu memverifikasi keakuratan informasi pengguna melalui proses *user provisioning*, yaitu proses membuat dan memelihara identitas digital pengguna (misalnya, membuat akun baru untuk instruktur dengan akses ke sumber daya khusus). Sebagai analis keamanan, Anda juga akan terlibat dalam **deprovisioning**, yaitu praktik penting untuk menghapus hak akses pengguna ketika mereka tidak lagi membutuhkannya.

### 3. Granting Authorization
Setelah pengguna diautentikasi, jaringan harus memastikan sumber daya yang tepat tersedia bagi mereka. Ada tiga kerangka kerja umum yang digunakan organisasi untuk menangani otorisasi:

* **Mandatory Access Control (MAC)**: Kerangka kerja paling ketat. Otorisasi didasarkan pada prinsip *need-to-know* dan harus diberikan secara manual oleh otoritas pusat atau administrator sistem. Sering digunakan di penegak hukum atau militer. Dikenal juga sebagai *non-discretionary control* karena akses tidak diberikan atas kebijakan pemilik data.
* **Discretionary Access Control (DAC)**: Diterapkan ketika pemilik data memutuskan tingkat akses yang sesuai. Contohnya adalah saat pemilik folder Google Drive membagikan akses *editor* atau *viewer* kepada orang lain.
* **Role-Based Access Control (RBAC)**: Otorisasi ditentukan oleh peran pengguna dalam organisasi. Misalnya, pengguna di departemen pemasaran memiliki akses ke analitik pengguna tetapi tidak ke administrasi jaringan.

### Access Control Technologies
Pengguna sering kali merasakan autentikasi dan otorisasi sebagai satu pengalaman yang mulus berkat teknologi kontrol akses yang dikonfigurasi untuk bekerja bersama. Sistem IAM atau AAA biasanya terdiri dari direktori pengguna, seperangkat alat untuk mengelola data di direktori tersebut, sistem otorisasi, dan sistem audit. 

Beberapa organisasi membangun solusi internal (*in-house*) yang disesuaikan dengan kebutuhan mereka, meskipun ini memakan banyak waktu dan sumber daya. Oleh karena itu, banyak organisasi memilih untuk melisensikan solusi pihak ketiga. Namun, perlu diingat bahwa sekadar menggabungkan alat tidak cukup; teknologi ini harus dikonfigurasi dengan benar untuk menyediakan lingkungan yang aman.

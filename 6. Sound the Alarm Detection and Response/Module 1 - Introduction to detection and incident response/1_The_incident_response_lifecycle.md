# Kerangka Kerja Respons Insiden dan Dokumentasi

## Kerangka Kerja Respons Insiden
Kerangka kerja respons insiden (*incident response framework*) memberikan struktur yang dibutuhkan organisasi untuk menangani insiden keamanan secara efektif, konsisten, dan terstandarisasi. Dalam konteks ini, fokus utama kita adalah pada **NIST CSF** (*Cybersecurity Framework*). 

Sebagai pengingat, lima fungsi inti dari NIST CSF adalah: *Identify, Protect, Detect, Respond,* dan *Recover*. Sebagai seorang analis keamanan, Anda akan sangat terlibat dalam tiga tahap terakhir: mendeteksi insiden, meresponsnya, dan menerapkan tindakan pemulihan (*recovery*).

Selain NIST CSF, terdapat pula **Siklus Hidup Respons Insiden NIST** (*NIST Incident Response Lifecycle*) yang memiliki sub-langkah lebih spesifik yang didedikasikan untuk penanganan insiden:
1. **Preparation** (Persiapan)
2. **Detection and Analysis** (Deteksi dan Analisis)
3. **Containment, Eradication, and Recovery** (Penahanan, Pemberantasan, dan Pemulihan)
4. **Post-Incident Activity** (Aktivitas Pasca-Insiden)

Penting untuk dicatat bahwa siklus hidup insiden bukanlah proses linier, melainkan sebuah **siklus**. Langkah-langkah di dalamnya dapat tumpang tindih (*overlap*) seiring dengan ditemukannya bukti atau informasi baru selama penyelidikan berlangsung.

## Perbedaan Event dan Incident
Sebelum menyelami proses deteksi dan respons, kita harus memahami perbedaan mendasar antara *event* (peristiwa) dan *incident* (insiden). Menurut NIST, insiden adalah kejadian yang membahayakan kerahasiaan, integritas, atau ketersediaan informasi, atau merupakan pelanggaran terhadap kebijakan keamanan dan prosedur yang berlaku.

* **Event (Peristiwa)**: Kejadian apa pun yang dapat diamati (*observable*) pada jaringan, sistem, atau perangkat. 
  * *Contoh:* Seorang pengguna lupa kata sandi emailnya, lalu meminta *reset password* dan berhasil mengubahnya. Sistem akan mencatat (*log*) permintaan ini sebagai bukti bahwa sesuatu telah terjadi, namun tidak ada kebijakan keamanan yang dilanggar.
* **Incident (Insiden)**: Sebuah *event* yang berimplikasi pada pelanggaran keamanan atau ancaman.
  * *Contoh:* Alih-alih pemilik sah, seorang *threat actor* (aktor jahat) yang berhasil memulai permintaan perubahan kata sandi dan mengambil alih akun tersebut. Ini adalah *event* (karena tercatat di log sistem) sekaligus *insiden keamanan* (karena melanggar kebijakan dan mengakses akun secara ilegal).

**Prinsip Utama:** Semua insiden keamanan adalah sebuah *event*, tetapi **tidak semua *event* adalah insiden keamanan**.

## Investigasi dan Dokumentasi Insiden
Sama seperti seorang detektif yang menangani tempat kejadian perkara dengan hati-hati, seorang analis keamanan harus mendokumentasikan bukti dan temuan mereka selama investigasi. Investigasi insiden bertujuan untuk mengungkap **5 W** dari sebuah insiden:
* **Who**: Siapa yang memicu insiden?
* **What**: Apa yang sebenarnya terjadi?
* **When**: Kapan insiden itu terjadi?
* **Where**: Di mana insiden itu terjadi (sistem/jaringan mana)?
* **Why**: Mengapa insiden itu terjadi (apa motif atau akar masalahnya)?

Melacak informasi ini sangat krusial, tidak hanya selama investigasi berlangsung, tetapi juga saat penutupan kasus ketika Anda harus menulis laporan akhir (*final report*). 

Untuk mengelola semua informasi ini, analis keamanan menggunakan **analyst journal** (jurnal pengendali insiden). Jurnal ini adalah bentuk dokumentasi terpusat yang digunakan dalam respons insiden untuk mencatat detail, temuan, dan langkah-langkah yang diambil secara *real-time*, sehingga informasi selalu mudah diakses dan direferensikan kapan pun Anda membutuhkannya.
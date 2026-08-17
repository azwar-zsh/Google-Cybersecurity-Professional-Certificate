#  Komunitas Linux dan Dukungan Terintegrasi (Integrated Support)

## Komunitas Linux (Linux Community)
Linux memiliki komunitas online yang sangat besar dan menjadi sumber daya luar biasa bagi pengguna dari semua tingkat keahlian. Anda hampir selalu bisa menemukan jawaban atas pertanyaan Anda hanya dengan pencarian online sederhana. 

Melakukan *troubleshooting* dengan mencari dan membaca diskusi online adalah cara yang sangat efektif untuk melihat bagaimana orang lain menyelesaikan masalah yang sama dengan Anda. Ini juga merupakan cara yang bagus bagi pemula untuk belajar lebih banyak tentang Linux.

Salah satu sumber daya tepercaya untuk *troubleshooting* masalah Linux adalah **UNIX and Linux Stack Exchange**. Ini adalah situs web tanya jawab di mana anggota komunitas dapat saling bertanya dan menjawab pertanyaan seputar Linux. Jawaban dari komunitas ini menggunakan sistem *voting*, sehingga jawaban dengan kualitas tertinggi akan otomatis ditampilkan di bagian atas. Banyak pertanyaan di sana berkaitan dengan topik spesifik dari pengguna tingkat lanjut, yang bisa sangat membantu Anda saat terus mendalami penggunaan Linux.

## Dukungan Linux Terintegrasi (Integrated Linux Support)
Selain mengandalkan komunitas online, Linux juga memiliki beberapa perintah (*commands*) bawaan yang bisa Anda gunakan langsung di terminal untuk mendapatkan bantuan.

### man
Perintah `man` (singkatan dari "manual") menampilkan informasi detail tentang perintah lain dan cara kerjanya. Untuk mencari informasi, cukup ketik `man` diikuti dengan nama perintahnya. Sebagai contoh, mengetik `man chown` akan mengembalikan informasi rinci tentang `chown`, termasuk berbagai *options* yang bisa Anda gunakan bersamanya. Output dari perintah ini sering disebut sebagai "**man page**".

### apropos
Terkadang *man page* bisa sangat panjang dan sulit dibaca jika Anda hanya mencari kata kunci tertentu. Di sinilah perintah `apropos` berperan. Perintah ini mencari deskripsi *man page* untuk *string* atau kata kunci yang Anda tentukan. 

Anda juga bisa menyertakan *option* `-a` untuk mencari beberapa kata sekaligus. Sebagai contoh, mengetik `apropos -a graph editor` akan menampilkan *man page* yang mengandung kata "graph" **dan** "editor" di dalam deskripsinya.

### whatis
Jika Anda tidak membutuhkan deskripsi yang panjang dan detail, gunakan perintah `whatis`. Perintah ini menampilkan deskripsi dari sebuah perintah hanya dalam satu baris. Sebagai contoh, mengetik `whatis nano` akan langsung memberikan gambaran umum tentang fungsi `nano`. 

Perintah ini sangat berguna sebagai pengingat cepat, atau ketika Anda mendengar perintah baru dari rekan kerja atau sumber online dan hanya ingin tahu fungsi dasarnya secara sekilas tanpa harus membaca seluruh manual.


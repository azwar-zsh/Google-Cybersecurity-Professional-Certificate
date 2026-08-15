# Komunikasi Lapisan Jaringan dan Pengalamatan IP (Network Layer & IP Addressing)

Lapisan 3 dalam model OSI, yaitu *network layer*, bertanggung jawab untuk mengorganisasi pengalamatan (*addressing*) dan pengiriman paket data dari perangkat sumber (*host*) menuju perangkat tujuan melintasi berbagai jaringan di internet. Router memanfaatkan informasi pada *header* protokol internet (IP) untuk meneruskan paket dari satu router ke router berikutnya berdasarkan tabel perutean (*routing tables*). Istilah paket data sering disebut sebagai **IP packet** pada koneksi TCP, atau **datagram** pada koneksi UDP.

## Format Paket IPv4
Paket IPv4 terdiri dari dua bagian utama, yaitu *header* dan *data section*. Ukuran *header* IPv4 berkisar antara 20 hingga 60 byte, di mana 20 byte pertama merupakan informasi tetap (*fixed set*) dan sisanya (0 hingga 40 byte) berupa bidang opsi (*options*). Bagian *data* berisi pesan aktual yang ditransfer (seperti data halaman web atau teks email) dengan ukuran maksimal keseluruhan paket IPv4 mencapai 65.535 byte.

Bidang (*fields*) di dalam header IPv4 meliputi:
* **Version (VER):** Komponen 4-bit yang mengidentifikasi versi protokol yang digunakan (misalnya IPv4).
* **IP Header Length (HLEN / IHL):** Menunjukkan panjang *header* paket dan titik awal segmen data.
* **Type of Service (ToS):** Memberikan informasi prioritas agar router dapat menjaga *Quality of Service* (QoS) pada jaringan.
* **Total Length:** Mengomunikasikan panjang total seluruh paket IP (termasuk *header* dan *data*).
* **Identification:** Memberikan pengidentifikasi unik bagi seluruh fragmen dari paket asli agar dapat dirakit kembali di perangkat tujuan.
* **Flags:** Menginformasikan perangkat perutean apakah paket mengalami fragmentasi dan apakah masih ada fragmen lanjutan dalam transmisi.
* **Fragmentation Offset:** Memberi tahu router letak posisi fragmen di dalam paket aslinya.
* **Time to Live (TTL):** Penghitung (*counter*) batas masa hidup paket yang dikurangi satu setiap melewati router untuk mencegah perputaran paket tanpa henti. Jika nilai mencapai nol, paket akan dibuang dan router mengirimkan pesan galat *ICMP Time Exceeded* ke pengirim.
* **Protocol:** Menunjukkan protokol yang digunakan pada bagian data paket (misalnya TCP atau UDP).
* **Header Checksum:** Digunakan untuk mendeteksi kerusakan pada *header* IP selama transit; paket yang rusak akan langsung dibuang.
* **Source IP Address:** Alamat IPv4 milik perangkat pengirim.
* **Destination IP Address:** Alamat IPv4 milik perangkat tujuan.
* **Options:** Bidang opsional untuk menerapkan parameter keamanan khusus jika nilai HLEN lebih besar dari 5.

## Perbedaan IPv4 dan IPv6
Pertumbuhan pesat perangkat yang terhubung ke internet memicu terjadinya kehabisan alamat (*IPv4 address exhaustion*), yang kemudian melahirkan IPv6 sebagai solusinya.

* **Format dan Panjang Alamat:** IPv4 berukuran 32-bit (4 byte) dan ditulis dalam empat angka desimal yang dipisahkan oleh titik (rentang 0–255), menyediakan sekitar 4,3 miliar alamat. IPv6 berukuran 128-bit (16 byte) dan ditulis dalam delapan kelompok heksadesimal yang dipisahkan tanda titik dua, menyediakan hingga 340 *undecillion* alamat. Penulisan angka nol berurutan pada IPv6 dapat disingkat menggunakan titik dua ganda (`::`).
* **Struktur Header:** *Header* IPv6 jauh lebih sederhana dan efisien karena menghilangkan bidang *IHL*, *Identification*, dan *Flags*, serta memperkenalkan bidang baru bernama **Flow Label** untuk menandai paket yang membutuhkan penanganan khusus.
* **Keamanan dan Performa:** IPv6 menawarkan perutean yang lebih efisien serta meniadakan tabrakan alamat privat (*address collisions*) yang kerap terjadi pada IPv4.

## Alamat IP Publik vs. Pribadi dan Alamat MAC
Alamat IP berfungsi sebagai pengenal logis perangkat di internet. Alamat IP publik ditetapkan oleh ISP dan mewakili identitas seluruh perangkat di jaringan lokal saat berkomunikasi ke internet luar (seperti halnya satu alamat surat untuk seluruh penghuni rumah). Sebaliknya, alamat IP pribadi (*private IP*) hanya berlaku dan terlihat di dalam jaringan lokal internal agar antardevice dapat saling berkomunikasi secara privat.

Selain alamat IP, komunikasi jaringan memanfaatkan alamat fisik yang disebut **MAC Address** (*Media Access Control*). Alamat MAC adalah pengenal alfanumerik permanen pada setiap antarmuka fisik perangkat. Sakelar (*switch*) membaca alamat MAC tujuan dari bingkai data yang masuk dan menyimpannya di dalam tabel alamat MAC (*MAC address table*) untuk mengarahkan lalu lintas data secara tepat ke *port* tujuan.

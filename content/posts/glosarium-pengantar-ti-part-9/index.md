---
title: "Glosarium Pengantar TI Part 9: Jaringan Komputer dan Komunikasi Data"
date: 2026-11-29T15:05:00+07:00
draft: false
tags: ["Glosarium", "Teknologi Informasi", "Jaringan Komputer", "Komunikasi Data", "Topologi", "Protokol", "TCP/IP", "Keamanan Jaringan"]
categories: ["Glosarium", "Teknologi"]
summary: "Glosarium istilah jaringan komputer dan komunikasi data, dari definisi dan lima komponennya sampai topologi, model OSI dan TCP/IP, multiplexing, pengendalian kesalahan, serta CIA Triad."
ShowToc: true
TocOpen: false
series: []

cover:
    image: "cover.png"
    alt: "Diagram cetak biru jaringan: klien nirkabel ke access point, lalu switch, router, dan awan WAN, dengan jejak paket"
    caption: ""
    relative: true
---

## Pendahuluan

Ada satu perangkat kecil di rumah yang menyala dua puluh empat jam dan jarang saya sentuh. Lampunya berkedip sepanjang hari, kadang cepat, kadang pelan, bahkan ketika tidak ada yang sedang membuka apa pun. Dulu saya pikir itu cuma hiasan. Sekarang saya tahu lampu itu sedang melaporkan pekerjaan yang tidak pernah berhenti: ada perangkat yang meminta alamat, ada paket yang lewat, ada percakapan yang terus berlangsung meski tidak ada manusia yang terlibat.

Jaringan termasuk bagian teknologi informasi yang paling sering dipakai dan paling jarang dipikirkan. Kita membuka edlink sebelum kelas, mengirim tugas dari laptop, menonton video sambil makan malam, dan semuanya berjalan tanpa upacara apa pun. Baru ketika gagal, kita sadar betapa banyak hal bergantung pada satu kabel atau satu sinyal yang sebelumnya tidak pernah kita anggap penting.

Materi Pertemuan 13 membuka dengan dua pertanyaan yang sangat mendasar. Bagaimana antar mesin saling terhubung, dan bagaimana pesannya sampai utuh. Pertanyaan pertama terdengar seperti urusan gambar dan kabel. Pertanyaan kedua terdengar seperti urusan teknis yang membosankan. Padahal dua-duanya menjelaskan hal yang sama dari dua sisi: jaringan bukan sekadar ada jalur, tetapi jalur itu harus bisa dipercaya.

Definisinya di materi juga sederhana: jaringan komputer adalah sekumpulan perangkat komputer beserta komponen pendukungnya yang saling terhubung agar dapat bertukar data, sumber daya, dan informasi, melalui kabel atau tanpa kabel. Yang paling saya ingat dari kalimat itu bukan kata terhubung, melainkan kata berbagi. Dua laptop yang berdampingan di meja yang sama, masing-masing dengan koneksi internet sendiri, tidak membentuk jaringan. Yang menjadikannya jaringan adalah ketika ada sesuatu yang dipakai bersama.

Materi membagi pertemuannya menjadi empat bagian. Pertama apa itu jaringan, asal usulnya, tujuan, dan tiga komponennya. Kedua jenis dan topologinya, dari cakupan wilayah sampai bentuk gambar yang sering muncul di soal ujian. Ketiga komunikasi data, yaitu perjalanan pesan dari satu perangkat ke perangkat lain. Keempat protokol dan keamanan, yaitu aturan yang membuat perjalanan itu mungkin dan aman.

Satu catatan soal penomoran. Materi ini adalah Pertemuan 13, tetapi di blog ini ia menjadi part kesembilan karena saya sudah menulis multimedia, yang di materi justru Pertemuan 14, lebih dulu. Urutannya jadi terbalik. Isinya tidak, karena jaringan tetap dibahas sebelum multimedia di kelas, dan beberapa istilah di sini justru sudah saya sebut sambil lalu di tulisan sebelumnya.

Beberapa istilah juga sudah pernah mampir di part lain dengan sudut pandang berbeda. [Bandwidth](/posts/glosarium-pengantar-ti-part-1/#bandwidth), [Ethernet](/posts/glosarium-pengantar-ti-part-1/#ethernet), dan [protokol](/posts/glosarium-pengantar-ti-part-1/#protokol) ada di part 1, ketika yang dibahas adalah perangkat keras. [Malware](/posts/glosarium-pengantar-ti-part-2/#malware) dan [ransomware](/posts/glosarium-pengantar-ti-part-2/#ransomware) ada di part 2, ketika yang dibahas adalah ancaman perangkat lunak. [Network engineer](/posts/glosarium-pengantar-ti-part-3/#network-engineer) dan [cybersecurity analyst](/posts/glosarium-pengantar-ti-part-3/#cybersecurity-analyst) ada di part 3, ketika yang dibahas adalah profesi. Di sini ketiganya muncul lagi sebagai bagian dari satu sistem yang harus bekerja bersama.

Ada juga beberapa hal yang materinya sebut secara umum, padahal di lapangan sudah punya versi yang lebih baru, jadi saya pakai versi terbaru. Hub yang sekarang nyaris hanya barang lama di gudang. Kabel UTP yang kategorinya sudah naik beberapa tingkat. WPA2 yang sejak lama wajib didampingi WPA3. HTTP yang sudah sampai versi ketiga. IPv4 yang mulai tergeser IPv6. Dan 4G yang sudah masuk generasi 5G-Advanced. Versi barunya saya sebutkan langsung di entri yang bersangkutan, karena tulisan ini memang catatan pribadi, bukan makalah dengan daftar rujukan.

### Mulai membaca dari mana?

Kalau bingung mau mulai dari mana, beberapa jalur ini mungkin bisa membantu:

- **Dari definisi ke bentuknya:** [jaringan komputer](#jaringan-komputer) → [topologi jaringan](#topologi-jaringan) → [LAN](#lan-local-area-network) → [MAN](#man-metropolitan-area-network) → [WAN](#wan-wide-area-network) → [PAN](#pan-personal-area-network) → [star](#star-topologi-star) → [bus](#bus-topologi-bus) → [ring](#ring-topologi-ring) → [mesh](#mesh-topologi-mesh) → [tree](#tree-topologi-tree).

- **Menelusuri satu pesan:** [komunikasi data](#komunikasi-data) → [lima komponen komunikasi data](#lima-komponen-komunikasi-data) → [pengirim](#pengirim-sender) → [pesan](#pesan-message) → [enkoding](#enkoding-encoding) → [media transmisi](#media-transmisi) → [transmisi](#transmisi-transmission) → [dekoding](#dekoding-decoding) → [penerima](#penerima-receiver) → [akurasi](#akurasi-accuracy).

- **Cara mesin menyepakati aturan:** [protokol](#protokol-protocol) → [sintaks, semantik dan timing](#sintaks-semantik-dan-timing) → [OSI](#osi-open-systems-interconnection) → [TCP/IP](#tcpip) → [IP](#ip-internet-protocol) → [HTTP](#http-hypertext-transfer-protocol) → [SMTP](#smtp-simple-mail-transfer-protocol) → [FTP dan SFTP](#ftp-dan-sftp).

- **Ketika satu jalur dipakai bersama:** [bandwidth](#bandwidth) → [throughput](#throughput) → [latensi](#latensi-latency) → [jitter](#jitter) → [multiplexing](#multiplexing) → [FDM](#fdm-frequency-division-multiplexing) → [TDM](#tdm-time-division-multiplexing) → [WDM](#wdm-wavelength-division-multiplexing).

- **Menjaga pesan tetap utuh dan aman:** [CIA Triad](#cia-triad) → [kerahasiaan](#kerahasiaan-confidentiality) → [integritas](#integritas-integrity) → [ketersediaan](#ketersediaan-availability) → [enkripsi](#enkripsi) → [autentikasi](#autentikasi-authentication) → [firewall](#firewall) → [VPN](#vpn-virtual-private-network) → [IDS dan IPS](#ids-dan-ips) → [zero trust](#zero-trust).

- **Perangkat yang ada di ruang jaringan:** [NIC](#nic-network-interface-card) → [hub](#hub) → [switch](#switch) → [router](#router) → [access point](#access-point-ap) → [modem](#modem) → [gateway](#gateway).

## Isi

## A

### Access Point (AP)

**Access point** adalah perangkat yang memancarkan sinyal Wi-Fi dan menjadi pintu masuk perangkat nirkabel ke jaringan kabel.

Materi hanya menyebut gelombang radio sebagai media, tanpa membahas perangkat yang memancarkannya. Di rumah, fungsi itu biasanya menyatu di dalam router yang diberikan penyedia internet, satu kotak hitam dengan dua antena yang diletakkan di dekat jendela. Di kampus, access point dipasang di langit-langit setiap koridor dan jumlahnya puluhan, semuanya tersambung ke switch yang sama lewat kabel.

Yang sering terlewat, access point bukan penguat sinyal. Ia titik akses, bukan pemancar ulang. Perangkat yang terlalu jauh dari access point tetap lemah, dan menambah access point di tengah ruangan hanya menolong jika kabelnya juga sampai ke sana. Itulah sebabnya kabel masih menjadi tulang punggung jaringan nirkabel. Tanpa kabel ke access point, Wi-Fi hanya siaran tanpa isi.

Access point juga bukan hal yang bisa ditambah tanpa batas. Dua access point yang berdekatan di kanal yang sama akan saling mengganggu, dan pengguna yang berpindah ruangan harus menunggu perangkatnya memilih ulang. Wi-Fi 6 dan Wi-Fi 7 mengurangi masalah ini dengan cara berbagi kanal yang lebih rapi, tetapi tidak menghapusnya.

**Terkait:** [Wi-Fi](#wi-fi), [Wireless (Nirkabel)](#wireless-nirkabel), [Switch](#switch), [Router](#router)

### Akurasi (Accuracy)

**Akurasi** adalah salah satu dari empat fitur kualitas komunikasi data, yaitu keadaan ketika data yang sampai persis sama dengan data yang dikirim, tanpa kesalahan maupun distorsi di perjalanan.

Fitur ini paling mudah dijelaskan lewat kegagalan. Bayangkan transfer bank yang nominalnya berubah satu digit di tengah jalan, atau pesan yang tiba dengan satu huruf bergeser sehingga artinya berbalik. Jaringan bisa saja tetap tersambung dan tetap cepat, tetapi kalau akurasinya hilang, seluruh gunanya ikut hilang.

Materi menempatkan akurasi bersebelahan dengan bandwidth, keandalan, dan keamanan. Empat-empatnya sama penting, tetapi bandwidth yang paling sering dibicarakan orang karena paling mudah diukur. Akurasi jarang dibahas sampai ia gagal, dan kegagalannya biasanya tidak terlihat: file yang terunduh utuh secara ukuran bisa saja berbeda satu bit di dalamnya.

Menjaga akurasi adalah pekerjaan lapisan bawah. Deteksi kesalahan menemukan kerusakan, koreksi kesalahan memperbaikinya, dan protokol transport meminta ulang bagian yang hilang. Semuanya berjalan tanpa kita lihat, dan kita baru sadar harganya ketika salah satu lapisan itu dimatikan.

**Terkait:** [Keandalan (Reliability)](#keandalan-reliability), [Deteksi Kesalahan (Error Detection)](#deteksi-kesalahan-error-detection), [Integritas (Integrity)](#integritas-integrity), [CRC (Cyclic Redundancy Check)](#crc-cyclic-redundancy-check)

### ARPANET

**ARPANET** adalah jaringan penelitian yang dibangun Departemen Pertahanan Amerika Serikat pada akhir 1960-an, menghubungkan universitas dan lembaga penelitian, dan dianggap sebagai awal internet modern.

Materi menyebutnya sebagai proyek untuk menghubungkan lembaga penelitian secara aman dan cepat. Yang menarik justru alasan di baliknya. Jaringan itu dirancang agar tetap bisa berfungsi walau sebagian simpulnya hancur, dan gagasan itulah yang melahirkan pengiriman data secara terpotong-potong, bukan sebagai satu saluran utuh dari ujung ke ujung.

Kronologinya sedikit berbeda dari yang biasa diceritakan. ARPANET mulai beroperasi pada 1969 dengan empat simpul, memakai protokol awal yang disebut NCP, lalu berpindah ke TCP/IP pada 1983. Materi menempatkan TCP/IP di awal 1980-an dan itu tepat, karena Vinton Cerf dan Bob Kahn sudah menerbitkan rancangannya sejak 1974. ARPANET sendiri resmi dihentikan pada 1990, setelah perannya digantikan jaringan lain yang lebih besar.

Yang membuatnya penting bukan ukurannya. Empat simpul bukan pencapaian besar. Yang penting adalah pembuktian bahwa komputer dari merek dan sistem operasi berbeda bisa berbicara dalam satu bahasa, dan bahwa bahasa itu bisa disepakati oleh banyak pihak yang tidak saling percaya.

**Terkait:** [TCP/IP](#tcpip), [Protokol (Protocol)](#protokol-protocol), [Jaringan Komputer](#jaringan-komputer), [IP (Internet Protocol)](#ip-internet-protocol)

### Asinkron (Asynchronous)

**Asinkron** adalah cara pengiriman data yang tidak memakai satu sinyal waktu bersama, melainkan mengirim byte demi byte dengan jeda yang tidak tetap, dan setiap karakter dibawa oleh bit awal serta bit akhir.

Contoh yang paling dekat adalah papan ketik. Setiap ketukan dikirim sebagai satu karakter lengkap dengan penanda kapan karakter itu mulai dan kapan berakhir. Karena penerima tidak perlu tahu kapan ketukan berikutnya datang, papan ketik bisa diam beberapa menit lalu tiba-tiba mengirim lagi, dan semuanya tetap terbaca.

Kelebihannya sederhana: perangkat tidak perlu menyamakan jam lebih dulu, sehingga rangkaiannya murah. Kekurangannya, sebagian kapasitas terbuang untuk bit penanda, dan kecepatannya tidak bisa terlalu tinggi.

Satu hal yang mudah tertukar: asinkron dalam istilah jaringan berbeda dari asinkron dalam pemrograman. Di jaringan, ia soal waktu pengiriman bit. Di pemrograman, ia soal kode yang tidak menunggu tugas lain selesai. Dua-duanya memakai kata yang sama untuk gagasan yang mirip, yaitu tidak terikat satu jadwal, tetapi konteksnya tidak berhubungan.

**Terkait:** [Sinkron (Synchronous)](#sinkron-synchronous), [Isochronous](#isochronous), [Sinkronisasi Transmisi](#sinkronisasi-transmisi)

### Autentikasi (Authentication)

**Autentikasi** adalah proses memverifikasi identitas pengirim dan penerima, lewat kata sandi, token, atau sertifikat digital.

Materi menyebutnya sebagai salah satu dari empat mekanisme yang menjaga CIA Triad. Perannya sering diremehkan karena dianggap bagian dari enkripsi, padahal keduanya berbeda. Enkripsi membuat pesan tidak terbaca orang lain. Autentikasi memastikan pesan itu benar-benar datang dari orang yang mengaku mengirimnya.

Kesalahpahaman ini punya contoh nyata. Situs yang memakai HTTPS bisa dipastikan terenkripsi, tetapi belum tentu situs yang benar. Kalau sertifikatnya diterbitkan untuk domain yang mirip, koneksi tetap aman secara teknis dan penipuannya tetap berhasil. Enkripsi melindungi isi, autentikasi melindungi lawan bicara.

Praktiknya sudah bergerak jauh dari kata sandi tunggal. Autentikasi dua faktor sekarang standar untuk layanan penting, dan passkey berbasis kunci publik mulai menggantikan kata sandi karena tidak bisa dicuri lewat pesan palsu. Materi hanya menyebut kata sandi, token, dan sertifikat, dan ketiganya masih benar, hanya saja bentuk tokennya sekarang lebih sering berupa kunci kriptografi daripada deretan angka.

**Terkait:** [Enkripsi](#enkripsi), [TLS (Transport Layer Security)](#tls-transport-layer-security), [Zero Trust](#zero-trust), [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality)

## B

### Bandwidth

**Bandwidth** adalah kapasitas saluran untuk mentransfer data per satuan waktu, biasanya diukur dalam bit per detik.

Materi memakai perumpamaan lebar jalan, dan itu perumpamaan yang sudah lama dipakai karena memang tepat sampai batas tertentu. Jalan yang lebih lebar bisa memuat lebih banyak kendaraan bersamaan. Tetapi jumlah kendaraan yang benar-benar lewat tetap bergantung pada kemacetan, lampu lalu lintas, dan kondisi jalannya. Di jaringan, kemacetan itu bernama antrean, dan hasil akhirnya terukur sebagai [throughput](#throughput).

Angka bandwidth yang tertulis di kemasan kabel, kartu jaringan, atau paket internet adalah batas atas. Kenyataannya selalu lebih rendah, dan itu bukan kebohongan pemasaran, melainkan cara kerja jaringan. Setiap paket membawa alamat, penanda, dan pemeriksaan kesalahan, jadi sebagian kapasitas terpakai untuk hal yang tidak pernah sampai ke pengguna.

Di part 1 saya sempat membahas istilah ini dari sisi perangkat keras, ketika yang dibandingkan adalah lebar jalur antarkomponen di dalam komputer. Di sini konteksnya berpindah ke jaringan antar mesin, tetapi gagasannya sama: yang menentukan kecepatan bukan hanya lebar jalur, tetapi juga siapa yang memakainya dan seberapa rapi antreannya.

**Terkait:** [Throughput](#throughput), [Latensi (Latency)](#latensi-latency), [Multiplexing](#multiplexing), [Bandwidth (part 1)](/posts/glosarium-pengantar-ti-part-1/#bandwidth)

### Bus (Topologi Bus)

**Topologi bus** adalah susunan jaringan di mana semua komputer terhubung ke satu kabel utama yang disebut backbone, dan data dikirim melalui kabel itu ke semua komputer.

Materi menyebutnya sederhana dan hemat biaya, dengan risiko kabel utama rusak membuat seluruh jaringan terganggu. Itu penilaian yang tepat, tetapi ada satu hal yang tidak disebut: topologi ini sudah praktis ditinggalkan. Jaringan bus di era 1980-an memakai kabel koaksial tipis yang harus diakhiri terminator di kedua ujungnya, dan setiap sambungan adalah titik lemah. Menambah satu komputer berarti memutus kabel di tengahnya.

Masalah terbesarnya adalah tabrakan. Karena semua perangkat berbagi satu kabel, dua komputer yang mengirim bersamaan akan saling menimpa, dan keduanya harus mengulang. Semakin banyak komputer, semakin sering tabrakan, dan kinerjanya menurun tajam. Teknologi ini bertahan cukup lama karena murah, lalu digantikan switch yang memberi setiap perangkat jalurnya sendiri.

Istilah bus sendiri masih hidup di tempat lain, yaitu bus sistem di dalam komputer yang menghubungkan CPU, memori, dan perangkat masukan keluaran. Di sana ia tetap dipakai, karena jaraknya pendek dan jumlah perangkatnya tetap.

**Terkait:** [Topologi Jaringan](#topologi-jaringan), [Star (Topologi Star)](#star-topologi-star), [Hub](#hub), [Switch](#switch)

## C

### CIA Triad

**CIA Triad** adalah tiga prinsip dasar keamanan informasi: kerahasiaan, integritas, dan ketersediaan.

Materi menempatkannya sebagai fondasi seluruh pembahasan keamanan, dan urutan hurufnya sering dihafal sebagai tiga kata. Yang lebih penting adalah memahami bahwa ketiganya bisa rusak secara terpisah, dan memperbaiki satu belum tentu memperbaiki yang lain.

Contoh yang membedakan ketiganya cukup jelas. Berkas nilai mahasiswa yang bisa dibaca orang luar melanggar kerahasiaan. Berkas yang sama, dengan satu angka diubah diam-diam, melanggar integritas. Berkas yang benar dan utuh tetapi servernya mati selama ujian melanggar ketersediaan. Tiga kegagalan berbeda pada objek yang sama.

Kebanyakan orang mengira keamanan berarti kerahasiaan saja, karena itu bagian yang paling terlihat dari cerita film. Materi menutup bagian ini dengan koreksi halus: keamanan itu tiga hal, bukan satu. Serangan pada salah satunya tetap pelanggaran yang nyata, bahkan ketika data aslinya tidak pernah dicuri.

**Terkait:** [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality), [Integritas (Integrity)](#integritas-integrity), [Ketersediaan (Availability)](#ketersediaan-availability), [Zero Trust](#zero-trust)

### Client-Server

**Client-server** adalah arsitektur jaringan dengan satu komputer pusat yang menyediakan layanan dan data bagi komputer lain yang meminta.

Materi menyebutnya dipakai di kampus untuk sistem akademik dan penyimpanan bersama, dan itu contoh yang tepat karena terasa setiap hari. Mahasiswa membuka edlink lewat peramban, server menjawab, dan yang terlihat di layar hanyalah hasil akhirnya.

Yang membuat arsitektur ini bertahan lama adalah kendali. Hak akses diatur di satu tempat, cadangan data dibuat di satu tempat, dan pembaruan dilakukan sekali untuk semua pengguna. Harganya, pusat itu harus selalu hidup dan selalu cukup kuat. Kalau servernya mati, seluruh layanan ikut mati, dan itu titik kegagalan yang tidak dimiliki arsitektur setara.

Bentuknya sekarang tidak lagi berupa satu komputer besar di ruang khusus. Server bisa berupa kumpulan mesin virtual di [cloud](/posts/glosarium-pengantar-ti-part-2/#cloud), dan satu layanan bisa dipecah menjadi banyak layanan kecil yang saling memanggil, seperti pada [microservices](/posts/glosarium-pengantar-ti-part-2/#microservices). Logikanya tetap client-server, hanya saja pusatnya sudah berpindah ke mana-mana dan tidak lagi terlihat.

**Terkait:** [Peer-to-Peer (P2P)](#peer-to-peer-p2p), [Jaringan Komputer](#jaringan-komputer), [Cloud (part 2)](/posts/glosarium-pengantar-ti-part-2/#cloud)

### CRC (Cyclic Redundancy Check)

**CRC** adalah teknik deteksi kesalahan yang menghitung sisa pembagian data dengan sebuah pola tertentu, lalu mengirim sisa itu bersama datanya agar penerima bisa memeriksa ulang.

Cara kerjanya terdengar rumit, tetapi idenya sederhana: apa pun isi datanya, hasil perhitungannya harus sama di kedua ujung. Kalau satu bit berubah, hasil perhitungannya hampir pasti ikut berubah, dan penerima bisa menolak paket itu.

CRC adalah mekanisme yang paling sering kita pakai tanpa sadar. Setiap bingkai Ethernet membawa pemeriksaan semacam ini di bagian akhirnya, dan setiap paket yang rusak dibuang tanpa diproses lebih jauh. Tanpa pemeriksaan seperti ini, kesalahan satu bit akan naik ke lapisan atas dan berubah menjadi angka yang salah di layar.

Bedanya dengan koreksi kesalahan perlu diingat. CRC menemukan kerusakan, tetapi tidak memperbaikinya. Paket yang gagal diperiksa akan diminta ulang, dan pengiriman ulang itulah harga yang dibayar. Materi menyebutnya dengan tepat: deteksi berbiaya pengiriman ulang, koreksi berbiaya bit tambahan di setiap pesan.

**Terkait:** [Deteksi Kesalahan (Error Detection)](#deteksi-kesalahan-error-detection), [Parity Check](#parity-check), [Hamming Code](#hamming-code), [Akurasi (Accuracy)](#akurasi-accuracy)

## D

### Dekoding (Decoding)

**Dekoding** adalah tahap ketiga komunikasi data, ketika sinyal yang diterima diubah kembali menjadi data digital yang bisa dibaca, diolah, atau ditampilkan perangkat penerima.

Materi menempatkannya sebagai penutup dari tiga tahap: enkoding, transmisi, dekoding. Urutannya terasa jelas, tetapi ada satu hal yang mudah terlewat. Dekoding bukan sekadar membalik enkoding. Penerima harus tahu aturan yang dipakai pengirim, kapan sinyal dimulai, seberapa cepat, dan apa arti setiap tingkat tegangan atau fase. Tanpa kesepakatan itu, sinyal yang diterima hanyalah perubahan bentuk yang tidak berarti.

Karena itu dekoding bergantung pada [protokol](#protokol-protocol), bukan hanya pada perangkat keras. Dua perangkat dengan kabel yang sama bisa gagal saling memahami kalau aturan pengirimannya berbeda, dan itu penyebab yang jauh lebih sering daripada kabel rusak.

Kegagalan dekoding paling mudah dikenali dari gejalanya. Bukan mati total, melainkan data yang tampak masuk akal tetapi salah. Huruf acak di tengah teks, suara yang terpotong, atau gambar yang sebagiannya berwarna aneh. Itu tanda bahwa sinyalnya sampai, tetapi tafsirnya kacau.

**Terkait:** [Enkoding (Encoding)](#enkoding-encoding), [Transmisi (Transmission)](#transmisi-transmission), [Penerima (Receiver)](#penerima-receiver), [Komunikasi Data](#komunikasi-data)

### Deteksi Kesalahan (Error Detection)

**Deteksi kesalahan** adalah cara sistem mengenali bahwa data yang diterima tidak lagi sama dengan data yang dikirim, tanpa berusaha memperbaikinya sendiri.

Materi menyebut dua teknik yang paling umum, yaitu parity check dan CRC. Keduanya bekerja dengan menambahkan informasi kecil di ujung pesan, lalu memeriksa apakah informasi itu masih cocok dengan isinya. Kalau tidak cocok, pesan dianggap rusak dan ditolak.

Pilihan ini terlihat seperti jalan pintas, tetapi sebenarnya ekonomis. Membuang pesan yang rusak dan meminta ulang jauh lebih murah daripada menyimpan bit cadangan di setiap pesan, apalagi ketika jaringan sedang bagus dan kesalahan jarang terjadi. Karena itu deteksi lebih sering dipakai di jaringan kabel, sementara koreksi lebih sering dipakai di jalur yang mahal dan lambat, seperti tautan satelit atau antariksa.

Yang perlu diingat, deteksi tidak sempurna. Ada peluang kecil kesalahan yang lolos karena pola kerusakannya kebetulan menghasilkan checksum yang sama. Peluangnya sangat kecil, tetapi bukan nol, dan itulah sebabnya lapisan atas masih memakai pemeriksaan tambahan sendiri.

**Terkait:** [Koreksi Kesalahan (Error Correction)](#koreksi-kesalahan-error-correction), [CRC (Cyclic Redundancy Check)](#crc-cyclic-redundancy-check), [Parity Check](#parity-check), [Akurasi (Accuracy)](#akurasi-accuracy)

### DNS (Domain Name System)

**DNS** adalah sistem yang menerjemahkan nama domain yang mudah diingat manusia menjadi alamat IP yang dipakai mesin.

Materi tidak menyebut DNS secara khusus, dan itu wajar karena pembahasannya berhenti di lapisan protokol. Padahal tanpa DNS, internet seperti sekarang tidak bisa dipakai. Kita mengetik nama situs, bukan deretan angka, dan mesin di belakang layar mencari angka itu di buku telepon raksasa yang tersebar di seluruh dunia.

Cara kerjanya berlapis. Perangkat bertanya ke penyelesai DNS, penyelesai bertanya ke server lain, dan jawabannya disimpan sementara agar pertanyaan berikutnya tidak perlu menyeberang lagi. Karena jawabannya disimpan, perubahan alamat situs butuh waktu sampai ke semua orang.

DNS juga menjadi titik lemah yang sering dipakai penyerang. Membajak jawaban DNS membuat pengguna diarahkan ke situs palsu walau alamat yang diketiknya benar. Karena itu sekarang ada DNS terenkripsi dan pemeriksaan keaslian jawaban, dua hal yang tidak ada di DNS versi awal.

**Terkait:** [IP (Internet Protocol)](#ip-internet-protocol), [HTTP (Hypertext Transfer Protocol)](#http-hypertext-transfer-protocol), [TLS (Transport Layer Security)](#tls-transport-layer-security), [Protokol (Protocol)](#protokol-protocol)

## E

### Enkoding (Encoding)

**Enkoding** adalah tahap pertama komunikasi data, ketika data digital dari sumber diubah menjadi sinyal listrik, optik, atau elektromagnetik yang bisa dibawa media transmisi.

Materi menyebut enkoding, transmisi, dan dekoding sebagai tiga tahapan yang tidak bisa ditukar urutannya. Enkoding adalah tahap yang paling banyak berisi keputusan teknis, karena data digital pada dasarnya hanya nol dan satu, dan mengubahnya menjadi sinyal butuh aturan tentang bentuk, tingkat, dan waktu.

Di kabel tembaga, aturannya berupa perubahan tegangan. Di serat optik, berupa nyala dan mati cahaya. Di udara, berupa perubahan fase atau amplitudo gelombang radio. Ketiganya membawa informasi yang sama dengan cara yang sangat berbeda, dan perangkat di kedua ujung harus memakai aturan yang sama.

Enkoding juga menentukan seberapa efisien media dipakai. Cara sederhana mengirim satu bit per perubahan sinyal memang mudah dibaca, tetapi lambat. Cara yang lebih rapat bisa mengirim beberapa bit sekaligus dalam satu perubahan, dengan risiko salah baca kalau sinyalnya ternoda. Seluruh sejarah modem, dari dial-up sampai serat optik, sebenarnya adalah sejarah perbaikan cara enkoding ini.

**Terkait:** [Dekoding (Decoding)](#dekoding-decoding), [Transmisi (Transmission)](#transmisi-transmission), [Media Transmisi](#media-transmisi), [Modem](#modem)

### Enkripsi

**Enkripsi** adalah pengubahan data asli yang bisa dibaca menjadi bentuk yang tidak terbaca, dengan algoritma dan kunci tertentu, sehingga hanya pihak yang memegang kunci bisa mengembalikannya.

Materi menyebut AES dan RSA sebagai contoh algoritma. Keduanya mewakili dua keluarga besar: enkripsi simetris yang memakai satu kunci untuk mengunci dan membuka, serta enkripsi asimetris yang memakai sepasang kunci berbeda. Praktiknya memakai keduanya bersamaan, karena simetris jauh lebih cepat tetapi asimetris lebih mudah dibagikan kuncinya.

Yang berubah sejak materi disusun adalah pilihan algoritmanya. AES masih dipakai dan masih kuat, tetapi RSA dengan panjang kunci yang dulu dianggap aman sekarang mulai ditinggalkan, dan RSA 1024 bit sudah tidak layak. Sertifikat situs sekarang lebih sering memakai kunci berbasis kurva eliptik yang jauh lebih pendek untuk keamanan setara.

Ada juga ancaman yang belum nyata tetapi sudah diperhitungkan. Komputer kuantum, kalau cukup besar, bisa membongkar kunci asimetris yang dipakai hari ini. Karena itu sudah ada algoritma tahan kuantum yang mulai distandarkan, dan data rahasia jangka panjang sudah sebaiknya dienkripsi dengan cara yang tahan terhadapnya.

**Terkait:** [Autentikasi (Authentication)](#autentikasi-authentication), [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality), [TLS (Transport Layer Security)](#tls-transport-layer-security), [VPN (Virtual Private Network)](#vpn-virtual-private-network)

### Ethernet

**Ethernet** adalah standar jaringan kabel untuk jaringan lokal, mendefinisikan bentuk kabel, kecepatan, dan aturan pengiriman data antarperangkat.

Materi menyebutnya sebagai bagian dari perangkat keras jaringan tanpa membahas detailnya. Di part 1 saya sudah menyinggungnya sebagai standar koneksi, dan di sini perannya lebih jelas: Ethernet adalah dasar hampir semua jaringan kabel yang kita pakai, dari laboratorium kampus sampai pusat data.

Kecepatannya sudah naik beberapa kali. Sepuluh megabit per detik di era awal, seratus megabit, lalu satu gigabit yang sekarang menjadi standar paling murah. Di atasnya ada 2,5 dan 5 gigabit untuk melayani access point Wi-Fi generasi baru, serta 10, 25, dan 100 gigabit di pusat data. Kabel yang dipakai juga naik kelas, dari kategori 5e ke kategori 6 dan 6a, karena kecepatan tinggi butuh kabel yang lebih rapi dalam menahan gangguan.

Satu hal yang jarang dibahas adalah daya. Ethernet versi terbaru bisa menyalurkan listrik lewat kabel data yang sama, dan teknologi itulah yang membuat access point di langit-langit kampus tidak perlu stopkontak sendiri. Cukup satu kabel, dan perangkatnya menyala serta tersambung.

**Terkait:** [Switch](#switch), [UTP (Unshielded Twisted Pair)](#utp-unshielded-twisted-pair), [Kabel Jaringan](#kabel-jaringan), [Ethernet (part 1)](/posts/glosarium-pengantar-ti-part-1/#ethernet)

## F

### FDM (Frequency Division Multiplexing)

**FDM** adalah cara berbagi satu media dengan membagi media itu menjadi beberapa pita frekuensi, dan setiap sinyal mendapat pita sendiri.

Perumpamaannya seperti radio. Banyak stasiun mengudara bersamaan di kota yang sama tanpa saling menimpa, karena masing-masing memakai frekuensi yang berbeda. FDM memakai gagasan yang sama, hanya saja kabelnya bukan udara.

Teknologi ini sudah lama dipakai dan masih dipakai. Siaran televisi kabel, sambungan internet lewat kabel koaksial, dan sebagian sistem telepon lama semuanya membagi frekuensi. Yang paling modern adalah versi optiknya, ketika panjang gelombang cahaya dipakai sebagai pengganti frekuensi, dan puluhan jalur bisa berjalan bersamaan di satu serat.

Kekurangannya, pita frekuensi adalah sumber daya yang terbatas dan tidak bisa dipakai ulang. Setiap pengguna mendapat potongan yang tetap, bahkan ketika ia sedang tidak mengirim apa pun. Itulah alasan TDM dan teknik berbagi yang lebih dinamis muncul sebagai alternatif.

**Terkait:** [Multiplexing](#multiplexing), [TDM (Time Division Multiplexing)](#tdm-time-division-multiplexing), [WDM (Wavelength Division Multiplexing)](#wdm-wavelength-division-multiplexing), [Media Transmisi](#media-transmisi)

### Firewall

**Firewall** adalah perangkat atau program yang menyaring lalu lintas jaringan, mengizinkan yang dianggap sah dan menolak yang tidak.

Materi menyebutnya bersama VPN sebagai mekanisme yang mencegah akses ilegal. Perumpamaan yang sering dipakai adalah penjaga pintu, dan itu cukup akurat sampai batas tertentu, karena firewall memang memeriksa siapa yang masuk dan ke mana tujuannya.

Bentuknya sudah banyak berubah. Dulu firewall adalah kotak tersendiri di ruang server, dan seluruh lalu lintas harus lewat kotak itu. Sekarang penyaringan dilakukan di banyak tempat sekaligus: di penyedia cloud, di sistem operasi, di aplikasi, bahkan di setiap layanan yang punya aturan aksesnya sendiri. Istilahnya berganti menjadi security group atau network policy, tetapi fungsinya sama.

Yang berubah juga cara berpikirnya. Firewall lama menganggap sisi dalam jaringan aman dan sisi luar berbahaya. Anggapan itu runtuh ketika pegawai bekerja dari rumah dan servernya ada di cloud. Sekarang aturannya lebih sering berbunyi: jangan percaya apa pun secara default, periksa setiap permintaan, dan beri akses seperlunya. Gagasan itu punya nama sendiri, yaitu [zero trust](#zero-trust).

**Terkait:** [VPN (Virtual Private Network)](#vpn-virtual-private-network), [IDS dan IPS](#ids-dan-ips), [Zero Trust](#zero-trust), [Ketersediaan (Availability)](#ketersediaan-availability)

### FTP dan SFTP

**FTP** adalah protokol lama untuk memindahkan file antarperangkat, dan **SFTP** adalah versi amannya yang berjalan di atas koneksi terenkripsi.

Materi menyebut FTP sebagai salah satu protokol yang sudah kita pakai, bersama TCP/IP, HTTP, dan SMTP. Itu benar untuk sejarahnya, tetapi tidak lagi benar untuk praktik hari ini. FTP mengirim nama pengguna, kata sandi, dan isi file tanpa enkripsi apa pun, sehingga siapa pun di jalur yang sama bisa membacanya.

Karena itu FTP polos sekarang jarang diizinkan di jaringan kantor, dan penggantinya adalah SFTP atau FTPS. Keduanya mirip dari sisi pengguna, sama-sama bisa mengunggah dan mengunduh, tetapi jalurnya sudah dibungkus enkripsi. Banyak penyedia hosting bahkan sudah mematikan FTP sepenuhnya.

Pelajaran yang bisa diambil lebih umum. Protokol yang dulu baik tidak otomatis tetap baik, dan yang membuatnya bertahan bukan usianya, melainkan apakah ia sudah diperbarui. Nama yang sama bisa merujuk ke versi yang sangat berbeda, dan versi lama biasanya tetap ada karena suatu tempat masih memakainya.

**Terkait:** [HTTP (Hypertext Transfer Protocol)](#http-hypertext-transfer-protocol), [SMTP (Simple Mail Transfer Protocol)](#smtp-simple-mail-transfer-protocol), [Enkripsi](#enkripsi), [Protokol (Protocol)](#protokol-protocol)

### Full Duplex

**Full duplex** adalah mode transmisi dua arah yang bisa berjalan bersamaan, sehingga kedua pihak bisa mengirim dan menerima pada waktu yang sama.

Contoh yang paling jelas adalah panggilan telepon. Kedua orang bisa bicara bersamaan, dan keduanya tetap terdengar. Materi menyebut konferensi video sebagai contoh modern, dan itu tepat karena di sana suara, gambar, dan data lain mengalir dua arah terus-menerus.

Di jaringan kabel, full duplex adalah keadaan normal sejak hub digantikan switch. Setiap port switch punya jalur kirim dan jalur terima sendiri, sehingga komputer bisa mengirim dan menerima tanpa antre. Sebelum itu, satu kabel dipakai bergantian, dan tabrakan data adalah hal yang biasa.

Wi-Fi adalah pengecualian yang menarik. Secara fisik, satu kanal radio hanya bisa dipancarkan satu perangkat pada satu waktu, jadi Wi-Fi sebenarnya bekerja setengah duplex. Yang membuatnya terasa seperti dua arah bersamaan adalah pembagian waktu yang sangat cepat dan antrean yang diatur rapi. Ini contoh bagus bahwa pengalaman pengguna tidak selalu sama dengan cara kerja di lapisan bawah.

**Terkait:** [Half Duplex](#half-duplex), [Simplex](#simplex), [Switch](#switch), [Wi-Fi](#wi-fi)

## G

### Gateway

**Gateway** adalah pintu keluar masuk lalu lintas data antarjaringan yang berbeda, biasanya berupa alamat perangkat yang meneruskan paket ke jaringan lain.

Di setiap perangkat yang terhubung ke jaringan, ada satu pengaturan bernama default gateway. Isinya alamat perangkat yang akan dituju kalau tujuannya tidak ada di jaringan lokal. Di rumah, alamat itu biasanya router. Di kampus, alamat itu bisa berupa perangkat yang jauh lebih besar dan tidak pernah kita lihat.

Istilah ini sering tertukar dengan router, dan memang di rumah keduanya menunjuk benda yang sama. Bedanya ada di penekanan. Router menunjuk perangkat yang memilih jalur. Gateway menunjuk peran sebagai pintu ke jaringan lain. Satu router bisa punya beberapa peran gateway sekaligus, dan satu jaringan bisa punya lebih dari satu gateway.

Kesalahan pengaturan gateway adalah salah satu penyebab gangguan yang paling sering dan paling membingungkan. Perangkat bisa tersambung ke Wi-Fi, mendapat alamat, dan tetap tidak bisa membuka apa pun, karena gateway-nya salah atau tidak ada. Tanda sambungan terlihat normal, padahal paketnya tidak pernah keluar rumah.

**Terkait:** [Router](#router), [IP (Internet Protocol)](#ip-internet-protocol), [NAT (Network Address Translation)](#nat-network-address-translation), [Modem](#modem)

## H

### Half Duplex

**Half duplex** adalah mode transmisi dua arah yang tidak bisa berjalan bersamaan, sehingga satu pihak harus menunggu pihak lain selesai sebelum mengirim.

Contoh yang paling akrab adalah walkie-talkie. Kita menekan tombol untuk bicara, melepasnya untuk mendengar, dan tidak bisa melakukan keduanya sekaligus. Materi memakai contoh radio dua arah dan interkom, dan keduanya bekerja dengan cara yang sama.

Di jaringan, half duplex adalah keadaan di era hub. Semua perangkat berbagi satu jalur, jadi hanya satu yang boleh mengirim pada satu waktu, dan yang lain harus menunggu. Switch menghapus batasan ini dengan memberi setiap port jalur sendiri, dan itulah alasan pergantian hub ke switch terasa seperti peningkatan besar meski kecepatan kabelnya sama.

Sisa half duplex yang masih ada di sekitar kita adalah Wi-Fi, yang secara fisik memang berbagi satu kanal. Perangkat yang sedang mengirim tidak bisa mendengar sinyal lain pada saat yang sama, sehingga pengaturan waktunya harus hati-hati. Semakin banyak perangkat di satu kanal, semakin banyak waktu yang terbuang untuk mengatur giliran.

**Terkait:** [Full Duplex](#full-duplex), [Simplex](#simplex), [Hub](#hub), [Wi-Fi](#wi-fi)

### Hamming Code

**Hamming code** adalah teknik koreksi kesalahan yang menambahkan beberapa bit pemeriksa pada posisi tertentu, sehingga penerima tidak hanya bisa mendeteksi satu bit yang rusak, tetapi juga memperbaikinya.

Materi menyebutnya sebagai contoh koreksi kesalahan pada transmisi digital. Gagasannya sederhana tetapi elegan: beberapa bit pemeriksa disusun sedemikian rupa sehingga pola kesalahannya menunjuk ke posisi bit yang rusak. Penerima cukup membaca pola itu, lalu membalik satu bit yang salah, tanpa perlu meminta pengirim mengulang.

Koreksi semacam ini berguna ketika pengiriman ulang mahal atau tidak mungkin. Tautan antariksa, misalnya, tidak bisa meminta ulang dengan cepat karena jaraknya sangat jauh, jadi data harus diperbaiki di tempat. Materi mencatat harganya dengan tepat: koreksi berbiaya bit tambahan di setiap pesan.

Di jaringan modern, koreksi kesalahan sudah berkembang jauh. Kabel serat optik dan sambungan seluler memakai kode yang lebih rapat dan lebih kuat, yang bisa memperbaiki kesalahan beruntun tanpa banyak tambahan. Hamming code tetap dipelajari karena gagasannya yang bersih, bukan karena masih mendominasi praktik.

**Terkait:** [Koreksi Kesalahan (Error Correction)](#koreksi-kesalahan-error-correction), [Deteksi Kesalahan (Error Detection)](#deteksi-kesalahan-error-detection), [Parity Check](#parity-check), [Akurasi (Accuracy)](#akurasi-accuracy)

### HTTP (Hypertext Transfer Protocol)

**HTTP** adalah protokol yang mengatur cara peramban meminta halaman dan cara server menjawabnya, dengan pola permintaan dan tanggapan yang sederhana.

Materi menyebutnya sebagai salah satu protokol yang sudah kita pakai sehari-hari. Pola dasarnya tetap sama sejak awal: klien mengirim permintaan berisi alamat sumber daya, server menjawab dengan kode status dan isi. Yang berubah adalah cara paket-paket itu dibawa.

Versi pertamanya bekerja satu permintaan per koneksi, lalu versi 1.1 menambahkan koneksi yang dipertahankan agar tidak perlu membuka jalur baru setiap kali. Versi 2 mengirim banyak permintaan bersamaan dalam satu koneksi, sehingga halaman yang berisi puluhan gambar tidak lagi menunggu bergiliran. Versi 3 memindahkan seluruh urusan itu ke protokol transport baru yang lebih cepat membuka koneksi dan lebih tahan terhadap paket yang hilang. Nama versi terakhir itu QUIC, dan standarnya sudah diterbitkan sejak 2022.

Yang paling banyak berubah justru sisi keamanannya. Dulu HTTP dan HTTPS adalah dua hal terpisah, dan situs bisa memilih. Sekarang hampir semua peramban menandai situs tanpa enkripsi sebagai tidak aman, dan penyedia sertifikat gratis membuat enkripsi tidak lagi menjadi kemewahan. HTTP tanpa TLS sekarang adalah pengecualian, bukan standar.

**Terkait:** [TLS (Transport Layer Security)](#tls-transport-layer-security), [TCP/IP](#tcpip), [DNS (Domain Name System)](#dns-domain-name-system), [Enkripsi](#enkripsi)

### Hub

**Hub** adalah perangkat penyambung jaringan paling sederhana, yang meneruskan sinyal dari satu port ke semua port lain tanpa memeriksa tujuannya.

Materi menyebut hub sebagai perangkat yang menyambung komputer dalam satu LAN, berdampingan dengan switch yang mengatur lalu lintas. Itu penggambaran yang adil untuk buku teks, tetapi di lapangan hub sudah praktis punah. Perangkat ini bekerja di lapisan fisik, tidak mengenal alamat, dan karena itu setiap paket dikirim ke semua port.

Akibatnya bisa ditebak. Semua perangkat berbagi satu jalur dan satu wilayah tabrakan, sehingga dua komputer yang mengirim bersamaan saling menimpa. Kecepatan yang tertulis di kotaknya juga dibagi rata, bukan diberikan per port. Dulu hub berharga murah dan itu alasan utamanya bertahan, tetapi switch yang tidak dikelola sekarang harganya nyaris sama dan jauh lebih baik.

Hub masih muncul di soal ujian karena konsepnya berguna untuk menjelaskan perbedaan lapisan. Kalau ada yang menawarkan hub untuk jaringan baru, itu tanda barangnya sudah lama di gudang, atau penjualnya belum memperbarui katalog.

**Terkait:** [Switch](#switch), [Star (Topologi Star)](#star-topologi-star), [Half Duplex](#half-duplex), [Bus (Topologi Bus)](#bus-topologi-bus)

### Hybrid (Topologi Hybrid)

**Topologi hybrid** adalah gabungan dua topologi atau lebih dalam satu jaringan, masing-masing dipilih karena kelebihannya.

Materi menyebutnya fleksibel dan dapat diperluas, dengan harga berupa perencanaan yang lebih rumit. Itu definisi yang benar, tetapi agak menyesatkan kalau dibaca sebagai daftar pilihan. Dalam praktik, hampir semua jaringan berukuran sedang adalah hybrid, karena tidak ada satu bentuk yang cukup untuk semua kebutuhan.

Kampus adalah contohnya. Setiap gedung memakai star dengan switch di tengah, antargedung dihubungkan serat optik membentuk jala atau rantai, dan jaringan nirkabel menempel di atasnya sebagai lapisan tambahan. Kalau digambar utuh, bentuknya tidak lagi mirip salah satu dari enam topologi, tetapi setiap bagiannya bisa dijelaskan dengan salah satunya.

Hal yang sama berlaku di pusat data modern. Susunan yang sekarang umum dipakai bernama spine-leaf, yaitu sekumpulan switch lapis bawah yang semuanya terhubung ke sekumpulan switch lapis atas. Bentuknya sekilas seperti tree, tetapi sengaja dibuat lebih rata agar tidak ada satu titik yang menanggung seluruh beban.

**Terkait:** [Tree (Topologi Tree)](#tree-topologi-tree), [Mesh (Topologi Mesh)](#mesh-topologi-mesh), [Topologi Jaringan](#topologi-jaringan), [Star (Topologi Star)](#star-topologi-star)

## I

### IDS dan IPS

**IDS** adalah sistem yang memantau lalu lintas jaringan dan memberi peringatan ketika melihat pola mencurigakan, sedangkan **IPS** adalah versi yang tidak hanya memantau tetapi juga memblokir.

Materi menyebut keduanya bersama antivirus sebagai mekanisme yang mendeteksi dan mencegah serangan. Perbedaan di antara keduanya penting dalam praktik, karena memantau dan memblokir punya risiko yang berbeda. Sistem yang hanya memantau bisa melewatkan serangan, tetapi tidak akan pernah memutus koneksi yang sah. Sistem yang memblokir bisa menghentikan serangan, tetapi juga bisa salah menuduh.

Cara mendeteksinya juga berbeda. Cara lama mencocokkan pola serangan yang sudah dikenal, sehingga hanya bisa menangkap yang sudah pernah terlihat. Cara yang lebih baru membandingkan perilaku normal dengan perilaku yang sedang terjadi, sehingga bisa menangkap penyimpangan yang belum punya nama. Keduanya punya kelemahan masing-masing, dan yang pertama selalu kalah cepat dari penyerang.

Bentuknya sekarang lebih sering menyatu dengan perangkat lain. Endpoint detection menggabungkan pemantauan di komputer dengan pemantauan di jaringan, dan keputusan pemblokiran diambil berdasarkan keduanya. Materi menyebut antivirus dan IDS sebagai dua hal, dan di lapangan keduanya memang cenderung menyatu.

**Terkait:** [Firewall](#firewall), [Zero Trust](#zero-trust), [Ketersediaan (Availability)](#ketersediaan-availability), [Malware (part 2)](/posts/glosarium-pengantar-ti-part-2/#malware)

### Integritas (Integrity)

**Integritas** adalah prinsip keamanan yang memastikan data tidak diubah, dimanipulasi, atau dirusak oleh pihak yang tidak berhak.

Materi menempatkannya sebagai salah satu dari tiga pilar CIA. Kalau kerahasiaan menjaga siapa yang boleh membaca, integritas menjaga apakah isi yang dibaca masih sama dengan isi yang ditulis.

Alat utamanya adalah sidik jari digital. Sebuah berkas dihitung menjadi deretan huruf dengan fungsi hash, dan perubahan satu huruf saja di dalam berkas itu menghasilkan sidik jari yang sama sekali berbeda. Dengan begitu, penerima bisa memeriksa apakah berkas yang diterimanya masih asli tanpa perlu membandingkan seluruh isinya.

Serangan terhadap integritas tidak selalu terlihat. Berkas bisa diubah dengan rapi sehingga ukurannya sama, namanya sama, dan tidak ada tanda kerusakan. Materi menyebut contoh yang tajam: penyerang tidak bisa membaca isi transfer bank, tetapi mengubah satu angka di dalamnya. Enkripsi saja tidak menolong di situ, karena data yang terenkripsi tetap bisa dirusak, dan yang dibutuhkan adalah pemeriksaan keutuhan.

**Terkait:** [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality), [CIA Triad](#cia-triad), [Autentikasi (Authentication)](#autentikasi-authentication), [CRC (Cyclic Redundancy Check)](#crc-cyclic-redundancy-check)

### IP (Internet Protocol)

**IP** adalah protokol yang memberi setiap perangkat alamat dan mengatur bagaimana paket dikirim dari satu jaringan ke jaringan lain.

Materi menyebut IP hanya sebagai bagian dari nama TCP/IP, tanpa membahas alamatnya. Padahal alamat itulah yang membuat seluruh sistem bisa bekerja. Setiap paket membawa alamat pengirim dan alamat tujuan, dan router di sepanjang jalan hanya perlu membaca alamat tujuan untuk memutuskan ke mana paket diteruskan.

Alamat versi lama, IPv4, panjangnya 32 bit dan jumlahnya sekitar empat miliar. Angka itu terlihat besar pada 1980-an dan jelas tidak cukup sekarang, ketika satu rumah punya belasan perangkat. Penyelamatnya adalah NAT, teknik berbagi satu alamat publik untuk banyak perangkat di belakangnya. Teknik itu memberi waktu, tetapi tidak menyelesaikan masalah.

Versi barunya, IPv6, memakai 128 bit dan jumlahnya praktis tidak terbatas. Perpindahannya berjalan lambat karena keduanya harus hidup bersamaan selama bertahun-tahun, dan karena IPv4 yang dibantu NAT masih terasa cukup. Meski begitu, arahnya sudah jelas. Pada 2026, untuk pertama kalinya trafik IPv6 ke Google melewati separuh dari seluruh trafik, dan angka itu terus naik.

**Terkait:** [TCP/IP](#tcpip), [NAT (Network Address Translation)](#nat-network-address-translation), [Router](#router), [DNS (Domain Name System)](#dns-domain-name-system)

### Isochronous

**Isochronous** adalah mode sinkronisasi yang menempatkan keseragaman waktu sebagai hal paling utama, sehingga keterlambatan dijaga seminimal mungkin dan jarak antarpaket dijaga tetap.

Materi menyebut streaming video dan audio sebagai contohnya. Yang membuat mode ini berbeda dari sinkron biasa adalah tujuan akhirnya. Pada transfer berkas, yang penting adalah semua data sampai dan utuh, dan keterlambatan beberapa detik tidak masalah. Pada video langsung, data yang terlambat sedikit sudah tidak berguna, karena penontonnya sudah melewati bagian itu.

Karena itu isochronous lebih memilih membuang daripada menunggu. Kalau satu potongan data tidak tiba tepat waktu, potongan itu dilewati agar aliran tetap lancar. Inilah yang terjadi ketika video tersendat: gambar dan suara tetap berjalan, tetapi resolusi turun atau ada bagian yang terlewat.

Istilah ini juga muncul di tempat lain, yaitu pada transfer data lewat USB untuk perangkat audio dan kamera. Gagasannya sama, waktu adalah syarat utama, dan data yang terlambat tidak bisa diselamatkan dengan mengirim ulang.

**Terkait:** [Sinkron (Synchronous)](#sinkron-synchronous), [Asinkron (Asynchronous)](#asinkron-asynchronous), [Jitter](#jitter), [Sinkronisasi Transmisi](#sinkronisasi-transmisi)

## J

### Jaringan Komputer

**Jaringan komputer** adalah sekumpulan perangkat komputer beserta komponen pendukungnya yang saling terhubung agar dapat bertukar data, sumber daya, dan informasi, baik lewat kabel maupun tanpa kabel.

Definisi ini pendek, tetapi bagian yang paling penting ada di kata berbagi. Materi menegaskan hal itu lewat contoh yang sederhana: dua laptop dalam satu ruangan, masing-masing dengan koneksi internet sendiri, tidak berbagi apa pun, dan karena itu bukan jaringan. Kedekatan bukan syarat. Berbagi sumber daya, berkas, atau satu koneksi internet, itulah yang menjadikannya jaringan.

Jaringan dibangun dari tiga komponen yang sama pentingnya. Perangkat keras berupa kabel, kartu jaringan, switch, router, dan media transmisi. Perangkat lunak berupa protokol, sistem operasi jaringan, dan pengaman. Manusia berupa administrator yang mengatur dan pengguna yang memakainya. Materi mengingatkan bahwa komponen ketiga paling sering terlewat, dan itu benar. Kabel bisa dibeli kapan saja, tetapi tanpa orang yang mengatur hak akses dan memantau, jaringan akan menjadi tempat yang tidak ada yang tahu apa isinya.

Tujuan orang membangun jaringan ada empat: berbagi sumber daya, berbagi informasi, bekerja lebih efisien, dan mengelola keamanan dari satu titik. Keempatnya terdengar seperti daftar di buku, tetapi semuanya terasa di kampus. Printer laboratorium yang dipakai semua orang, edlink yang menyimpan tugas, dan Wi-Fi kampus yang satu kata sandinya adalah contoh dari tiga tujuan pertama sekaligus.

**Terkait:** [Komunikasi Data](#komunikasi-data), [Topologi Jaringan](#topologi-jaringan), [Protokol (Protocol)](#protokol-protocol), [LAN (Local Area Network)](#lan-local-area-network), [Brainware (part 3)](/posts/glosarium-pengantar-ti-part-3/#brainware)

### Jitter

**Jitter** adalah variasi waktu tiba antarpaket yang seharusnya berjarak tetap, dan besarnya diukur dalam milidetik.

Istilah ini tidak disebut di materi, padahal ia menjelaskan banyak keluhan yang tidak bisa dijelaskan bandwidth. Koneksi yang cepat tetap bisa terasa buruk untuk panggilan video kalau paketnya datang bergerombol, karena sebagian menumpuk dan sebagian terlambat.

Penyebabnya bermacam-macam. Jaringan yang ramai membuat paket mengantre dengan urutan yang tidak teratur, dan koneksi nirkabel menambah variasi karena kondisi sinyalnya berubah-ubah. Jitter juga meningkat ketika perangkat di jalur sibuk memproses paket lain, karena setiap paket mendapat giliran yang tidak sama.

Penawarnya adalah penyangga. Penerima menyimpan paket sebentar sebelum memutarnya, sehingga kedatangan yang bergelombang bisa diratakan. Harganya adalah tambahan keterlambatan, dan itu sebabnya penyangga yang terlalu besar membuat percakapan terasa tertunda, sementara penyangga yang terlalu kecil membuat suara terputus.

**Terkait:** [Latensi (Latency)](#latensi-latency), [Isochronous](#isochronous), [Throughput](#throughput), [Bandwidth](#bandwidth)

## K

### Kabel Jaringan

**Kabel jaringan** adalah media fisik yang membawa sinyal antarsimpul, dan yang paling umum dipakai adalah kabel pasangan berpilin serta serat optik.

Materi menyebut UTP dan serat optik sebagai media berkabel tanpa membahas perbedaannya lebih jauh. Padahal perbedaan itu menjelaskan banyak hal, mulai dari harga pemasangan sampai batas jarak. Kabel tembaga murah, mudah dipasang, dan cukup untuk jarak dalam satu gedung. Serat optik mahal, butuh alat khusus, tetapi bisa membawa data jauh lebih banyak dan tidak terpengaruh gangguan listrik.

Kabel pasangan berpilin punya tingkatan yang disebut kategori. Kategori 5e sudah lama menjadi standar rumah dan kantor kecil, dan sekarang mulai digantikan kategori 6 dan 6a karena perangkat baru menuntut kecepatan lebih tinggi. Perbedaannya bukan hanya kecepatan, tetapi juga kerapian pilinan dan pelindung, yang menentukan seberapa tahan kabel terhadap gangguan dari kabel lain di sebelahnya.

Satu hal yang sering dilupakan: kabel punya batas panjang. Kabel tembaga untuk jaringan lokal umumnya dibatasi seratus meter, dan melewati batas itu sinyalnya melemah sampai tidak terbaca. Kalau sebuah ruangan terlalu jauh, jawabannya bukan kabel yang lebih panjang, melainkan serat optik atau perangkat perantara.

**Terkait:** [UTP (Unshielded Twisted Pair)](#utp-unshielded-twisted-pair), [Serat Optik](#serat-optik), [Media Transmisi](#media-transmisi), [Ethernet](#ethernet)

### Keandalan (Reliability)

**Keandalan** adalah fitur kualitas komunikasi data yang membuat sistem tetap berfungsi secara konsisten, tanpa gangguan dan tanpa kehilangan data.

Materi menempatkannya bersama bandwidth, akurasi, dan keamanan sebagai empat hal yang menentukan kualitas. Bedanya dengan akurasi halus tetapi penting. Akurasi berbicara tentang data yang sampai, keandalan berbicara tentang apakah sistemnya tetap bekerja sepanjang waktu.

Jaringan yang akurat tetapi tidak andal akan gagal pada saat yang paling tidak tepat. Kabel yang putus, switch yang mati, atau jalur yang penuh akan menghentikan pengiriman, dan data yang tadinya utuh tidak pernah sampai ke tujuan. Karena itu jaringan penting dirancang dengan jalur cadangan, dan topologi mesh mendapat pujian justru karena alasan ini.

Ukurannya biasanya bukan angka tunggal. Yang dipakai adalah persentase waktu aktif, misalnya 99,9 persen, dan angka itu terlihat tinggi sampai dihitung: pada layanan yang berjalan terus, sisa 0,1 persen berarti beberapa jam mati dalam setahun. Materi tidak membahas angka ini, tetapi wujud nyatanya terasa di kampus ketika server edlink tidak bisa dibuka pada malam sebelum tenggat.

**Terkait:** [Ketersediaan (Availability)](#ketersediaan-availability), [Akurasi (Accuracy)](#akurasi-accuracy), [Mesh (Topologi Mesh)](#mesh-topologi-mesh), [Topologi Jaringan](#topologi-jaringan)

### Kerahasiaan (Confidentiality)

**Kerahasiaan** adalah prinsip keamanan yang memastikan hanya pihak berwenang yang bisa mengakses data.

Materi menempatkannya sebagai pilar pertama CIA Triad. Prinsip ini yang paling mudah dibayangkan karena wujud pelanggarannya paling jelas: berkas pribadi yang terbaca orang lain, percakapan yang tersadap, atau kata sandi yang bocor.

Alat utamanya dua: enkripsi dan kendali akses. Enkripsi membuat data tidak terbaca meski berhasil disalin. Kendali akses memastikan hanya orang tertentu yang bisa membukanya, bahkan ketika datanya tidak dienkripsi. Keduanya sering dipakai bersama karena masing-masing menutup celah yang berbeda. Data yang dienkripsi tetapi bisa dibaca siapa pun yang memegang kuncinya tidak banyak menolong.

Yang paling sering bocor justru bukan jalur komunikasi, melainkan kebiasaan. Kata sandi yang dipakai di banyak layanan, berkas yang dibagikan lewat tautan terbuka, dan cadangan data yang diletakkan di tempat yang salah. Materi menyebut kerahasiaan sebagai salah satu dari tiga hal, dan praktiknya menunjukkan bahwa pelanggarannya sering tidak datang dari serangan canggih.

**Terkait:** [CIA Triad](#cia-triad), [Integritas (Integrity)](#integritas-integrity), [Ketersediaan (Availability)](#ketersediaan-availability), [Enkripsi](#enkripsi), [VPN (Virtual Private Network)](#vpn-virtual-private-network)

### Ketersediaan (Availability)

**Ketersediaan** adalah prinsip keamanan yang memastikan data dan layanan jaringan tetap bisa diakses kapan pun oleh pengguna yang sah.

Pilar ketiga CIA Triad ini yang paling sering diabaikan dalam pembicaraan sehari-hari, karena tidak terlihat seperti keamanan. Padahal serangan yang membuat situs tidak bisa dibuka adalah pelanggaran yang sama nyatanya dengan pencurian data, dan dampaknya bisa lebih luas.

Contoh yang dipakai materi cukup tepat: situs universitas dibanjiri permintaan palsu sampai mahasiswa sungguhan tidak bisa membukanya. Serangan semacam ini tidak mencuri apa pun, tetapi menghabisi hal yang justru paling dibutuhkan, yaitu akses.

Menjaganya berarti menyiapkan hal yang tidak dipakai saat semuanya normal. Jalur cadangan, daya cadangan, salinan data di beberapa lokasi, dan pembatasan permintaan yang masuk. Semuanya terasa berlebihan sampai hari ketika salah satunya dibutuhkan. Materi tidak membahas biayanya, tetapi logikanya jelas: ketersediaan dibeli dengan sumber daya yang sengaja dibiarkan menganggur.

**Terkait:** [CIA Triad](#cia-triad), [Keandalan (Reliability)](#keandalan-reliability), [Firewall](#firewall), [IDS dan IPS](#ids-dan-ips)

### Komunikasi Data

**Komunikasi data** adalah proses pertukaran data dalam bentuk sinyal digital atau analog antara dua perangkat atau lebih melalui suatu media transmisi, dengan tujuan agar pesan sampai secara akurat, efisien, dan tepat waktu.

Definisi di materi panjang, tetapi tiga kata di ujungnya yang paling menentukan: akurat, efisien, dan tepat waktu. Akurat berarti isinya tidak berubah. Efisien berarti tidak memakai lebih banyak sumber daya daripada yang perlu. Tepat waktu berarti sampai ketika masih berguna. Ketiganya bisa gagal sendiri-sendiri, dan setiap kegagalan punya penyebab teknis yang berbeda.

Yang membuat pembahasan ini terasa lebih dalam daripada sekadar memindahkan bit adalah kata menjamin. Materi menegaskan bahwa komunikasi data bukan hanya soal mengirim, melainkan soal menjaga pesan tetap utuh di sepanjang jalan. Di situlah pengendalian kesalahan, sinkronisasi, dan protokol masuk.

Perjalanannya terdiri dari tiga tahap: enkoding, transmisi, dan dekoding. Setiap tahap adalah peluang pesan menjadi rusak, dan setiap tahap butuh aturan sendiri. Materi menyebut ini dengan kalimat yang bagus, bahwa tiga tahapan itulah alasan bagian keempat ada.

**Terkait:** [Lima Komponen Komunikasi Data](#lima-komponen-komunikasi-data), [Enkoding (Encoding)](#enkoding-encoding), [Transmisi (Transmission)](#transmisi-transmission), [Dekoding (Decoding)](#dekoding-decoding), [Akurasi (Accuracy)](#akurasi-accuracy)

### Koreksi Kesalahan (Error Correction)

**Koreksi kesalahan** adalah teknik yang memungkinkan penerima memperbaiki sendiri data yang rusak, tanpa perlu meminta pengirim mengirim ulang.

Materi menyebut Hamming code sebagai contohnya, dan mencatat harganya dengan jujur: koreksi berbiaya bit tambahan di setiap pesan. Biaya itu dibandingkan dengan deteksi, yang berbiaya pengiriman ulang ketika terjadi kesalahan.

Kapan memilih yang mana bergantung pada dua hal: seberapa sering kesalahan terjadi dan seberapa mahal pengiriman ulang. Pada jaringan kabel yang bersih, kesalahan jarang, sehingga deteksi plus pengiriman ulang lebih murah. Pada tautan tanpa kabel yang berisik, atau tautan satelit yang jaraknya sangat jauh, pengiriman ulang terlalu mahal, sehingga menambahkan bit pemeriksa sejak awal lebih masuk akal.

Bentuk modernnya disebut koreksi kesalahan ke depan, dan ia sudah menyatu di lapisan fisik. Serat optik jarak jauh, sambungan seluler, dan cakram penyimpanan memakainya tanpa kita sadar. Materi hanya menyebut Hamming code, dan itu gerbang masuk yang bagus, tetapi praktiknya sekarang memakai kode yang jauh lebih kuat dan lebih rumit.

**Terkait:** [Deteksi Kesalahan (Error Detection)](#deteksi-kesalahan-error-detection), [Hamming Code](#hamming-code), [Akurasi (Accuracy)](#akurasi-accuracy), [Transmisi (Transmission)](#transmisi-transmission)

## L

### LAN (Local Area Network)

**LAN** adalah jaringan yang mencakup wilayah kecil, seperti satu gedung, satu laboratorium, atau satu ruang kantor, dengan kecepatan tinggi dan biaya pemasangan yang relatif murah.

Materi menempatkannya sebagai kategori pertama berdasarkan cakupan wilayah. Contohnya laboratorium komputer dan gedung kampus, dan itu memang bentuk yang paling sering ditemui. Satu switch, beberapa kabel, dan semua komputer di ruangan itu bisa berbagi printer serta berkas.

Yang berubah sejak materi disusun adalah kecepatannya. Satu gigabit per detik yang dulu terasa mewah sekarang menjadi standar paling murah, dan jaringan lokal kecil sudah mulai memakai 2,5 gigabit untuk melayani perangkat nirkabel generasi baru. Di pusat data, angka itu naik lagi menjadi sepuluh, dua puluh lima, bahkan seratus gigabit.

Batas antara LAN dan kategori di atasnya juga makin kabur. Wi-Fi membuat perangkat yang tidak tersambung kabel tetap terhitung bagian dari LAN, dan kampus yang seluruh gedungnya tersambung serat optik bisa dianggap satu LAN besar atau kumpulan LAN yang saling terhubung. Label cakupan wilayah tetap berguna, tetapi tidak lagi sesederhana jarak.

**Terkait:** [MAN (Metropolitan Area Network)](#man-metropolitan-area-network), [WAN (Wide Area Network)](#wan-wide-area-network), [Ethernet](#ethernet), [Switch](#switch)

### Latensi (Latency)

**Latensi** adalah waktu yang dibutuhkan data untuk menempuh perjalanan dari pengirim ke penerima, diukur dalam milidetik.

Istilah ini tidak disebut di materi, padahal ia menjelaskan hal yang tidak bisa dijelaskan bandwidth. Koneksi yang bandwidth-nya besar tetap bisa terasa lambat untuk hal-hal tertentu, karena jumlah data yang bisa dibawa per detik berbeda dari waktu yang dibutuhkan data pertama untuk sampai.

Penyebabnya tiga. Jarak, karena cahaya di serat optik tetap butuh waktu untuk menyeberang benua. Antrean, karena paket harus menunggu giliran di setiap perangkat yang dilewati. Dan pemrosesan, karena setiap pemeriksaan dan penerusan memakan waktu. Dari ketiganya, jarak hampir tidak bisa dilawan, sementara antrean bisa dikurangi dengan jalur yang lebih baik.

Cara mengukurnya sederhana, yaitu dengan mengirim pesan bolak-balik dan menghitung waktunya. Angka yang muncul di permainan daring biasanya versi sederhana dari pengukuran ini. Yang membuatnya rumit adalah latensi tidak tetap, dan variasi itulah yang disebut [jitter](#jitter).

**Terkait:** [Bandwidth](#bandwidth), [Throughput](#throughput), [Jitter](#jitter), [Topologi Jaringan](#topologi-jaringan)

### Lima Komponen Komunikasi Data

**Lima komponen komunikasi data** adalah pengirim, penerima, media transmisi, pesan, dan protokol, dan kelimanya harus ada agar data bisa sampai.

Materi menyusunnya sebagai daftar, lalu menambahkan satu kalimat yang layak diingat: hilangkan salah satunya, tidak ada yang sampai. Kalimat itu terdengar berlebihan sampai dicoba. Tanpa pengirim tidak ada yang dikirim. Tanpa penerima tidak ada yang menerima. Tanpa media tidak ada jalur. Tanpa pesan tidak ada isi. Dan tanpa protokol, semua yang lain bisa ada tetapi tidak saling memahami.

Protokol adalah yang paling sering dilupakan mahasiswa, kata materi, dan alasannya masuk akal. Empat komponen pertama punya bentuk fisik yang bisa dilihat. Protokol tidak punya bentuk, tidak bisa difoto, dan tidak muncul di daftar belanja perangkat. Padahal tanpa kesepakatan tentang cara mengirim dan menafsirkan, kabel dan sinyal hanya membawa kebisingan yang teratur.

Komponen-komponen ini juga saling memengaruhi. Media yang buruk menuntut protokol yang lebih tahan kesalahan. Pesan yang besar menuntut media dengan bandwidth lebih lebar. Penerima yang lambat bisa menjadi hambatan meski jalurnya cepat. Materi tidak membahas interaksi ini, tetapi ia muncul sendiri begitu salah satu komponennya diganti.

**Terkait:** [Pengirim (Sender)](#pengirim-sender), [Penerima (Receiver)](#penerima-receiver), [Media Transmisi](#media-transmisi), [Pesan (Message)](#pesan-message), [Protokol (Protocol)](#protokol-protocol)

## M

### MAN (Metropolitan Area Network)

**MAN** adalah jaringan yang menghubungkan beberapa LAN dalam satu kota atau kawasan, umumnya memakai serat optik untuk kecepatan tinggi.

Materi memberi contoh yang tepat untuk kampus: antargedung program studi di lingkungan universitas. Jaraknya beberapa kilometer, dan kabel tembaga tidak lagi memadai untuk jarak itu, sehingga serat optik menjadi pilihan utama.

Yang menarik, istilah MAN sekarang lebih sering muncul di dokumen penyedia jaringan daripada di percakapan sehari-hari. Penyedia menyebutnya metro ethernet, dan yang mereka jual adalah sambungan serat optik antarlokasi dengan jaminan kecepatan. Bagi pengguna, batas antara LAN dan MAN nyaris tidak terasa, karena semuanya tampak seperti satu jaringan yang sama.

Di sisi lain, beberapa organisasi memilih memasang serat optiknya sendiri antargedung, tanpa menyewa penyedia. Pilihan itu mahal di awal tetapi menghilangkan biaya bulanan, dan pilihan semacam ini punya nama sendiri di industri, yaitu serat gelap, karena kabelnya sudah ada tetapi belum dinyalakan.

**Terkait:** [LAN (Local Area Network)](#lan-local-area-network), [WAN (Wide Area Network)](#wan-wide-area-network), [Serat Optik](#serat-optik), [Topologi Jaringan](#topologi-jaringan)

### Media Transmisi

**Media transmisi** adalah jalur yang dilalui data, berupa kabel tembaga, serat optik, atau gelombang radio.

Materi menempatkannya sebagai komponen ketiga dari lima komponen komunikasi data. Pembagian besarnya dua: media terpandu yang membatasi sinyal di dalam jalur fisik, dan media tak terpandu yang menyebarkan sinyal ke udara. Kabel masuk ke kelompok pertama, gelombang radio masuk ke kelompok kedua.

Pilihan media menentukan hampir semua hal lain. Kecepatan maksimum, jarak maksimum, ketahanan terhadap gangguan, biaya pemasangan, dan bahkan jenis konektornya. Kabel tembaga murah dan mudah, tetapi melemah setelah seratus meter dan rentan terhadap gangguan listrik di sekitarnya. Serat optik mahal dan rapuh saat dipasang, tetapi bisa membawa data sangat banyak sejauh puluhan kilometer. Udara gratis dan fleksibel, tetapi dipakai bersama oleh semua orang yang berada di jangkauannya.

Yang sering terlewat, media tak terpandu bukan berarti tanpa batas. Gelombang radio punya jangkauan, punya kanal, dan punya aturan pemakaian. Dua jaringan nirkabel di gedung yang sama bisa saling mengganggu, dan itu masalah media, bukan masalah perangkat.

**Terkait:** [Kabel Jaringan](#kabel-jaringan), [Serat Optik](#serat-optik), [Wireless (Nirkabel)](#wireless-nirkabel), [Enkoding (Encoding)](#enkoding-encoding)

### Mesh (Topologi Mesh)

**Topologi mesh** adalah susunan jaringan di mana setiap komputer terhubung langsung ke komputer lain, sehingga tersedia banyak jalur alternatif.

Materi menyebutnya sangat andal karena punya jalur cadangan di mana-mana, dengan harga berupa banyak kabel dan biaya pemasangan yang tinggi. Perbandingan itu tepat, dan mesh memang paling mahal di antara enam topologi kalau dihitung dari jumlah sambungan.

Namun mesh punya dua wujud yang sangat berbeda. Mesh penuh, ketika setiap simpul terhubung ke semua simpul lain, hampir hanya ada di jaringan kecil yang sangat kritis. Yang lebih umum adalah mesh sebagian, ketika hanya simpul penting yang punya banyak sambungan, dan simpul lainnya cukup terhubung ke beberapa tetangga.

Wujud keduanya yang paling kita kenal adalah jaringan nirkabel. Perangkat mesh di rumah saling terhubung lewat radio dan meneruskan lalu lintas satu sama lain, sehingga satu titik yang lemah tidak memutus semuanya. Di jaringan kabel, mesh muncul di tulang punggung antarkota dan di pusat data, ketika beberapa jalur sengaja dipasang agar satu kabel putus tidak menghentikan layanan.

**Terkait:** [Star (Topologi Star)](#star-topologi-star), [Tree (Topologi Tree)](#tree-topologi-tree), [Topologi Jaringan](#topologi-jaringan), [Keandalan (Reliability)](#keandalan-reliability)

### Modem

**Modem** adalah perangkat yang mengubah sinyal digital menjadi sinyal yang bisa dibawa media transmisi, dan sebaliknya.

Materi menyebutnya sebagai pengubah sinyal digital menjadi analog, dan itu definisi yang berasal dari era sambungan telepon. Nama modem sendiri adalah gabungan dari modulasi dan demodulasi, dan tugasnya memang menyiapkan sinyal agar cocok dengan jalur yang dipakai.

Bentuknya sudah berubah banyak. Modem dial-up yang berderit saat menyambung sudah hilang. Modem DSL memakai kabel telepon, dan masih ada di beberapa tempat. Di rumah yang memakai serat optik, perangkat di dinding sekarang bernama ONT, yang tugasnya mengubah cahaya menjadi sinyal listrik, dan itu masih bisa disebut modem karena fungsinya sama.

Bahkan sambungan seluler punya padanannya. Perangkat yang menerima sinyal 5G dan menyediakan Wi-Fi untuk rumah disebut CPE, dan ia melakukan pekerjaan yang sama seperti modem, hanya saja jalurnya udara. Istilah modem akhirnya bertahan sebagai nama fungsi, bukan sebagai nama bentuk perangkat.

**Terkait:** [Router](#router), [Gateway](#gateway), [Media Transmisi](#media-transmisi), [WAN (Wide Area Network)](#wan-wide-area-network)

### Multiplexing

**Multiplexing** adalah teknik berbagi satu media transmisi untuk banyak sinyal sekaligus, sehingga satu kabel atau satu serat bisa melayani banyak pengguna.

Materi menyebut tiga caranya: membagi frekuensi, membagi waktu, dan membagi panjang gelombang. Ketiganya menjawab pertanyaan yang sama, yaitu bagaimana beberapa percakapan bisa berjalan di jalur yang sama tanpa saling menimpa.

Alasannya ekonomis. Kabel dan serat optik punya kapasitas jauh lebih besar daripada kebutuhan satu percakapan. Tanpa multiplexing, sebagian besar kapasitas itu akan menganggur. Dengan multiplexing, satu serat optik bisa membawa ribuan percakapan telepon, ratusan saluran televisi, dan lalu lintas internet sekaligus.

Bentuk modernnya lebih dinamis daripada pembagian tetap. Alih-alih memberi setiap pengguna potongan frekuensi atau jatah waktu yang kaku, sistem sekarang membagi kapasitas berdasarkan kebutuhan saat itu. Wi-Fi 6 dan jaringan 5G memakai cara ini, dan itulah sebabnya satu access point bisa melayani banyak perangkat dengan pembagian yang terasa adil.

**Terkait:** [FDM (Frequency Division Multiplexing)](#fdm-frequency-division-multiplexing), [TDM (Time Division Multiplexing)](#tdm-time-division-multiplexing), [WDM (Wavelength Division Multiplexing)](#wdm-wavelength-division-multiplexing), [Bandwidth](#bandwidth)

## N

### NAT (Network Address Translation)

**NAT** adalah teknik menerjemahkan alamat IP lokal menjadi satu alamat publik saat data keluar jaringan, dan menerjemahkannya kembali saat jawabannya masuk.

Materi tidak menyebut NAT, padahal ia menjelaskan mengapa IPv4 masih bertahan sampai sekarang. Alamat versi lama jumlahnya terbatas, dan NAT membuat satu alamat publik bisa dipakai bersama oleh puluhan perangkat di rumah, kampus, atau kantor.

Cara kerjanya menyerupai resepsionis. Semua perangkat di dalam memakai nomor ekstensi, tetapi surat yang keluar memakai alamat gedung dan nomor urut yang dicatat resepsionis. Saat balasan datang, resepsionis mencocokkan nomor urut itu dan meneruskannya ke orang yang tepat.

Harganya adalah sebagian kesederhanaan jaringan hilang. Perangkat di dalam tidak bisa dihubungi langsung dari luar tanpa pengaturan tambahan, dan itu mempersulit permainan daring, panggilan peer-to-peer, serta sebagian aplikasi yang butuh sambungan dua arah. Karena itu IPv6 yang alamatnya berlimpah dianggap lebih rapi, karena setiap perangkat bisa punya alamat sendiri tanpa perlu penerjemahan.

**Terkait:** [IP (Internet Protocol)](#ip-internet-protocol), [Router](#router), [Gateway](#gateway), [Peer-to-Peer (P2P)](#peer-to-peer-p2p)

### NIC (Network Interface Card)

**NIC** atau kartu jaringan adalah perangkat keras yang menghubungkan komputer ke jaringan, dan menjadi tempat alamat fisik perangkat disimpan.

Materi menyebutnya sebagai kartu yang dipasang di komputer. Dulu bentuknya memang kartu tambahan yang harus dibuka dari kotaknya, dan itu asal namanya. Sekarang fungsinya menyatu di papan induk, dan yang tersisa hanyalah port tempat kabel dipasang, atau antena untuk sambungan nirkabel.

Setiap NIC membawa alamat fisik yang unik, yang dipakai untuk berkomunikasi di jaringan lokal. Alamat itu yang membuat switch tahu port mana milik perangkat mana, dan alamat itulah yang tercatat ketika sebuah perangkat pertama kali tersambung.

Kecepatannya juga naik seiring waktu. Satu gigabit sudah standar bertahun-tahun, dan sekarang banyak laptop serta komputer meja menawarkan 2,5 gigabit untuk mengimbangi jaringan nirkabel yang makin cepat. Kabel dan perangkat di kedua ujung harus mendukung kecepatan yang sama agar hasilnya terpakai, dan kalau tidak, keduanya turun ke kecepatan yang paling rendah di antara keduanya.

**Terkait:** [Ethernet](#ethernet), [Switch](#switch), [Media Transmisi](#media-transmisi), [Jaringan Komputer](#jaringan-komputer)

## O

### OSI (Open Systems Interconnection)

**OSI** adalah model referensi tujuh lapisan yang menggambarkan perpindahan data antarperangkat secara bertahap, dari sinyal fisik sampai aplikasi pengguna.

Materi menempatkannya berdampingan dengan TCP/IP. OSI adalah kerangka konseptual untuk merancang sistem yang terstandarisasi, sementara TCP/IP adalah yang benar-benar dipakai internet. Pembedaan itu penting, karena OSI sering disalahpahami sebagai protokol yang bisa dipasang.

Tujuh lapisannya, dari bawah ke atas, adalah physical, data link, network, transport, session, presentation, dan application. Setiap lapisan punya tugas sendiri dan hanya berbicara dengan lapisan di atas serta di bawahnya. Data turun dari aplikasi ke lapisan bawah sambil dibungkus satu per satu, lalu naik kembali di sisi penerima sambil dibuka satu per satu.

Manfaat model ini bukan pada pemakaiannya, tetapi pada bahasanya. Ketika jaringan bermasalah, pertanyaan pertama biasanya adalah lapisan mana yang gagal, apakah kabelnya, alamatnya, atau aplikasinya. OSI memberi kosakata untuk pertanyaan itu, dan itulah alasan ia masih diajarkan meski internet tidak memakainya.

**Terkait:** [TCP/IP](#tcpip), [Protokol (Protocol)](#protokol-protocol), [Sintaks, Semantik dan Timing](#sintaks-semantik-dan-timing), [Jaringan Komputer](#jaringan-komputer)

## P

### PAN (Personal Area Network)

**PAN** adalah jaringan pribadi berskala kecil yang menghubungkan perangkat di sekitar satu orang, seperti laptop, ponsel, dan printer.

Materi menyebut Bluetooth dan Wi-Fi antarponsel sebagai contohnya. Jangkauannya pendek, biasanya beberapa meter, dan yang tersambung adalah perangkat yang dipakai satu orang, bukan seluruh gedung.

Yang berubah sejak materi disusun adalah isi jaringan ini. Dulu PAN identik dengan Bluetooth untuk headphone dan transfer berkas. Sekarang perangkat rumah tangga ikut masuk, dari lampu sampai kunci pintu, dan banyak di antaranya memakai jaringan jala kecil yang saling meneruskan pesan. Istilahnya berbeda, tetapi skalanya tetap personal.

Satu hal yang perlu diingat, PAN bukan pengganti jaringan lain. Ia lapisan tambahan yang menempel pada perangkat, dan sebagian besar isinya tetap butuh koneksi internet untuk hal-hal yang berguna. Kunci pintu yang bisa dibuka dari jauh tetap bergantung pada jaringan di belakangnya.

**Terkait:** [Bluetooth (part 1)](/posts/glosarium-pengantar-ti-part-1/#bluetooth), [Wireless (Nirkabel)](#wireless-nirkabel), [Wi-Fi](#wi-fi), [Internet of Things (part 2)](/posts/glosarium-pengantar-ti-part-2/#internet-of-things-iot)

### Parity Check

**Parity check** adalah cara paling sederhana mendeteksi kesalahan, yaitu dengan menambahkan satu bit yang membuat jumlah bit bernilai satu menjadi ganjil atau genap.

Idenya sederhana dan murah. Kalau data aslinya punya jumlah bit ganjil, bit paritas disetel supaya totalnya jadi genap, dan penerima tinggal memeriksa apakah jumlahnya masih sesuai. Kalau satu bit berubah, jumlahnya ikut berubah, dan kerusakan terdeteksi.

Kelemahannya sama sederhananya. Kalau dua bit berubah, jumlahnya bisa kembali benar dan kesalahannya lolos. Bit paritas juga tidak menunjukkan bit mana yang rusak, jadi tidak bisa dipakai untuk memperbaiki. Karena itu ia digantikan pemeriksaan yang lebih kuat pada jaringan modern.

Parity check masih dipakai di tempat yang menuntut kesederhanaan luar biasa, misalnya pada memori komputer dengan pemeriksaan paritas untuk mendeteksi kerusakan bit tunggal. Di jaringan kabel, tempatnya sudah diambil alih CRC yang jauh lebih tahan terhadap pola kerusakan beruntun.

**Terkait:** [Deteksi Kesalahan (Error Detection)](#deteksi-kesalahan-error-detection), [CRC (Cyclic Redundancy Check)](#crc-cyclic-redundancy-check), [Hamming Code](#hamming-code), [Akurasi (Accuracy)](#akurasi-accuracy)

### Peer-to-Peer (P2P)

**Peer-to-peer** adalah arsitektur jaringan di mana semua komputer berkedudukan setara dan berbagi sumber daya langsung tanpa server pusat.

Materi menyebutnya cocok untuk jaringan kecil dan sederhana. Itu benar untuk jaringan kantor kecil yang hanya butuh berbagi berkas, tetapi P2P juga bukan teknologi kuno, karena ia hidup kembali dalam bentuk yang lebih besar.

Sistem berbagi berkas antarpengguna memakai P2P untuk menyebarkan data tanpa satu titik pusat, dan itu membuatnya sulit dimatikan karena setiap pengguna ikut menjadi penyedia. Jaringan blockchain memakai gagasan yang sama untuk menghindari otoritas tunggal, meski dengan tujuan yang sangat berbeda.

Kembalinya P2P tidak lepas dari satu masalah lama. Tanpa pusat, tidak ada yang mengatur siapa boleh ikut, apa yang dibagikan, dan bagaimana kualitasnya. Di jaringan kecil, masalah itu diselesaikan dengan kepercayaan antarorang. Di jaringan besar, penyelesaiannya jauh lebih rumit, dan itu sebabnya banyak sistem memilih bentuk campuran, dengan pusat untuk pengaturan dan P2P untuk pengiriman.

**Terkait:** [Client-Server](#client-server), [Mesh (Topologi Mesh)](#mesh-topologi-mesh), [Jaringan Komputer](#jaringan-komputer), [NAT (Network Address Translation)](#nat-network-address-translation)

### Penerima (Receiver)

**Penerima** adalah perangkat yang menerima dan menafsirkan data, serta mengubah sinyal menjadi data yang bisa dibaca.

Materi menempatkannya sebagai komponen kedua dari lima komponen komunikasi data. Perannya sering dianggap pasif, padahal penerima ikut menentukan hasil akhirnya. Sinyal yang sama bisa ditafsirkan berbeda kalau aturan yang dipakai berbeda, dan perangkat yang lambat bisa membuat data yang sudah benar terasa salah.

Penerima juga punya batas. Kalau data datang lebih cepat daripada kemampuan memprosesnya, data itu harus disimpan sementara, dan penyimpanan sementara ada batasnya. Di situlah paket mulai dibuang, dan pengirim harus mengulang. Materi tidak membahas hal ini, tetapi ia menjelaskan mengapa dua perangkat dengan koneksi bagus bisa tetap mengalami gangguan.

Dalam praktik, penerima hampir selalu juga pengirim. Ponsel yang menerima pesan akan mengirim balasan, dan server yang menerima permintaan akan mengirim jawaban. Karena itu istilahnya sering dipakai sebagai dua peran, bukan dua perangkat yang berbeda.

**Terkait:** [Pengirim (Sender)](#pengirim-sender), [Dekoding (Decoding)](#dekoding-decoding), [Lima Komponen Komunikasi Data](#lima-komponen-komunikasi-data), [Pesan (Message)](#pesan-message)

### Pengirim (Sender)

**Pengirim** adalah perangkat yang menghasilkan dan mengirim data, seperti komputer, ponsel, atau server.

Materi menempatkannya sebagai komponen pertama dari lima komponen komunikasi data. Tugasnya bukan hanya mengirim, tetapi juga menyiapkan data agar bisa dibawa media. Data digital diubah menjadi sinyal lewat enkoding, lalu dikirim dalam bentuk yang sesuai dengan jalurnya.

Yang menarik, pengirim juga yang paling sering menjadi sumber kesalahan tanpa disadari. Jam perangkat yang tidak akurat, pengaturan jaringan yang salah, atau aplikasi yang mengirim terlalu banyak permintaan sekaligus bisa membuat jalur yang sehat terlihat rusak.

Pengirim juga yang menentukan apa yang terjadi ketika ada data yang hilang. Protokol yang dipakai pengirim menentukan apakah data yang hilang akan dikirim ulang, apakah kecepatannya menyesuaikan kondisi jaringan, dan apakah penerima bisa memastikan isinya utuh. Materi menyebut pengirim sebagai komponen paling sederhana, dan secara fisik memang begitu. Secara logika, di situlah keputusan terbesar diambil.

**Terkait:** [Penerima (Receiver)](#penerima-receiver), [Enkoding (Encoding)](#enkoding-encoding), [Lima Komponen Komunikasi Data](#lima-komponen-komunikasi-data), [Komunikasi Data](#komunikasi-data)

### Pesan (Message)

**Pesan** adalah informasi yang dikirim, berupa teks, gambar, suara, atau video, dan dikodekan secara digital.

Materi menempatkannya sebagai komponen keempat dari lima komponen komunikasi data. Pesan adalah satu-satunya komponen yang bukan perangkat dan bukan aturan. Ia isi, dan seluruh bagian lain bekerja untuk membawanya.

Ukuran pesan menentukan banyak hal. Pesan kecil seperti ketukan tombol bisa dikirim segera, sementara berkas besar harus dipecah menjadi paket-paket dan disusun ulang di tujuan. Semakin besar pesannya, semakin terasa pengaruh bandwidth, dan semakin penting pengendalian kesalahan.

Ada satu hal yang jarang disadari, yaitu pesan tidak pernah dikirim sendirian. Setiap paket membawa bagian pesan ditambah alamat, nomor urut, dan pemeriksaan kesalahan. Semakin banyak potongan, semakin besar bagian yang dipakai untuk hal selain isi. Karena itu pengiriman satu berkas besar lebih efisien daripada pengiriman ribuan berkas kecil yang totalnya sama.

**Terkait:** [Lima Komponen Komunikasi Data](#lima-komponen-komunikasi-data), [Pengirim (Sender)](#pengirim-sender), [Transmisi (Transmission)](#transmisi-transmission), [Throughput](#throughput)

### Protokol (Protocol)

**Protokol** adalah aturan yang mengatur cara data dikirim, diterima, dan ditafsirkan, sehingga dua perangkat dapat saling memahami.

Materi menyebutnya sebagai komponen kelima yang paling sering dilupakan mahasiswa. Contoh yang diberikannya sudah kita pakai setiap hari: TCP/IP untuk pengiriman, HTTP untuk halaman web, FTP untuk berkas, dan SMTP untuk surel.

Protokol mengatur tiga hal sekaligus, yaitu sintaks atau struktur data, semantik atau makna isinya, dan timing atau waktu pengirimannya. Ketiadaannya membuat dua perangkat yang secara fisik tersambung tetap tidak bisa berbicara, seperti dua orang yang berbicara di telepon tetapi satu memakai bahasa yang tidak dimengerti yang lain.

Yang membuat protokol menarik adalah ia harus disepakati, bukan hanya benar. Protokol yang paling elegan tetap berguna kalau tidak ada yang memakainya, dan protokol yang paling sederhana bisa menjadi standar dunia kalau dipakai bersama. Materi menyebut TCP/IP sebagai standar yang memungkinkan sistem operasi berbeda berbicara dengan satu bahasa, dan itulah pencapaian terbesar dari seluruh pembahasan ini.

**Terkait:** [Sintaks, Semantik dan Timing](#sintaks-semantik-dan-timing), [TCP/IP](#tcpip), [OSI (Open Systems Interconnection)](#osi-open-systems-interconnection), [Lima Komponen Komunikasi Data](#lima-komponen-komunikasi-data)

## R

### Ring (Topologi Ring)

**Topologi ring** adalah susunan jaringan di mana komputer terhubung membentuk lingkaran tertutup, dan data mengalir satu arah dari satu komputer ke komputer berikutnya sampai kembali ke titik asal.

Materi menyebutnya efisien untuk lalu lintas data yang stabil, dengan risiko satu komputer terganggu membuat aliran data terputus. Itu penilaian yang benar, dan kelemahannya memang melekat pada bentuknya. Karena jalurnya satu lingkaran, satu simpul yang mati memutus seluruh putaran, kecuali ada mekanisme yang bisa melompatinya.

Di era 1990-an, topologi ini punya penggemar karena bisa memberi giliran yang adil. Setiap perangkat mendapat kesempatan mengirim secara berurutan, sehingga tidak ada yang kelaparan. Harga yang dibayar adalah menunggu, karena perangkat harus menunggu gilirannya tiba.

Di jaringan modern, ring masih hidup di tulang punggung penyedia jaringan. Serat optik dipasang melingkar antarkota, sehingga kalau satu jalur terputus, lalu lintasnya bisa berbalik arah dan tetap sampai. Bentuknya ring, fungsinya redundansi, dan itu contoh bagus bahwa topologi lama bisa bertahan ketika tujuannya berubah.

**Terkait:** [Bus (Topologi Bus)](#bus-topologi-bus), [Star (Topologi Star)](#star-topologi-star), [Mesh (Topologi Mesh)](#mesh-topologi-mesh), [Topologi Jaringan](#topologi-jaringan)

### Router

**Router** adalah perangkat yang menghubungkan jaringan berbeda dan memilih jalur terbaik untuk setiap paket yang lewat.

Materi menyebutnya sebagai penghubung antara LAN kampus dan internet. Perannya lebih besar daripada itu. Router adalah perangkat yang membuat internet bisa disebut internet, karena ia yang menyambungkan banyak jaringan yang tidak saling mengenal, dan yang memutuskan ke mana paket harus pergi berdasarkan alamat tujuan.

Cara kerjanya berlapis. Router menyimpan semacam peta jaringan yang memetakan tujuan ke jalur keluar, lalu memperbarui peta itu ketika ada jalur yang berubah. Kalau satu jalur putus, peta diperbarui dan paket dikirim lewat jalur lain. Itulah yang membuat internet tetap berfungsi meski sebagian jalurnya sedang bermasalah.

Di rumah, semua peran itu menyatu dalam satu kotak. Router yang diberikan penyedia internet biasanya juga menjadi switch, access point, modem, dan gateway sekaligus. Ketika orang menyebutnya router, yang dimaksud sebenarnya adalah beberapa perangkat yang digabung menjadi satu, dan itu sebabnya istilah-istilah ini sering tertukar dalam percakapan sehari-hari.

**Terkait:** [Switch](#switch), [Gateway](#gateway), [IP (Internet Protocol)](#ip-internet-protocol), [NAT (Network Address Translation)](#nat-network-address-translation)

## S

### Serat Optik

**Serat optik** adalah media transmisi yang membawa data dalam bentuk cahaya, sehingga bisa mencapai kecepatan sangat tinggi dan jangkauan sangat jauh.

Materi menyebutnya sebagai alternatif kabel tembaga tanpa membahas keunggulannya lebih jauh. Padahal serat optik adalah alasan mengapa internet bisa berjalan seperti sekarang. Kabel tembaga melemah setelah seratus meter, sementara serat optik bisa membawa data puluhan kilometer tanpa penguat, dan di sisi kapasitas, satu serat bisa membawa jauh lebih banyak data daripada kabel tembaga terbaik.

Ada dua jenis yang perlu dibedakan. Serat mode tunggal dipakai untuk jarak jauh, dan serat mode jamak dipakai untuk jarak pendek di dalam gedung. Perbedaan namanya berasal dari cara cahaya merambat di dalamnya, dan pemilihan jenisnya menentukan perangkat dan biaya pemasangan.

Keunggulan lainnya adalah ketahanan terhadap gangguan. Kabel tembaga bisa terganggu oleh motor listrik, petir, dan kabel lain di sebelahnya. Serat optik tidak terpengaruh oleh gangguan listrik, karena yang dibawa adalah cahaya, bukan arus. Karena itu serat optik dipakai di tempat-tempat yang tidak ramah bagi kabel tembaga, misalnya di dekat peralatan berdaya besar atau di antara gedung yang berjarak jauh.

**Terkait:** [Kabel Jaringan](#kabel-jaringan), [Media Transmisi](#media-transmisi), [WDM (Wavelength Division Multiplexing)](#wdm-wavelength-division-multiplexing), [MAN (Metropolitan Area Network)](#man-metropolitan-area-network)

### Simplex

**Simplex** adalah mode transmisi satu arah, tanpa umpan balik dari penerima.

Materi memakai papan informasi digital sebagai contoh, dan itu tepat. Papan itu mengirim informasi terus-menerus, dan tidak ada jalur untuk bertanya balik. Kalau isinya salah, penerima tidak bisa meminta ulang lewat jalur yang sama.

Di jaringan, mode ini jarang dipakai untuk percakapan, tetapi umum untuk siaran. Televisi dan radio adalah contoh yang paling jelas, begitu juga sensor yang mengirim pembacaan ke pusat data tanpa pernah menerima perintah. Komunikasi satu arah tetap berguna ketika tujuan utamanya menyebarkan, bukan bertukar.

Bandingkan dengan dua mode lainnya. Half duplex memberi dua arah bergantian, seperti walkie-talkie. Full duplex memberi dua arah bersamaan, seperti telepon. Simplex tidak memberi arah balik sama sekali, dan karena itu ia pilihan paling murah sekaligus paling terbatas.

**Terkait:** [Half Duplex](#half-duplex), [Full Duplex](#full-duplex), [Sinkronisasi Transmisi](#sinkronisasi-transmisi), [Media Transmisi](#media-transmisi)

### Sinkron (Synchronous)

**Sinkron** adalah cara pengiriman data yang memakai satu sinyal waktu bersama, sehingga pengirim dan penerima berjalan pada jadwal yang sama dan data bisa dikirim terus-menerus dalam jumlah besar.

Materi menyebut transfer berkas berukuran besar sebagai contohnya. Bedanya dengan asinkron terletak pada siapa yang mengatur waktu. Pada asinkron, setiap karakter membawa penandanya sendiri, sehingga penerima tidak perlu tahu kapan kiriman berikutnya datang. Pada sinkron, ada satu denyut yang mengatur keduanya, dan data mengalir tanpa penanda di setiap karakter.

Karena tidak ada penanda berulang, kapasitas yang terbuang lebih sedikit dan kecepatannya bisa lebih tinggi. Harganya, kedua perangkat harus tetap sinkron, dan kalau salah satunya melambat atau kehilangan denyut, seluruh aliran bisa terganggu.

Bentuk modernnya ada di mana-mana, meski namanya jarang dipakai. Jaringan serat optik, sambungan seluler, dan jalur data di dalam komputer semuanya bekerja dengan cara ini. Materi memakai istilah sinkron untuk membedakannya dari asinkron, dan perbedaan itu masih relevan untuk memahami mengapa perangkat keras lama lebih murah tetapi lebih lambat.

**Terkait:** [Asinkron (Asynchronous)](#asinkron-asynchronous), [Isochronous](#isochronous), [Sinkronisasi Transmisi](#sinkronisasi-transmisi), [Transmisi (Transmission)](#transmisi-transmission)

### Sinkronisasi Transmisi

**Sinkronisasi transmisi** adalah cara pengirim dan penerima menyepakati waktu, sehingga penerima tahu kapan harus membaca sinyal yang datang.

Materi membagi sinkronisasi menjadi tiga jenis, yaitu asinkron, sinkron, dan isochronous. Pembagian ini terdengar seperti tiga istilah hafalan, padahal ia menjelaskan perbedaan kebutuhan yang sangat nyata.

Asinkron bekerja dengan penanda per karakter, cocok untuk data yang datang tidak teratur seperti ketukan papan ketik. Sinkron bekerja dengan satu denyut bersama, cocok untuk data besar yang mengalir terus seperti transfer berkas. Isochronous menempatkan keseragaman waktu di atas segalanya, cocok untuk suara dan video yang tidak berguna kalau terlambat.

Pilihan di antara ketiganya bergantung pada apa yang paling tidak boleh gagal. Kalau yang penting semua data sampai, asinkron atau sinkron sudah cukup. Kalau yang penting alirannya halus, isochronous yang dibutuhkan, dengan risiko sebagian data dibuang demi kelancaran.

**Terkait:** [Asinkron (Asynchronous)](#asinkron-asynchronous), [Sinkron (Synchronous)](#sinkron-synchronous), [Isochronous](#isochronous), [Komunikasi Data](#komunikasi-data)

### Sintaks, Semantik dan Timing

**Sintaks, semantik, dan timing** adalah tiga elemen yang diatur sebuah protokol, yaitu struktur data, makna isinya, dan waktu pengirimannya.

Materi menyusun ketiganya sebagai kerangka, dan kerangka itu berguna karena menjelaskan mengapa dua perangkat bisa gagal saling memahami dengan cara yang berbeda-beda. Kalau sintaksnya berbeda, data yang diterima tidak bisa diurai. Kalau semantiknya berbeda, data terurai tetapi salah ditafsirkan. Kalau timingnya berbeda, data benar tetapi datang pada waktu yang salah.

Contoh yang paling mudah dibayangkan adalah percakapan. Dua orang bisa memakai kata yang sama tetapi menyusun kalimat dengan urutan berbeda, dan hasilnya tidak terbaca. Mereka juga bisa menyusun kalimat dengan benar tetapi memakai kata yang maknanya berbeda menurut kamus masing-masing. Dan mereka bisa memahami satu sama lain dengan sempurna, tetapi satu berbicara terlalu cepat sehingga yang lain kehilangan bagian awal.

Di jaringan, ketiga masalah itu nyata dan punya penanganannya sendiri. Protokol mendefinisikan format bit secara rinci, memberi arti pada setiap bagian, dan mengatur kapan data boleh dikirim. Materi tidak menyebut istilah enkapsulasi, tetapi itulah wujud nyatanya, ketika data dibungkus lapisan demi lapisan dan setiap lapisan menambahkan informasi sesuai aturannya sendiri.

**Terkait:** [Protokol (Protocol)](#protokol-protocol), [OSI (Open Systems Interconnection)](#osi-open-systems-interconnection), [TCP/IP](#tcpip), [Sinkronisasi Transmisi](#sinkronisasi-transmisi)

### SMTP (Simple Mail Transfer Protocol)

**SMTP** adalah protokol yang dipakai untuk mengirim surel dari pengirim ke server penerima.

Materi menyebutnya bersama TCP/IP, HTTP, dan FTP sebagai protokol yang sudah kita pakai. Perannya terbatas pada pengiriman, dan itu penting untuk dipahami karena surel sebenarnya memakai beberapa protokol sekaligus. SMTP mengantar surat, sementara protokol lain mengambilnya dari kotak masuk, dan keduanya terpisah.

Protokol ini sudah sangat tua, dan itu menjelaskan masalahnya. SMTP dirancang pada masa ketika semua orang di jaringan saling percaya, sehingga ia tidak punya cara untuk memastikan bahwa pengirimnya benar-benar orang yang mengaku mengirim. Dari celah itulah lahir surel palsu, dan penawarnya berupa pemeriksaan tambahan yang ditumpuk di atas SMTP, bukan penggantian protokolnya.

Sekarang SMTP berjalan dengan pembungkus enkripsi untuk jalur antar-server, dan sebagian besar penyedia surel menolak surat yang datang tanpa pemeriksaan keaslian. Materi menyebutnya sebagai protokol sederhana, dan namanya memang masih mengandung kata itu, meski tambalan di sekitarnya sudah membuatnya jauh dari sederhana.

**Terkait:** [FTP dan SFTP](#ftp-dan-sftp), [HTTP (Hypertext Transfer Protocol)](#http-hypertext-transfer-protocol), [Protokol (Protocol)](#protokol-protocol), [Enkripsi](#enkripsi)

### Star (Topologi Star)

**Topologi star** adalah susunan jaringan di mana semua komputer terhubung ke satu perangkat pusat seperti hub atau switch, dan perangkat pusat itu yang mengatur lalu lintasnya.

Materi menyebutnya sebagai bentuk yang paling banyak dipakai, dengan kelebihan satu kabel putus tidak mengganggu yang lain, dan kelemahan perangkat pusat rusak membuat seluruh jaringan mati. Keduanya benar, dan kelemahan itulah yang membuat topologi ini tidak pernah menjadi satu-satunya pilihan.

Yang menarik, kelemahan itu sudah banyak dilunakkan di praktik. Switch pusat di kampus jarang berdiri sendiri, dan biasanya ada jalur cadangan atau perangkat pengganti yang bisa dipasang cepat. Jadi bentuknya tetap star, tetapi titik kegagalannya sudah dikurangi dengan cara lain.

Star juga paling mudah diperluas. Menambah satu komputer berarti menambah satu kabel ke switch, tanpa memutus apa pun, dan itulah alasan bentuk ini menang di jaringan kantor. Materi menyebutnya jalan tengah yang paling banyak dipilih, dan pilihan itu masuk akal karena biaya dan risikonya bisa diperkirakan.

**Terkait:** [Bus (Topologi Bus)](#bus-topologi-bus), [Tree (Topologi Tree)](#tree-topologi-tree), [Switch](#switch), [Topologi Jaringan](#topologi-jaringan)

### Switch

**Switch** adalah perangkat penyambung jaringan yang meneruskan data hanya ke port tujuan, berdasarkan alamat fisik perangkat yang tersambung.

Materi membedakannya dari hub dengan kalimat singkat, bahwa switch mengatur lalu lintas sedangkan hub hanya menyambung. Perbedaan itu terasa kecil di atas kertas dan sangat besar di praktik, karena switch menghapus tabrakan yang menjadi masalah utama hub.

Cara kerjanya bertahap. Switch mencatat alamat fisik perangkat di setiap port, lalu memakai catatan itu untuk mengirim paket ke port yang tepat. Sejak itu, setiap port punya jalur sendiri, dan dua komputer bisa mengirim bersamaan tanpa saling menimpa. Inilah yang membuat full duplex menjadi keadaan normal di jaringan kabel.

Switch modern juga melakukan pekerjaan lain. Ia bisa memisahkan jaringan menjadi beberapa bagian tanpa kabel tambahan, memberi prioritas pada lalu lintas tertentu, dan menyalurkan listrik lewat kabel data. Switch yang tidak dikelola bekerja begitu saja saat dicolok, sementara switch yang dikelola bisa diatur jauh lebih rinci. Materi hanya menyebut fungsinya yang paling dasar, dan itu cukup sebagai titik awal.

**Terkait:** [Hub](#hub), [Ethernet](#ethernet), [Star (Topologi Star)](#star-topologi-star), [Router](#router)

## T

### TCP/IP

**TCP/IP** adalah kumpulan protokol yang menjadi bahasa bersama internet, terdiri atas lapisan akses jaringan, internet, transport, dan aplikasi.

Materi menempatkannya berdampingan dengan OSI dan menyebut asal usulnya, yaitu Vinton Cerf dan Bob Kahn pada awal 1980-an. Rancangan itu diterbitkan lebih awal, pada 1974, lalu menjadi standar yang dipakai ARPANET pada 1983. Yang membuatnya menang bukan karena paling sempurna, melainkan karena paling bisa dijalankan oleh siapa saja tanpa izin.

Lapisan-lapisannya lebih sedikit daripada OSI, dan itu disengaja. OSI memisahkan sesi dan penyajian sebagai lapisan tersendiri, sementara TCP/IP menggabungkan urusan itu ke lapisan aplikasi. Dalam praktik, banyak buku sekarang memakai lima lapisan, dengan lapisan fisik dipisahkan dari lapisan akses jaringan, karena pembagian empat lapisan terlalu kasar untuk menjelaskan kabel dan sinyal.

Di dalamnya ada dua protokol transport yang berbeda sifat. TCP memastikan semua data sampai dan berurutan, dengan harga pengiriman ulang dan penantian. UDP tidak menjamin apa pun, tetapi jauh lebih cepat dan lebih sederhana. Materi tidak membahas keduanya, padahal hampir semua keluhan tentang jaringan, dari video yang tersendat sampai permainan yang terasa berat, bisa dijelaskan dengan pilihan di antara dua protokol ini.

**Terkait:** [OSI (Open Systems Interconnection)](#osi-open-systems-interconnection), [IP (Internet Protocol)](#ip-internet-protocol), [HTTP (Hypertext Transfer Protocol)](#http-hypertext-transfer-protocol), [Protokol (Protocol)](#protokol-protocol)

### TDM (Time Division Multiplexing)

**TDM** adalah cara berbagi satu media dengan membagi waktu menjadi potongan-potongan, dan setiap sinyal mendapat giliran pada potongan waktunya sendiri.

Perumpamaannya seperti antrean yang diatur ketat. Setiap pengguna mendapat jatah waktu yang sama, dan ketika gilirannya habis, ia harus menunggu putaran berikutnya. Cara ini rapi dan mudah diatur, tetapi tidak efisien ketika sebagian pengguna sedang tidak mengirim apa pun, karena jatah waktunya tetap terbuang.

Teknologi ini lama menjadi tulang punggung jaringan telepon digital, dan sebagian sistem masih memakainya karena sederhana serta bisa dijamin waktunya. Pada jaringan telepon, jaminan waktu memang penting, karena suara yang datang terlambat tidak berguna.

Bentuk modernnya lebih luwes. Alih-alih memberi setiap pengguna jatah tetap, sistem membagi waktu berdasarkan permintaan, sehingga pengguna yang aktif mendapat lebih banyak dan yang diam tidak membuang kapasitas. Wi-Fi 6 dan jaringan 5G memakai gagasan ini, dan itulah sebabnya keduanya lebih efisien di tempat yang ramai.

**Terkait:** [FDM (Frequency Division Multiplexing)](#fdm-frequency-division-multiplexing), [WDM (Wavelength Division Multiplexing)](#wdm-wavelength-division-multiplexing), [Multiplexing](#multiplexing), [Isochronous](#isochronous)

### TLS (Transport Layer Security)

**TLS** adalah protokol yang membungkus lalu lintas jaringan dengan enkripsi dan pemeriksaan keaslian, sehingga isinya tidak bisa dibaca atau diubah di jalan.

Materi membahas enkripsi secara umum dan menyebut autentikasi lewat sertifikat digital, tanpa menyebut TLS secara langsung. Padahal TLS adalah tempat kedua hal itu bertemu dalam praktik, dan hampir semua yang kita anggap aman di internet berjalan di atasnya.

Cara kerjanya dua tahap. Pertama, kedua pihak menyepakati kunci enkripsi lewat proses yang dirancang agar kuncinya tidak bisa disadap. Kedua, seluruh data yang lewat dibungkus dengan kunci itu. Sertifikat berperan di tahap pertama untuk memastikan pihak yang diajak bicara memang pemilik alamat yang diketik.

Versi terbarunya lebih cepat dan lebih sederhana. TLS 1.3 memangkas beberapa langkah yang dulu dianggap perlu dan sekarang dianggap berlebihan, sehingga sambungan bisa terbentuk dalam satu perjalanan bolak-balik, bukan dua. Versi lama masih ada di beberapa sistem, tetapi arahnya jelas, dan penyedia layanan besar sudah mematikan versi yang paling tua.

**Terkait:** [Enkripsi](#enkripsi), [Autentikasi (Authentication)](#autentikasi-authentication), [HTTP (Hypertext Transfer Protocol)](#http-hypertext-transfer-protocol), [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality)

### Throughput

**Throughput** adalah jumlah data yang benar-benar berhasil dikirim dalam satuan waktu, dan angkanya selalu lebih rendah daripada bandwidth.

Materi tidak membedakan keduanya, padahal perbedaan itu menjelaskan hampir semua kekecewaan terhadap kecepatan internet. Bandwidth adalah kapasitas jalur. Throughput adalah hasil nyata yang terukur, setelah dikurangi bagian yang dipakai untuk alamat, penanda, pemeriksaan kesalahan, dan pengiriman ulang.

Ada tiga hal yang membuat throughput turun. Pertama, bagian data yang bukan isi, karena setiap paket membawa informasi tambahan. Kedua, antrean dan tabrakan, karena jalur dipakai bersama banyak pengguna. Ketiga, jarak dan cara protokol bekerja, karena TCP memperlambat pengiriman ketika mendeteksi paket yang hilang, lalu menaikkannya lagi perlahan.

Karena itu hasil pengukuran kecepatan sering berbeda dari paket yang dibeli. Angka di layar pengukuran adalah throughput, bukan bandwidth, dan selisihnya bukan penipuan. Materi menyebut bandwidth sebagai kapasitas saluran, dan kata kapasitas itulah yang perlu diingat, karena kapasitas bukan hasil.

**Terkait:** [Bandwidth](#bandwidth), [Latensi (Latency)](#latensi-latency), [Jitter](#jitter), [TCP/IP](#tcpip)

### Topologi Jaringan

**Topologi jaringan** adalah pola hubungan antarperangkat dalam sebuah jaringan, dan pola itu menentukan kecepatan, efisiensi, serta biaya pembangunannya.

Materi menyebut enam bentuk: bus, star, ring, mesh, tree, dan hybrid. Enam-enamnya punya kelebihan dan kekurangan yang bisa diringkas dalam satu kalimat, bahwa setiap topologi membeli sesuatu dan mengorbankan sesuatu.

Bus membeli harga murah dengan mengorbankan ketahanan. Star membeli kemudahan perawatan dengan mengorbankan ketergantungan pada satu titik. Ring membeli giliran yang adil dengan mengorbankan keutuhan lingkaran. Mesh membeli keandalan dengan mengorbankan biaya kabel. Tree membeli keteraturan dengan mengorbankan ketergantungan pada lapisan atas. Hybrid membeli fleksibilitas dengan mengorbankan kesederhanaan.

Cara membaca topologi yang lebih berguna adalah dengan bertanya apa yang terjadi ketika satu bagian gagal. Jawaban atas pertanyaan itu menjelaskan bentuknya lebih cepat daripada menghafal gambar. Materi menyarankan hal yang sama lewat tiga pertanyaan interaksi, yaitu dorong mereka menyebut konsekuensinya, bukan sekadar nama bentuknya.

**Terkait:** [Bus (Topologi Bus)](#bus-topologi-bus), [Star (Topologi Star)](#star-topologi-star), [Ring (Topologi Ring)](#ring-topologi-ring), [Mesh (Topologi Mesh)](#mesh-topologi-mesh), [Tree (Topologi Tree)](#tree-topologi-tree), [Hybrid (Topologi Hybrid)](#hybrid-topologi-hybrid)

### Transmisi (Transmission)

**Transmisi** adalah pengiriman sinyal yang sudah dienkode melalui media, dari pengirim menuju penerima.

Materi menempatkannya sebagai tahap kedua dari tiga tahap komunikasi data. Tahap ini yang paling terlihat secara fisik, karena di sinilah kabel, serat, atau gelombang radio benar-benar dipakai. Tetapi transmisi bukan sekadar mengirim. Ia harus menjaga sinyal tetap bisa dibaca sepanjang jalur, dan itulah pekerjaan yang tidak terlihat.

Gangguan datang dari mana-mana. Kabel tembaga yang panjang melemahkan sinyal. Kabel di sebelahnya menginduksi arus. Gelombang radio bertabrakan dengan gelombang lain di kanal yang sama. Sinyal bisa memantul dan tiba dua kali dengan waktu berbeda. Semua itu menumpuk, dan penerima harus bisa membedakan isi dari kebisingan.

Penawarnya berlapis. Enkoding memilih bentuk sinyal yang paling tahan terhadap gangguan. Media memilih jalur yang paling bersih. Pengendalian kesalahan menambal sisa kerusakan yang lolos. Materi menempatkan transmisi di tengah, dan posisi itu memang tepat, karena di situlah semua lapisan bertemu.

**Terkait:** [Enkoding (Encoding)](#enkoding-encoding), [Dekoding (Decoding)](#dekoding-decoding), [Media Transmisi](#media-transmisi), [Komunikasi Data](#komunikasi-data)

### Tree (Topologi Tree)

**Topologi tree** adalah gabungan topologi star dan bus dalam struktur hierarki, biasa dipakai pada jaringan besar seperti kampus atau gedung perkantoran.

Materi menyebut struktur hierarkinya memudahkan pengelolaan per bagian, dengan risiko tingkat atasnya menjadi titik kegagalan tunggal. Itu gambaran yang tepat, dan gambaran itu masih berlaku di jaringan kampus yang switch gedungnya bermuara ke satu ruang utama.

Yang membuat tree bertahan adalah pembagian tanggung jawab. Setiap lantai atau gedung punya switch sendiri, sehingga gangguan di satu bagian tidak langsung menjatuhkan yang lain. Jalur ke atas dipakai bersama, dan di situlah risikonya terkumpul.

Pusat data modern memakai bentuk yang mirip dengan penyesuaian penting. Susunan spine-leaf juga berlapis, tetapi setiap switch lapis bawah terhubung ke semua switch lapis atas, sehingga tidak ada satu jalur yang harus dilalui semua orang. Bentuknya masih hierarki, tetapi ketergantungannya sengaja dibuat lebih rata.

**Terkait:** [Star (Topologi Star)](#star-topologi-star), [Bus (Topologi Bus)](#bus-topologi-bus), [Hybrid (Topologi Hybrid)](#hybrid-topologi-hybrid), [Switch](#switch)

## U

### UTP (Unshielded Twisted Pair)

**UTP** adalah kabel pasangan berpilin tanpa pelindung, yang paling banyak dipakai untuk jaringan lokal karena murah dan mudah dipasang.

Nama itu menjelaskan bentuknya. Ada empat pasang kabel yang masing-masing dipilin, dan pilinan itulah yang menahan gangguan dari luar serta menekan gangguan yang dihasilkan kabel itu sendiri. Tanpa pilinan, kabel yang membawa sinyal berkecepatan tinggi akan saling mengganggu dengan kabel di sebelahnya.

Kategori kabelnya naik seiring kebutuhan. Kategori 5e masih memadai untuk satu gigabit dan bahkan 2,5 gigabit pada jarak penuh, tetapi untuk 5 dan 10 gigabit dibutuhkan kategori 6 atau 6a dengan pilinan yang lebih rapat. Materi menyebut UTP tanpa kategori, dan itu wajar karena yang dibahas hanya jenis medianya.

Batas panjangnya seratus meter, dan itu batas yang ditentukan oleh melemahnya sinyal, bukan oleh kabelnya. Melewati batas itu, paket mulai hilang dan kecepatannya turun, meski kabelnya masih tampak baik-baik saja. Karena itu jarak jauh diselesaikan dengan serat optik, bukan dengan menyambung kabel tembaga lebih panjang.

**Terkait:** [Kabel Jaringan](#kabel-jaringan), [Ethernet](#ethernet), [Serat Optik](#serat-optik), [Switch](#switch)

## V

### VPN (Virtual Private Network)

**VPN** adalah jaringan pribadi maya yang membungkus lalu lintas pengguna dalam terowongan terenkripsi, sehingga data bisa lewat jaringan publik tanpa terbaca.

Materi menyebutnya sebagai mekanisme yang mengenkripsi seluruh jalur, bahkan lewat jaringan publik. Fungsinya asli sederhana: menghubungkan kantor pusat dengan cabang, atau pegawai yang bekerja dari rumah dengan jaringan internal, tanpa menyewa kabel khusus.

Kegunaan itu bergeser di kalangan pengguna umum. VPN komersial sekarang lebih sering dipakai untuk mengganti alamat IP atau menghindari pembatasan wilayah, dan itu fungsi yang berbeda dari asalnya. Untuk keperluan itu, VPN memang menyembunyikan tujuan lalu lintas dari jaringan setempat, tetapi juga memindahkan kepercayaan kepada penyedia VPN, yang bisa melihat ke mana pengguna pergi.

Di sisi organisasi, VPN mulai digantikan pendekatan yang lebih rinci. Alih-alih memberi akses ke seluruh jaringan internal, sistem sekarang memberi akses hanya ke aplikasi yang dibutuhkan, dan memeriksa kondisi perangkat sebelum mengizinkan. Gagasan itu bagian dari [zero trust](#zero-trust), dan VPN masih dipakai di tempat-tempat yang belum siap berpindah.

**Terkait:** [Firewall](#firewall), [Enkripsi](#enkripsi), [Zero Trust](#zero-trust), [WAN (Wide Area Network)](#wan-wide-area-network)

## W

### WAN (Wide Area Network)

**WAN** adalah jaringan yang mencakup area geografis luas, bahkan antarnegara, dan internet adalah contoh WAN terbesar.

Materi menyebutnya sebagai kategori terakhir berdasarkan cakupan wilayah. Bedanya dengan LAN dan MAN bukan hanya jarak, tetapi juga siapa yang memiliki jalurnya. LAN biasanya milik satu organisasi, sementara WAN biasanya memakai jalur milik penyedia jaringan, disewa, atau berbagi dengan lalu lintas orang lain.

Karena itu WAN lebih mahal dan lebih rumit. Jalur yang dipakai bersama orang lain tidak bisa dijamin secepat kabel di dalam gedung, dan gangguan di satu tempat bisa terasa jauh di tempat lain. Materi menyebutnya luas tanpa membahas harga, dan harganya memang tidak terlihat oleh pengguna akhir.

Teknologinya juga berganti. Dulu WAN identik dengan sambungan khusus yang mahal dan kaku. Sekarang banyak organisasi memakai sambungan internet biasa yang dipadukan dengan pengaturan lalu lintas, sehingga jalur murah bisa dipakai untuk sebagian besar pekerjaan, dan jalur mahal hanya untuk hal yang benar-benar kritis.

**Terkait:** [LAN (Local Area Network)](#lan-local-area-network), [MAN (Metropolitan Area Network)](#man-metropolitan-area-network), [VPN (Virtual Private Network)](#vpn-virtual-private-network), [Router](#router)

### WDM (Wavelength Division Multiplexing)

**WDM** adalah cara berbagi satu serat optik dengan membagi kapasitasnya menurut panjang gelombang cahaya, sehingga beberapa jalur bisa berjalan bersamaan di kabel yang sama.

Prinsipnya sama dengan FDM, hanya medianya berbeda. Kalau FDM membagi pita frekuensi pada kabel tembaga atau udara, WDM membagi warna cahaya. Karena cahaya dengan panjang gelombang berbeda tidak saling mengganggu, satu serat bisa membawa puluhan jalur sekaligus.

Versi yang lebih rapat disebut DWDM, dan di situlah kapasitas jaringan tulang punggung internet sebenarnya berada. Satu serat yang dipasang melintasi dasar laut bisa membawa puluhan jalur, masing-masing berkecepatan tinggi, dan itu menjelaskan bagaimana satu kabel kecil bisa melayani lalu lintas antarbenua.

Materi menyebut WDM sebagai salah satu dari tiga teknik multiplexing, dan penempatannya tepat. Yang menarik, WDM adalah satu-satunya di antara ketiganya yang benar-benar mengubah media, karena yang dibagi bukan waktu dan bukan frekuensi radio, melainkan sifat cahaya yang selama ini dipakai untuk membawa data.

**Terkait:** [Serat Optik](#serat-optik), [Multiplexing](#multiplexing), [FDM (Frequency Division Multiplexing)](#fdm-frequency-division-multiplexing), [TDM (Time Division Multiplexing)](#tdm-time-division-multiplexing)

### Wi-Fi

**Wi-Fi** adalah teknologi jaringan nirkabel yang memakai gelombang radio untuk menghubungkan perangkat ke jaringan, dan namanya merujuk pada keluarga standar yang terus bertambah versinya.

Materi menyebutnya sebagai contoh media nirkabel tanpa membahas generasinya. Padahal versi-versi itu menjelaskan banyak hal yang kita alami sehari-hari. Generasi keempat memperkenalkan banyak antena sekaligus. Generasi kelima memindahkan fokus ke pita lima gigahertz yang lebih lega. Generasi keenam menambahkan pita enam gigahertz dan cara berbagi kanal yang lebih rapi di tempat ramai.

Generasi ketujuh, yang standarnya disahkan pada 2024, menambahkan kemampuan memakai beberapa pita sekaligus dan kanal yang jauh lebih lebar. Kecepatan teoretisnya mencapai puluhan gigabit, meski kecepatan nyata di rumah tetap jauh lebih rendah karena dibatasi jarak, dinding, dan jumlah perangkat yang berbagi kanal.

Satu hal yang perlu diingat soal angka. Wi-Fi selalu bekerja setengah duplex secara fisik, karena satu kanal hanya bisa dipancarkan satu perangkat pada satu waktu. Semakin banyak perangkat, semakin banyak waktu terbuang untuk mengatur giliran, dan itu sebabnya menambah bandwidth tidak selalu membuat jaringan terasa lebih cepat. Versi berikutnya, yang disebut Wi-Fi 8, justru mengutamakan keandalan dan kestabilan waktu, bukan kecepatan puncak.

**Terkait:** [Access Point (AP)](#access-point-ap), [Wireless (Nirkabel)](#wireless-nirkabel), [WPA3](#wpa3), [Half Duplex](#half-duplex)

### Wired (Berkabel)

**Wired** adalah koneksi jaringan yang memakai kabel sebagai media transmisi, dan masih menjadi tulang punggung hampir semua jaringan.

Materi menyebutnya stabil dan cepat, cocok untuk jaringan tetap di kantor atau laboratorium. Itu benar, dan alasannya bukan hanya soal kecepatan. Kabel memberi jalur yang tidak dibagi dengan orang lain, sehingga waktu tiba paket jauh lebih teratur. Di dunia yang makin bergantung pada video dan panggilan, keteraturan itu sama pentingnya dengan kecepatan.

Kabel juga lebih sulit disadap dari jauh, karena penyadapan membutuhkan akses fisik ke jalurnya. Sebaliknya, sinyal nirkabel bisa ditangkap dari luar ruangan tanpa perlu masuk. Itu sebabnya jaringan kabel lebih dipercaya untuk hal-hal yang sensitif.

Pekerjaan utamanya bergeser, bukan hilang. Kabel tidak lagi dipasang ke setiap kursi di kantor yang semua pegawainya memakai laptop. Kabel sekarang dipasang ke tempat-tempat yang menanggung beban, yaitu access point, kamera, switch, dan server. Nirkabel melayani manusia, kabel melayani perangkat yang tidak berpindah.

**Terkait:** [Wireless (Nirkabel)](#wireless-nirkabel), [Kabel Jaringan](#kabel-jaringan), [Ethernet](#ethernet), [UTP (Unshielded Twisted Pair)](#utp-unshielded-twisted-pair)

### Wireless (Nirkabel)

**Wireless** adalah koneksi jaringan yang memakai gelombang radio sebagai media transmisi, tanpa kabel fisik.

Materi menyebutnya lebih fleksibel karena tidak perlu kabel. Itu keunggulan yang jelas, dan keunggulan itulah yang membuat nirkabel menang di perangkat pribadi. Tidak ada kabel berarti tidak ada batas ruangan, dan perangkat bisa berpindah tanpa diputus.

Harganya adalah berbagi. Udara dipakai bersama oleh semua perangkat di jangkauan, dan tidak ada yang bisa memesan jalurnya sendiri. Dua jaringan nirkabel yang berdekatan saling mengganggu, dan tetangga yang memasang access point di kanal yang sama ikut memengaruhi kualitas sambungan di rumah.

Keamanannya juga berbeda sifat. Pada kabel, penyadapan butuh akses fisik. Pada nirkabel, siapa pun dalam jangkauan bisa menangkap sinyal, sehingga enkripsi bukan pilihan, melainkan syarat. Materi menyebut nirkabel sebagai media, dan pada media ini pengamanan harus dipasang sejak awal, bukan ditambahkan kemudian.

**Terkait:** [Wired (Berkabel)](#wired-berkabel), [Wi-Fi](#wi-fi), [Media Transmisi](#media-transmisi), [WPA3](#wpa3)

### WPA3

**WPA3** adalah standar keamanan untuk jaringan Wi-Fi yang menggantikan WPA2, dengan proses pertukaran kunci yang lebih tahan terhadap penyadapan dan penebakan kata sandi.

Materi tidak menyebut standar keamanan Wi-Fi sama sekali, padahal ini bagian yang paling menentukan apakah jaringan nirkabel bisa dipercaya. Standar pertama, yang disebut WEP, sudah lama terbukti bisa dibongkar dalam hitungan menit dan tidak boleh dipakai lagi. WPA2 menggantikannya dan bertahan lebih dari satu dekade, tetapi tetap punya kelemahan pada cara pertukaran kuncinya.

WPA3 memperbaiki titik itu dengan cara yang membuat setiap percobaan tebakan kata sandi harus dilakukan satu per satu, bukan sekaligus. Ia juga mewajibkan enkripsi yang lebih kuat untuk jaringan publik, dan memberi perlindungan tambahan pada perangkat yang sudah tersambung. Dukungan WPA3 menjadi syarat bagi perangkat berlogo Wi-Fi sejak 2020, meski WPA2 tetap disediakan untuk kompatibilitas.

Bagi pengguna, pilihannya sederhana tetapi jarang dilakukan: periksa pengaturan router dan pastikan WPA3 atau setidaknya WPA2 aktif, bukan WEP atau mode terbuka. Perbedaan pengaturannya kecil, dan perbedaan risikonya besar.

**Terkait:** [Wi-Fi](#wi-fi), [Enkripsi](#enkripsi), [Autentikasi (Authentication)](#autentikasi-authentication), [Kerahasiaan (Confidentiality)](#kerahasiaan-confidentiality)

## Z

### Zero Trust

**Zero trust** adalah pendekatan keamanan yang tidak menganggap jaringan internal otomatis aman, dan memeriksa setiap permintaan akses seolah-olah datang dari tempat yang tidak dipercaya.

Materi tidak menyebut istilah ini, dan itu wajar karena materinya membahas CIA Triad sebagai fondasi. Zero trust adalah lapisan di atasnya, yaitu cara menerapkan tiga prinsip itu ketika batas jaringan sudah tidak jelas lagi.

Gagasan lama berasumsi ada sisi dalam yang aman dan sisi luar yang berbahaya. Asumsi itu masuk akal ketika semua komputer ada di satu gedung dan semuanya dikelola satu tim. Sekarang pegawai bekerja dari mana saja, server ada di [cloud](/posts/glosarium-pengantar-ti-part-2/#cloud), dan perangkatnya belum tentu milik kantor. Batas itu tidak lagi punya bentuk.

Karena itu zero trust memindahkan pemeriksaan ke setiap permintaan. Siapa yang meminta, dari perangkat apa, untuk mengakses apa, dan apakah perangkatnya dalam keadaan sehat. Akses diberikan sesaat dan sesempit mungkin, lalu dicabut kembali. Materi menyebut keamanan itu tiga hal, bukan satu, dan zero trust adalah cara menjaga ketiganya tetap berlaku di jaringan yang tidak punya pagar.

**Terkait:** [CIA Triad](#cia-triad), [Firewall](#firewall), [VPN (Virtual Private Network)](#vpn-virtual-private-network), [Autentikasi (Authentication)](#autentikasi-authentication)

## Kesimpulan

Hal yang paling berubah dari cara saya melihat jaringan bukan definisinya, melainkan kesadaran bahwa bagian terpentingnya tidak terlihat.

Dulu saya membayangkan jaringan sebagai kumpulan kabel dan kotak yang menyala. Sekarang saya melihatnya sebagai kesepakatan. Kabel hanya jalur, dan yang membuat jalur itu berguna adalah aturan yang disepakati di kedua ujungnya. Materi menutup dengan empat hal yang perlu diingat, dan keempatnya mengarah ke kesimpulan yang sama: yang bekerja bukan perangkatnya, melainkan susunannya.

Empat hal itu terasa berbeda setelah dibaca ulang. Jaringan itu berbagi, bukan berdekatan, dan itu menjelaskan mengapa dua laptop di meja yang sama bukan jaringan. Topologi selalu soal untung rugi, dan itu menjelaskan mengapa tidak ada bentuk yang benar untuk semua keadaan. Lima komponen dan tiga tahapan, dan itu menjelaskan mengapa pesan bisa gagal dengan banyak cara. Keamanan itu tiga hal, bukan satu, dan itu menjelaskan mengapa enkripsi saja tidak pernah cukup.

Yang paling membekas justru bagian yang paling tidak heroik, yaitu pengendalian kesalahan. Seluruh pembahasan tentang jaringan biasanya berhenti di gambar topologi dan nama perangkat, padahal yang membuat pesan sampai utuh adalah pekerjaan kecil yang berjalan terus-menerus. Setiap paket diperiksa, sebagian dibuang, sebagian diminta ulang, dan tidak ada yang menyadarinya sampai pemeriksaan itu berhenti bekerja.

Ada satu hal yang saya catat untuk diri sendiri. Kebanyakan gangguan jaringan yang saya alami bukan kabel putus. Yang lebih sering adalah alamat yang salah, nama yang tidak bisa diterjemahkan, sertifikat yang kedaluwarsa, atau perangkat yang tersambung ke jaringan yang salah tanpa memberi tahu siapa pun. Semuanya bukan kerusakan fisik, melainkan kesepakatan yang tidak cocok. Itu sebabnya bagian keempat materi ini terasa paling relevan, karena protokol dan keamanan adalah tempat kesepakatan itu disimpan.

Jadi kalau nanti ada yang bertanya apa itu jaringan komputer, jawaban saya sekarang bukan daftar perangkat. Jaringan adalah sekumpulan mesin yang sepakat untuk berbagi, dengan aturan yang membuat apa yang mereka bagikan tetap utuh. Dan seperti kesepakatan lainnya, ia hanya bekerja selama semua pihak mematuhinya.

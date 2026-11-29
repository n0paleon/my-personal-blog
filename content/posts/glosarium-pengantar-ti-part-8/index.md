---
title: "Glosarium Pengantar TI Part 8: Multimedia"
date: 2026-11-29T13:30:00+07:00
draft: false
tags: ["Glosarium", "Teknologi Informasi", "Multimedia", "Media Digital", "Interaktivitas", "Kompresi", "MDLC", "Desain"]
categories: ["Glosarium", "Teknologi"]
summary: "Glosarium istilah multimedia, dari lima komponen dan lima karakteristiknya sampai format file, kompresi lossless dan lossy, perangkat produksi, serta tujuh tahap MDLC."
ShowToc: true
TocOpen: false
series: []

cover:
    image: "cover.png"
    alt: "Lima komponen multimedia mengelilingi satu pusat pengalaman"
    caption: ""
    relative: true
---

## Pendahuluan

Malam ini kita menonton video pendek sebelum tidur. Kemarin kita mendengarkan lagu sambil menyiapkan makan malam. Kemarinnya lagi, kita menggulir galeri foto dari acara kampus. Tiga kegiatan yang berbeda, satu label yang sama: multimedia.

Label itu datang terlalu mudah. Apa pun yang bergerak dan bersuara di layar kita sebut multimedia. Bahkan PDF berisi foto dan diagram kadang ikut mendapat sebutan itu, mungkin karena isinya tidak lagi hanya huruf.

Materi Pertemuan 14 membuka dengan kalimat yang cukup mengganggu: sebuah file video bukan multimedia. Kalimat itu ditaruh di halaman awal, sebelum lima komponen dan tujuh tahap apa pun dibahas.

Maksudnya bukan meremehkan video. Maksudnya, video tunggal baru satu media. Multimedia terjadi ketika beberapa media digabungkan dan dikoordinasikan, lalu pengguna bisa mengendalikan alurnya. Asal katanya juga menunjuk ke arah yang sama. *Multi* berarti banyak, *medium* berarti perantara.

Dari situ materi bercabang ke empat arah: apa itu multimedia, karakter dan jenisnya, perangkat dan format yang dipakai, serta siklus yang harus dilalui sebelum produknya jadi. Bagian terakhir bernama MDLC, dan ia terasa akrab karena di [part 6](/posts/glosarium-pengantar-ti-part-6/) kita sudah membahas SDLC, siklus yang menjadi asalnya.

Ini part kedelapan. Rangkaian sebelumnya sudah membahas perangkat keras, cloud dan keamanan, profesi TI, sistem informasi, basis data, rekayasa perangkat lunak, dan pemrograman. Beberapa istilah lama juga muncul lagi di sini, misalnya [GPU](/posts/glosarium-pengantar-ti-part-1/#gpu-graphics-processing-unit) yang menghasilkan tampilan, [HDMI](/posts/glosarium-pengantar-ti-part-1/#hdmi) yang membawa video ke proyektor, dan [VR](/posts/glosarium-pengantar-ti-part-1/#virtual-reality-vr) yang dulu cuma lewat sebentar.

Setelah ini materi berpindah ke kecerdasan buatan. Jadi ini pertemuan multimedia terakhir di semester ini, sebelum pembahasannya berpindah ke topik yang lebih serius dan tidak bisa ditonton sambil makan malam.

Sama seperti sebelumnya, istilahnya saya susun alfabetis, dan istilah yang berkaitan saya tautkan. Satu catatan sebelum masuk: istilah di materi ini tidak banyak, tetapi hampir semuanya saling bergantung. Membacanya dari atas ke bawah terasa seperti membaca daftar. Mengikuti salah satu jalur di bawah terasa seperti membaca satu proyek dari awal sampai akhir.

### Mulai membaca dari mana?

Kalau masih bingung mau mulai dari mana, beberapa jalur ini mungkin bisa membantu:

- **Dari definisi ke jenisnya:** [multimedia](#multimedia) → [lima komponen multimedia](#lima-komponen-multimedia) → [karakteristik multimedia](#karakteristik-multimedia) → [integrasi](#integrasi-integration) → [linear](#linear-multimedia-linear) → [non-linear](#non-linear-multimedia-non-linear) → [interaktivitas](#interaktivitas-interactivity) → [kontrol pengguna](#kontrol-pengguna-user-control) → [imersivitas](#imersivitas-immersiveness).

- **Membangun satu produk:** [MDLC](#mdlc-multimedia-development-life-cycle) → [konsep](#konsep-atau-inisiasi-concept) → [analisis dan persyaratan](#analisis-dan-persyaratan-requirements-analysis) → [desain](#desain-design) → [storyboard](#storyboard) → [flowchart navigasi](#flowchart-navigasi-navigation-flowchart) → [pengumpulan aset](#pengumpulan-aset-asset-collection) → [pengembangan](#pengembangan-atau-implementasi-implementation) → [pengujian](#pengujian-atau-validasi-testing) → [distribusi](#distribusi-distribution) → [pemeliharaan](#pemeliharaan-maintenance).

- **Format dan ukuran:** [format file](#format-file-file-format) → [kompresi](#kompresi-compression) → [lossless](#lossless) → [lossy](#lossy) → [kodek](#kodek-codec) → [perceptual coding](#perceptual-coding) → [motion compensation](#motion-compensation-kompensasi-gerak) → [PNG](#png) → [JPEG](#jpeg) → [FLAC](#flac) → [MP3](#mp3) → [MP4](#mp4) → [MKV](#mkv).

- **Perangkat produksinya:** [perangkat keras multimedia](#perangkat-keras-multimedia) → [perangkat lunak multimedia](#perangkat-lunak-multimedia) → [authoring tool](#authoring-tool) → [video](#video) → [audio](#audio) → [animasi](#animasi-animation) → [gambar](#gambar-image) → [teks](#teks-text).

- **Ujung yang lebih baru:** [animasi](#animasi-animation) → [VR dan AR](#vr-dan-ar-virtual-reality-dan-augmented-reality) → [imersivitas](#imersivitas-immersiveness).

## Isi

## A

### Analisis dan Persyaratan (Requirements Analysis)

**Analisis dan persyaratan** adalah tahap kedua MDLC, tempat kebutuhan yang masih samar diubah menjadi daftar yang bisa diperiksa.

Yang dirinci ada tiga: konten apa saja yang dibutuhkan tiap komponen, bagaimana alur interaksi kalau produknya non-linear, dan persyaratan teknis platform sasarannya. Daftar itu menjadi dasar desain, jadi kalau daftarnya kabur, desainnya ikut kabur.

Contoh yang sering terjadi: sebuah modul belajar direncanakan memakai video 4K karena terlihat bagus di laptop pengembang. Padahal modul itu akan dibuka mahasiswa lewat koneksi kampus yang lambat. Kebutuhan videonya benar, persyaratan platformnya yang terlewat. Masalahnya baru muncul di tahap distribusi, ketika perbaikannya sudah jauh lebih mahal.

Bedanya dengan [analisis kebutuhan](/posts/glosarium-pengantar-ti-part-6/#analisis-kebutuhan-requirements-analysis) di part 6 ada pada objeknya. Di sana yang dirinci adalah fitur perangkat lunak. Di sini yang dirinci adalah media, durasi, ukuran, dan jalur interaksi pengguna.

**Terkait:** [Konsep atau Inisiasi (Concept)](#konsep-atau-inisiasi-concept), [Desain (Design)](#desain-design), [Pengujian atau Validasi (Testing)](#pengujian-atau-validasi-testing), [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle)

### Animasi (Animation)

**Animasi** adalah rangkaian gambar yang diurutkan sedemikian rupa sehingga muncul ilusi gerak.

Bedanya dengan video sederhana tetapi sering terlewat. Video merekam sesuatu yang sudah ada di depan kamera. Animasi membangun sesuatu yang tidak bisa direkam, misalnya perjalanan data di dalam jaringan atau cara kerja mesin di balik dinding.

Karena itu animasi paling berguna untuk konsep abstrak. Grafik bergerak yang menunjukkan bagaimana sebuah paket berpindah dari ponsel ke server menjelaskan lebih banyak daripada tiga paragraf teks. Tapi animasi juga paling mudah berubah menjadi hiasan: gerakan yang tidak menjelaskan apa pun, hanya membuat halaman terasa hidup.

Dari sisi biaya, animasi adalah komponen yang paling mahal waktunya. Setiap detiknya harus digambar, diberi *timing*, lalu dirender. Materi juga menyebut animasi sebagai titik temu multimedia dengan VR dan AR, bagian paling baru dari daftar komponen.

**Terkait:** [Video](#video), [Imersivitas (Immersiveness)](#imersivitas-immersiveness), [VR dan AR (Virtual Reality dan Augmented Reality)](#vr-dan-ar-virtual-reality-dan-augmented-reality), [Lima Komponen Multimedia](#lima-komponen-multimedia)

### Audio

**Audio** adalah komponen suara, mencakup narasi, musik, dan efek bunyi.

Perannya sering diremehkan karena tidak terlihat. Padahal audio yang baik bisa membuat video biasa terasa profesional, sementara audio yang buruk, misalnya suara bergema atau derau kipas laptop, membuat video dengan gambar bagus terasa amatir.

Ada satu sifat audio yang perlu diingat: ia berjalan menurut waktu. Kita bisa memindai halaman teks dalam hitungan detik untuk mencari satu angka, tetapi untuk menemukan satu kalimat dalam rekaman berdurasi satu jam, kita harus mendengarkannya atau melompat-lompat menebak posisinya. Artinya, audio memaksa pengguna mengikuti durasi yang ditentukan pembuatnya.

Karena itu, narasi pada produk belajar sebaiknya pendek dan disertai teks. Bagi yang telinganya sedang tidak bisa dipakai, misalnya di bus atau di kelas, teks tetap menyelamatkan.

**Terkait:** [Video](#video), [Teks (Text)](#teks-text), [MP3](#mp3), [FLAC](#flac), [Linear (Multimedia Linear)](#linear-multimedia-linear)

### Authoring Tool

**Authoring tool** adalah perangkat lunak yang menggabungkan seluruh aset menjadi satu produk interaktif. Contoh yang disebut materi adalah Unity dan Articulate Storyline.

Bedanya dengan aplikasi pengolah aset cukup jelas. Photoshop mengubah foto, Premiere menyusun klip, Audacity memotong suara. Semuanya menghasilkan aset. Yang menyatukan aset itu adalah authoring tool, yang menempelkan aturan interaksi lalu mengemasnya menjadi aplikasi yang bisa dijalankan pengguna.

Materi menyebut authoring tool sebagai alat yang paling sering dilewati mahasiswa. Penggantinya biasanya presentasi atau halaman web sederhana yang dibuat seadanya. Hasilnya bukan produk multimedia, melainkan tumpukan aset yang kebetulan diletakkan di tempat yang sama. Padahal justru di alat inilah aset berubah menjadi pengalaman yang punya alur.

**Terkait:** [Perangkat Lunak Multimedia](#perangkat-lunak-multimedia), [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Storyboard](#storyboard), [Pengembangan atau Implementasi (Implementation)](#pengembangan-atau-implementasi-implementation)

## D

### Desain (Design)

**Desain** adalah tahap ketiga MDLC, tempat hasil analisis diubah menjadi cetak biru teknis dan visual.

Keluarannya berupa storyboard, [flowchart navigasi](#flowchart-navigasi-navigation-flowchart), prototipe antarmuka, skema navigasi, serta spesifikasi desain grafis dan audio. Belum ada aset yang diproduksi, belum ada kode yang ditulis. Yang ada dokumen yang bisa diperiksa dan diperbaiki.

Alasan tahap ini penting justru karena murah. Mengubah kotak di storyboard butuh beberapa menit. Mengubah adegan yang sudah direkam, disunting, dan diberi animasi butuh beberapa hari. Materi mengatakannya dengan tajam: storyboard yang tidak dibuat muncul sebagai video yang harus direkam ulang, bukan sebagai dokumen yang hilang.

Kalau di part 6 ada UML untuk memeriksa rancangan perangkat lunak sebelum kode ditulis, di sini storyboard memainkan peran yang sama. Ia membuat kesalahan terlihat saat masih berupa kotak dan panah.

**Terkait:** [Storyboard](#storyboard), [Analisis dan Persyaratan (Requirements Analysis)](#analisis-dan-persyaratan-requirements-analysis), [Pengumpulan Aset (Asset Collection)](#pengumpulan-aset-asset-collection), [Tahapan MDLC (Tujuh Tahap)](#tahapan-mdlc-tujuh-tahap)

### Distribusi (Distribution)

**Distribusi** adalah bagian dari tahap ketujuh MDLC, saat produk diserahkan ke pengguna lewat instalasi, distribusi daring, atau penerapan di kelas.

Sekilas ini bagian yang paling mudah karena pekerjaan besarnya sudah selesai. Kenyataannya, di sinilah ukuran file, izin perangkat, dan kompatibilitas platform berubah dari catatan di dokumen menjadi masalah nyata.

Modul yang berjalan mulus di laptop pengembang bisa rusak di ponsel mahasiswa karena layarnya sempit atau perambannya berbeda. Video yang kualitasnya bagus di komputer bisa tersendat di jaringan kampus. Tidak satu pun dari itu kesalahan desain. Semuanya kesalahan asumsi tentang tempat produk akan dipakai.

Distribusi juga bukan garis akhir. Setelah produk sampai ke pengguna, tahap pemeliharaan baru dimulai.

**Terkait:** [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance), [Pengujian atau Validasi (Testing)](#pengujian-atau-validasi-testing), [Tahapan MDLC (Tujuh Tahap)](#tahapan-mdlc-tujuh-tahap)

## F

### FLAC

**FLAC** adalah format audio lossless, dipakai untuk pengarsipan dan *mastering* ketika kualitas suara perlu dijaga utuh.

Cocok dipakai untuk rekaman yang akan disunting berkali-kali. Setiap penyuntingan pada rekaman lossy membuang sedikit detail lagi, dan setelah beberapa putaran hasilnya mulai terdengar tipis. FLAC menyimpan semuanya, jadi tidak ada yang hilang selama proses penyuntingan. Harganya ukuran file yang jauh lebih besar daripada MP3.

Strategi yang umum dipakai: simpan rekaman asli dalam FLAC atau WAV, lalu ekspor ke MP3 untuk versi yang dibagikan. Dengan begitu, kualitas cadangannya tetap ada saat suatu hari perlu dibuat versi lain.

**Terkait:** [Lossless](#lossless), [Lossy](#lossy), [MP3](#mp3), [Audio](#audio)

### Flowchart Navigasi (Navigation Flowchart)

**Flowchart navigasi** adalah diagram alur yang memetakan ke mana pengguna bisa pergi dari satu layar ke layar lain, termasuk keputusan yang menentukan arahnya.

Storyboard menjawab apa yang terlihat dan terdengar. Flowchart navigasi menjawab apa yang terjadi saat pengguna menekan sesuatu. Keduanya bagian dari tahap desain MDLC, dan yang kedua baru terasa penting kalau produknya [non-linear](#non-linear-multimedia-non-linear).

Dasar diagramnya sama dengan [flowchart](/posts/glosarium-pengantar-ti-part-7/#flowchart) di part 7. Bedanya pada bahan yang dipetakan. Di sana langkah-langkah algoritma, di sini layar, pilihan, dan jalan kembali.

Gunanya menemukan masalah sebelum dikodekan. Layar yang tidak punya jalan pulang, menu yang mengarah ke dirinya sendiri, dan cabang yang akhirnya tidak pernah dipakai. Semua itu jauh lebih murah diperbaiki di atas kertas daripada di authoring tool.

**Terkait:** [Desain (Design)](#desain-design), [Storyboard](#storyboard), [Non-Linear (Multimedia Non-Linear)](#non-linear-multimedia-non-linear), [Flowchart](/posts/glosarium-pengantar-ti-part-7/#flowchart)

### Format File (File Format)

**Format file** adalah cara data dikodekan, disimpan, dan ditampilkan. Ia menentukan seberapa besar filenya, seberapa baik kualitasnya, dan perangkat mana yang bisa membukanya.

Materi memberi enam contoh yang sering dipakai. [PNG](#png) untuk grafis dan latar transparan. [JPEG](#jpeg) untuk foto ketika ukuran kecil lebih diutamakan. [FLAC](#flac) untuk audio yang harus utuh. [MP3](#mp3) untuk mendengarkan sehari-hari. [MP4](#mp4) untuk berbagi video. [MKV](#mkv) untuk menampung beberapa jalur audio, video, serta subtitle.

Satu hal yang mudah tertukar: MKV bukan format kompresi, melainkan wadah. Di dalamnya bisa ada video H.264, audio AAC, dan tiga subtitle berbahasa berbeda. Karena itu, ekstensi file tidak selalu menjelaskan seluruh isinya. Sebuah MP4 bisa berisi kodek yang berbeda dari MP4 lain, dan tidak semua pemutar mau membuka keduanya.

Materi menutup bagian ini dengan kalimat yang cukup untuk diingat: tidak ada format terbaik. Yang ada adalah format yang sesuai dengan tujuan filenya.

**Terkait:** [Kompresi (Compression)](#kompresi-compression), [Kodek (Codec)](#kodek-codec), [Lossy](#lossy), [Lossless](#lossless)

## G

### Gambar (Image)

**Gambar** adalah komponen visual berupa foto, ilustrasi, atau grafik yang memperjelas makna, memperindah tampilan, atau menarik perhatian.

Gambar punya dua keluarga besar yang berguna untuk memahami formatnya. Gambar raster tersusun dari piksel, jadi ia pecah saat diperbesar. Gambar vektor tersusun dari rumus geometris, jadi ukurannya tetap tajam di segala ukuran. Logo dan ikon umumnya vektor, sedangkan foto selalu raster.

Kesalahan yang sering terjadi adalah memakai foto beresolusi rendah lalu membesarkannya di layar proyektor. Hasilnya kabur dan bertepi kasar, dan itu tidak bisa diperbaiki oleh perangkat lunak apa pun. Ukuran gambar harus diputuskan sejak awal, sesuai tempat tampil terbesarnya.

**Terkait:** [PNG](#png), [JPEG](#jpeg), [Format File (File Format)](#format-file-file-format), [Lima Komponen Multimedia](#lima-komponen-multimedia)

## I

### Imersivitas (Immersiveness)

**Imersivitas** adalah karakteristik multimedia yang membuat pengguna merasa hadir di dalam lingkungan digital, bukan sekadar melihatnya dari luar.

Contoh paling jelas ada di VR, dengan headset yang menutup pandangan dan mengikuti gerakan kepala. Versi yang lebih sederhana juga ada di mana-mana: suara surround di bioskop, latar 360 derajat, atau game yang kamera dan suaranya bereaksi terhadap gerakan pemain.

Materi menyebut imersivitas bisa meningkatkan konsentrasi dan daya ingat. Itu masuk akal selama isinya memang mendukung. Pengalaman imersif yang isinya kosong hanya bertahan beberapa menit sebelum pengguna menyadari bahwa tidak ada yang bisa dilakukan di dalamnya.

Dari sisi teknis, imersivitas menuntut hal yang tidak kelihatan, yaitu respons yang cepat. Kalau tampilan telat mengikuti gerakan kepala, bukan rasa hadir yang muncul, melainkan rasa mual.

**Terkait:** [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [VR dan AR (Virtual Reality dan Augmented Reality)](#vr-dan-ar-virtual-reality-dan-augmented-reality), [Virtual Reality (VR)](/posts/glosarium-pengantar-ti-part-1/#virtual-reality-vr)

### Integrasi (Integration)

**Integrasi** adalah karakteristik multimedia yang menggabungkan teks, suara, gambar, video, dan animasi dalam satu sistem terpadu, sehingga tiap elemen saling memperkuat.

Inilah garis yang memisahkan multimedia dari kumpulan file. Folder berisi foto, lagu, dan klip video bukan multimedia. Media itu baru terintegrasi ketika ada pesan yang sama dan setiap elemen mengambil bagian dalam menyampaikannya.

Contohnya halaman penjelasan tentang gunung berapi. Teks menjelaskan istilahnya, peta menunjukkan lokasinya, foto memperlihatkan bentuknya, animasi memperlihatkan proses letusannya, dan narasi mengikat semuanya. Kalau salah satu elemen hanya mengulang yang sudah dikatakan elemen lain, ia bukan bagian dari integrasi, melainkan tambahan.

Integrasi juga menuntut konsistensi. Warna, jenis huruf, gaya suara, dan tempo yang berbeda di tiap bagian membuat produk terasa seperti lima proyek yang digabung apa adanya.

**Terkait:** [Multimedia](#multimedia), [Lima Komponen Multimedia](#lima-komponen-multimedia), [Karakteristik Multimedia](#karakteristik-multimedia), [Interaktivitas (Interactivity)](#interaktivitas-interactivity)

### Interaktivitas (Interactivity)

**Interaktivitas** adalah karakteristik multimedia yang membuat pengguna berperan aktif lewat klik, navigasi, atau input langsung.

Materi menempatkannya sebagai ciri utama multimedia modern, yang menaruh pengalaman pengguna dan personalisasi di tengah. Sebuah produk bisa punya lima komponen lengkap dan tetap terasa seperti tayangan televisi kalau pengguna hanya bisa menonton.

Tapi interaktivitas punya batas yang sering kabur. Menjeda video, memundurkan sepuluh detik, atau mengatur volume adalah kendali pemutaran. Pengguna mengubah kapan kontennya berjalan, bukan apa yang ditampilkan berikutnya. Yang disebut non-linear adalah ketika pengguna memilih jalur kontennya, misalnya memilih modul lanjutan atau melewati bagian yang sudah dikuasai.

Perbedaan ini kelihatan sepele, tetapi menentukan seluruh rancangan produk. Kendali pemutaran cukup ditambahkan di akhir. Jalur konten yang bercabang harus dirancang sejak tahap desain, dan setiap cabangnya harus diuji.

**Terkait:** [Kontrol Pengguna (User Control)](#kontrol-pengguna-user-control), [Non-Linear (Multimedia Non-Linear)](#non-linear-multimedia-non-linear), [Desain (Design)](#desain-design), [Pengujian atau Validasi (Testing)](#pengujian-atau-validasi-testing)

## J

### JPEG

**JPEG** adalah format gambar lossy yang paling umum dipakai untuk foto, terutama ketika ukuran file lebih penting daripada kesempurnaan detail.

Kelemahannya muncul saat file yang sama disunting lalu disimpan ulang berkali-kali. Setiap penyimpanan membuang sedikit detail lagi, dan detail yang sudah dibuang tidak kembali. Setelah sepuluh putaran, gambarnya mulai belang-belang dan tepi objeknya berdering. Itu bukan karena JPEG buruk, tetapi karena cara memakainya salah.

Kebiasaan yang benar cukup satu: simpan versi asli dalam format lossless, sunting file itu, lalu ekspor ke JPEG sekali di akhir.

**Terkait:** [PNG](#png), [Lossy](#lossy), [Kompresi (Compression)](#kompresi-compression), [Format File (File Format)](#format-file-file-format)

## K

### Karakteristik Multimedia

**Karakteristik multimedia** adalah lima ciri yang membedakannya dari media konvensional: interaktivitas, integrasi, non-linearitas, kontrol pengguna, dan imersivitas.

Daftar ini bukan syarat mutlak yang harus dimiliki setiap produk. Poster juga mengintegrasikan teks dan gambar, tetapi tidak interaktif. Film juga imersif, tetapi jalurnya sudah ditetapkan. Yang membedakan multimedia adalah ketika beberapa ciri itu hadir bersamaan dan saling mendukung.

Cara paling mudah mengingatnya adalah dengan memisahkan tiga soal. Soal susunan, dijawab oleh integrasi. Soal kendali, dijawab oleh interaktivitas, non-linearitas, dan kontrol pengguna. Soal pengalaman, dijawab oleh imersivitas.

**Terkait:** [Integrasi (Integration)](#integrasi-integration), [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Non-Linear (Multimedia Non-Linear)](#non-linear-multimedia-non-linear), [Kontrol Pengguna (User Control)](#kontrol-pengguna-user-control), [Imersivitas (Immersiveness)](#imersivitas-immersiveness)

### Kodek (Codec)

**Kodek** adalah algoritma yang mengodekan data media saat disimpan dan mengurainya lagi saat diputar. Namanya gabungan dari dua kata: kompresor dan dekompresor.

Bedanya dengan format file mirip perbedaan antara isi dan bungkus. MP4 adalah wadah, sedangkan kodek adalah cara isinya dikemas. Satu file MP4 bisa memakai H.264 atau H.265, dan perangkat lama mungkin hanya bisa membuka yang pertama.

Materi menyebut kodek modern memakai [perceptual coding](#perceptual-coding) dan [motion compensation](#motion-compensation-kompensasi-gerak), serta standar seperti AV1 dan VVC yang mampu memangkas ukuran file hingga 50 persen. Itulah yang membuat streaming 4K dan 8K masuk akal. Tapi ada harga yang jarang disebut: kodek yang lebih baru butuh dukungan di perangkat pemutar. File yang lebih kecil tetapi tidak bisa dibuka tidak memberi keuntungan apa pun.

**Terkait:** [Format File (File Format)](#format-file-file-format), [Kompresi (Compression)](#kompresi-compression), [Lossy](#lossy), [MP4](#mp4)

### Kompresi (Compression)

**Kompresi** adalah proses memperkecil ukuran data media sambil mempertahankan informasi yang penting.

Ada dua pendekatan. [Lossless](#lossless) menyimpan seluruh data asli, sehingga hasilnya bisa dikembalikan persis. [Lossy](#lossy) membuang sebagian data yang diperkirakan tidak disadari oleh mata atau telinga manusia, dan pembuangan itu permanen.

Kompresi sering dibayangkan sebagai soal teknis, padahal ia soal pilihan. Rekaman mentah berdurasi empat puluh menit berukuran besar, durasi yang sama dalam MP3 jauh lebih kecil, dan kualitas pendengarannya bisa berbeda tipis. Selama file itu cuma didengar sekali di bus, selisihnya tidak penting. Kalau file itu akan disunting untuk keperluan lain, selisihnya jadi penting.

Prinsip yang cukup untuk diingat: simpan versi lossless selama masih mungkin berubah, dan pakai versi lossy untuk salinan yang disebarkan.

**Terkait:** [Lossless](#lossless), [Lossy](#lossy), [Kodek (Codec)](#kodek-codec), [Format File (File Format)](#format-file-file-format)

### Konsep atau Inisiasi (Concept)

**Konsep atau inisiasi** adalah tahap pertama MDLC, tempat ide diubah menjadi keputusan yang punya batas.

Yang ditetapkan di tahap ini adalah tujuan, audiens sasaran, fitur inti, platform, anggaran, dan jadwal. Keluarannya dokumen inisiasi proyek yang menetapkan ruang lingkup, tim, dan sumber daya.

Terasa terlalu administratif untuk proyek sekelas tugas kuliah. Tapi tanpa dokumen itu, tidak ada yang bisa menolak ide baru di tengah jalan. Setiap tambahan terasa masuk akal sendiri-sendiri sampai produknya membengkak dan tenggatnya lewat.

Audiens sasaran adalah bagian yang paling menentukan. Produk untuk anak SMP dan produk untuk rekan mahasiswa bisa memakai topik yang sama, tetapi durasi, bahasa, dan tingkat interaksinya berbeda. Memutuskan hal itu di awal lebih murah daripada memutuskannya saat produk sudah setengah jadi.

**Terkait:** [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle), [Analisis dan Persyaratan (Requirements Analysis)](#analisis-dan-persyaratan-requirements-analysis), [Desain (Design)](#desain-design)

### Kontrol Pengguna (User Control)

**Kontrol pengguna** adalah karakteristik multimedia yang memberi kebebasan memilih menu, mengatur tempo, atau memilih tingkat kesulitan.

Bedanya dengan non-linearitas tipis. Non-linearitas soal susunan, yakni apakah pengguna boleh menentukan jalurnya. Kontrol pengguna soal irama, yakni seberapa cepat ia bergerak dan seberapa sulit tantangan yang ia ambil.

Contoh yang jelas ada di aplikasi belajar bahasa. Pengguna bisa memilih bab mana saja, tetapi ia juga bisa memilih apakah latihannya mudah, sedang, atau sulit. Pilihan kedua tidak mengubah susunan materi, hanya menyesuaikan bebannya.

Kontrol yang baik membuat pengguna merasa produknya menyesuaikan diri. Kontrol yang berlebihan justru melelahkan, karena setiap langkah menjadi keputusan. Kadang pengguna hanya ingin dibawa dari awal sampai akhir tanpa memilih apa pun.

**Terkait:** [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Non-Linear (Multimedia Non-Linear)](#non-linear-multimedia-non-linear), [Karakteristik Multimedia](#karakteristik-multimedia), [Imersivitas (Immersiveness)](#imersivitas-immersiveness)

## L

### Lima Komponen Multimedia

**Lima komponen multimedia** adalah teks, gambar, audio, video, dan animasi.

Kelimanya punya tugas berbeda. Teks menyampaikan informasi verbal. Gambar memperjelas dan memperindah. Audio memperkuat suasana. Video menjelaskan proses secara dinamis. Animasi membangun ilusi gerak untuk hal yang tidak bisa direkam.

Dalam praktiknya, tidak semua produk memakai kelimanya. Ada aplikasi belajar yang hanya memakai teks, gambar, dan audio, dan itu wajar. Yang menjadi masalah adalah ketika satu komponen absen tanpa alasan, misalnya modul yang penuh teks tetapi tidak punya satu pun gambar penjelas.

Materi juga menempatkan animasi sebagai titik temu multimedia dengan VR dan AR. Itu bagian paling baru dari daftar, dan mungkin bagian yang paling cepat berubah.

**Terkait:** [Teks (Text)](#teks-text), [Gambar (Image)](#gambar-image), [Audio](#audio), [Video](#video), [Animasi (Animation)](#animasi-animation)

### Linear (Multimedia Linear)

**Multimedia linear** adalah multimedia yang disajikan berurutan dari awal sampai akhir, tanpa interaksi yang mengubah alurnya.

Contohnya film, video dokumenter, dan iklan televisi. Pengguna hanya menonton, karena urutannya sudah ditetapkan pembuatnya. Materi mencatat satu kelebihannya, yaitu alur naratifnya terstruktur, dan satu kekurangannya, yaitu fleksibilitasnya sangat minim.

Linear bukan versi murahan dari non-linear. Ada hal yang hanya bekerja kalau urutannya dijaga. Iklan tiga puluh detik yang kejutannya ada di detik terakhir akan hancur kalau penonton bisa melompat ke bagian mana saja. Cerita detektif juga. Latihan keselamatan kerja yang langkahnya harus diikuti berurutan tidak cocok disajikan sebagai menu bebas.

Yang perlu disadari, linear tetap bisa interaktif dalam hal pemutaran. Tombol jeda dan bilah waktu tidak mengubah jenisnya.

**Terkait:** [Non-Linear (Multimedia Non-Linear)](#non-linear-multimedia-non-linear), [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Video](#video), [Multimedia](#multimedia)

### Lossless

**Lossless** adalah kompresi yang tidak membuang data apa pun. Hasilnya bisa dikembalikan persis seperti aslinya.

Contohnya ZIP untuk berkas umum, PNG untuk gambar, dan FLAC untuk audio. Dipakai untuk grafis teknis, teks, dan arsip digital yang menuntut akurasi tinggi.

Harga yang dibayar adalah ukuran. File lossless lebih besar, dan pada proyek yang asetnya ratusan, selisih itu terasa di penyimpanan dan waktu unggah. Karena itu lossless cocok untuk versi kerja dan arsip, bukan untuk versi yang dibagikan ke pengguna akhir.

**Terkait:** [Lossy](#lossy), [Kompresi (Compression)](#kompresi-compression), [PNG](#png), [FLAC](#flac)

### Lossy

**Lossy** adalah kompresi yang membuang sebagian data, biasanya data yang diperkirakan tidak disadari oleh mata atau telinga manusia.

Contohnya MP3, AAC, dan MP4. Dipakai luas pada audio dan video karena penghematannya besar dan penurunan kualitasnya sering tidak terdengar pada pemakaian biasa.

Yang perlu diingat, pembuangannya permanen. Konversi MP3 kembali ke FLAC tidak mengembalikan detail yang hilang, hanya memperbesar file. Rantai konversi yang berulang, misalnya MP3 ke MP3 ke MP3, menumpuk kerusakan yang sama seperti JPEG yang disimpan ulang berkali-kali.

**Terkait:** [Lossless](#lossless), [Kompresi (Compression)](#kompresi-compression), [MP3](#mp3), [MP4](#mp4), [JPEG](#jpeg)

## M

### MDLC (Multimedia Development Life Cycle)

**MDLC** adalah siklus pengembangan produk multimedia, adaptasi dari siklus pengembangan perangkat lunak yang dibentuk ulang untuk konteks media.

Banyak kajian memakai siklus ini karena alasan yang sama dengan [SDLC](/posts/glosarium-pengantar-ti-part-6/#sdlc-software-development-life-cycle). Pekerjaan media juga punya tahap, keluaran, dan ketergantungan. Materi menyebut tiga alasan utama. Tiap tahap punya keluaran yang bisa diperiksa. Melewatinya mahal. Dan ini siklus, bukan garis lurus.

Alasan kedua yang paling perlu diingat. Tahap yang dilewati tidak gagal dengan suara keras. Ia gagal belakangan, biasanya saat produk sudah dipamerkan ke pengguna. Storyboard yang tidak dibuat baru terasa sebagai video yang harus direkam ulang. Pengujian yang dilewati baru terasa sebagai tombol yang tidak bekerja di ponsel dosen.

Ketujuh tahapnya berurutan: konsep, analisis, desain, pengumpulan aset, pengembangan, pengujian, lalu distribusi dan pemeliharaan. Materi juga menegaskan bahwa ini siklus. Pengujian mengumpan balik ke desain, dan pemeliharaan mengumpan balik ke konten.

**Terkait:** [Tahapan MDLC (Tujuh Tahap)](#tahapan-mdlc-tujuh-tahap), [Konsep atau Inisiasi (Concept)](#konsep-atau-inisiasi-concept), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance), [SDLC (Software Development Life Cycle)](/posts/glosarium-pengantar-ti-part-6/#sdlc-software-development-life-cycle)

### MKV

**MKV** adalah format wadah yang bisa menampung beberapa jalur audio, video, dan subtitle dalam satu file.

Format ini bukan kompresi, melainkan kemasan. Isi di dalamnya bisa memakai kodek yang berbeda-beda, dan justru di situ kekuatannya: satu file bisa membawa tiga subtitle berbahasa berbeda tanpa membuat tiga salinan video.

Materi menempatkan MKV di kolom container, sementara MP4 dicatat sebagai format lossy karena begitulah cara pakainya yang umum. Keduanya sebenarnya wadah. Bedanya lebih pada isi yang biasa ditampung serta dukungan pemutar, yang untuk MKV tidak seluas MP4, terutama di peramban dan televisi.

**Terkait:** [Format File (File Format)](#format-file-file-format), [MP4](#mp4), [Kodek (Codec)](#kodek-codec)

### Motion Compensation (Kompensasi Gerak)

**Motion compensation** adalah teknik kompresi video yang memanfaatkan kesamaan antarframe, sehingga yang disimpan hanya bagian yang benar-benar berubah.

Ide dasarnya sederhana. Pada video, frame kedua dan frame ketiga biasanya hampir sama. Yang bergerak mungkin hanya tangan pembicara, sementara latar belakangnya tetap. Menyimpan ulang seluruh layar berarti membuang ruang untuk informasi yang sudah ada. Teknik ini mencari bagian yang mirip dengan frame sebelumnya, lalu menyimpan selisihnya saja.

Karena itu video bisa dikompresi jauh lebih besar daripada satu gambar diam, walau ukuran mentahnya berkali-kali lipat. Materi menyebutnya bersama [perceptual coding](#perceptual-coding) sebagai dasar kodek modern.

Harganya muncul saat adegan berubah total, misalnya potongan tajam dari ruangan gelap ke lapangan terang. Di titik itu tidak ada kemiripan yang bisa dimanfaatkan, dan kualitasnya mulai turun. Itu sebabnya jumlah *keyframe* ikut menentukan kualitas sebuah hasil kompresi.

**Terkait:** [Kodek (Codec)](#kodek-codec), [Perceptual Coding](#perceptual-coding), [Video](#video), [Kompresi (Compression)](#kompresi-compression)

### MP3

**MP3** adalah format audio lossy yang paling dikenal, dipakai untuk mendengarkan sehari-hari dan streaming.

Cocok untuk podcast, musik di ponsel, dan rekaman yang akan didengar sekali. Tidak cocok untuk *mastering* atau rekaman yang akan disunting berkali-kali, karena detail yang sudah dibuang tidak bisa kembali.

Satu hal yang sering dilupakan, MP3 adalah standar lama. Kodek yang lebih baru seperti AAC umumnya memberi kualitas lebih baik pada ukuran yang sama. Tapi MP3 menang di satu hal yang sulit dikalahkan: hampir semua perangkat bisa membukanya.

**Terkait:** [FLAC](#flac), [Lossy](#lossy), [Audio](#audio), [Kompresi (Compression)](#kompresi-compression)

### MP4

**MP4** adalah format video lossy yang paling umum dipakai untuk berbagi dan streaming.

Kelebihannya bukan pada kualitas terbaik, tetapi pada dukungan yang luas. Hampir semua ponsel, peramban, dan aplikasi bisa memutarnya tanpa pemasangan tambahan. Untuk produk yang harus dibuka di perangkat yang tidak kita ketahui, itu alasan yang cukup kuat.

MP4 juga wadah, bukan kodek. Isi di dalamnya bisa berbeda-beda, dan itu menjelaskan mengapa dua file MP4 kadang berperilaku berbeda di perangkat yang sama.

**Terkait:** [MKV](#mkv), [Kodek (Codec)](#kodek-codec), [Video](#video), [Lossy](#lossy)

### Multimedia

**Multimedia** adalah penggabungan beberapa bentuk media, yaitu teks, gambar, suara, animasi, dan video, menjadi satu kesatuan untuk menyampaikan informasi atau menciptakan pengalaman interaktif bagi pengguna.

Kata kuncinya ada dua, yaitu penggabungan dan satu kesatuan. Tanpa yang kedua, yang kita punya hanyalah kumpulan file yang kebetulan sejenis.

Asal katanya menjelaskan hal yang sama. *Multi* berarti banyak, *medium* berarti perantara atau alat penyampai pesan. Banyak perantara yang bekerja bersama untuk satu pesan.

Penegasannya justru lebih tajam daripada definisi formalnya. Multimedia bukan sekadar kumpulan format file. Sebuah file video bukan multimedia. Multimedia terjadi ketika beberapa media digabungkan dan dikoordinasikan, dan makin ke sini, ketika pengguna bisa mengendalikan alurnya.

Dari definisi itu, interaktivitas naik menjadi ciri utama multimedia modern. Pengalaman pengguna dan personalisasi berada di tengah, bukan di pinggir. Itu sebabnya produk yang lengkap komponennya tetapi hanya bisa ditonton terasa seperti langkah yang belum selesai.

**Terkait:** [Lima Komponen Multimedia](#lima-komponen-multimedia), [Integrasi (Integration)](#integrasi-integration), [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Karakteristik Multimedia](#karakteristik-multimedia)

## N

### Non-Linear (Multimedia Non-Linear)

**Multimedia non-linear** adalah multimedia yang bersifat interaktif, tempat pengguna mengendalikan alur, urutan, dan kedalaman informasi lewat menu atau hyperlink.

Contohnya e-learning, game edukatif, dan simulasi interaktif. Kelebihannya fleksibilitas tinggi karena tiap pengguna bisa memilih jalur sesuai kebutuhannya. Kekurangannya, produk seperti ini lebih sulit dan lebih mahal dirancang dengan baik.

Biayanya tumbuh lebih cepat daripada isinya. Setiap cabang yang ditambahkan bukan hanya menambah halaman, tetapi menambah kombinasi yang harus diuji. Produk dengan sepuluh halaman berurutan punya satu jalur. Produk dengan sepuluh halaman yang saling terhubung bisa punya puluhan jalur, dan semuanya harus berakhir dengan benar.

Materi juga memberi peringatan halus lewat contoh tutorial video. Menggeser bilah waktu terasa seperti kendali, padahal itu bukan non-linearitas. Yang non-linear adalah ketika pengguna memilih bagian mana yang ingin dibuka berikutnya.

**Terkait:** [Linear (Multimedia Linear)](#linear-multimedia-linear), [Interaktivitas (Interactivity)](#interaktivitas-interactivity), [Kontrol Pengguna (User Control)](#kontrol-pengguna-user-control), [Desain (Design)](#desain-design)

## P

### Pemanfaatan Multimedia

**Pemanfaatan multimedia** dalam materi dikelompokkan ke lima peran: komunikasi dan presentasi, pendidikan dan pelatihan digital, bisnis dan industri kreatif, sistem informasi, serta budaya dan komunikasi publik.

Komunikasi dan presentasi paling jelas. Elemen visual dan auditori yang bekerja bersama memperkuat makna dan meningkatkan daya serap informasi. Materi menyebut angka 60 persen pemahaman lebih baik dibanding teks tunggal, karena penglihatan dan pendengaran dilibatkan bersamaan. Angka itu muncul tanpa keterangan asal, jadi sebaiknya dibaca sebagai ilustrasi, bukan temuan yang bisa dikutip begitu saja.

Pendidikan memakai e-learning, video pembelajaran, dan simulasi interaktif. Bisnis memakai iklan digital, pemasaran interaktif, dan video promosi. Sistem informasi memakai dashboard visual, peta interaktif, dan antarmuka AR/VR. Budaya memakai museum virtual dan dokumentasi digital.

Aplikasi yang paling kuat biasanya menggabungkan beberapa peran sekaligus. Museum virtual adalah produk budaya, tetapi juga sistem informasi dan sarana presentasi. Label perannya membantu menentukan siapa penggunanya dan apa yang harus mereka bawa pulang.

**Terkait:** [Multimedia](#multimedia), [Imersivitas (Immersiveness)](#imersivitas-immersiveness), [VR dan AR (Virtual Reality dan Augmented Reality)](#vr-dan-ar-virtual-reality-dan-augmented-reality)

### Pemeliharaan (Maintenance)

**Pemeliharaan** adalah bagian dari tahap ketujuh MDLC, mencakup perbaikan bug, pembaruan konten, dan penyesuaian ke platform baru.

Tahap ini paling sering ditinggalkan karena peluncuran terasa seperti garis akhir. Produk sudah dipamerkan, nilai sudah keluar, dan tim bubar. Padahal konten menua. Tautan mati, versi peramban berubah, dan materi yang tadinya relevan jadi usang.

Di [part 6](/posts/glosarium-pengantar-ti-part-6/#pemeliharaan-maintenance), pemeliharaan disebut sebagai tahap dengan biaya terbesar dalam siklus perangkat lunak. Di sini alasannya mirip, hanya objeknya berbeda. Yang membusuk bukan cuma kode, tetapi juga isi.

Produk multimedia yang tidak pernah disentuh setahun setelah diluncurkan biasanya bukan produk yang selesai, melainkan produk yang berhenti di tengah.

**Terkait:** [Distribusi (Distribution)](#distribusi-distribution), [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle), [Tahapan MDLC (Tujuh Tahap)](#tahapan-mdlc-tujuh-tahap)

### Pengembangan atau Implementasi (Implementation)

**Pengembangan atau implementasi** adalah tahap kelima MDLC, inti produksinya.

Di sini sistem interaksi dikodekan, aset diintegrasikan, dan alur pengguna diprogram. Versi alpha atau beta diuji secara internal lebih dulu, sebelum dibawa ke penguji luar.

Tahap ini terasa seperti tahap yang paling teknis, padahal sebagian besar keputusannya sudah seharusnya diambil sebelumnya. Kalau desainnya cukup rinci, pengembangan hanya menjalankannya. Kalau desainnya kabur, pengembangan berubah menjadi rapat darurat setiap hari, dan keputusan diambil oleh orang yang paling dekat dengan tenggat.

Materi menempatkan [authoring tool](#authoring-tool) sebagai alat utama di sini. Aset yang sudah terkumpul disatukan, diberi aturan, lalu dikemas.

**Terkait:** [Authoring Tool](#authoring-tool), [Desain (Design)](#desain-design), [Pengumpulan Aset (Asset Collection)](#pengumpulan-aset-asset-collection), [Pengujian atau Validasi (Testing)](#pengujian-atau-validasi-testing)

### Pengujian atau Validasi (Testing)

**Pengujian atau validasi** adalah tahap keenam MDLC, memastikan produk bebas bug, sesuai spesifikasi, dan berjalan di platform sasaran.

Yang membedakannya dari pengujian perangkat lunak biasa adalah tiga penilai yang terlibat. Ahli materi memeriksa kebenaran isi. Ahli media memeriksa rancangan dan pengalaman penggunaannya. Pengguna akhir memeriksa apakah produknya benar-benar bisa dipakai. Urutannya alpha test lalu beta test.

Materi menegaskan satu hal yang sering terlewat. Produk yang hanya lolos dari salah satu penilai belum selesai. Ahli materi tidak akan menemukan tombol yang rusak di ponsel, dan pengguna akhir tidak akan menemukan kesalahan konsep fisika. Ketiga penilai itu menutup celah yang berbeda.

**Terkait:** [Distribusi (Distribution)](#distribusi-distribution), [Pengembangan atau Implementasi (Implementation)](#pengembangan-atau-implementasi-implementation), [Analisis dan Persyaratan (Requirements Analysis)](#analisis-dan-persyaratan-requirements-analysis), [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle)

### Pengumpulan Aset (Asset Collection)

**Pengumpulan aset** adalah tahap keempat MDLC, menyiapkan, mengklasifikasi, dan menata seluruh aset media.

Yang dikumpulkan mencakup foto, ilustrasi, narasi, musik, efek, klip video, animasi, dan elemen antarmuka.

Tahap ini terdengar seperti pekerjaan memindahkan file, tetapi kualitasnya menentukan tahap berikutnya. Aset yang buruk bukan hanya aset yang jelek tampilannya. Aset yang buruk juga aset yang resolusinya salah, durasinya tidak cocok, hak pakainya tidak jelas, atau namanya tidak konsisten sehingga sulit ditemukan lagi.

Kebiasaan kecil seperti menamai file dengan isi dan versinya, serta menyimpan aset dalam folder per komponen, terasa berlebihan di awal. Ia jadi penyelamat saat proyeknya punya seratus aset dan tenggatnya tinggal dua hari.

**Terkait:** [Desain (Design)](#desain-design), [Pengembangan atau Implementasi (Implementation)](#pengembangan-atau-implementasi-implementation), [Perangkat Keras Multimedia](#perangkat-keras-multimedia)

### Perangkat Keras Multimedia

**Perangkat keras multimedia** adalah sisi fisik produksinya, dengan komputer atau laptop sebagai pusat kendali yang mengintegrasikan semua elemen.

Materi membaginya menjadi empat kelompok. Perangkat input berupa mikrofon dan kamera untuk merekam suara serta gambar langsung. Perangkat output audio berupa speaker atau headset. Perangkat pengolah visual berupa scanner dan digital drawing tablet. Perangkat tampilan berupa monitor dan proyektor.

Pembagian ini berguna karena tiap kelompok punya batas kualitasnya sendiri. Merekam narasi dengan mikrofon bawaan laptop lalu berharap hasilnya seperti studio adalah harapan yang salah tempat. Perangkatnya menentukan batas atas yang bisa dicapai, dan perangkat lunak tidak bisa melewatinya.

**Terkait:** [Perangkat Lunak Multimedia](#perangkat-lunak-multimedia), [Audio](#audio), [Video](#video), [Authoring Tool](#authoring-tool)

### Perangkat Lunak Multimedia

**Perangkat lunak multimedia** adalah alat untuk membuat, menyunting, dan menggabungkan elemen media menjadi satu produk utuh.

Materi mengelompokkannya menurut pekerjaan. Pengolahan gambar: Adobe Photoshop dan CorelDRAW. Pengolahan video: Adobe Premiere dan Final Cut Pro. Pengolahan audio: Audacity dan Adobe Audition. Animasi 2D dan 3D: Blender dan Adobe Animate. Authoring tool: Unity dan Articulate Storyline.

Alat yang mahal tidak otomatis menghasilkan produk yang baik. Materi ini bukan soal merek, melainkan soal urutan pekerjaan. Aset dibuat di alat pengolah, lalu dirakit di authoring tool. Kalau urutannya dibalik, hasilnya cuma slide dengan foto yang ditempel.

**Terkait:** [Authoring Tool](#authoring-tool), [Perangkat Keras Multimedia](#perangkat-keras-multimedia), [Desain (Design)](#desain-design), [Video](#video)

### Perceptual Coding

**Perceptual coding** adalah teknik kompresi lossy yang membuang data berdasarkan batas persepsi manusia, bukan berdasarkan pola data semata.

Contohnya suara berfrekuensi sangat tinggi yang nyaris tidak terdengar, atau perbedaan warna halus yang mata tidak bisa bedakan pada jarak baca normal. Kompresi lossy modern tidak membuang data secara sembarangan. Ia membuang bagian yang diperkirakan tidak akan disadari pendengar atau penglihat.

Materi menyebut perceptual coding bersama motion compensation sebagai dasar kodek modern seperti AV1 dan VVC. Di situlah ukuran file turun sampai setengah tanpa penurunan kualitas yang tampak.

Batasnya tetap perlu diingat. "Yang tidak disadari" adalah rata-rata, bukan jaminan. Pada materi musik dengan gradasi gelap, atau saat didengar lewat headphone bagus, detail yang dibuang bisa mulai terlihat atau terdengar. Karena itu arsip tetap disimpan lossless.

**Terkait:** [Lossy](#lossy), [Lossless](#lossless), [Kodek (Codec)](#kodek-codec), [Kompresi (Compression)](#kompresi-compression)

### PNG

**PNG** adalah format gambar lossless yang paling cocok untuk grafis, logo, dan apa pun yang butuh latar transparan.

Contoh yang diberikan materi cukup tepat. Sebuah logo kampus dirancang dengan latar transparan untuk dipasang di poster dan di situs web. Kalau disimpan sebagai JPEG, latar transparannya berubah menjadi kotak putih, dan tepi hurufnya dipenuhi bintik yang muncul dari kompresi.

Ukuran PNG lebih besar daripada JPEG, terutama untuk foto. Karena itu PNG dipakai untuk gambar yang jumlahnya sedikit tetapi harus tajam, misalnya logo, ikon, dan diagram.

**Terkait:** [JPEG](#jpeg), [Lossless](#lossless), [Gambar (Image)](#gambar-image), [Format File (File Format)](#format-file-file-format)

## S

### Storyboard

**Storyboard** adalah cetak biru urutan visual, berisi rangkaian bingkai yang menjelaskan apa yang terlihat, apa yang terdengar, dan apa yang dilakukan pengguna di tiap bagian.

Storyboard adalah bagian dari tahap desain MDLC. Fungsinya sama seperti UML di rekayasa perangkat lunak: membuat kesalahan terlihat sebelum biayanya menjadi besar.

Storyboard yang baik tidak perlu indah. Kotak dengan tulisan "kamera bergerak ke kanan, narasi mulai di detik ketiga" sudah cukup untuk memaksa pembuatnya memutuskan sesuatu. Yang berbahaya justru storyboard yang terlalu rapi, karena bisa membuat orang percaya bahwa keputusannya sudah matang.

**Terkait:** [Desain (Design)](#desain-design), [Animasi (Animation)](#animasi-animation), [Video](#video), [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle)

## T

### Tahapan MDLC (Tujuh Tahap)

**Tahapan MDLC** terdiri dari tujuh langkah berurutan. Materi menyusunnya seperti ini.

1. **Konsep.** Menetapkan ide, tujuan, audiens, fitur inti, platform, anggaran, dan jadwal.
2. **Analisis.** Merinci konten, alur interaksi, dan persyaratan teknis.
3. **Desain.** Membuat storyboard, flowchart, prototipe, dan skema navigasi.
4. **Pengumpulan aset.** Menyiapkan dan menata seluruh bahan media.
5. **Pengembangan.** Menyusun interaksi, mengintegrasikan aset, dan menguji versi internal.
6. **Pengujian.** Memvalidasi dengan ahli materi, ahli media, dan pengguna akhir.
7. **Distribusi dan pemeliharaan.** Meluncurkan produk, lalu memperbaiki dan memperbaruinya.

Urutannya bukan soal penomoran, melainkan soal ketergantungan. Desain bergantung pada analisis. Aset bergantung pada desain. Pengujian butuh sesuatu yang sudah jadi. Kalau satu tahap dibalik, biayanya bukan cuma waktu, tetapi juga pekerjaan yang dikerjakan dua kali.

**Terkait:** [MDLC (Multimedia Development Life Cycle)](#mdlc-multimedia-development-life-cycle), [Konsep atau Inisiasi (Concept)](#konsep-atau-inisiasi-concept), [Analisis dan Persyaratan (Requirements Analysis)](#analisis-dan-persyaratan-requirements-analysis), [Desain (Design)](#desain-design), [Pengumpulan Aset (Asset Collection)](#pengumpulan-aset-asset-collection), [Pengembangan atau Implementasi (Implementation)](#pengembangan-atau-implementasi-implementation), [Pengujian atau Validasi (Testing)](#pengujian-atau-validasi-testing), [Distribusi (Distribution)](#distribusi-distribution), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance)

### Teks (Text)

**Teks** adalah komponen berupa susunan huruf, angka, atau simbol yang menyampaikan informasi secara verbal, dibantu bentuk, warna, dan tata letak.

Komponen ini paling murah dan paling tua, tetapi juga paling sering kelebihan beban. Halaman yang penuh paragraf panjang membuat pengguna berhenti membaca, sedangkan halaman yang penuh potongan teks pendek tanpa urutan membuatnya kehilangan arah.

Teks juga yang membuat produk multimedia bisa diakses orang lain. Subtitle untuk video, transkrip untuk audio, dan teks alternatif untuk gambar semuanya berasal dari komponen yang sama. Materi tidak membahas aksesibilitas secara khusus, tetapi komponen ini adalah tempatnya paling masuk akal.

**Terkait:** [Audio](#audio), [Gambar (Image)](#gambar-image), [Lima Komponen Multimedia](#lima-komponen-multimedia)

## V

### Video

**Video** adalah gabungan gambar bergerak dan suara, dipakai untuk menjelaskan proses atau menampilkan simulasi secara dinamis dan realistis.

Video adalah komponen yang paling mahal. Mulai dari perekaman, penyuntingan, penyimpanan, sampai bandwidth yang dibutuhkan saat diputar. Karena itu video paling sering gagal bukan di produksi, melainkan di distribusi. Rekaman kuliah berdurasi empat puluh menit yang harus diunggah lewat koneksi kampus yang lambat adalah masalah yang bisa dihindari sejak awal.

Pertanyaan yang berguna sebelum merekam: apakah yang ditampilkan benar-benar butuh gerakan, atau cukup satu gambar dan tiga kalimat? Kalau jawabannya yang kedua, video hanya menambah biaya tanpa menambah pemahaman.

**Terkait:** [Audio](#audio), [Animasi (Animation)](#animasi-animation), [MP4](#mp4), [Distribusi (Distribution)](#distribusi-distribution)

### VR dan AR (Virtual Reality dan Augmented Reality)

**VR dan AR** adalah dua bentuk pengalaman media yang memanfaatkan ruang tiga dimensi. VR menghadirkan lingkungan digital yang membuat pengguna merasa berada di dalamnya, biasanya lewat headset. AR menambahkan elemen digital ke dunia nyata, biasanya lewat kamera ponsel.

Keduanya bertumpu pada animasi, karena gerak dan tampilan tiga dimensi itulah yang membuat lingkungannya terasa hidup. Materi menempatkan animasi sebagai titik temu multimedia dengan kedua teknologi ini.

Di [part 1](/posts/glosarium-pengantar-ti-part-1/#virtual-reality-vr), VR sudah dibahas dari sisi perangkat. Sensor membaca gerakan sebagai masukan, lalu layar dan speaker menyampaikan keluaran, dan GPU ikut menghasilkan tampilannya. Di sini sudut pandangnya bergeser: bukan lagi perangkatnya, tetapi produk media yang harus dirancang agar pengalaman itu terasa nyata.

**Terkait:** [Animasi (Animation)](#animasi-animation), [Imersivitas (Immersiveness)](#imersivitas-immersiveness), [Perangkat Keras Multimedia](#perangkat-keras-multimedia)

## Kesimpulan

Hal yang paling berubah dari cara saya melihat multimedia adalah definisinya.

Dulu saya menganggap multimedia sebagai sebutan untuk file yang isinya campuran. Ada gambar, ada suara, ada teks, jadi multimedia. Sekarang batasnya terasa lebih jelas. Multimedia bukan jenis file, melainkan hasil integrasi. Komponennya boleh lima, boleh tiga, asalkan semuanya bekerja untuk satu pesan dan penggunanya punya kendali atas alur.

Empat hal dari materi ini layak dibawa pulang. Multimedia itu integrasi, bukan jenis file. Linear dan non-linear adalah soal kendali, bukan soal kecanggihan. Format selalu soal pertukaran, tidak ada yang gratis. Dan MDLC pada dasarnya SDLC dengan pakaian berbeda, karena pekerjaannya sama-sama punya tahap, keluaran, dan ketergantungan.

Yang paling membekas justru bagian yang paling sepi. Tahap yang dilewati tidak pernah gagal dengan suara keras. Ia gagal belakangan, saat produk sudah dipamerkan, dan biayanya sudah berlipat. Storyboard yang tidak dibuat tidak muncul sebagai dokumen yang hilang, melainkan sebagai rekaman yang harus diulang. Pengujian yang dilewati tidak muncul sebagai jadwal yang kosong, melainkan sebagai tombol yang tidak bekerja di ponsel orang lain.

Karena itu, lain kali membuka video atau modul belajar, ada empat pertanyaan yang bisa diajukan. Komponen apa saja yang ada di dalamnya. Siapa yang memegang kendali atas alurnya. Apa yang dikorbankan demi ukuran filenya. Dan tahap mana yang mungkin dilewati pembuatnya.

Multimedia memang banyak media. Tapi yang membuatnya bekerja tetap satu hal: keputusan tentang apa yang dilihat, apa yang didengar, dan siapa yang memegang kendali.

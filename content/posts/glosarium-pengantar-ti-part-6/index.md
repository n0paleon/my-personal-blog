---
title: "Glosarium Pengantar TI Part 6"
date: 2026-11-26T10:41:00+07:00
draft: false
tags: ["Glosarium", "Teknologi Informasi", "Rekayasa Perangkat Lunak", "SDLC", "Software Engineering", "Agile", "Waterfall", "DevOps"]
categories: ["Glosarium", "Teknologi"]
summary: "Glosarium istilah rekayasa perangkat lunak, dari krisis 1968 dan tujuh tahap SDLC sampai Waterfall, Agile, DevOps, serta alasan pemeliharaan jadi biaya terbesar."
ShowToc: true
TocOpen: false
series: []

cover:
    image: "cover.png"
    alt: "Tahapan siklus pengembangan perangkat lunak mengelilingi satu siklus"
    caption: ""
    relative: true
---

## Pendahuluan

Setiap beberapa minggu, ponsel kita menampilkan pemberitahuan yang sama: ada pembaruan aplikasi. Kita menekan tombol perbarui, menunggu sebentar, lalu membuka aplikasi dengan tampilan yang sedikit berbeda. Ada menu baru, ada tombol yang berpindah tempat, dan kadang gangguan kecil yang tadinya sering muncul sekarang hilang.

Kita menerimanya sebagai hal biasa. Padahal di balik satu pembaruan kecil itu ada rantai pekerjaan yang panjang. Ada yang merencanakan, ada yang menanyakan kebutuhan ke pengguna, ada yang merancang, menulis kode, menguji, merilis, lalu memantau apakah ada yang rusak setelah rilis.

Rantai itulah yang jadi bahan materi Pertemuan 11, dengan nama **rekayasa perangkat lunak**.

Selama ini, kata "rekayasa" sering terdengar seperti tambahan agar pekerjaan ngoding terasa lebih bergengsi. Seolah-olah programmer yang menulis kode dengan rapi sudah otomatis disebut *software engineer*.

Materi ini justru menunjukkan kebalikannya: kode adalah bagian kecil dari pekerjaan yang jauh lebih besar.

Di [part 1](/posts/glosarium-pengantar-ti-part-1/), saya menulis bahwa perangkat lunak adalah program beserta data pendukung yang mengarahkan kerja perangkat keras. Materi ini menambahkan satu unsur yang sering terlewat, yaitu **dokumentasi**. Program, struktur data, dokumentasi. Dari tiga unsur itu, dokumentasi adalah yang paling sering tidak ada di proyek mahasiswa, sekaligus yang paling dicari ketika proyek itu harus dirawat orang lain.

Kisahnya sendiri dimulai jauh sebelum era aplikasi ponsel. Pada akhir 1960-an, banyak proyek perangkat lunak terlambat, tidak sesuai kebutuhan, bahkan tidak berfungsi setelah bertahun-tahun dikerjakan. Pada 1968, konferensi NATO di bidang perangkat lunak memberi nama untuk kondisi itu: **krisis perangkat lunak**. Diagnosisnya sederhana: kompleksitas perangkat lunak tumbuh jauh lebih cepat daripada kemampuan manusia mengelolanya.

Jawaban yang diusulkan juga sederhana: perlakukan pembuatan perangkat lunak seperti bidang rekayasa lain. Ada rancangan, ada ukuran, ada pengujian, dan ada proses yang bisa diperiksa. Dari situ istilah *software engineering* mulai dipakai.

Bagian yang menarik, masalahnya belum selesai sampai sekarang. Bentuknya saja yang berubah. Dulu proyek gagal karena tidak ada proses. Sekarang proyek gagal karena prosesnya ada tapi dilewati, atau karena kebutuhannya berubah di tengah jalan dan tidak ada yang berani mengatakannya.

Part [1](/posts/glosarium-pengantar-ti-part-1/) dan [2](/posts/glosarium-pengantar-ti-part-2/) membahas dasar perangkat keras, lunak, cloud, dan keamanan. Part [3](/posts/glosarium-pengantar-ti-part-3/) membahas profesi di bidang TI, part [4](/posts/glosarium-pengantar-ti-part-4/) sistem informasi, dan part [5](/posts/glosarium-pengantar-ti-part-5/) basis data. Di part keenam ini, ceritanya bergeser ke belakang layar: bagaimana sebuah sistem direncanakan, dibangun, diuji, dirilis, dan dirawat.

Sama seperti sebelumnya, istilahnya saya susun alfabetis. Istilah yang berkaitan saya tautkan, jadi teman-teman bisa masuk dari mana saja dan mengikuti alurnya.

### Mulai membaca dari mana?

Kalau masih bingung mau mulai dari mana, beberapa jalur ini mungkin bisa membantu:

- **Dari definisi ke siklus:** [rekayasa perangkat lunak](#rekayasa-perangkat-lunak-software-engineering) → [krisis perangkat lunak](#krisis-perangkat-lunak-software-crisis) → [pemrograman](#pemrograman-programming) → [SDLC](#sdlc-software-development-life-cycle).

- **Tujuh tahap:** [perencanaan](#perencanaan-planning) → [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis) → [desain sistem](#desain-sistem-system-design) → [implementasi](#implementasi-implementation) → [pengujian](#pengujian-testing) → [penerapan](#penerapan-deployment) → [pemeliharaan](#pemeliharaan-maintenance).

- **Model klasik:** [Waterfall](#waterfall) → [V-Model](#v-model) → [prototyping](#prototyping-prototipe) → [iteratif](#iteratif-iterative).

- **Model modern:** [spiral](#spiral) → [RAD](#rad-rapid-application-development) → [Agile](#agile) → [DevOps](#devops).

- **Sisi yang jarang dibahas:** [dokumentasi](#dokumentasi-documentation) → [SRS](#srs-software-requirements-specification) → [uji kelayakan](#uji-kelayakan-feasibility-study) → [analisis risiko](#analisis-risiko-risk-analysis).

## Isi

## A

### Acceptance Testing (Uji Penerimaan)

**Acceptance testing** adalah pengujian terakhir yang dilakukan oleh pengguna atau perwakilannya, untuk memastikan sistem sesuai kebutuhan, bukan sekadar sesuai desain.

Di sinilah pertanyaan yang diuji berubah. Bukan lagi "apakah programnya berjalan", tetapi "apakah pekerjaan saya jadi lebih mudah". Sebuah aplikasi kasir bisa lolos semua pengujian teknis dan tetap ditolak kasir karena alurnya lebih lambat daripada cara lama. Itu bukan kegagalan teknis, tetapi kegagalan penerimaan.

Di [V-Model](#v-model), acceptance testing sudah dirancang bersamaan dengan [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis), jauh sebelum baris kode pertama ditulis. Kalau kebutuhan yang dijanjikan berbeda dengan yang dibangun, pengujian ini yang akan menemukannya, dan itulah momen paling mahal untuk menemukan kesalahan.

**Terkait:** [Pengujian (Testing)](#pengujian-testing), [V-Model](#v-model), [SRS](#srs-software-requirements-specification)

### Agile

**Agile** adalah pendekatan pengembangan yang menekankan fleksibilitas, kolaborasi, dan kecepatan, dengan pekerjaan dipecah menjadi siklus pendek bernama [sprint](#sprint).

Agile lahir dari Manifesto Agile pada 2001 sebagai reaksi terhadap model yang kaku. Janjinya bukan menyelesaikan proyek lebih cepat, tetapi membuat proyek lebih mudah menyesuaikan diri ketika kenyataan berubah.

Agile sering disalahpahami sebagai "tanpa perencanaan dan tanpa dokumentasi". Padahal keduanya tetap ada, hanya saja tidak lagi menjadi tujuan akhir. Perencanaan dilakukan tiap sprint dan boleh berubah. Dokumentasi dibuat seperlunya, bukan untuk memenuhi binder. Yang berubah adalah sikap terhadap perubahan: di [Waterfall](#waterfall) perubahan dianggap gangguan, di Agile perubahan dianggap hal biasa.

Istilah ini sudah muncul di [part 2](/posts/glosarium-pengantar-ti-part-2/) dari sisi alat dan praktik. Di sini ia dilihat dari sisi siklus hidup.

**Terkait:** [Sprint](#sprint), [Backlog (Product Backlog)](#backlog-product-backlog), [Iteratif (Iterative)](#iteratif-iterative), [Waterfall](#waterfall)

### Analisis Kebutuhan (Requirements Analysis)

**Analisis kebutuhan** adalah tahap kedua [SDLC](#sdlc-software-development-life-cycle), tempat tim bekerja bersama pengguna untuk memahami apa yang benar-benar dibutuhkan sistem.

Pekerjaannya tidak dilakukan di depan editor kode. Tim melakukan wawancara, mengamati proses bisnis yang sedang berjalan, lalu menuliskan kebutuhan [fungsional dan nonfungsional](#kebutuhan-fungsional-dan-nonfungsional) ke dalam dokumen [SRS](#srs-software-requirements-specification).

Contoh yang sering terjadi: klien meminta "aplikasi absensi". Setelah ditanya lebih jauh, ternyata masalah utamanya bukan absensi, melainkan rekap lembur yang setiap bulan dikerjakan manual dan sering salah. Kalau tim langsung membangun aplikasi absensi, yang dibuat adalah solusi untuk masalah yang bukan masalahnya.

Karena itu, kebutuhan bukan daftar fitur. Fitur hanyalah salah satu cara memenuhi kebutuhan, dan biasanya ada cara yang lebih murah.

**Terkait:** [SRS](#srs-software-requirements-specification), [Kebutuhan Fungsional dan Nonfungsional](#kebutuhan-fungsional-dan-nonfungsional), [Perencanaan (Planning)](#perencanaan-planning)

### Analisis Risiko (Risk Analysis)

**Analisis risiko** adalah tahap dalam [Spiral](#spiral) yang mengenali dan menangani hal-hal yang bisa membuat proyek gagal, sebelum pekerjaan besar dimulai.

Risiko di sini bukan hanya soal bencana. Risiko bisa berupa teknologi baru yang belum pernah dipakai tim, integrasi dengan sistem lama yang tidak punya dokumentasi, ketergantungan pada satu vendor, atau tenggat yang ditetapkan karena kepentingan politik kantor. Semuanya bisa membuat proyek berhenti di tengah jalan.

Bedanya dengan perencanaan biasa cukup jelas. Perencanaan bertanya "apa yang harus dikerjakan". Analisis risiko bertanya "apa yang bisa membuat pekerjaan ini gagal, dan apa yang kita lakukan sebelum itu terjadi". Pada model Spiral, pertanyaan kedua ini dijawab di setiap putaran, bukan sekali di awal.

**Terkait:** [Spiral](#spiral), [Perencanaan (Planning)](#perencanaan-planning), [Uji Kelayakan (Feasibility Study)](#uji-kelayakan-feasibility-study)

## B

### Backlog (Product Backlog)

**Backlog** adalah daftar pekerjaan yang belum dikerjakan, disusun berdasarkan prioritas.

Isinya tidak harus fitur besar. Backlog yang sehat berisi campuran fitur, perbaikan bug, perbaikan desain, dan hal kecil seperti memperbaiki pesan error yang membingungkan. Di Agile, daftar ini hidup: item bisa ditambah, dipotong, atau diurutkan ulang setiap [sprint](#sprint).

Masalah klasiknya adalah ketika semua hal dianggap prioritas tinggi. Daftar yang isinya seratus item penting sama saja dengan daftar tanpa prioritas. Karena itu, gunanya bukan mencatat semua keinginan, tetapi memutuskan apa yang dengan sadar tidak dikerjakan dulu.

**Terkait:** [Sprint](#sprint), [Agile](#agile), [Perencanaan (Planning)](#perencanaan-planning)

## C

### CI/CD (Continuous Integration dan Continuous Delivery)

**CI** atau *continuous integration* adalah praktik menggabungkan perubahan kode secara rutin dan mengujinya otomatis. **CD** atau *continuous delivery* melanjutkan praktik itu sampai versi terbaru bisa dirilis ke produksi kapan saja dengan aman.

Tanpa CI, lima orang bisa bekerja di cabang masing-masing selama sebulan, lalu menghabiskan seminggu berikutnya untuk memperbaiki konflik saat menggabungkannya. Dengan CI, penggabungan terjadi berkali-kali sehari, dan konfliknya cukup kecil untuk diselesaikan sambil lalu. Alat bantu seperti Jenkins, Docker, dan Kubernetes membuat proses ini berjalan tanpa banyak campur tangan manusia.

Tapi CI/CD bukan sekadar alat. Kalau tes otomatisnya tidak ada, yang dipercepat hanyalah pengiriman kode yang belum tentu berjalan. Otomasi tanpa pengujian hanya membuat kesalahan sampai ke pengguna lebih cepat.

**Terkait:** [DevOps](#devops), [Rilis (Release)](#rilis-release), [Implementasi (Implementation)](#implementasi-implementation)

## D

### Desain Sistem (System Design)

**Desain sistem** adalah tahap ketiga [SDLC](#sdlc-software-development-life-cycle), yang mengubah kebutuhan menjadi rancangan: modul, komponen, dan antarmuka.

Keluarannya bisa berupa diagram [UML](#uml-unified-modeling-language) seperti *use case*, *class*, dan *sequence*, rancangan basis data, serta rancangan antarmuka. Kebutuhan "pengguna bisa melihat riwayat pesanan" diterjemahkan menjadi halaman, endpoint, tabel, dan aturan hak akses.

Prinsip yang dipegang di tahap ini sering disebut [KISS](#kiss-keep-it-simple-stupid). Desain yang baik bukan yang paling canggih, tetapi yang paling jelas. Sistem yang rumit mungkin terlihat mengesankan saat presentasi, tetapi biayanya dibayar setiap kali ada orang baru yang harus memahaminya, dan itu terjadi berulang-ulang selama bertahun-tahun.

**Terkait:** [UML (Unified Modeling Language)](#uml-unified-modeling-language), [KISS (Keep It Simple, Stupid)](#kiss-keep-it-simple-stupid), [Implementasi (Implementation)](#implementasi-implementation)

### DevOps

**DevOps** adalah perluasan Agile yang menyatukan tim pengembangan dan tim operasional dalam satu alur kerja, dengan otomasi sebagai tumpuannya.

Alurnya biasanya dibagi empat bagian. Perencanaan dan penulisan kode, dengan versi kode dikelola seperti Git. Build dan pengujian otomatis lewat CI. Rilis dan penerapan lewat CD, memakai alat seperti Jenkins, Docker, dan Kubernetes. Terakhir operasi dan pemantauan, dengan Prometheus atau Grafana yang mengawasi sistem setelah berjalan.

Masalah yang diselesaikan cukup nyata. Dulu tim pengembang menyerahkan aplikasi ke tim operasional setelah selesai, lalu keduanya saling menyalahkan ketika produksi bermasalah. DevOps menghapus batas itu dengan membuat keduanya bertanggung jawab pada hal yang sama.

Karena itu DevOps lebih tepat disebut cara kerja daripada jabatan. Tidak ada gunanya memasang semua alatnya kalau kedua tim masih bekerja di ruangan yang berbeda tanpa saling bicara.

**Terkait:** [CI/CD (Continuous Integration dan Continuous Delivery)](#cicd-continuous-integration-dan-continuous-delivery), [Agile](#agile), [Monitoring (Pemantauan)](#monitoring-pemantauan)

### Dokumentasi (Documentation)

**Dokumentasi** adalah salah satu dari tiga unsur perangkat lunak, berisi catatan kebutuhan, model desain, dan cara penggunaan sistem.

Tiga unsur itu adalah program, struktur data, dan dokumentasi. Dari ketiganya, dokumentasi paling sering dianggap pekerjaan tambahan, padahal ia yang membuat perangkat lunak bisa dipahami orang lain. Manual pengguna, catatan arsitektur, dan komentar kode yang menjelaskan alasan sebuah keputusan semuanya masuk ke sini.

Alasannya sederhana: [pemeliharaan](#pemeliharaan-maintenance) menghabiskan sebagian besar biaya proyek, dan orang yang merawat belum tentu orang yang menulisnya. Enam bulan setelah rilis, satu-satunya yang tersisa dari keputusan desain adalah apa yang tertulis.

Tapi dokumentasi juga bisa menjadi beban kalau tidak dirawat. Dokumen yang sudah tidak sesuai kenyataan lebih berbahaya daripada tidak ada dokumen, karena orang akan memercayainya.

**Terkait:** [SRS](#srs-software-requirements-specification), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance), [Struktur Data (Data Structure)](#struktur-data-data-structure)

## I

### Implementasi (Implementation)

**Implementasi** adalah tahap keempat [SDLC](#sdlc-software-development-life-cycle), tempat desain diterjemahkan menjadi kode, diuji per modul, lalu diintegrasikan.

Ini tahap yang paling terlihat, dan sering dianggap satu-satunya pekerjaan. Padahal ia cuma satu dari tujuh. Demo yang memukau di depan klien tidak menjamin sistemnya masih bisa dipelihara setahun kemudian. [Unit testing](#unit-testing) biasanya dilakukan di sini, untuk memastikan tiap bagian berjalan sebelum digabungkan.

Yang perlu disadari, implementasi adalah tempat kesalahan desain terlihat, bukan tempat memperbaikinya. Kalau di tahap ini tim mulai menambal desain di tengah kode, tambalannya akan menumpuk dan biayanya baru muncul di [pemeliharaan](#pemeliharaan-maintenance).

**Terkait:** [Pemrograman (Programming)](#pemrograman-programming), [Unit Testing](#unit-testing), [Desain Sistem (System Design)](#desain-sistem-system-design)

### Iteratif (Iterative)

**Iteratif** adalah pendekatan yang membangun sistem secara bertahap dan berulang. Versi awal dirilis, lalu disempurnakan lewat beberapa siklus.

Tiap siklus biasanya berisi perencanaan iterasi, analisis dan desain, implementasi dan pengujian, lalu evaluasi untuk menentukan apa yang dikerjakan pada iterasi berikutnya. Bedanya dengan [prototyping](#prototyping-prototipe) ada pada hasil akhirnya. Prototipe sering dibuang setelah tujuannya tercapai, sedangkan iterasi menghasilkan versi yang benar-benar dipakai.

Pendekatan ini cocok ketika kebutuhan belum stabil dan pengguna baru tahu apa yang mereka inginkan setelah melihat versi pertama. Risikonya juga jelas: iterasi tanpa batas waktu mudah berubah menjadi proyek yang tidak pernah selesai. Karena itu tiap iterasi perlu batas yang jelas, dan hasilnya harus bisa diuji.

**Terkait:** [Agile](#agile), [Prototyping (Prototipe)](#prototyping-prototipe), [Sprint](#sprint)

## K

### Kebutuhan Fungsional dan Nonfungsional

**Kebutuhan fungsional** menjelaskan apa yang harus dilakukan sistem. **Kebutuhan nonfungsional** menjelaskan seberapa baik sistem harus melakukannya, misalnya kecepatan, keamanan, dan ketersediaan.

Contohnya begini. "Pengguna bisa mencetak laporan" adalah kebutuhan fungsional. "Laporan tercetak dalam dua detik untuk sepuluh ribu baris" adalah kebutuhan nonfungsional. Yang pertama terlihat di demo, yang kedua tidak.

Di situlah masalahnya. Sistem bisa lolos semua pengujian fungsional dan tetap dianggap gagal karena lambat, sering mati, atau membocorkan data. Pengguna biasanya tidak berpindah karena satu tombol salah tempat, tetapi karena aplikasi yang menunggu terlalu lama setiap pagi.

Karena itu, kebutuhan nonfungsional sebaiknya ditulis sejak awal, bukan ditambahkan setelah sistem terasa lambat.

**Terkait:** [Analisis Kebutuhan (Requirements Analysis)](#analisis-kebutuhan-requirements-analysis), [SRS](#srs-software-requirements-specification), [Acceptance Testing (Uji Penerimaan)](#acceptance-testing-uji-penerimaan)

### KISS (Keep It Simple, Stupid)

**KISS** adalah prinsip desain agar solusi diusahakan sesederhana mungkin, bukan sekompleks mungkin.

Prinsip ini sering dikutip sebagai lelucon, padahal isinya serius. Semakin kompleks sebuah sistem, semakin mahal ia dirawat, diuji, dan dipahami. Dua tabel yang jelas biasanya lebih baik daripada satu tabel serba bisa dengan dua puluh kolom opsional yang hanya dipahami penulisnya.

Sederhana bukan berarti malas atau kekurangan fitur. Sederhana justru menuntut lebih banyak berpikir, karena kita harus memilih apa yang tidak dibuat. Keputusan untuk tidak menambahkan satu lapisan abstraksi sering kali lebih sulit daripada keputusan untuk menambahkannya.

**Terkait:** [Desain Sistem (System Design)](#desain-sistem-system-design), [Model Pengembangan (Development Model)](#model-pengembangan-development-model), [Rekayasa Perangkat Lunak (Software Engineering)](#rekayasa-perangkat-lunak-software-engineering)

### Krisis Perangkat Lunak (Software Crisis)

**Krisis perangkat lunak** adalah sebutan untuk gelombang kegagalan proyek perangkat lunak pada 1960-an, ketika banyak proyek terlambat, tidak sesuai kebutuhan, bahkan tidak berfungsi.

Sebelum akhir 1960-an, perangkat lunak dibuat tanpa pendekatan sistematis. Programmer bekerja sendiri-sendiri, menulis kode sesuai kebutuhan yang muncul, dan jarang mendokumentasikan prosesnya. Ketika sistem yang diminta semakin besar, cara kerja itu berhenti berfungsi.

Pada 1968, konferensi NATO tentang perangkat lunak membahas kondisi ini. Diagnosisnya: kompleksitas perangkat lunak tumbuh jauh lebih cepat daripada kemampuan manusia mengelolanya. Konferensi itu memberi nama pada masalah sekaligus jawabannya, yaitu [rekayasa perangkat lunak](#rekayasa-perangkat-lunak-software-engineering).

Yang menarik, krisis ini lahir bukan karena ada teknologi baru, tetapi karena cara lama tidak lagi cukup. Itu sebabnya disiplin ini lebih tua daripada C, Java, atau Python yang kita pakai sekarang.

**Terkait:** [Rekayasa Perangkat Lunak (Software Engineering)](#rekayasa-perangkat-lunak-software-engineering), [SDLC](#sdlc-software-development-life-cycle), [Pemrograman (Programming)](#pemrograman-programming)

## M

### Model Pengembangan (Development Model)

**Model pengembangan** adalah cara memilih urutan dan penekanan saat melewati tujuh tahap [SDLC](#sdlc-software-development-life-cycle).

Materi menyebut delapan model: [Waterfall](#waterfall), [V-Model](#v-model), [prototyping](#prototyping-prototipe), [iteratif](#iteratif-iterative), [Spiral](#spiral), [RAD](#rad-rapid-application-development), [Agile](#agile), dan [DevOps](#devops). Semuanya melewati tahap yang sama. Bedanya ada pada urutan, jumlah pengulangan, dan bagian mana yang diberi porsi lebih besar.

Karena itu tidak ada model terbaik, hanya model yang cocok untuk situasi tertentu. Kebutuhan yang sudah pasti dan terdokumentasi cocok dibawa ke Waterfall atau V-Model. Kebutuhan yang masih kabur lebih terbantu dengan prototyping. Kebutuhan yang berubah cepat menuntut iteratif atau Agile. Risiko besar dengan anggaran memadai pantas ditangani Spiral. Proyek kecil yang butuh cepat bisa memakai RAD. Rilis yang sering dan andal adalah wilayah DevOps.

Memilih model pada akhirnya adalah keputusan tentang risiko, bukan tentang selera.

**Terkait:** [Waterfall](#waterfall), [Agile](#agile), [Spiral](#spiral), [SDLC](#sdlc-software-development-life-cycle)

### Monitoring (Pemantauan)

**Monitoring** adalah bagian akhir alur [DevOps](#devops), yaitu memantau sistem yang sudah berjalan di produksi.

Yang dipantau biasanya hal-hal yang tidak terlihat di lingkungan uji: apakah layanan masih hidup, berapa lama responsnya, berapa banyak permintaan yang gagal, dan apakah kapasitas penyimpanan mulai penuh. Alat seperti Prometheus mengumpulkan angka-angka itu, Grafana menampilkannya dalam grafik, dan tim operasional menindaklanjuti ketika ada yang tidak wajar.

Bedanya dengan pengujian cukup mendasar. Pengujian mencari kesalahan sebelum rilis, memakai skenario yang disiapkan. Monitoring menemukan masalah yang tidak pernah disiapkan skenarionya, misalnya pola pemakaian yang melonjak di jam tertentu atau koneksi lambat dari satu wilayah.

Sistem yang tidak dipantau bukan sistem yang stabil. Ia hanya sistem yang belum dilaporkan bermasalah.

**Terkait:** [DevOps](#devops), [Penerapan (Deployment)](#penerapan-deployment), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance)

## P

### Pair Programming

**Pair programming** adalah praktik menulis kode berdua di satu komputer, satu orang mengetik dan satu orang meninjau.

Yang meninjau bukan hanya mencari salah ketik. Ia memikirkan kasus yang terlewat, desain yang lebih sederhana, dan nama variabel yang akan membingungkan enam bulan kemudian. Peran keduanya biasanya bertukar beberapa kali dalam satu sesi.

Biayanya jelas: dua orang untuk satu pekerjaan. Manfaatnya juga jelas: kesalahan tertangkap lebih awal, dan pengetahuan menyebar karena tidak ada satu orang yang menjadi satu-satunya pemilik sebuah bagian kode. Dalam tim kecil dengan anggota baru, manfaat itu sering sepadan.

Tapi tidak semua pekerjaan cocok dikerjakan berdua. Memaksakannya di seluruh proyek bisa menjadi mahal tanpa manfaat yang sebanding.

**Terkait:** [Agile](#agile), [Sprint](#sprint), [Implementasi (Implementation)](#implementasi-implementation)

### Pemeliharaan (Maintenance)

**Pemeliharaan** adalah tahap ketujuh [SDLC](#sdlc-software-development-life-cycle), yaitu memperbaiki kesalahan, menambah fitur, dan menyesuaikan sistem dengan kebutuhan baru. Tahap ini praktis tidak pernah selesai.

Angkanya sering mengejutkan: sekitar 60 sampai 80 persen total biaya proyek dihabiskan di tahap ini, setelah sistem beroperasi. Materi membaginya menjadi empat jenis. **Korektif** untuk memperbaiki kesalahan yang ditemukan. **Adaptif** untuk menyesuaikan sistem dengan perubahan lingkungan, misalnya aturan baru atau versi pustaka yang sudah usang. **Perfektif** untuk meningkatkan kinerja atau menambah kemampuan yang diminta pengguna. **Preventif** untuk mencegah masalah sebelum muncul, misalnya memperbarui dependensi yang rentan.

Angka itu alasan paling kuat untuk menulis kode yang jelas dan dokumentasi yang sungguhan sejak awal. Kebanyakan orang membayangkan proyek selesai saat rilis. Kenyataannya, justru setelah rilis biaya terbesar baru dimulai.

**Terkait:** [Dokumentasi (Documentation)](#dokumentasi-documentation), [Penerapan (Deployment)](#penerapan-deployment), [Model Pengembangan (Development Model)](#model-pengembangan-development-model)

### Pemrograman (Programming)

**Pemrograman** adalah kegiatan menerjemahkan solusi yang sudah diketahui ke dalam bahasa pemrograman sampai program itu bisa berjalan.

Kegiatan ini fokus pada kode, dan biasanya bisa dikerjakan satu orang. [Rekayasa perangkat lunak](#rekayasa-perangkat-lunak-software-engineering) fokus pada sistem dan seluruh umur hidupnya, dari sebelum kode ditulis sampai bertahun-tahun setelah rilis. Karena itu, menulis kode bukan lawan dari rekayasa, melainkan salah satu bagian di dalamnya.

Perbedaan ini paling terasa di cerita mahasiswa yang menyelesaikan aplikasi dalam semalam lalu merasa sudah melakukan rekayasa perangkat lunak. Yang dibuat mungkin berjalan, tetapi yang tidak ada adalah [perencanaan](#perencanaan-planning), [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis), [desain](#desain-sistem-system-design), [pengujian](#pengujian-testing), dan [dokumentasi](#dokumentasi-documentation).

Pemrograman adalah keterampilan. Rekayasa adalah disiplin. Yang pertama membuat program berjalan, yang kedua membuatnya tetap berjalan ketika orang yang menulisnya sudah pindah kerja.

**Terkait:** [Rekayasa Perangkat Lunak (Software Engineering)](#rekayasa-perangkat-lunak-software-engineering), [Implementasi (Implementation)](#implementasi-implementation), [Dokumentasi (Documentation)](#dokumentasi-documentation)

### Penerapan (Deployment)

**Penerapan** adalah tahap keenam [SDLC](#sdlc-software-development-life-cycle), yaitu membawa sistem yang sudah lulus uji ke lingkungan nyata, lengkap dengan instalasi, pelatihan, dan manual penggunaan.

Tahap ini sering dianggap formalitas, padahal di sinilah sistem bertemu orang yang tidak membaca dokumentasi dan tidak peduli arsitektur di baliknya. Aplikasi absensi bisa sangat rapi secara teknis tetapi tidak dipakai karena pelatihannya hanya satu jam dan tidak ada yang bisa ditanya setelahnya.

Bedanya dengan [rilis](#rilis-release) cukup tipis tetapi penting. Rilis berbicara tentang versi yang keluar, penerapan berbicara tentang orang yang mulai memakainya. Sistem yang tidak diadopsi sama saja dengan sistem yang gagal, walaupun semua tesnya hijau.

**Terkait:** [Rilis (Release)](#rilis-release), [Pengujian (Testing)](#pengujian-testing), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance)

### Pengujian (Testing)

**Pengujian** adalah tahap kelima [SDLC](#sdlc-software-development-life-cycle), yaitu memastikan perangkat lunak sesuai spesifikasi dan bebas dari kesalahan logika maupun teknis.

Materi membaginya menjadi empat tingkat. [Unit testing](#unit-testing) menguji bagian terkecil, biasanya satu fungsi atau modul. *Integration testing* menguji hubungan antar modul. *System testing* menguji keseluruhan sistem sebagai satu unit. [Acceptance testing](#acceptance-testing-uji-penerimaan) menguji dari sisi pengguna, untuk memastikan sistem berguna, bukan sekadar benar.

Di model seperti Agile, pengujian berlangsung terus-menerus, bukan dikumpulkan di akhir. Setiap perubahan kode melewati tes otomatis sebelum masuk ke versi berikutnya.

Yang perlu dipahami, pengujian tidak membuktikan tidak ada bug. Ia hanya menunjukkan bahwa bug tertentu berhasil ditemukan. Karena itu yang menentukan bukan jumlah tes, tetapi apakah tesnya menguji hal yang benar.

**Terkait:** [Unit Testing](#unit-testing), [Acceptance Testing (Uji Penerimaan)](#acceptance-testing-uji-penerimaan), [V-Model](#v-model)

### Perencanaan (Planning)

**Perencanaan** adalah tahap pertama [SDLC](#sdlc-software-development-life-cycle), tempat tujuan, ruang lingkup, jadwal, dan sumber daya dirumuskan.

Di sini juga dilakukan [uji kelayakan](#uji-kelayakan-feasibility-study) dari sisi teknis, ekonomi, dan operasional, serta perkiraan siapa yang akan mengerjakan dan sampai kapan. Hasilnya bukan dokumen tebal yang langsung disimpan, melainkan kesepakatan tentang apa yang akan dikerjakan dan apa yang tidak.

Materi menyebut bahwa kebanyakan proyek gagal di tahap ini, bukan di kodenya. Proyek yang sejak awal tidak jelas siapa penggunanya bisa berjalan enam bulan dengan rapi dan berakhir sebagai aplikasi yang tidak dibutuhkan siapa pun.

Perencanaan bukan menebak masa depan dengan tepat. Ia menyiapkan cara menghadapi hal yang meleset. Rencana yang tidak pernah diperbarui bukan rencana, hanya catatan harapan.

**Terkait:** [Uji Kelayakan (Feasibility Study)](#uji-kelayakan-feasibility-study), [Analisis Kebutuhan (Requirements Analysis)](#analisis-kebutuhan-requirements-analysis), [Analisis Risiko (Risk Analysis)](#analisis-risiko-risk-analysis)

### Prototyping (Prototipe)

**Prototyping** adalah pendekatan yang membuat versi awal sederhana agar pengguna bisa melihat dan menanggapinya, lalu menyempurnakannya putaran demi putaran.

Langkahnya berulang: identifikasi kebutuhan awal, buat prototipe, evaluasi bersama pengguna, lalu revisi. Prototipe bisa berupa mockup yang bisa diklik tanpa basis data sama sekali, cukup untuk menemukan bahwa alur pendaftaran tiga langkah ternyata terlalu panjang.

Pendekatan ini efektif ketika kebutuhan belum jelas. Pengguna jauh lebih mudah menanggapi sesuatu yang nyata daripada diminta membayangkan. Kekurangannya, prosesnya memakan waktu karena revisi bisa terjadi berkali-kali.

Yang perlu dijaga, prototipe adalah alat berpikir, bukan produk setengah jadi. Bahayanya muncul ketika prototipe langsung dianggap selesai dan dikirim ke produksi, lengkap dengan kode yang ditulis untuk sekadar demo.

**Terkait:** [Analisis Kebutuhan (Requirements Analysis)](#analisis-kebutuhan-requirements-analysis), [Iteratif (Iterative)](#iteratif-iterative), [KISS (Keep It Simple, Stupid)](#kiss-keep-it-simple-stupid)

## R

### RAD (Rapid Application Development)

**RAD** adalah pendekatan yang mengejar kecepatan tanpa mengorbankan kualitas, dengan prototipe cepat, umpan balik intensif, dan alat bantu otomasi. Model ini diperkenalkan James Martin pada 1991.

Fasenya empat: *requirement planning*, *user design*, *construction*, dan *cutover*. RAD menempatkan pengguna sebagai peserta aktif, bukan penonton yang baru dimintai pendapat di akhir.

RAD cocok untuk proyek kecil sampai menengah dengan pengguna yang bisa merespons cepat. Ia bergantung pada dua hal yang tidak selalu tersedia: tim yang berpengalaman dan pengguna yang bersedia terlibat. Kalau penggunanya sibuk dan sulit ditemui, RAD melambat dan berubah menjadi Waterfall yang lebih mahal.

**Terkait:** [Prototyping (Prototipe)](#prototyping-prototipe), [Agile](#agile), [Model Pengembangan (Development Model)](#model-pengembangan-development-model)

### Rekayasa Perangkat Lunak (Software Engineering)

**Rekayasa perangkat lunak** adalah disiplin untuk membangun sistem perangkat lunak yang andal, efisien, dan terstruktur, dengan menerapkan prinsip-prinsip ilmiah pada perancangan, pembangunan, dan pengoperasiannya.

Cakupannya jauh lebih luas daripada menulis kode. Ia dimulai dari [perencanaan](#perencanaan-planning), berlanjut ke [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis), [desain](#desain-sistem-system-design), [implementasi](#implementasi-implementation), [pengujian](#pengujian-testing), [penerapan](#penerapan-deployment), dan berakhir di [pemeliharaan](#pemeliharaan-maintenance) yang tidak pernah benar-benar berakhir.

Menurut Pressman, perangkat lunak terdiri dari tiga unsur: program komputer, struktur data, dan [dokumentasi](#dokumentasi-documentation). Unsur ketiga itulah yang paling sering hilang, padahal ia yang membedakan perangkat lunak dari sekadar kumpulan file yang kebetulan bisa dijalankan.

Disiplin ini lahir dari [krisis perangkat lunak](#krisis-perangkat-lunak-software-crisis) pada 1968, dan alasan kelahirannya masih relevan: kompleksitas sistem tumbuh lebih cepat daripada kemampuan kita mengelolanya.

**Terkait:** [Krisis Perangkat Lunak (Software Crisis)](#krisis-perangkat-lunak-software-crisis), [SDLC](#sdlc-software-development-life-cycle), [Pemrograman (Programming)](#pemrograman-programming), [Dokumentasi (Documentation)](#dokumentasi-documentation)

### Retrospective (Retrospektif)

**Retrospective** adalah pertemuan singkat di akhir [sprint](#sprint) untuk membahas cara kerja tim, bukan produknya.

Pertanyaannya biasanya tiga: apa yang berjalan baik, apa yang tidak, dan apa yang akan diubah pada sprint berikutnya. Bedanya dengan *sprint review* cukup jelas. Review membahas hasil untuk pengguna, retrospective membahas proses untuk tim.

Retrospektif yang tidak menghasilkan perubahan konkret hanya menjadi rapat curhat yang diadakan rutin. Nilainya ada pada satu atau dua hal yang benar-benar diubah, misalnya memindahkan pengujian ke awal alur atau mengurangi rapat harian menjadi dua kali seminggu.

**Terkait:** [Sprint](#sprint), [Agile](#agile), [Backlog (Product Backlog)](#backlog-product-backlog)

### Rilis (Release)

**Rilis** adalah versi kerja yang dikirim keluar, baik ke pengguna maupun ke lingkungan produksi.

Di Agile, setiap sprint seharusnya menghasilkan versi yang bisa dirilis, walaupun tidak semua langsung dirilis. Rilis juga sering berarti momen ketika perubahan akhirnya terlihat oleh pengguna, lengkap dengan nomor versi dan catatan perubahan.

Rilis yang jarang biasanya berisi banyak perubahan sekaligus. Ketika ada masalah, penyebabnya harus dicari di antara puluhan perubahan yang masuk bersamaan. Rilis kecil yang sering jauh lebih mudah dilacak, dan itulah alasan [CI/CD](#cicd-continuous-integration-dan-continuous-delivery) menekankan pengiriman yang rutin.

**Terkait:** [Penerapan (Deployment)](#penerapan-deployment), [CI/CD (Continuous Integration dan Continuous Delivery)](#cicd-continuous-integration-dan-continuous-delivery), [Sprint](#sprint)

## S

### SDLC (Software Development Life Cycle)

**SDLC** adalah rangkaian tahap yang dilalui sebuah sistem perangkat lunak, dari ide awal sampai siap digunakan dan dipelihara.

Tahapnya tujuh: [perencanaan](#perencanaan-planning), [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis), [desain sistem](#desain-sistem-system-design), [implementasi](#implementasi-implementation), [pengujian](#pengujian-testing), [penerapan](#penerapan-deployment), dan [pemeliharaan](#pemeliharaan-maintenance). Tujuannya mengendalikan kompleksitas agar proyek selesai tepat waktu, sesuai kebutuhan, dan dengan kualitas yang bisa diukur.

Ada tiga hal yang perlu diingat. Pertama, setiap tahap punya keluaran nyata: dokumen, diagram, kode, laporan uji, versi siap pakai. Kedua, kesalahan di tahap awal menimbulkan biaya berlipat di tahap berikutnya. Ketiga, semua model pengembangan memakai tahap yang sama, hanya urutan dan penekanannya yang berbeda.

Karena itu SDLC lebih tepat dipahami sebagai daftar hal yang tidak boleh dilewati, bukan sebagai jadwal proyek.

**Terkait:** [Model Pengembangan (Development Model)](#model-pengembangan-development-model), [Perencanaan (Planning)](#perencanaan-planning), [Pemeliharaan (Maintenance)](#pemeliharaan-maintenance)

### Spiral

**Spiral** adalah model yang menggabungkan Waterfall dan iteratif, dengan manajemen risiko sebagai pusatnya, berputar ke luar seperti spiral. Model ini dikemukakan Barry Boehm pada 1986.

Setiap putaran terdiri dari empat bagian: perencanaan, [analisis risiko](#analisis-risiko-risk-analysis), rekayasa, dan evaluasi. Putaran berikutnya tidak dimulai sebelum risiko pada putaran sebelumnya dipahami dan ditangani.

Spiral cocok untuk proyek berisiko tinggi dengan anggaran besar, misalnya sistem yang harus terhubung ke banyak sistem lama atau sistem yang kesalahannya berbahaya. Kelebihannya ada pada kesadaran risiko sejak awal. Kekurangannya, biayanya mahal dan waktunya panjang, karena setiap putaran menuntut analisis yang serius.

Untuk proyek kecil, Spiral terasa seperti memakai alat berat untuk pekerjaan yang cukup diselesaikan dengan sekop.

**Terkait:** [Analisis Risiko (Risk Analysis)](#analisis-risiko-risk-analysis), [Iteratif (Iterative)](#iteratif-iterative), [Waterfall](#waterfall)

### Sprint

**Sprint** adalah siklus kerja pendek dalam Agile, biasanya satu sampai empat minggu, yang diakhiri dengan versi kerja.

Isinya berulang: perencanaan sprint dengan [backlog](#backlog-product-backlog) dan prioritasnya, desain dan pengembangan dengan [pair programming](#pair-programming) dan integrasi berkelanjutan, pengujian dan review bersama pengguna, lalu [rilis](#rilis-release) dan [retrospective](#retrospective-retrospektif).

Satu aturan yang sering dilanggar, kebutuhan boleh berubah setiap sprint tetapi tidak di tengah sprint. Tanpa batas itu, tim terus menambah pekerjaan dan tidak pernah menyelesaikan apa pun. Sprint memaksa tim berhenti menambah dan mulai menyelesaikan.

**Terkait:** [Agile](#agile), [Backlog (Product Backlog)](#backlog-product-backlog), [Retrospective (Retrospektif)](#retrospective-retrospektif)

### SRS (Software Requirements Specification)

**SRS** adalah dokumen keluaran [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis), berisi kebutuhan fungsional dan nonfungsional yang disepakati.

Isinya menjelaskan apa yang harus dilakukan sistem, batasan yang berlaku, siapa penggunanya, dan kriteria yang membuat pekerjaan dianggap selesai. Fungsinya bukan administrasi, melainkan alat kesepakatan. Ketika klien berkata "ini bukan yang saya minta", SRS yang baik membuat perdebatan menjadi tentang isi dokumen, bukan tentang ingatan siapa pun.

Tapi SRS juga bukan dokumen keramat. Ia harus diperbarui ketika kenyataan berubah, atau setidaknya diberi catatan tentang perubahan yang disepakati. SRS yang sudah tidak sesuai kenyataan tetapi masih dijadikan acuan justru lebih berbahaya daripada tidak ada SRS.

**Terkait:** [Analisis Kebutuhan (Requirements Analysis)](#analisis-kebutuhan-requirements-analysis), [Kebutuhan Fungsional dan Nonfungsional](#kebutuhan-fungsional-dan-nonfungsional), [Acceptance Testing (Uji Penerimaan)](#acceptance-testing-uji-penerimaan)

### Struktur Data (Data Structure)

**Struktur data** dalam konteks ini adalah cara data disimpan dan diatur di dalam sistem, salah satu dari tiga unsur perangkat lunak.

Ini bukan mata kuliah struktur data yang membahas linked list dan pohon. Yang dimaksud adalah keputusan tentang bentuk data: riwayat pesanan disimpan sebagai tabel terpisah atau sebagai satu kolom teks panjang, nilai disimpan sebagai angka atau teks, dan apakah satu entitas dipecah menjadi beberapa tabel.

Pilihan itu terlihat kecil saat sistem masih berisi sepuluh baris. Setelah setahun, pilihan yang sama menentukan seberapa mudah laporan dibuat, seberapa cepat pencarian berjalan, dan seberapa sering data harus dibersihkan manual.

Struktur data yang salah akan tetap salah walaupun kodenya rapi. Seperti halnya [basis data](/posts/glosarium-pengantar-ti-part-5/#basis-data-database), bentuk yang tepat jauh lebih murah diperbaiki sebelum data terisi.

**Terkait:** [Dokumentasi (Documentation)](#dokumentasi-documentation), [Rekayasa Perangkat Lunak (Software Engineering)](#rekayasa-perangkat-lunak-software-engineering), [Desain Sistem (System Design)](#desain-sistem-system-design)

## U

### Uji Kelayakan (Feasibility Study)

**Uji kelayakan** adalah penilaian di tahap perencanaan tentang apakah sebuah proyek layak dijalankan, dilihat dari sisi teknis, ekonomi, dan operasional.

Kelayakan teknis menanyakan apakah tim mampu dan teknologinya tersedia. Kelayakan ekonomi menimbang apakah manfaatnya sepadan dengan biaya dan waktunya. Kelayakan operasional memeriksa apakah orang yang akan memakai sistemnya siap, termasuk kebiasaan dan kemampuan mereka.

Contoh yang sering terlewat: aplikasi canggih yang tidak akan dipakai karena stafnya sudah nyaman dengan cara lama dan tidak ada waktu untuk pelatihan. Secara teknis proyeknya berhasil, secara operasional gagal.

Karena itu, kelayakan bukan soal bisa atau tidak bisa dibuat, tetapi soal pantas atau tidak dikerjakan sekarang.

**Terkait:** [Perencanaan (Planning)](#perencanaan-planning), [Analisis Risiko (Risk Analysis)](#analisis-risiko-risk-analysis), [Penerapan (Deployment)](#penerapan-deployment)

### UML (Unified Modeling Language)

**UML** adalah bahasa notasi untuk menggambarkan desain sistem, dengan beberapa jenis diagram sesuai kebutuhan.

Materi menyebut tiga di antaranya. *Use case* menggambarkan siapa berinteraksi dengan sistem dan untuk tujuan apa. *Class* menggambarkan struktur data beserta hubungannya. *Sequence* menggambarkan urutan interaksi antar bagian dalam satu skenario.

Diagram-diagram itu berguna karena membuat orang bisa membicarakan hal yang sama. Pengguna membaca use case, programmer membaca class, dan keduanya bisa berdebat tentang hal yang konkret.

Tapi diagram bukan tujuan. Kalau diagramnya bagus dan tidak ada yang membacanya, ia cuma gambar. Nilainya muncul ketika diagram itu dipakai untuk mengambil keputusan desain sebelum kodenya ditulis.

**Terkait:** [Desain Sistem (System Design)](#desain-sistem-system-design), [SRS](#srs-software-requirements-specification), [Model Pengembangan (Development Model)](#model-pengembangan-development-model)

### Unit Testing

**Unit testing** adalah pengujian pada tingkat paling kecil, biasanya satu fungsi atau modul, dan dilakukan saat [implementasi](#implementasi-implementation).

Contohnya sederhana. Fungsi yang menghitung total belanja diuji dengan keranjang kosong, satu barang, banyak barang, dan diskon yang membuat totalnya nol. Kalau salah satu kasus gagal, kesalahannya bisa ditemukan dalam hitungan detik, bukan setelah aplikasi dirakit.

Di [V-Model](#v-model), unit testing dipasangkan dengan perancangan modul. Tesnya disiapkan bersamaan dengan rancangannya, bukan setelah kodenya selesai.

Unit testing bukan jaminan sistemnya benar, karena modul yang benar bisa tetap salah ketika digabungkan. Tapi tanpa unit testing, kesalahan yang sama harus dicari di seluruh sistem, dan itu jauh lebih mahal.

**Terkait:** [Pengujian (Testing)](#pengujian-testing), [Implementasi (Implementation)](#implementasi-implementation), [V-Model](#v-model)

## V

### V-Model

**V-Model** adalah model pengembangan bergaya Waterfall yang memasangkan setiap tahap pembangunan dengan pengujian yang memverifikasinya.

Bentuknya seperti huruf V. Sisi kiri menurun dari [analisis kebutuhan](#analisis-kebutuhan-requirements-analysis) ke [desain sistem](#desain-sistem-system-design), desain arsitektur, dan desain modul, lalu berhenti di titik terbawah yaitu penulisan kode. Sisi kanan naik kembali lewat [unit testing](#unit-testing), *integration testing*, *system testing*, dan [acceptance testing](#acceptance-testing-uji-penerimaan).

Pasangannya rapi. Analisis kebutuhan diperiksa acceptance testing, desain sistem diperiksa system testing, desain arsitektur diperiksa integration testing, dan desain modul diperiksa unit testing. Karena itu, tesnya sudah dirancang saat tahap yang diperiksanya masih berjalan.

Keuntungannya bukan pada kode yang lebih cepat selesai, tetapi pada kesalahan yang tertangkap lebih awal. Kekurangannya tetap sama seperti Waterfall: model ini lemah ketika kebutuhan berubah di tengah jalan.

**Terkait:** [Waterfall](#waterfall), [Pengujian (Testing)](#pengujian-testing), [Acceptance Testing (Uji Penerimaan)](#acceptance-testing-uji-penerimaan)

## W

### Waterfall

**Waterfall** adalah model pengembangan linier berurutan seperti air terjun. Setiap tahap diselesaikan sebelum tahap berikutnya dimulai. Model ini diperkenalkan Winston Royce pada 1970.

Tahapnya mengikuti [SDLC](#sdlc-software-development-life-cycle): analisis kebutuhan, desain sistem, implementasi, pengujian, penerapan, dan pemeliharaan. Kelebihannya struktur yang jelas dan dokumentasi yang lengkap. Kekurangannya kurang fleksibel ketika kebutuhan berubah.

Waterfall cocok untuk proyek yang kebutuhannya sudah pasti dan terdokumentasi, misalnya pengadaan pemerintah atau sistem di sektor yang diatur ketat. Di situasi seperti itu, urutan yang kaku justru menjadi kelebihan karena setiap keputusan tercatat dan bisa diperiksa.

Model ini sering dituding kuno. Padahal masalahnya bukan pada urutannya, tetapi pada situasi yang tidak mengizinkan urutan itu. Kalau kebutuhannya benar-benar sudah pasti, Waterfall masih masuk akal.

**Terkait:** [V-Model](#v-model), [SDLC](#sdlc-software-development-life-cycle), [Agile](#agile)

## Kesimpulan

Setelah membaca semua istilah tadi, rekayasa perangkat lunak terasa lebih dekat dengan pekerjaan sehari-hari daripada yang saya bayangkan.

Tujuh tahapnya bahkan terdengar masuk akal semua: rencanakan, pahami kebutuhan, rancang, bangun, uji, terapkan, rawat. Tidak ada yang aneh. Yang membedakan proyek yang berhasil dan yang tidak bukan pengetahuan tentang tahapnya, tetapi kesediaan melewatinya walaupun tenggatnya sudah dekat dan semua orang ingin segera melihat hasilnya.

Bagian model juga bukan soal mana yang paling modern. Waterfall, Agile, Spiral, dan DevOps semuanya memakai tahap yang sama. Yang berbeda adalah rute dan taruhannya. Waterfall cocok ketika kebutuhan sudah pasti dan perubahan mahal. Agile cocok ketika kebutuhan berubah dan umpan balik cepat lebih berharga daripada dokumen lengkap. Spiral cocok ketika risiko besar dan orang bersedia membayar lebih untuk mengelolanya. Memilih model adalah memilih risiko mana yang sanggup ditanggung.

Yang paling membekas bagi saya justru angka pemeliharaan, 60 sampai 80 persen. Angka itu membalik cara saya melihat proyek. Rilis bukan garis akhir. Rilis adalah awal dari bagian yang paling mahal, dan di situlah kualitas keputusan sebelumnya diuji. Kode yang jelas, dokumentasi yang jujur, dan desain yang sederhana bukan kerapian yang berlebihan, melainkan tabungan untuk tahap yang tidak pernah selesai itu.

Sebagai latihan kecil, coba buka satu aplikasi yang paling sering teman-teman pakai, lalu lihat tanggal pembaruan terakhirnya. Kalau aplikasi itu diperbarui hampir tiap bulan dengan perubahan kecil, kemungkinan besar ia tidak dibangun dengan Waterfall. Kalau ia sistem yang jarang berubah dan setiap perubahannya harus melalui banyak persetujuan, mungkin justru sebaliknya. Tidak ada jawaban yang pasti dari luar, tetapi menebaknya membuat istilah-istilah di atas berhenti menjadi hafalan.

Karena pada akhirnya, perangkat lunak yang baik bukan yang selesai paling cepat. Ia yang masih bisa dirawat orang lain dua tahun kemudian, oleh orang yang mungkin belum pernah bertemu penulisnya.

---
title: "Glosarium Pengantar TI Part 10: Kecerdasan Buatan"
date: 2026-11-29T15:50:00+07:00
draft: false
tags: ["Glosarium", "Teknologi Informasi", "Kecerdasan Buatan", "Artificial Intelligence", "Machine Learning", "Deep Learning", "Etika AI", "Privasi", "Tata Kelola AI"]
categories: ["Glosarium", "Teknologi"]
summary: "Glosarium istilah kecerdasan buatan, dari definisi dan empat pendekatannya sampai narrow dan general AI, tujuh gaya belajar machine learning, sembilan cabang, enam prinsip etika, empat risiko privasi, serta aturan seperti EU AI Act dan UU PDP."
ShowToc: true
TocOpen: false
series: []

cover:
    image: "cover.png"
    alt: "Diagram hub dan simpul: chip AI di tengah, dikelilingi ikon jaringan saraf, data, percakapan, etika, dan robotika"
    caption: ""
    relative: true
---

## Pendahuluan

Ponsel saya terbuka karena mengenali wajah saya. Saya tidak mengetik apa pun, tidak memasukkan pola, tidak memilih tombol. Kamera membaca susunan wajah, membandingkannya dengan data yang tersimpan, lalu memutuskan bahwa orang di depan layar memang pemiliknya.

Momen kecil itu berlangsung kurang dari satu detik dan sudah saya lakukan ribuan kali. Mungkin karena terlalu sering, saya jarang menganggapnya sebagai kecerdasan buatan. Padahal sepanjang hari perangkat saya melakukan hal serupa. Rekomendasi video memilih apa yang akan saya tonton berikutnya, papan ketik menebak kata yang sedang saya tulis, peta memilih rute yang paling masuk akal, penyaring surel membuang pesan yang mirip spam, dan chatbot kampus menjawab pertanyaan yang dulu harus ditanyakan ke petugas.

Semuanya disebut AI. Di iklan, di berita, dan di percakapan sehari-hari, kata itu dipakai untuk hampir semua hal yang terasa agak pintar. Kadang untuk kamera yang mempercantik foto, kadang untuk aplikasi yang menyusun jadwal, kadang untuk sekadar tombol yang menyarankan kata berikutnya.

Materi Pertemuan 15 membuka dengan satu permintaan yang sederhana dan cukup menantang: sebelum berdebat soal AI, sepakati dulu arti katanya.

Definisinya di materi cukup jelas. Kecerdasan buatan adalah cabang ilmu komputer yang membangun sistem untuk meniru kemampuan intelektual manusia, seperti berpikir, belajar, memecahkan masalah, memahami bahasa, dan membuat keputusan. Materi juga mengutip Russell dan Norvig: AI adalah studi tentang agen yang menerima persepsi dari lingkungannya lalu bertindak berdasarkan persepsi itu.

Dari dua rumusan itu, ada satu kata yang menurut saya paling penting, yaitu **bertindak**. AI bukan komputer yang sekadar pintar menghitung. AI adalah sistem yang menyerap keadaan di sekitarnya, memilih tindakan, lalu terus membaik dalam memilih. Kalkulator tidak melakukan itu. Ia menghitung dengan benar, tetapi tidak mengamati apa pun dan tidak mengubah caranya sendiri.

Sebelum menulis part ini, saya sempat menganggap AI sama dengan chatbot. Setelah membaca materinya, saya sadar cakupannya jauh lebih luas, sekaligus jauh lebih sempit dari yang saya bayangkan. Lebih luas karena ada sembilan cabang, tujuh gaya belajar, dan puluhan istilah lain di dalamnya. Lebih sempit karena hampir semua yang kita pakai hari ini masih narrow AI: hebat pada satu tugas, lalu tidak berguna untuk tugas lain.

Part ini juga menutup rangkaian glosarium yang saya tulis sepanjang semester. Kecerdasan buatan sebenarnya sudah beberapa kali mampir dengan sudut pandang berbeda. Di [part 1](/posts/glosarium-pengantar-ti-part-1/) ia muncul lewat GPU yang dipakai mempercepat machine learning dan NPU yang dibuat khusus untuk operasi jaringan saraf. Di [part 2](/posts/glosarium-pengantar-ti-part-2/#kecerdasan-buatan-ai) ia dibahas sekilas sebagai istilah umum. Di [part 3](/posts/glosarium-pengantar-ti-part-3/#ai--ml-engineer) ia muncul sebagai profesi, di [part 4](/posts/glosarium-pengantar-ti-part-4/#perubahan-teknologi) sebagai salah satu perubahan teknologi yang harus dihadapi organisasi, dan di [part 8](/posts/glosarium-pengantar-ti-part-8/) ia baru disebut sebagai topik yang menunggu di depan. Kali ini ia akhirnya jadi pusat cerita.

Ada satu hal yang membuat part ini berbeda dari part sebelumnya. Materi Pertemuan 15 bukan cuma soal teknologi. Separuh isinya membahas etika, privasi, dan aturan. Bagian itulah yang paling cepat berubah sejak materi disusun, jadi ada beberapa hal yang saya perbarui atau lengkapi dengan versi yang lebih baru. Misalnya EU AI Act yang sudah mulai berlaku, UU Pelindungan Data Pribadi yang masa transisi dua tahunnya sudah lewat meskipun aturan pelaksananya baru berlaku penuh pada 2027, dan model-model AI yang namanya berubah hampir setiap tahun. Versi barunya saya sebutkan langsung di entri yang bersangkutan, karena tulisan ini memang catatan pribadi, bukan makalah dengan daftar rujukan.

Sama seperti part sebelumnya, istilahnya saya susun menurut abjad supaya bisa dibaca dari mana saja. Istilah yang saling berkaitan saya tautkan, jadi teman-teman bisa mengikuti alurnya tanpa harus mencari manual.

### Mulai membaca dari mana?

Kalau bingung mau mulai dari mana, beberapa jalur ini mungkin bisa membantu:

- **Dari definisi ke dua kategorinya:** [kecerdasan buatan](#kecerdasan-buatan-artificial-intelligence) → [agen](#agen-agent) → [empat pendekatan AI](#empat-pendekatan-ai) → [narrow AI](#narrow-ai-ai-sempit) → [general AI](#general-ai-ai-umum).

- **Menelusuri sejarahnya:** [Turing test](#turing-test-uji-turing) → [Dartmouth Conference](#dartmouth-conference) → [sejarah AI](#sejarah-ai) → [AI Winter](#ai-winter) → [MYCIN](#mycin) → [Deep Blue](#deep-blue) → [deep learning](#deep-learning-pembelajaran-mendalam) → [AlphaGo](#alphago).

- **Mengenal sembilan cabangnya:** [machine learning](#machine-learning-pembelajaran-mesin) → [natural language processing](#natural-language-processing-pemrosesan-bahasa-alami) → [computer vision](#computer-vision-visi-komputer) → [speech recognition](#speech-recognition-pengenalan-ucapan) → [expert system](#expert-system-sistem-pakar) → [fuzzy logic](#fuzzy-logic-logika-fuzzy) → [neural networks](#neural-networks-jaringan-saraf-tiruan) → [evolutionary computation](#evolutionary-computation-komputasi-evolusioner) → [robotika](#robotika-robotics).

- **Tujuh cara mesin belajar:** [supervised learning](#supervised-learning-pembelajaran-terbimbing) → [unsupervised learning](#unsupervised-learning-pembelajaran-tanpa-pengawasan) → [semi-supervised learning](#semi-supervised-learning-pembelajaran-semiterbimbing) → [reinforcement learning](#reinforcement-learning-pembelajaran-penguatan) → [deep learning](#deep-learning-pembelajaran-mendalam) → [self-supervised learning](#self-supervised-learning-pembelajaran-swasupervisi) → [online learning](#online-learning-pembelajaran-daring). Setelah itu lanjut ke [overfitting](#overfitting), [inferensi](#inferensi-inference), [transformer](#transformer), [large language model](#large-language-model-model-bahasa-besar), dan [generative AI](#generative-ai-ai-generatif).

- **Menimbang etikanya:** [etika AI](#etika-ai-ai-ethics) → [keadilan](#keadilan-fairness) → [transparansi](#transparansi-transparency) → [akuntabilitas](#akuntabilitas-accountability) → [kebaikan](#kebaikan-beneficence) → [tidak merugikan](#tidak-merugikan-non-maleficence) → [berpusat pada manusia](#berpusat-pada-manusia-human-centered) → [bias](#bias).

- **Menjaga privasi:** [data pribadi](#data-pribadi-personal-data) → [penyalahgunaan data pribadi](#penyalahgunaan-data-pribadi-data-misuse) → [persetujuan](#persetujuan-consent) → [minimisasi data](#minimisasi-data-data-minimization) → [hak untuk dilupakan](#hak-untuk-dilupakan-right-to-be-forgotten) → [profiling](#profiling) → [kebocoran data](#kebocoran-data-data-breach) → [GDPR](#gdpr-general-data-protection-regulation) → [UU PDP](#uu-pdp).

- **Membaca aturannya:** [regulasi AI](#regulasi-ai-ai-regulation) → [tata kelola AI](#tata-kelola-ai-ai-governance) → [EU AI Act](#eu-ai-act) → [NIST AI RMF](#nist-ai-rmf) → [OECD AI Principles](#oecd-ai-principles) → [UNESCO](#unesco) → [Stranas KA](#stranas-ka) → [Rencana Etika AI Nasional](#rencana-etika-ai-nasional).

## Isi

## A

### Agen (Agent)

**Agen** adalah sistem yang menerima persepsi dari lingkungannya lalu memilih tindakan berdasarkan persepsi tersebut.

Definisi ini yang dipakai Russell dan Norvig, dan menurut saya justru bagian paling penting dari seluruh materi. Perhatikan bahwa tidak ada kata "pintar" di dalamnya. Yang ada hanya dua hal: masukan dari luar, lalu keputusan untuk bertindak.

Kalkulator tidak memenuhi syarat itu. Ia menerima angka yang kita tekan, menghitung, lalu menampilkan hasil. Tidak ada lingkungan yang diamati, tidak ada pilihan tindakan, dan tidak ada penyesuaian cara kerja. Sistem rekomendasi memenuhi syarat itu. Ia mengamati apa yang kita tonton, berapa lama, lalu memilih apa yang akan ditampilkan berikutnya. Pilihannya bisa salah, dan kesalahan itu masuk sebagai bahan perbaikan.

Istilah **agen rasional** dipakai ketika pilihannya diarahkan untuk mencapai tujuan dengan sebaik mungkin berdasarkan apa yang diketahui sistem. Rasional di sini bukan soal benar atau salah secara moral, tetapi soal seberapa baik pilihan itu mendekati tujuan yang sudah ditetapkan.

Beberapa tahun terakhir, istilah **AI agent** dipakai untuk program yang bisa menjalankan beberapa langkah tanpa disuruh di setiap langkah. Ia membaca surel, mencari data, menyusun ringkasan, lalu menyerahkan hasilnya. Sama seperti agen lain, ia tetap mengamati dan memilih. Bedanya, ruang tindakan yang boleh diambil jauh lebih luas, dan itu sekaligus alasan ia lebih berisiko.

**Terkait:** [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence), [Empat Pendekatan AI](#empat-pendekatan-ai), [Narrow AI](#narrow-ai-ai-sempit), [Reinforcement Learning](#reinforcement-learning-pembelajaran-penguatan)

### AI Winter

**AI Winter** adalah periode ketika minat, dana, dan kepercayaan terhadap AI menurun tajam karena janji penelitiannya tidak terpenuhi.

Materi menyebut AI Winter pertama pada akhir 1970-an. Ada juga musim dingin kedua pada akhir 1980-an sampai awal 1990-an, ketika sistem pakar yang mahal mulai gagal memenuhi harapan. Dua-duanya terjadi karena pola yang sama: harapan naik lebih cepat daripada kemampuan teknologi saat itu.

Yang membuat AI Winter menarik bukan kejatuhannya, tetapi penyebabnya. Gagasannya tidak salah. Komputer pada 1970-an terlalu lambat dan terlalu kecil untuk menampung data yang dibutuhkan, sementara alat untuk mengumpulkan data belum ada. Ketika batas itu hilang pada 2010-an, gagasan yang sama tiba-tiba bekerja.

Pola ledakan harapan, kekecewaan, lalu pembangunan ulang ini masih berulang. Saya menulis bagian ini ketika hampir setiap minggu ada pengumuman model baru, dan tidak semuanya akan bertahan. Siklusnya sekarang lebih cepat dan taruhannya lebih besar, karena AI sudah masuk ke keputusan yang menyangkut orang banyak.

**Terkait:** [Sejarah AI](#sejarah-ai), [Deep Learning](#deep-learning-pembelajaran-mendalam), [General AI](#general-ai-ai-umum), [Expert System](#expert-system-sistem-pakar)

### Akuntabilitas (Accountability)

**Akuntabilitas** adalah prinsip bahwa pengembang dan pengguna sistem AI bertanggung jawab atas dampak sosial, ekonomi, dan hukum dari sistem yang mereka buat dan pakai.

Kedengarannya sederhana sampai kita bertanya siapa yang sebenarnya bertanggung jawab. Sebuah model dilatih oleh satu perusahaan, memakai data dari banyak sumber, dijalankan di platform lain, lalu dipakai oleh organisasi ketiga untuk menilai orang. Kalau keputusannya merugikan, siapa yang menjawab?

Materi menempatkan akuntabilitas sebagai salah satu dari enam prinsip etika global. Yang diminta bukan hanya tanggung jawab moral, tetapi juga jalur yang bisa ditelusuri. Ada dokumentasi tentang data yang dipakai, ada catatan tentang keputusan yang diambil, dan ada pihak yang bisa dihubungi ketika hasilnya dipersoalkan.

Bentuk paling sederhananya terlihat di keputusan yang menolak orang. Kalau sebuah AI menolak pengajuan pinjaman, pengguna berhak tahu alasan penolakan itu cukup jelas untuk dipahami manusia. Kalau jawabannya hanya "sistem yang memutuskan", maka tidak ada yang bisa dimintai pertanggungjawaban, dan itu justru masalah yang lebih besar daripada penolakannya.

**Terkait:** [Etika AI](#etika-ai-ai-ethics), [Transparansi](#transparansi-transparency), [Regulasi AI](#regulasi-ai-ai-regulation), [XAI](#xai-explainable-ai)

### AlphaGo

**AlphaGo** adalah program dari DeepMind yang mengalahkan Lee Sedol, salah satu pemain Go terbaik dunia, pada 2016.

Go adalah permainan yang jauh lebih sulit dihitung daripada catur. Jumlah kemungkinan langkahnya luar biasa besar, sehingga cara Deep Blue tidak cukup. AlphaGo memakai jaringan saraf untuk menilai posisi dan reinforcement learning untuk mengasah kemampuannya, awalnya dari ribuan permainan manusia, lalu dengan bermain melawan dirinya sendiri.

Materi menyebut AlphaGo sebagai tonggak era deep learning, bersama AlexNet pada 2012. Bagi publik, kemenangan itu mengubah cara orang membicarakan AI. Sebelumnya AI terdengar seperti urusan laboratorium. Setelah 2016, pertanyaannya berubah menjadi "kapan mesin bisa melakukan pekerjaan saya?"

Padahal AlphaGo tetap narrow AI. Ia hebat luar biasa di satu permainan, dan tidak bisa memindahkan kemampuannya ke bidang lain. Versi berikutnya, AlphaGo Zero, bahkan belajar tanpa contoh dari manusia, hanya dari aturan permainan dan hasil menang kalah. Menarik, tetapi tetap sama sempitnya.

**Terkait:** [Reinforcement Learning](#reinforcement-learning-pembelajaran-penguatan), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [Narrow AI](#narrow-ai-ai-sempit)

## B

### Berpusat pada Manusia (Human-Centered)

**Berpusat pada manusia** adalah prinsip bahwa AI dibangun dengan martabat, kebebasan, dan hak asasi manusia sebagai prioritas utama, bukan pertimbangan yang ditambahkan belakangan.

Bedanya dengan "ramah pengguna" cukup jauh. Ramah pengguna berarti tombolnya mudah ditekan dan alurnya tidak membingungkan. Berpusat pada manusia berarti pertanyaannya lebih awal: apakah sistem ini pantas dipakai sejak awal, siapa yang mendapat manfaat, dan siapa yang menanggung risikonya.

Contoh yang dekat dengan kampus: aplikasi absensi berbasis pengenalan wajah. Dari sisi pengelola, alat itu menghemat waktu dan mengurangi titip absen. Dari sisi mahasiswa, ada wajah yang dipindai setiap hari, ada data biometrik yang disimpan, dan belum tentu ada pilihan untuk menolak. Manfaat dan risikonya tidak jatuh pada orang yang sama.

Materi menempatkan prinsip ini sebagai penutup enam prinsip etika global. Letaknya di akhir, tetapi fungsinya seperti atap. Prinsip lain menjaga agar sistem bekerja adil dan terbuka. Prinsip ini menjaga agar tujuannya tidak bergeser dari manusia ke efisiensi.

**Terkait:** [Etika AI](#etika-ai-ai-ethics), [Kebaikan](#kebaikan-beneficence), [Tidak Merugikan](#tidak-merugikan-non-maleficence), [Privasi](#privasi-privacy)

### Bias

**Bias** adalah kecenderungan keliru yang dipelajari sistem dari data, sehingga keputusannya tidak adil bagi kelompok tertentu.

Bias bukan kesalahan ketik di kode. Bias biasanya masuk lewat data, dan data berasal dari dunia yang sudah timpang. Sistem rekrutmen yang dilatih dari riwayat perusahaan yang selama puluhan tahun lebih banyak menerima satu kelompok akan belajar bahwa pola kelompok itu yang "berhasil". Modelnya bekerja dengan benar secara teknis, tetapi hasilnya mengulang ketimpangan lama dengan kecepatan komputer.

Materi menekankan satu hal yang sering terlewat: bias sudah hidup di dalam data jauh sebelum sampai ke model. Karena itu, membersihkan data tidak otomatis menghapus bias. Menghapus kolom nama dan jenis kelamin juga tidak cukup, karena model bisa menemukan pengganti dari kolom lain, misalnya kode pos atau jenis pekerjaan.

Yang lebih sulit diakui, keputusan tentang apa yang dianggap berhasil juga mengandung nilai. Kalau sistem diukur hanya dari akurasi terhadap data lama, ia akan belajar meniru keputusan lama. Jadi pertanyaan soal bias tidak berhenti di "datanya bersih tidak", tetapi berlanjut ke "siapa yang menentukan ukuran keberhasilan ini".

**Terkait:** [Keadilan](#keadilan-fairness), [Etika AI](#etika-ai-ai-ethics), [Machine Learning](#machine-learning-pembelajaran-mesin), [Data Pribadi](#data-pribadi-personal-data)

## C

### Chatbot

**Chatbot** adalah program yang berinteraksi dengan pengguna melalui percakapan, baik dalam bentuk teks maupun suara.

Materi menyebut chatbot sebagai contoh narrow AI dan hasil kerja natural language processing. Deskripsi itu masih benar, tetapi bentuknya sudah berubah cukup jauh. Chatbot lama bekerja dengan aturan: mencocokkan kata kunci, lalu memilih jawaban dari daftar yang sudah disiapkan. Kalau pertanyaannya sedikit berbeda, jawabannya bisa meleset atau tidak ada.

Chatbot sekarang sering dibangun di atas large language model. Ia tidak memilih jawaban dari daftar, tetapi menyusun kalimat baru berdasarkan pola bahasa yang dipelajari dari data dalam jumlah besar. Kemampuannya jauh lebih lentur, termasuk menjawab pertanyaan yang tidak pernah disiapkan pembuatnya.

Perubahan itu membawa masalah baru. Chatbot berbasis aturan salah karena tidak tahu jawabannya. Chatbot berbasis model bisa salah sambil tetap terdengar meyakinkan. Bagi pengguna, dua jenis kesalahan itu terasa berbeda, dan yang kedua lebih berbahaya karena sulit dibedakan dari jawaban yang benar.

**Terkait:** [Natural Language Processing](#natural-language-processing-pemrosesan-bahasa-alami), [Large Language Model](#large-language-model-model-bahasa-besar), [Hallucination](#hallucination-halusinasi), [Narrow AI](#narrow-ai-ai-sempit)

### CNN (Convolutional Neural Network)

**CNN** adalah jenis jaringan saraf yang dirancang khusus untuk membaca data berbentuk grid, terutama gambar.

Cara kerjanya bisa dibayangkan seperti kaca pembesar yang bergeser di atas gambar. Bagian kecil gambar diperiksa satu per satu untuk menemukan pola sederhana seperti garis dan sudut. Lapisan berikutnya menggabungkan pola-pola itu menjadi bentuk yang lebih rumit, misalnya mata, roda, atau huruf. Lapisan paling akhir menyimpulkan apa yang ada di gambar.

Yang membuat CNN penting adalah gagasan bahwa pola visual bisa dikenali di mana saja dalam gambar. Mata kucing tetap mata kucing, baik di kiri atas maupun di kanan bawah. Sebelum pendekatan ini populer, model harus mempelajari posisi setiap pola satu per satu, dan itu tidak efisien.

Materi menyebut CNN sebagai salah satu arsitektur dalam deep learning. Penggunaannya luas: pengenalan wajah, deteksi objek, pemindaian dokumen, sampai pemeriksaan citra medis. Batasnya juga nyata. Model yang dilatih dengan foto berkualitas baik bisa kesulitan pada gambar gelap, buram, atau sudut yang tidak biasa, dan kesulitan itu tidak selalu terlihat sebagai error.

**Terkait:** [Computer Vision](#computer-vision-visi-komputer), [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Overfitting](#overfitting)

### Computer Vision (Visi Komputer)

**Computer vision** adalah cabang AI yang membuat komputer mampu menafsirkan dunia visual, seperti gambar, video, wajah, dan tulisan.

Materi menyebut beberapa penerapannya: deteksi wajah di CCTV, diagnosis citra CT dan MRI, serta parkir otomatis. Ketiganya bekerja dengan prinsip yang sama. Gambar diubah menjadi angka, model mencari pola, lalu hasilnya diterjemahkan menjadi keputusan seperti "ada wajah", "ada tumor", atau "ada mobil".

Perubahan besar di cabang ini terjadi setelah deep learning. Sebelumnya, orang harus menentukan sendiri ciri apa yang penting, misalnya bentuk tepi atau warna. Sekarang model menemukan cirinya sendiri dari data, dan itu membuat kualitasnya melonjak pada tugas seperti pengenalan wajah dan klasifikasi gambar.

Namun visi komputer bukan mata yang selalu benar. Model bisa gagal pada kondisi yang jarang ada di data latih, dan kegagalannya sering tidak terlihat oleh manusia yang mengawasi. Sistem yang membaca plat nomor di gerbang parkir bisa bekerja berbulan-bulan, lalu tiba-tiba salah membaca karena hujan dan bayangan. Karena itu, sistem visual yang dipakai di dunia nyata biasanya tetap menyiapkan jalur pemeriksaan manusia.

**Terkait:** [CNN](#cnn-convolutional-neural-network), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Bias](#bias), [Robotika](#robotika-robotics)

## D

### Dartmouth Conference

**Dartmouth Conference** adalah lokakarya musim panas pada 1956 di Dartmouth College yang dianggap sebagai titik lahir kecerdasan buatan sebagai bidang penelitian formal.

Istilah *Artificial Intelligence* yang diusulkan John McCarthy dalam proposal lokakarya setahun sebelumnya dipakai sebagai nama bidang di forum itu. Sebelumnya, pada 1950, Alan Turing sudah mengajukan pertanyaannya tentang apakah mesin bisa berpikir. Dartmouth mengubah pertanyaan itu menjadi program penelitian: ada nama bidangnya, ada peneliti yang berkumpul, dan ada anggapan bahwa masalahnya bisa diselesaikan dalam satu generasi.

Anggapan terakhir itulah yang keliru. Para pendirinya optimistis bahwa dalam beberapa puluh tahun mesin akan mampu melakukan hampir semua hal yang bisa dilakukan manusia. Kenyataannya butuh tujuh puluh tahun, dua AI Winter, dan beberapa terobosan perangkat keras sebelum sebagian harapan itu terlihat masuk akal.

Materi menempatkan Dartmouth sebagai peristiwa kedua setelah Turing. Yang pertama merumuskan pertanyaan, yang kedua memberi bidangnya nama dan komunitas. Tanpa pertemuan itu, istilah AI mungkin tetap jadi kalimat penutup di makalah, bukan cabang ilmu yang punya konferensi sendiri.

**Terkait:** [Turing Test](#turing-test-uji-turing), [Sejarah AI](#sejarah-ai), [AI Winter](#ai-winter), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence)

### Data Pribadi (Personal Data)

**Data pribadi** adalah informasi yang bisa dikaitkan dengan orang tertentu, baik secara langsung maupun tidak langsung.

Nama, nomor induk, alamat, dan nomor telepon jelas termasuk data pribadi. Tetapi data yang tampak tidak berbahaya juga bisa mengarah ke orang yang sama. Riwayat lokasi, pola belanja, jenis perangkat yang dipakai, jam aktif, sampai cara mengetik bisa dipakai untuk mengenali seseorang meski namanya tidak pernah tercatat.

AI bekerja dari data, dan sebagian besar data itu berasal dari perilaku kita. Materi membahas empat risiko privasi yang muncul dari ketergantungan ini. Penyalahgunaan data pribadi, kebocoran data, profiling, dan kurangnya transparansi punya bentuk yang berbeda, tetapi bermuara pada satu hal yang sama: pengguna tidak pernah benar-benar tahu apa yang terjadi pada datanya. Masing-masing saya bahas di entri lain.

Di Indonesia, definisi dan kewajiban seputar data pribadi diatur dalam UU Pelindungan Data Pribadi. Di Uni Eropa, aturan serupa ada di GDPR. Keduanya tidak melarang pengumpulan data, tetapi memberi syarat: harus ada dasar yang sah, tujuannya jelas, dan pemilik data punya hak atas datanya.

**Terkait:** [Privasi](#privasi-privacy), [Penyalahgunaan Data Pribadi](#penyalahgunaan-data-pribadi-data-misuse), [Persetujuan](#persetujuan-consent), [Profiling](#profiling), [UU PDP](#uu-pdp), [GDPR](#gdpr-general-data-protection-regulation)

### Deep Blue

**Deep Blue** adalah komputer catur buatan IBM yang mengalahkan Garry Kasparov, juara dunia catur saat itu, pada 1997.

Materi menyebutnya sebagai salah satu tonggak era kebangkitan AI modern. Kemenangannya mengubah cara publik memandang mesin. Sebelumnya, catur dianggap permainan yang sepenuhnya butuh kecerdasan manusia. Setelah 1997, anggapan itu tidak lagi aman.

Cara Deep Blue bekerja berbeda dari AI modern yang kita kenal. Ia tidak belajar dari jutaan permainan seperti model sekarang. Ia menghitung langkah dengan sangat cepat dan menilai posisi dengan fungsi yang dirancang manusia. Kekuatannya ada di kecepatan pencarian, bukan di kemampuan belajar.

Perbedaan itu penting karena menjelaskan mengapa Deep Blue tidak dianggap langkah menuju general AI. Ia hebat pada satu tugas dengan aturan yang jelas, dan tidak membawa kemampuan apa pun ke luar papan catur. Pertanyaan yang muncul saat itu, apakah ini kecerdasan atau sekadar pencarian cepat, masih relevan ketika kita membaca kemampuan model bahasa hari ini.

**Terkait:** [AlphaGo](#alphago), [Sejarah AI](#sejarah-ai), [Agen](#agen-agent), [Machine Learning](#machine-learning-pembelajaran-mesin)

### Deep Learning (Pembelajaran Mendalam)

**Deep learning** adalah pendekatan machine learning yang memakai jaringan saraf berlapis untuk mempelajari pola rumit dari data berukuran besar, seperti gambar, teks, dan suara.

Kata "deep" bukan istilah pemasaran. Ia merujuk pada banyaknya lapisan di dalam jaringan. Lapisan pertama menangkap pola sederhana, lapisan berikutnya menggabungkan pola itu menjadi sesuatu yang lebih abstrak, dan lapisan terakhir menghasilkan keputusan. Pada pengenalan wajah, lapisan awal mungkin belajar tepi dan bayangan, lapisan tengah belajar bentuk mata dan hidung, lalu lapisan akhir belajar susunan wajah secara keseluruhan.

Materi menempatkan deep learning di era 2010-an, dengan AlexNet pada 2012 dan AlphaGo pada 2016 sebagai tonggak. Ledakan itu bukan karena gagasannya baru. Jaringan saraf sudah dibahas sejak puluhan tahun sebelumnya. Yang baru adalah tiga bahan yang akhirnya tersedia sekaligus: data dalam jumlah besar, daya komputasi dari GPU, dan algoritma yang lebih baik.

Harganya juga jelas. Model deep learning sulit dijelaskan, mahal dilatih, dan sangat bergantung pada kualitas data. Ia bisa menemukan pola yang tidak terlihat manusia, tetapi juga bisa mempelajari pola yang seharusnya tidak dipelajari, termasuk bias yang ada di data latih.

**Terkait:** [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [CNN](#cnn-convolutional-neural-network), [Transformer](#transformer), [Machine Learning](#machine-learning-pembelajaran-mesin), [GPU (part 1)](/posts/glosarium-pengantar-ti-part-1/#gpu-graphics-processing-unit)

### Deepfake

**Deepfake** adalah gambar, video, atau audio palsu yang dibuat dengan model generatif untuk menampilkan seseorang melakukan atau mengatakan sesuatu yang tidak pernah terjadi.

Materi Pertemuan 15 tidak menyebut istilah ini, tetapi ia adalah akibat langsung dari generative AI yang dibahas di sana. Sebelum model generatif, membuat video palsu yang meyakinkan butuh tim editor dan berhari-hari kerja. Sekarang prosesnya bisa selesai dalam hitungan menit dengan satu gambar wajah sebagai contoh.

Kerugiannya bermacam-macam. Ada penipuan yang memakai suara kerabat untuk meminta uang. Ada pemerasan dengan video palsu. Ada manipulasi politik menjelang pemilu. Ada juga dampak yang lebih halus, yaitu ketika orang berhenti percaya pada video asli karena video palsu sudah terlalu mudah dibuat.

Beberapa aturan sudah mulai menjawab masalah ini. EU AI Act mewajibkan konten sintetis diberi penanda yang jelas. Tiongkok sudah punya aturan penandaan konten AI generatif. Di Indonesia, UU ITE bisa dipakai untuk kasus pemalsuan dan pencemaran nama baik, sementara UU PDP mengatur penggunaan data pribadi seperti wajah dan suara. Aturannya ada, tetapi penegakannya tetap bergantung pada kemampuan membuktikan bahwa konten itu palsu.

**Terkait:** [Generative AI](#generative-ai-ai-generatif), [Hallucination](#hallucination-halusinasi), [Etika AI](#etika-ai-ai-ethics), [Tata Kelola AI](#tata-kelola-ai-ai-governance)

## E

### Empat Pendekatan AI

**Empat pendekatan AI** adalah cara mengelompokkan proyek kecerdasan buatan berdasarkan tujuan yang dikejar. Poole, Mackworth, dan Goebel membaginya menjadi empat: berpikir seperti manusia, bertindak seperti manusia, berpikir secara rasional, dan bertindak secara rasional.

Dua pendekatan pertama mengejar kemiripan dengan manusia. **Berpikir seperti manusia** berarti memodelkan proses penalaran yang benar-benar terjadi di pikiran manusia, lalu menirukannya di mesin. **Bertindak seperti manusia** berarti membuat mesin berperilaku seperti orang, sampai pengamat tidak bisa membedakannya. Uji Turing termasuk kelompok kedua ini, karena yang diuji adalah perilaku yang terlihat, bukan isi kepala mesin.

Dua pendekatan berikutnya mengejar kebenaran. **Berpikir secara rasional** berarti bernalar mengikuti hukum logika dan sampai pada kesimpulan yang bisa dibuktikan. **Bertindak secara rasional** berarti memilih tindakan terbaik untuk mencapai tujuan berdasarkan apa yang diketahui sistem. Kelompok terakhir inilah yang menjadi sasaran kebanyakan AI hari ini.

Perbedaan itu penting karena menjelaskan dua hal yang sering dicampur. Manusia bisa saja tidak rasional, sedangkan agen rasional tidak boleh. Jadi "seperti manusia" dan "rasional" bukan tujuan yang sama. Ketika sebuah model menjawab dengan yakin padahal salah, ia sedang gagal di pendekatan keempat, bukan sedang berhasil meniru manusia.

**Terkait:** [Agen](#agen-agent), [Turing Test](#turing-test-uji-turing), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence), [General AI](#general-ai-ai-umum)

### Etika AI (AI Ethics)

**Etika AI** adalah seperangkat prinsip moral yang mengatur bagaimana AI dikembangkan, digunakan, dan diawasi agar tetap selaras dengan kepentingan manusia.

Materi menyebut dua rujukan besar: OECD pada 2019 dan UNESCO pada 2021. Keduanya merumuskan prinsip yang mirip, yaitu keadilan, transparansi, akuntabilitas, kebaikan, tidak merugikan, dan berpusat pada manusia. Enam prinsip itu saya bahas satu per satu di entri lain, karena masing-masing punya masalah praktis yang berbeda.

Yang perlu diingat, etika bukan pelengkap di akhir proyek. Materi menempatkannya tepat setelah bagian tentang manfaat AI, seolah memberi jeda untuk bertanya: manfaat ini dibayar dengan apa, dan oleh siapa? Setiap keuntungan biasanya punya ongkos yang jatuh pada orang lain, sering orang yang tidak pernah dimintai pendapat.

Etika juga belum tentu sama dengan hukum. Prinsip OECD dan rekomendasi UNESCO bersifat sukarela, tidak bisa dipakai untuk menuntut perusahaan. Perkembangan terbaru menambah satu lapisan: prinsip OECD diperbarui pada 2024 untuk menjawab model general-purpose, misinformasi sintetis, dan integritas informasi. Artinya, etika juga harus diperbarui ketika bentuk teknologinya berubah.

**Terkait:** [Keadilan](#keadilan-fairness), [Transparansi](#transparansi-transparency), [Akuntabilitas](#akuntabilitas-accountability), [Kebaikan](#kebaikan-beneficence), [Tidak Merugikan](#tidak-merugikan-non-maleficence), [Berpusat pada Manusia](#berpusat-pada-manusia-human-centered)

### EU AI Act

**EU AI Act** adalah undang-undang Uni Eropa tentang kecerdasan buatan, dengan nama resmi Regulation (EU) 2024/1689.

Cara mengaturnya berbeda dari kebanyakan undang-undang lain. AI Act tidak melarang atau mengizinkan AI secara umum, tetapi mengelompokkan sistem berdasarkan tingkat risikonya. Ada risiko yang tidak dapat diterima dan praktiknya dilarang, ada risiko tinggi dengan kewajiban uji kepatuhan yang ketat, ada risiko terbatas dengan kewajiban transparansi, dan ada risiko minimal yang tidak mendapat kewajiban tambahan.

AI Act diadopsi pada Juni 2024 dan mulai berlaku pada 1 Agustus 2024. Penerapannya bertahap, bukan serentak. Larangan untuk praktik tertentu mulai berlaku pada Februari 2025. Kewajiban untuk penyedia model general-purpose mulai berlaku pada Agustus 2025. Kewajiban umum dan aturan transparansi mulai berlaku pada Agustus 2026, sementara sistem berisiko tinggi mendapat tenggat lebih panjang, sampai 2027 untuk sebagian kategori, dan 2028 untuk kategori lain.

Ada satu pembaruan yang perlu disebut karena materi lama tidak memuatnya. Pada 2026, Uni Eropa mengesahkan paket penyederhanaan (digital omnibus) yang menunda sebagian kewajiban untuk sistem berisiko tinggi. Isi kewajibannya tidak dihapus, hanya waktunya yang digeser. Ini contoh yang bagus untuk melihat bahwa regulasi AI bukan dokumen sekali jadi. Ia bergerak bersama teknologi dan keluhan industri.

AI Act juga punya jangkauan di luar Uni Eropa. Kalau sistem dipakai di sana atau keluarannya dipakai di sana, aturannya bisa berlaku meskipun perusahaannya berada di negara lain. Bagi pengembang di Indonesia, ini alasan praktis untuk membaca aturan tersebut, bukan hanya urusan politik negara jauh.

**Terkait:** [Regulasi AI](#regulasi-ai-ai-regulation), [Tata Kelola AI](#tata-kelola-ai-ai-governance), [Etika AI](#etika-ai-ai-ethics), [Transparansi](#transparansi-transparency)

### Evolutionary Computation (Komputasi Evolusioner)

**Evolutionary computation** adalah cabang AI yang mencari solusi dengan meniru cara kerja seleksi alam, memakai seleksi, mutasi, dan crossover.

Caranya bisa dibayangkan seperti peternakan solusi. Sistem membuat banyak calon jawaban sekaligus, menilai mana yang paling baik, lalu menggabungkan bagian-bagian terbaik dari beberapa calon untuk membentuk calon baru. Proses itu diulang berkali-kali sampai hasilnya cukup memuaskan.

Materi menyebut penerapannya pada optimasi rute transportasi, desain jaringan, dan perencanaan logistik. Semua masalah itu punya satu ciri yang sama: jumlah kemungkinan solusinya terlalu besar untuk diperiksa satu per satu, tetapi tidak semua kombinasi perlu dicoba.

Yang menarik, pendekatan ini tidak selalu membutuhkan data latih. Ia bekerja dari aturan penilaian yang kita tentukan sendiri. Jadi ia lebih dekat ke pencarian daripada ke pembelajaran. Beberapa peneliti menggunakannya untuk mencari arsitektur jaringan saraf yang baik, dan di situ ia bertemu lagi dengan deep learning.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [Robotika](#robotika-robotics), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence)

### Expert System (Sistem Pakar)

**Expert system** adalah sistem AI yang meniru kemampuan pakar manusia dengan memakai basis pengetahuan dan aturan logika.

Di dalamnya ada dua bagian utama. Basis pengetahuan menyimpan fakta dan aturan yang ditulis oleh pakar, misalnya "jika pasien demam dan ada ruam, maka pertimbangkan campak". Mesin inferensi memakai aturan itu untuk menarik kesimpulan dari gejala yang dimasukkan pengguna.

Materi menyebut contoh MYCIN, sistem yang membantu mendiagnosis infeksi bakteri pada 1970-an. Pada 1980-an, sistem pakar dianggap masa depan AI. Perusahaan membangunnya untuk diagnosis penyakit, analisis kerusakan mesin, sampai rekomendasi investasi.

Masalahnya muncul ketika dunia nyata tidak sesuai dengan aturan yang ditulis. Pakar tahu kapan aturan itu tidak berlaku, tetapi sistem pakar tidak. Menambah aturan baru juga tidak selalu mudah, karena aturan lama bisa saling bertabrakan. Itulah salah satu sebab AI Winter kedua pada akhir 1980-an.

Sistem pakar tidak hilang. Ia hidup lagi dalam bentuk sistem berbasis aturan yang dipakai di alur kerja, misalnya penentuan kelayakan kredit atau pemeriksaan berkas. Bedanya, sistem sekarang biasanya menggabungkan aturan yang ditulis manusia dengan model yang belajar dari data.

**Terkait:** [MYCIN](#mycin), [AI Winter](#ai-winter), [Sejarah AI](#sejarah-ai), [Machine Learning](#machine-learning-pembelajaran-mesin)

## F

### Foundation Model (Model Fondasi)

**Foundation model** adalah model besar yang dilatih secara luas pada data umum, lalu bisa diadaptasi untuk banyak tugas turunan.

Istilah ini muncul untuk membedakannya dari model yang dilatih khusus untuk satu pekerjaan. Model pendeteksi spam hanya bisa mendeteksi spam. Model fondasi dilatih untuk memahami pola bahasa secara umum, lalu bisa dipakai untuk meringkas, menerjemahkan, menjawab pertanyaan, menulis kode, atau menjadi dasar chatbot.

Contoh yang paling sering disebut adalah keluarga GPT, Gemini, Claude, dan Llama. Sebagian model fondasi terbuka bobotnya sehingga bisa dijalankan sendiri, sebagian hanya bisa dipakai lewat layanan. Perbedaan itu penting untuk organisasi yang tidak ingin seluruh datanya keluar dari kendali mereka.

Ada harga yang menyertai istilah "fondasi". Model seperti ini sangat mahal dibuat, sehingga hanya sedikit organisasi yang mampu melatihnya dari nol. Akibatnya, banyak produk AI di atasnya sebenarnya adalah lapisan tipis di atas model milik perusahaan lain. Itu bukan kesalahan, tetapi perlu disadari ketika membahas ketergantungan dan tata kelola.

Materi membahas GPT, DALL-E, dan Stable Diffusion sebagai contoh era generative AI. Dalam beberapa tahun, istilah yang lebih umum untuk kelas model di belakangnya adalah foundation model, dan beberapa di antaranya sudah beberapa kali berganti versi.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [GPT](#gpt-generative-pre-trained-transformer), [Generative AI](#generative-ai-ai-generatif), [Multimodal](#multimodal-multimodalitas)

### Fuzzy Logic (Logika Fuzzy)

**Fuzzy logic** adalah cara mengambil keputusan dalam keadaan tidak pasti, dengan nilai yang tidak hanya benar atau salah, tetapi berada di antaranya.

Logika biasa bekerja dengan dua nilai: benar atau salah. Logika fuzzy memakai derajat, misalnya suhu ruangan bisa "agak panas" dengan nilai 0,7 dan "sangat panas" dengan nilai 0,3. Dari derajat itu, sistem menghitung keputusan yang lebih halus, bukan menyalakan atau mematikan sesuatu secara mendadak.

Materi menyebut penerapannya pada AC otomatis, pengatur kecepatan mobil, dan energi rumah pintar. Contoh yang paling mudah dibayangkan adalah AC yang tidak hanya menyalakan kompresor saat suhu melewati satu angka, tetapi menyesuaikan kekuatan pendinginan secara bertahap.

Pendekatan ini sudah lama dipakai di sistem kendali, jauh sebelum AI generatif menjadi populer. Ia bukan model yang belajar dari data, melainkan aturan yang dirancang manusia dengan variabel yang tidak tegas. Karena itu, ia lebih mudah dijelaskan daripada jaringan saraf, tetapi juga lebih terbatas pada masalah yang aturannya bisa dirumuskan.

**Terkait:** [Expert System](#expert-system-sistem-pakar), [Robotika](#robotika-robotics), [Machine Learning](#machine-learning-pembelajaran-mesin), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence)

## G

### GDPR (General Data Protection Regulation)

**GDPR** adalah aturan perlindungan data pribadi Uni Eropa yang berlaku sejak 25 Mei 2018 dan menjadi salah satu tolok ukur hukum serupa di banyak negara.

Di dalamnya ada tiga prinsip yang dibahas materi. **Persetujuan** berarti setiap penggunaan data pribadi harus bersandar pada izin yang jelas dari pemiliknya. **Minimisasi data** berarti hanya data yang relevan dan benar-benar diperlukan yang boleh dikumpulkan. **Hak untuk dilupakan** berarti orang berhak meminta datanya dihapus dari sistem digital.

GDPR berlaku untuk organisasi di luar Uni Eropa jika mereka memproses data orang yang berada di sana. Karena itu, banyak situs di seluruh dunia menampilkan pengaturan cookie dan formulir persetujuan yang sama, meskipun penggunanya tidak tinggal di Eropa. Aturan satu kawasan menyebar ke kebiasaan global.

Sanksinya berat. Pelanggaran tertentu bisa dikenai denda sampai puluhan juta euro atau persentase dari omzet tahunan global, mana yang lebih besar. Angka itu yang membuat perusahaan besar tiba-tiba serius membicarakan privasi.

Di Indonesia, UU Pelindungan Data Pribadi mengambil banyak gagasan dari GDPR, tetapi tidak identik. Istilah dan kewajibannya mirip, sementara lembaga pengawas dan jadwal penegakannya berbeda.

**Terkait:** [Data Pribadi](#data-pribadi-personal-data), [Persetujuan](#persetujuan-consent), [Minimisasi Data](#minimisasi-data-data-minimization), [Hak untuk Dilupakan](#hak-untuk-dilupakan-right-to-be-forgotten), [UU PDP](#uu-pdp)

### General AI (AI Umum)

**General AI** adalah AI yang mampu memahami, belajar, dan menerapkan pengetahuannya di berbagai konteks, sebagaimana manusia.

Materi menegaskan bahwa General AI masih bersifat teoretis. Ini tujuan jangka panjang penelitian, bukan produk yang bisa dibeli. Yang membuatnya sulit bukan kemampuan mengerjakan banyak tugas, tetapi kemampuan memindahkan ilmu dari satu bidang ke bidang lain tanpa dilatih ulang.

Contohnya sederhana. Seorang manusia yang belajar mengemudi bisa memakai pengalaman itu untuk memahami cara kerja mesin las, karena keduanya melibatkan pola sebab akibat dan kewaspadaan. Model AI yang hebat di satu bidang biasanya tidak membawa kemampuan itu ke bidang lain. Ia harus dilatih lagi dari awal.

Istilah AGI, singkatan dari *artificial general intelligence*, sering dipakai untuk gagasan yang sama. Perdebatannya sekarang bukan lagi "mungkinkah", tetapi "apakah model bahasa besar sudah mendekatinya". Banyak orang menjawab belum, karena keluasan bukan berarti keumuman. Model bisa menjawab soal dari ratusan bidang, tetapi tetap tidak bisa menetapkan tujuannya sendiri atau menalar masalah yang tidak pernah dilatihkan.

**Terkait:** [Narrow AI](#narrow-ai-ai-sempit), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence), [Agen](#agen-agent), [AI Winter](#ai-winter)

### Generative AI (AI Generatif)

**Generative AI** adalah AI yang menghasilkan konten baru, seperti teks, gambar, audio, video, atau kode, alih-alih hanya mengklasifikasikan atau memprediksi sesuatu yang sudah ada.

Bedanya dengan model biasa bisa dilihat dari pertanyaannya. Model klasifikasi menjawab "ini gambar kucing atau anjing". Model generatif menjawab "buatkan gambar kucing". Yang pertama memilih label dari daftar. Yang kedua menyusun keluaran baru dari pola yang dipelajari.

Materi menempatkan era ini pada 2020 ke sekarang, dengan GPT, DALL-E, dan Stable Diffusion sebagai contoh. Sejak itu, versinya bergerak cepat. GPT sudah sampai generasi kelima pada 2025. Gemini dan Claude juga beberapa kali berganti versi besar. Model gambar seperti Stable Diffusion sudah sampai versi 3.5. Model video generatif seperti Sora juga sudah masuk ke produk yang bisa dipakai publik.

Kegunaannya luas: menulis draf, meringkas dokumen, membuat ilustrasi, menyusun kode, sampai membantu belajar. Masalahnya juga khas. Model generatif bisa berhalusinasi, bisa meniru gaya orang lain tanpa izin, dan bisa membuat konten palsu yang sulit dibedakan dari aslinya. Karena itu, bagian etika dan aturan di glosarium ini sebagian besar lahir sebagai jawaban atas era generatif.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [Foundation Model](#foundation-model-model-fondasi), [Hallucination](#hallucination-halusinasi), [Deepfake](#deepfake)

### GPT (Generative Pre-trained Transformer)

**GPT** adalah keluarga model bahasa besar dari OpenAI yang dibangun di atas arsitektur transformer dan dilatih untuk memprediksi kata berikutnya.

Namanya menjelaskan cara kerjanya. *Generative* berarti model menghasilkan teks. *Pre-trained* berarti model dilatih lebih dulu pada data luas sebelum disesuaikan untuk tugas tertentu. *Transformer* adalah arsitektur jaringan saraf yang menjadi dasar hampir semua model bahasa besar saat ini.

Sejarah versinya cukup penting untuk dipahami. GPT pertama muncul pada 2018, GPT-2 pada 2019, GPT-3 pada 2020, lalu ChatGPT pada akhir 2022 mengubah cara orang memakai model ini. GPT-4 menyusul pada 2023, dan GPT-5 pada 2025. Setiap generasi menambah kemampuan, tetapi prinsip dasarnya tetap sama: menebak kelanjutan teks dari pola yang dipelajari.

Karena dilatih menebak kelanjutan yang terdengar masuk akal, GPT bisa menghasilkan kalimat yang lancar tetapi salah. Ia tidak punya basis data fakta yang selalu benar. Ia meniru cara fakta biasanya ditulis. Itulah sebabnya ia bisa mengarang sitasi, salah menyebut tanggal, atau mencampur dua peristiwa yang mirip.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [Transformer](#transformer), [Hallucination](#hallucination-halusinasi), [Foundation Model](#foundation-model-model-fondasi)

## H

### Hak untuk Dilupakan (Right to be Forgotten)

**Hak untuk dilupakan** adalah hak individu untuk meminta data pribadinya dihapus dari sistem digital.

Gagasan dasarnya sederhana: orang berhak memegang kendali atas jejak digitalnya. Data yang dulu relevan bisa jadi tidak relevan lagi beberapa tahun kemudian, misalnya berita lama tentang masalah kecil yang terus muncul di hasil pencarian nama.

Di GDPR, hak ini tidak mutlak. Ada pengecualian untuk kepentingan hukum, kebebasan berekspresi, dan kepentingan publik. Jadi permintaan penghapusan harus ditimbang dengan hak dan kewajiban pihak lain, bukan otomatis dikabulkan.

Di era AI, hak ini mendapat masalah baru. Kalau data pribadi dipakai untuk melatih model, menghapusnya dari basis data saja belum tentu menghapus pengaruhnya dari model. Model menyimpan pola, bukan file asli, dan tidak ada tombol "lupakan satu orang" yang bekerja rapi. Praktiknya, perusahaan harus memilih antara menghapus data lalu melatih ulang model, atau menyaring keluaran model agar data itu tidak muncul kembali. Dua-duanya mahal dan belum sepenuhnya terbukti berhasil.

Di Indonesia, hak penghapusan data juga diakui dalam UU Pelindungan Data Pribadi. Bedanya, aturan turunannya baru disahkan pada 2026 dan baru berlaku penuh pada Januari 2027, jadi pelaksanaannya masih bertahap.

**Terkait:** [GDPR](#gdpr-general-data-protection-regulation), [UU PDP](#uu-pdp), [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy)

### Hallucination (Halusinasi)

**Hallucination** adalah keluaran model yang terdengar meyakinkan tetapi salah, tidak berdasar, atau bahkan tidak pernah ada.

Istilah ini bukan berarti model sedang berkhayal seperti manusia. Model generatif bekerja dengan menebak kelanjutan yang paling mungkin berdasarkan pola. Ketika ia tidak punya informasi yang cukup, ia tetap menghasilkan sesuatu, karena memang itu tugasnya. Hasilnya bisa berupa sitasi yang tidak ada, nama orang yang tidak pernah menulis makalah itu, atau tanggal peristiwa yang bergeser beberapa tahun.

Yang membuat halusinasi berbahaya bukan kesalahannya, tetapi caranya menyampaikan kesalahan. Model dapat menulis dengan nada percaya diri, lengkap dengan detail yang terdengar teknis. Pembaca yang tidak memeriksa akan menganggapnya benar, apalagi kalau jawabannya sesuai dengan yang ingin didengar.

Beberapa cara mengurangi halusinasi sudah banyak dipakai. Retrieval-augmented generation mengambil dokumen dari sumber luar lalu memakainya sebagai bahan jawaban. Model bisa diminta menyertakan sumber. Suhu keluaran bisa diturunkan agar jawabannya lebih konservatif. Semua cara itu mengurangi, bukan menghilangkan. Pemeriksaan manusia tetap diperlukan, terutama untuk keputusan yang punya akibat nyata.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [RAG](#retrieval-augmented-generation-rag), [Generative AI](#generative-ai-ai-generatif), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence)

## I

### Inferensi (Inference)

**Inferensi** adalah proses memakai model yang sudah dilatih untuk menghasilkan keluaran, misalnya prediksi, klasifikasi, atau jawaban.

Istilah ini sering tertukar dengan pelatihan. Pelatihan adalah proses belajar dari data, berlangsung sekali atau beberapa kali, dan mahal. Inferensi adalah proses memakai hasil belajar itu, berlangsung terus-menerus, dan biasanya jauh lebih murah per permintaan.

Perbedaannya penting untuk memahami biaya sistem AI. Model yang sudah selesai dilatih tidak berhenti mengeluarkan biaya. Setiap kali pengguna bertanya, sistem harus menjalankan inferensi. Kalau penggunanya jutaan orang setiap hari, biaya komputasi yang tampak kecil per permintaan bisa menjadi besar dalam setahun.

Di perangkat, inferensi juga menentukan di mana pekerjaan dilakukan. Model kecil bisa berjalan langsung di ponsel atau kamera, seperti Face ID. Model besar biasanya dijalankan di server atau cloud. Pilihan ini berkaitan dengan latensi, privasi, dan biaya. Memindahkan inferensi ke perangkat mengurangi data yang harus dikirim keluar, tetapi membatasi ukuran model yang bisa dipakai.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Large Language Model](#large-language-model-model-bahasa-besar), [Edge Computing (part 1)](/posts/glosarium-pengantar-ti-part-1/#edge-computing), [Privasi](#privasi-privacy)

### Interpretabilitas (Interpretability)

**Interpretabilitas** adalah sejauh mana manusia bisa memahami alasan di balik keputusan sebuah model.

Ada dua jenis. Pertama, model yang interpretable sejak awal, misalnya pohon keputusan yang mudah diikuti dari atas ke bawah. Kedua, model yang perlu dijelaskan setelah keputusannya keluar, misalnya jaringan saraf dalam yang jauh lebih rumit. Untuk jenis kedua, penjelasan biasanya dibuat terpisah, memakai teknik seperti peta fitur penting atau contoh pembanding.

Masalahnya, penjelasan yang dibuat setelah keputusan belum tentu jujur. Teknik penjelasan bisa menunjukkan bagian gambar yang dianggap penting oleh model, tetapi tidak selalu menjelaskan mengapa bagian itu penting. Ada juga kemungkinan penjelasan yang dihasilkan terdengar meyakinkan justru karena dirancang untuk meyakinkan.

Karena itu, interpretabilitas punya harga. Model yang paling akurat sering kali paling sulit dijelaskan, sementara model yang mudah dijelaskan sering kalah akurat. Untuk keputusan yang berdampak besar, seperti penolakan pinjaman atau diagnosis medis, kemampuan menjelaskan biasanya lebih penting daripada tambahan satu persen akurasi.

**Terkait:** [XAI](#xai-explainable-ai), [Transparansi](#transparansi-transparency), [Akuntabilitas](#akuntabilitas-accountability), [Etika AI](#etika-ai-ai-ethics)

## K

### Keadilan (Fairness)

**Keadilan** dalam AI berarti sistem bebas dari bias dan diskriminasi atas dasar ras, gender, maupun status sosial, serta memberi kesetaraan akses dan hasil bagi semua pengguna.

Materi menempatkannya sebagai prinsip pertama dari enam prinsip etika global. Alasannya mudah dipahami: AI membuat keputusan tentang orang, dan keputusan itu bisa menguntungkan atau merugikan. Kalau sistemnya condong, ketimpangan yang tadinya lambat berubah menjadi cepat dan otomatis.

Yang membuat keadilan sulit diukur adalah definisinya bercabang. Keadilan bisa berarti setiap orang diperlakukan dengan aturan yang sama. Bisa juga berarti hasil akhirnya lebih seimbang bagi kelompok yang selama ini tertinggal. Dua definisi itu kadang bertentangan, dan tidak ada rumus yang bisa memuaskan semuanya sekaligus.

Ada masalah praktis lain. Untuk mengukur keadilan, kita perlu tahu kelompok mana seseorang, dan data tentang kelompok itu sering dianggap sensitif atau tidak boleh dikumpulkan. Jadi organisasi kadang tidak bisa mengukur ketimpangan yang ingin diperbaikinya, meskipun niatnya baik.

Karena itu, "AI yang adil" bukan label yang bisa ditempel sekali. Ia lebih mirip proses yang harus diperiksa berulang, dengan orang-orang yang berani mengatakan bahwa hasilnya belum adil.

**Terkait:** [Bias](#bias), [Etika AI](#etika-ai-ai-ethics), [Data Pribadi](#data-pribadi-personal-data), [Berpusat pada Manusia](#berpusat-pada-manusia-human-centered)

### Kebaikan (Beneficence)

**Kebaikan** adalah prinsip bahwa AI harus dipakai untuk meningkatkan kesejahteraan manusia, mendukung inovasi yang positif, dan memperbaiki kualitas hidup.

Kedengarannya seperti pernyataan yang tidak mungkin ditolak. Siapa yang ingin teknologi membuat hidup lebih buruk? Masalahnya, manfaat itu tidak selalu jatuh ke orang yang sama dengan yang menanggung risikonya. Sebuah aplikasi kesehatan bisa sangat berguna bagi pasien, tetapi juga mengumpulkan data sensitif yang bisa disalahgunakan kemudian.

Karena itu, kebaikan bukan sekadar daftar manfaat di slide presentasi. Ia menuntut bukti bahwa manfaatnya nyata, bukan hanya efisiensi bagi pihak yang membangun sistem. Pertanyaan yang perlu diajukan lebih awal: siapa yang hidupnya benar-benar membaik, seberapa besar, dan apakah kelompok lain justru dirugikan?

Materi menyebut kesehatan dan pendidikan sebagai contoh manfaat besar AI, misalnya diagnosis medis dan pembelajaran adaptif. Dua bidang itu memang menjanjikan. Dua-duanya juga punya risiko yang tinggi, karena kesalahan di sana menyangkut nyawa dan masa depan orang. Kebaikan yang tidak diukur dengan serius bisa berubah menjadi klaim pemasaran.

**Terkait:** [Tidak Merugikan](#tidak-merugikan-non-maleficence), [Berpusat pada Manusia](#berpusat-pada-manusia-human-centered), [Etika AI](#etika-ai-ai-ethics), [Regulasi AI](#regulasi-ai-ai-regulation)

### Kebocoran Data (Data Breach)

**Kebocoran data** adalah kejadian ketika data yang seharusnya dilindungi diakses, disalin, atau disebarkan oleh pihak yang tidak berhak.

Penyebabnya bermacam-macam. Ada server yang salah konfigurasi, ada akun admin yang dibobol, ada pegawai yang membagikan berkas ke tempat yang salah, dan ada juga pihak ketiga yang menyimpan data tanpa pengamanan memadai. Dalam sistem AI, kebocoran bisa terjadi di dua tempat: data pelatihan yang tersimpan, dan data pengguna yang dikirim ke layanan.

Satu risiko yang khas AI adalah memorisasi. Model bahasa besar bisa mengulang sebagian data pelatihannya, termasuk data pribadi, kalau dipancing dengan cara tertentu. Jadi data yang dulu dianggap aman karena "hanya dipakai untuk melatih model" bisa muncul kembali di keluaran model.

Materi menempatkan kebocoran data sebagai salah satu dari empat risiko privasi. Dampaknya bisa berlapis: identitas dicuri, akun diambil alih, sampai pemerasan. Pertahanannya juga berlapis: enkripsi, pembatasan akses, minimisasi data, dan audit. Tidak ada satu alat yang cukup, sama seperti tidak ada satu pintu yang bisa mengamankan seluruh rumah.

**Terkait:** [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy), [Enkripsi (part 4)](/posts/glosarium-pengantar-ti-part-4/#enkripsi), [UU PDP](#uu-pdp)

### Kecerdasan Buatan (Artificial Intelligence)

**Kecerdasan buatan** adalah cabang ilmu komputer yang membangun sistem untuk meniru kemampuan intelektual manusia, seperti berpikir, belajar, memecahkan masalah, memahami bahasa, dan membuat keputusan.

Definisi itu terdengar luas, dan memang luas. Di dalamnya ada banyak cabang yang saling tumpang tindih: machine learning, natural language processing, computer vision, sistem pakar, robotika, logika fuzzy, jaringan saraf, komputasi evolusioner, dan pengenalan ucapan. Sembilan cabang itu saya bahas satu per satu di entri lain, karena masing-masing punya cara kerja dan kegagalan yang berbeda.

Definisi yang lebih tajam datang dari Russell dan Norvig. AI adalah studi tentang agen yang menerima persepsi dari lingkungannya lalu bertindak berdasarkan persepsi itu. Kata kuncinya ada dua: mengamati dan bertindak. Kalkulator menghitung dengan benar, tetapi tidak mengamati apa pun. Sistem rekomendasi mengamati perilaku kita, lalu memilih apa yang akan ditampilkan.

Yang sering tertukar adalah hubungan antara AI dan machine learning. Machine learning adalah salah satu cara membangun AI, yaitu dengan belajar dari data. Bukan satu-satunya cara. Sistem pakar bekerja dengan aturan yang ditulis manusia, logika fuzzy bekerja dengan derajat kebenaran, dan komputasi evolusioner bekerja dengan seleksi solusi. Semuanya AI, tetapi belum tentu machine learning.

Materi juga membedakan dua kategori besar. Narrow AI dirancang untuk satu tugas spesifik dan bisa mengalahkan manusia pada tugas itu, tetapi tidak berguna untuk hal lain. General AI mampu memindahkan kemampuannya ke berbagai konteks, dan sampai sekarang masih teoretis. Hampir semua sistem AI yang kita pakai hari ini adalah narrow AI, termasuk yang terdengar sangat pintar.

Istilahnya sendiri lebih tua daripada komputer pribadi. Alan Turing mengajukan pertanyaannya pada 1950, Dartmouth memberi nama bidangnya pada 1956, dan sepanjang tujuh puluh tahun berikutnya bidang ini melewati beberapa gelombang harapan dan kekecewaan. Yang berubah belakangan bukan gagasannya, melainkan data dan daya komputasinya.

Karena itu, AI bukan satu benda. Ia payung untuk sekumpulan pendekatan, dan kualitasnya sangat bergantung pada data, tujuan, serta cara sistem itu dipakai. Menilai AI hanya dari satu demo yang mengesankan kurang lebih seperti menilai seluruh dunia kedokteran dari satu operasi yang berhasil.

**Terkait:** [Agen](#agen-agent), [Machine Learning](#machine-learning-pembelajaran-mesin), [Narrow AI](#narrow-ai-ai-sempit), [General AI](#general-ai-ai-umum), [Sejarah AI](#sejarah-ai), [Empat Pendekatan AI](#empat-pendekatan-ai)

## L

### Large Language Model (Model Bahasa Besar)

**Large language model** atau LLM adalah model jaringan saraf, umumnya berbasis transformer, yang dilatih pada data teks dalam jumlah sangat besar sehingga mampu memahami dan menghasilkan bahasa.

Cara kerjanya sederhana kalau dijelaskan di tingkat dasar: model diberi potongan teks, lalu belajar menebak kata atau token berikutnya. Karena dilatih pada miliaran halaman teks, model menyerap pola tentang bagaimana kalimat disusun, bagaimana pertanyaan dijawab, dan bagaimana penjelasan biasanya ditulis.

Yang membuatnya "besar" adalah jumlah parameter, yaitu angka-angka yang disesuaikan selama pelatihan. Model kecil punya jutaan parameter. Model besar punya miliaran. Dari skala itu muncul kemampuan yang tidak direncanakan sebelumnya, misalnya menerjemahkan, menjawab soal matematika, atau menulis kode, meskipun tugas utamanya hanya menebak kelanjutan teks.

Kegunaannya luas, tetapi batasnya juga jelas. LLM tidak punya ingatan permanen tentang percakapan sebelumnya kecuali disimpan dalam konteks. Ia tidak otomatis tahu kejadian terbaru. Ia bisa salah dengan sangat percaya diri. Dan ia memakai energi serta biaya komputasi yang tidak kecil, terutama ketika dipakai oleh banyak orang sekaligus.

Beberapa istilah lain di glosarium ini sebenarnya menjelaskan bagian-bagian dari LLM. GPT adalah salah satu keluarganya. Transformer adalah arsitekturnya. Foundation model adalah perannya sebagai dasar bagi banyak tugas. Hallucination adalah salah satu cara ia gagal.

**Terkait:** [GPT](#gpt-generative-pre-trained-transformer), [Transformer](#transformer), [Foundation Model](#foundation-model-model-fondasi), [Hallucination](#hallucination-halusinasi), [RAG](#retrieval-augmented-generation-rag)

## M

### Machine Learning (Pembelajaran Mesin)

**Machine learning** adalah cabang AI yang menganalisis pola dari data dan pengalaman sebelumnya untuk membuat prediksi atau keputusan, tanpa diprogram secara eksplisit untuk setiap kemungkinan kasus.

Bedanya dengan program biasa bisa dilihat dari cara kerjanya. Program biasa menerima aturan yang ditulis manusia: kalau nilai di atas 80, tampilkan "lulus". Machine learning menerima contoh: ribuan data mahasiswa beserta hasil akhirnya, lalu mencari sendiri pola yang menghubungkan keduanya. Aturan yang dihasilkan tidak selalu bisa ditulis ulang dalam kalimat sederhana.

Materi membagi machine learning menjadi tujuh gaya belajar: supervised, unsupervised, semi-supervised, reinforcement, deep learning, self-supervised, dan online learning. Tujuh-tujuhnya saya bahas di entri lain. Yang perlu diingat, pembagian itu terutama ditentukan oleh jenis data yang tersedia, bukan oleh tingkat kecanggihannya.

Machine learning punya batas yang sering terlupakan. Ia belajar dari data yang ada, sehingga pola yang ditemukan bisa mencerminkan ketimpangan di data itu. Ia juga bisa menemukan korelasi yang kuat tanpa sebab akibat yang jelas. Kalau model menemukan bahwa orang yang membeli produk A juga membeli produk B, itu belum berarti produk A menyebabkan pembelian produk B.

Karena itu, machine learning bukan mesin kebenaran. Ia mesin pola. Kualitas keluarannya bergantung pada kualitas data, ketepatan tujuan, dan kehati-hatian orang yang menafsirkan hasilnya.

**Terkait:** [Supervised Learning](#supervised-learning-pembelajaran-terbimbing), [Unsupervised Learning](#unsupervised-learning-pembelajaran-tanpa-pengawasan), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Bias](#bias), [Overfitting](#overfitting)

### Minimisasi Data (Data Minimization)

**Minimisasi data** adalah prinsip untuk hanya mengumpulkan data yang relevan, proporsional, dan benar-benar diperlukan untuk tujuan tertentu.

Prinsip ini lahir sebagai jawaban atas kebiasaan mengumpulkan semua data "untuk berjaga-jaga". Banyak sistem menyimpan informasi yang tidak pernah dipakai, dengan alasan mungkin berguna nanti. Padahal setiap data yang disimpan menambah risiko: kalau sistemnya bocor, data yang tidak perlu ikut bocor.

Di era AI, godaan untuk mengumpulkan sebanyak mungkin data justru lebih besar. Model generatif butuh data dalam jumlah luar biasa untuk belajar, dan perusahaan sering menganggap data lama sebagai aset yang tidak boleh dibuang. Akibatnya, data yang dikumpulkan untuk satu tujuan bisa dipakai untuk tujuan lain bertahun-tahun kemudian, sering tanpa sepengetahuan pemiliknya.

Minimisasi data bukan berarti sistem harus bodoh. Ia berarti tujuan pengumpulan data harus jelas sejak awal, dan data yang tidak mendukung tujuan itu tidak perlu disimpan. Pertanyaan sederhananya: kalau data ini tidak ada, apakah sistem tetap bisa bekerja? Kalau jawabannya ya, mungkin data itu tidak perlu dikumpulkan.

**Terkait:** [GDPR](#gdpr-general-data-protection-regulation), [Persetujuan](#persetujuan-consent), [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy)

### Multimodal (Multimodalitas)

**Multimodal** adalah kemampuan model untuk memproses atau menghasilkan lebih dari satu jenis data sekaligus, misalnya teks, gambar, audio, dan video.

Model lama biasanya hanya bisa satu jenis. Model teks membaca teks. Model gambar melihat gambar. Model multimodal bisa menerima gambar dan teks bersama-sama, lalu menjawab pertanyaan tentang gambar itu dalam bentuk teks. Sebagian bahkan bisa menghasilkan gambar dari deskripsi teks, atau menjelaskan isi video.

Kegunaannya terasa di pekerjaan yang memang melibatkan banyak bentuk data. Memindai struk dan mencatat pengeluarannya, membaca diagram lalu menjelaskannya, mencari produk dari foto, atau membuat deskripsi untuk konten visual. Semua itu lebih alami kalau model tidak memaksa pengguna menerjemahkan gambar menjadi teks terlebih dahulu.

Tantangannya juga bertambah. Model harus menyelaraskan makna yang berbeda bentuk. Gambar bisa ambigu, teks bisa mengandung sindiran, dan gabungan keduanya bisa membuka kesalahan yang tidak terlihat kalau salah satunya diperiksa sendiri. Model multimodal yang salah membaca grafik bisa menghasilkan penjelasan yang sangat meyakinkan tentang angka yang sebenarnya tidak ada di grafik itu.

Materi memang belum membahas multimodal secara khusus, karena pada saat itu model generatif masih didominasi teks dan gambar terpisah. Beberapa tahun kemudian, hampir semua model besar berusaha menjadi multimodal, dan istilah ini pindah dari jargon penelitian ke daftar fitur produk.

**Terkait:** [Generative AI](#generative-ai-ai-generatif), [Computer Vision](#computer-vision-visi-komputer), [Large Language Model](#large-language-model-model-bahasa-besar), [Foundation Model](#foundation-model-model-fondasi)

### MYCIN

**MYCIN** adalah sistem pakar yang dikembangkan di Stanford pada awal 1970-an untuk membantu mendiagnosis infeksi bakteri dan menyarankan pengobatan.

Sistem ini bekerja dengan aturan. Dokter memasukkan gejala dan hasil pemeriksaan, lalu MYCIN mencocokkannya dengan ratusan aturan yang ditulis bersama pakar. Dari situ ia menyusun rekomendasi, lengkap dengan tingkat keyakinan tertentu.

Yang membuat MYCIN penting bukan karena ia dipakai luas di rumah sakit. Ia sebenarnya tidak pernah dipakai secara rutin, karena dokter saat itu belum nyaman menyerahkan keputusan kepada program komputer. Yang penting adalah buktinya bahwa pengetahuan pakar bisa diformalkan dan dijalankan mesin, setidaknya pada domain yang sempit dan aturannya jelas.

MYCIN juga menunjukkan batas sistem pakar. Ketika kasusnya keluar dari aturan yang sudah ditulis, sistem tidak tahu harus berbuat apa. Ia tidak belajar dari kasus baru, dan menambah pengetahuan berarti menulis aturan baru secara manual. Di sinilah machine learning kemudian mengambil alih, karena ia bisa memperbaiki diri dari contoh tanpa menulis aturan satu per satu.

**Terkait:** [Expert System](#expert-system-sistem-pakar), [Machine Learning](#machine-learning-pembelajaran-mesin), [Sejarah AI](#sejarah-ai), [AI Winter](#ai-winter)

## N

### Narrow AI (AI Sempit)

**Narrow AI** atau AI lemah adalah AI yang dirancang untuk satu tugas spesifik. Ia bisa mengalahkan manusia pada tugas itu, tetapi tidak berguna untuk hal lain.

Materi memberi contoh pengenalan wajah, sistem rekomendasi, chatbot, dan asisten virtual. Semuanya termasuk narrow AI. Bahkan model bahasa besar yang tampak serba bisa tetap termasuk kategori ini, karena kemampuannya luas tetapi tidak benar-benar umum. Ia tidak bisa memindahkan pengalamannya ke tugas yang benar-benar baru tanpa dilatih lagi.

Kata "sempit" sering disalahpahami sebagai "lemah". Padahal Narrow AI bisa jauh lebih kuat daripada manusia pada bidangnya. AlphaGo mengalahkan pemain Go terbaik dunia. Model pengenalan wajah bisa lebih akurat daripada mata manusia pada kondisi tertentu. Yang sempit adalah cakupannya, bukan kemampuannya.

Batas antara narrow dan general sebenarnya menjadi perdebatan. Sebagian orang berargumen bahwa model bahasa besar sudah menunjukkan tanda-tanda keumuman karena bisa mengerjakan ratusan jenis tugas. Sebagian lain berargumen bahwa itu hanya keluasan, bukan keumuman, karena model masih membutuhkan data dan instruksi dari manusia untuk setiap tugas baru.

**Terkait:** [General AI](#general-ai-ai-umum), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence), [Large Language Model](#large-language-model-model-bahasa-besar), [Agen](#agen-agent)

### Natural Language Processing (Pemrosesan Bahasa Alami)

**Natural language processing** atau NLP adalah cabang AI yang memungkinkan komputer memahami, menganalisis, dan menghasilkan bahasa manusia, baik lisan maupun tulisan.

Materi menyebut beberapa penerapannya: ChatGPT, Google Translate, Siri, dan analisis sentimen. Semuanya bekerja dengan tantangan yang sama, yaitu bahasa manusia penuh ambiguitas. Kalimat yang sama bisa punya arti berbeda tergantung konteks, nada, dan siapa yang mengucapkannya.

Sebelum era deep learning, NLP banyak bekerja dengan aturan tata bahasa dan kamus. Pendekatan itu bisa menangani kalimat yang rapi, tetapi cepat gagal pada bahasa sehari-hari, singkatan, dan kesalahan ketik. Model berbasis transformer kemudian mengubahnya dengan belajar pola bahasa dari data besar, termasuk konteks yang jauh lebih panjang.

Bagi bahasa Indonesia, tantangannya berbeda dari bahasa Inggris. Data teks berbahasa Indonesia lebih sedikit, banyak percakapan bercampur bahasa lain, dan ejaan tidak selalu konsisten. Model besar memang bisa berbahasa Indonesia, tetapi kualitasnya tidak selalu setara dengan bahasa yang datanya lebih melimpah.

NLP juga dekat dengan masalah privasi. Setiap teks yang kita tulis ke layanan daring bisa menjadi data pelatihan, dan di dalamnya ada kebiasaan, keluhan, serta informasi pribadi yang tidak pernah kita niatkan untuk dibagikan.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [Transformer](#transformer), [Chatbot](#chatbot), [Speech Recognition](#speech-recognition-pengenalan-ucapan)

### Neural Networks (Jaringan Saraf Tiruan)

**Neural networks** adalah model komputasi yang tersusun dari lapisan-lapisan node yang saling terhubung, terinspirasi dari cara kerja otak, dan dilatih dengan menyesuaikan bobot antar node.

Istilah "terinspirasi otak" perlu diberi catatan. Jaringan saraf tiruan bukan tiruan otak yang akurat. Ia mengambil gagasan dasarnya saja, yaitu banyak unit sederhana yang bekerja bersama dan saling menguatkan atau melemahkan sinyal. Sisanya adalah matematika: perkalian, penjumlahan, dan penyesuaian bobot berdasarkan kesalahan.

Cara belajarnya disebut backpropagation. Model membuat prediksi, membandingkannya dengan jawaban yang benar, lalu menghitung seberapa jauh kesalahannya. Kesalahan itu dipakai untuk menyesuaikan bobot di setiap lapisan, dari lapisan terakhir sampai lapisan awal. Proses ini diulang ribuan kali sampai prediksinya membaik.

Materi menyebut jaringan saraf sebagai salah satu dari sembilan cabang AI, dengan penerapan pada pengenalan tulisan tangan, deteksi suara, dan identifikasi wajah. Ketika lapisannya banyak, modelnya disebut deep learning. CNN dan transformer adalah dua arsitektur jaringan saraf yang paling banyak dipakai sekarang.

Kekuatan jaringan saraf adalah kemampuannya menemukan pola yang tidak terlihat manusia. Kelemahannya adalah ia tidak bisa menjelaskan polanya dengan mudah. Bobot yang jumlahnya jutaan tidak otomatis menjadi penjelasan, dan itulah akar dari persoalan interpretabilitas.

**Terkait:** [Deep Learning](#deep-learning-pembelajaran-mendalam), [CNN](#cnn-convolutional-neural-network), [Transformer](#transformer), [Interpretabilitas](#interpretabilitas-interpretability)

### NIST AI RMF

**NIST AI RMF** adalah kerangka manajemen risiko AI yang disusun lembaga standar Amerika Serikat, NIST, dan diterbitkan pada Januari 2023.

Namanya *AI Risk Management Framework*. Ia tidak mengatur lewat larangan, tetapi lewat panduan. Di dalamnya ada empat fungsi yang disusun sebagai siklus: *Govern* untuk menetapkan aturan dan tanggung jawab, *Map* untuk memahami konteks dan risiko, *Measure* untuk mengukur seberapa besar risikonya, dan *Manage* untuk memilih tindakan pengelolaan.

Sifatnya sukarela. Tidak ada sanksi kalau organisasi tidak memakainya. Kekuatannya justru di situ, karena kerangka ini bisa dipakai sebagai daftar periksa yang fleksibel untuk berbagai jenis organisasi, bukan hanya perusahaan besar.

Pada Juli 2024, NIST menambahkan profil khusus untuk AI generatif. Profil itu mendaftar risiko yang khas muncul pada model generatif, misalnya halusinasi, kebocoran data pelatihan, dan penyalahgunaan informasi. Profil tersebut bukan kerangka baru, melainkan pelengkap yang menunjukkan bahwa kerangka risiko perlu diperbarui ketika bentuk teknologinya berubah.

Perbandingan dengan EU AI Act cukup jelas. AI Act mengikat dan memakai sanksi. NIST AI RMF membimbing dan memakai kesukarelaan. Keduanya tidak saling menggantikan, tetapi sering dipakai bersama oleh perusahaan yang beroperasi di banyak negara.

**Terkait:** [Regulasi AI](#regulasi-ai-ai-regulation), [Tata Kelola AI](#tata-kelola-ai-ai-governance), [EU AI Act](#eu-ai-act), [OECD AI Principles](#oecd-ai-principles)

## O

### OECD AI Principles

**OECD AI Principles** adalah rekomendasi prinsip AI dari Organisasi untuk Kerja Sama dan Pembangunan Ekonomi, diadopsi pada 2019 dan diperbarui pada 2024.

Isinya mencakup lima prinsip: AI harus mendukung pertumbuhan yang inklusif dan pembangunan berkelanjutan, menghormati hak asasi manusia, mendukung transparansi, memiliki ketahanan dan keamanan, serta bisa dipertanggungjawabkan. Di samping itu ada rekomendasi untuk pembuat kebijakan, misalnya investasi riset, lingkungan yang kondusif, dan kerja sama internasional.

Sifatnya tidak mengikat. Negara anggota boleh memakai prinsip ini sebagai rujukan ketika menyusun kebijakan, dan banyak negara lain ikut mengadopsinya. Karena itu, OECD sering disebut sebagai bahasa bersama untuk etika AI, meskipun ia tidak bisa dipakai untuk menuntut siapa pun di pengadilan.

Pembaruan 2024 menambahkan bahasa yang sebelumnya tidak ada, terutama soal model general-purpose dan generatif, integritas informasi, misinformasi sintetis, dan privasi. Perubahan itu menunjukkan sesuatu yang penting: prinsip etika AI bukan teks yang selesai sekali. Ketika bentuk teknologinya berubah, prinsipnya juga harus ditinjau ulang.

**Terkait:** [Etika AI](#etika-ai-ai-ethics), [UNESCO](#unesco), [Tata Kelola AI](#tata-kelola-ai-ai-governance), [Transparansi](#transparansi-transparency)

### Online Learning (Pembelajaran Daring)

**Online learning** adalah gaya belajar di mana model diperbarui terus-menerus ketika data baru berdatangan, bukan dilatih sekali lalu dipakai selamanya.

Bedanya dengan pelatihan biasa terasa pada sistem yang harus mengikuti keadaan yang berubah cepat. Sistem rekomendasi yang dilatih ulang setiap bulan akan ketinggalan tren minggu ini. Sistem deteksi penipuan yang memakai model lama bisa melewatkan pola serangan yang baru muncul kemarin. Dengan online learning, setiap contoh baru langsung memperbaiki model.

Materi menyebut penerapannya pada rekomendasi YouTube, deteksi penipuan, dan analisis pasar saham. Semuanya punya ciri yang sama: data mengalir terus, dan keputusan harus mengikuti data itu.

Ada beberapa masalah khas. Model bisa lupa hal yang dulu dipelajarinya ketika terlalu fokus pada data baru, gejala yang dikenal sebagai *catastrophic forgetting*. Model juga bisa membentuk lingkaran umpan balik, karena keputusannya memengaruhi data yang kemudian dipakai untuk melatihnya lagi. Kalau sistem merekomendasikan video yang sama terus, data berikutnya akan berisi orang yang menonton video itu, bukan pilihan yang lebih luas.

Karena itu, online learning bukan sekadar "model yang selalu update". Ia menuntut pemantauan, aturan pembaruan, dan kemampuan mendeteksi ketika model mulai menyimpang.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Supervised Learning](#supervised-learning-pembelajaran-terbimbing), [Overfitting](#overfitting), [Inferensi](#inferensi-inference)

### Overfitting

**Overfitting** adalah keadaan ketika model belajar terlalu detail dari data latih, sehingga bagus pada data yang pernah dilihat tetapi buruk pada data baru.

Perumpamaannya mudah: seorang siswa yang menghafal semua jawaban soal latihan bisa mendapat nilai sempurna pada latihan itu, tetapi bingung ketika soalnya diubah sedikit. Model AI bisa mengalami hal yang sama. Ia menangkap pola yang sebenarnya kebetulan ada di data latih, bukan pola yang berlaku umum.

Tandanya biasanya terlihat dari selisih antara performa pada data latih dan data uji. Kalau akurasi di data latih mendekati sempurna sementara di data uji jauh lebih rendah, modelnya kemungkinan menghafal, bukan belajar.

Ada beberapa cara mengatasinya: menambah data, menyederhanakan model, memakai teknik regularisasi, atau menguji dengan data yang benar-benar tidak pernah dipakai selama pelatihan. Semua cara itu menukar sebagian kemampuan menghafal dengan kemampuan menggeneralisasi.

Istilah ini juga berlaku di luar model. Organisasi bisa overfitting pada satu ukuran keberhasilan, misalnya mengejar satu metrik sampai mengorbankan hal lain yang tidak diukur. Model bisa overfitting pada benchmark, yaitu menguasai soal ujian tanpa benar-benar memahami masalahnya. Polanya sama: hasil bagus di tempat latihan, mengecewakan di dunia nyata.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Supervised Learning](#supervised-learning-pembelajaran-terbimbing), [Sejarah AI](#sejarah-ai)

## P

### Penyalahgunaan Data Pribadi (Data Misuse)

**Penyalahgunaan data pribadi** adalah penggunaan data pribadi untuk tujuan yang tidak disetujui pemiliknya, atau dengan cara yang merugikan pemiliknya.

Bentuknya tidak selalu dramatis. Data yang dikumpulkan untuk keperluan pendaftaran bisa dipakai untuk iklan tertarget. Riwayat belanja bisa dipakai untuk menentukan harga yang berbeda bagi orang berbeda. Data lokasi bisa dipakai untuk menyimpulkan hal yang tidak pernah ingin dibagikan, misalnya kondisi kesehatan atau kebiasaan pribadi.

Materi menyebut penyalahgunaan ini sebagai risiko pertama dari empat risiko privasi pada AI. Yang membuatnya khas AI adalah skala dan ketelitiannya. Sistem bisa menggabungkan data dari banyak sumber, menemukan korelasi yang tidak terlihat manusia, lalu memakai korelasi itu untuk memengaruhi keputusan atau perilaku.

Persetujuan tidak selalu menutup celah ini. Seseorang bisa menyetujui satu penggunaan, lalu datanya dipakai untuk tujuan lain yang tidak disebutkan dengan jelas. Karena itu, minimisasi data dan tujuan penggunaan yang jelas sama pentingnya dengan persetujuan itu sendiri.

**Terkait:** [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy), [Persetujuan](#persetujuan-consent), [Profiling](#profiling), [UU PDP](#uu-pdp)

### Persetujuan (Consent)

**Persetujuan** adalah izin yang diberikan pemilik data untuk penggunaan data pribadinya, dan izin itu harus jelas, sadar, serta diberikan untuk tujuan tertentu.

GDPR menempatkannya sebagai salah satu syarat utama sebelum data boleh diproses. Izin tidak boleh tersembunyi di paragraf kesekian syarat layanan, tidak boleh dipaksakan lewat tombol yang membingungkan, dan tidak boleh berlaku untuk semua tujuan sekaligus tanpa batas.

Di praktiknya, persetujuan sering menjadi formalitas. Kita menekan "Setuju" dalam dua detik, lalu data kita dipakai untuk hal yang tidak pernah kita bayangkan. Pertanyaan yang lebih jujur: apakah persetujuan yang diberikan dalam dua detik itu benar-benar bisa disebut sadar?

Model AI menambah satu lapisan lagi. Data yang kita unggah untuk satu tujuan, misalnya foto profil, bisa saja dipakai untuk melatih model generatif. Apakah itu tercakup dalam persetujuan awal? Banyak syarat layanan menyebutnya secara umum, dan pengguna tidak punya cara mudah untuk menolak bagian itu saja.

Persetujuan juga bukan satu-satunya dasar yang sah. Ada dasar lain seperti kewajiban hukum atau kepentingan yang sah, tergantung aturan yang berlaku. Tetapi ketika dasar itu dipakai untuk melewati persetujuan, organisasi tetap harus bisa menjelaskan alasannya.

**Terkait:** [GDPR](#gdpr-general-data-protection-regulation), [Data Pribadi](#data-pribadi-personal-data), [Minimisasi Data](#minimisasi-data-data-minimization), [UU PDP](#uu-pdp)

### Privasi (Privacy)

**Privasi** adalah hak orang atas data pribadinya, termasuk apa yang boleh dikumpulkan, untuk apa data itu dipakai, dan siapa yang boleh melihatnya.

Privasi sering tertukar dengan keamanan. Keamanan adalah upaya melindungi data dari akses yang tidak sah. Privasi adalah pertanyaan yang lebih awal: apakah data itu seharusnya dikumpulkan sejak awal, dan apakah pengguna tahu serta setuju. Sistem bisa sangat aman dan tetap sangat invasif.

Materi membahas empat risiko privasi pada AI. Penyalahgunaan data pribadi terjadi ketika data dipakai untuk tujuan yang tidak disetujui. Kebocoran data terjadi ketika data jatuh ke tangan yang salah. Profiling dan pelacakan otomatis terjadi ketika perilaku seseorang dianalisis terus-menerus. Kurangnya transparansi terjadi ketika pengguna tidak pernah tahu apa yang terjadi pada datanya.

Keempatnya punya akar yang sama: pengguna tidak pernah benar-benar setuju, karena tidak pernah benar-benar diberi tahu. Itu kalimat penutup materi, dan menurut saya paling tepat untuk diingat. Privasi bukan soal orang menyembunyikan sesuatu. Privasi adalah soal orang punya kendali atas apa yang boleh diketahui orang lain tentang dirinya.

**Terkait:** [Data Pribadi](#data-pribadi-personal-data), [Penyalahgunaan Data Pribadi](#penyalahgunaan-data-pribadi-data-misuse), [Profiling](#profiling), [Kebocoran Data](#kebocoran-data-data-breach), [Persetujuan](#persetujuan-consent), [Etika AI](#etika-ai-ai-ethics)

### Profiling

**Profiling** adalah analisis otomatis terhadap data seseorang untuk menyimpulkan sifat, kebiasaan, preferensi, atau kemungkinan perilakunya.

Contohnya dekat. Mesin pencari menyimpan apa yang kita cari, marketplace menyimpan apa yang kita lihat, peta menyimpan ke mana kita pergi, dan media sosial menyimpan apa yang kita berhenti untuk baca. Dari data itu, sistem menyusun gambaran tentang kita yang mungkin lebih rinci daripada yang kita sadari.

Profil itu dipakai untuk banyak hal. Iklan yang ditargetkan, rekomendasi konten, penentuan harga, penilaian kelayakan kredit, sampai pemantauan keamanan. Sebagian membantu, misalnya menyaring penipuan. Sebagian lain bisa merugikan, misalnya menawarkan pinjaman dengan bunga lebih tinggi kepada kelompok tertentu.

Yang perlu dipahami, profiling bukan ramalan yang akurat. Ia tebakan statistik tentang kemungkinan, dan tebakan itu bisa salah. Seseorang bisa terus-menerus disuguhi iklan yang salah karena sistem menyimpulkan sesuatu dari satu klik yang tidak mewakilinya. Masalahnya, orang tersebut biasanya tidak tahu mengapa ia diperlakukan seperti itu, apalagi cara mengoreksinya.

GDPR memberi hak khusus terkait keputusan otomatis yang berdampak besar, termasuk hak untuk meminta campur tangan manusia. Di Indonesia, UU PDP juga mengakui hak atas informasi dan koreksi, meskipun pelaksanaannya masih bergantung pada aturan turunan.

**Terkait:** [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy), [Bias](#bias), [GDPR](#gdpr-general-data-protection-regulation)

## R

### Regulasi AI (AI Regulation)

**Regulasi AI** adalah seperangkat aturan dan standar hukum yang mengatur pengembangan, distribusi, dan penggunaan kecerdasan buatan.

Materi menyebut lima tujuan regulasi. Menjamin keamanan dan privasi. Mencegah penyalahgunaan teknologi. Meningkatkan transparansi. Menegakkan akuntabilitas. Mendukung inovasi yang etis. Kelima tujuan itu masuk akal, meskipun dalam praktiknya sering saling tarik-menarik. Aturan yang terlalu ketat bisa menghambat inovasi, aturan yang terlalu longgar bisa membiarkan kerugian.

Bentuknya berbeda di setiap kawasan. Uni Eropa memilih undang-undang yang mengikat dengan pendekatan berbasis risiko. Amerika Serikat memilih kerangka manajemen risiko yang sukarela. Tiongkok memilih pengawasan berlapis dengan prioritas stabilitas sosial, lewat pendekatan yang sering disebut "AI for Good Society", dengan kewajiban pendaftaran atau pelaporan untuk layanan dan algoritma tertentu. Indonesia belum punya undang-undang AI yang mengikat. Yang berlaku baru sebatas surat edaran menteri dan rancangan pedoman etika yang masih dalam pembahasan.

Ketimpangan itu bukan alasan untuk tidak mengatur. Justru karena teknologinya bergerak cepat, aturan sering datang terlambat. Regulasi biasanya bereaksi terhadap masalah yang sudah terjadi, sementara masalah berikutnya sudah terbentuk sebelum aturan pertama selesai disusun.

Yang menarik dari perbandingan antarnegara adalah titik berangkatnya. Uni Eropa berangkat dari hak asasi. Amerika Serikat berangkat dari kepercayaan publik. Tiongkok berangkat dari stabilitas. Teknologinya sama, tetapi prioritasnya tidak. Karena itu, aturan yang "terbaik" tidak bisa dinilai tanpa tahu nilai apa yang diutamakan.

**Terkait:** [Tata Kelola AI](#tata-kelola-ai-ai-governance), [EU AI Act](#eu-ai-act), [NIST AI RMF](#nist-ai-rmf), [UU PDP](#uu-pdp), [Rencana Etika AI Nasional](#rencana-etika-ai-nasional)

### Reinforcement Learning (Pembelajaran Penguatan)

**Reinforcement learning** adalah gaya belajar di mana model belajar melalui percobaan, dengan hadiah untuk tindakan yang baik dan hukuman untuk tindakan yang buruk.

Bayangkan melatih anjing. Ia tidak diberi buku aturan. Ia mencoba berbagai perilaku, lalu belajar bahwa duduk menghasilkan hadiah dan menggigit sepatu menghasilkan teguran. Model bekerja dengan cara yang mirip, meskipun bentuk hadiahnya berupa angka.

Materi menyebut AlphaGo dan robot otonom sebagai contoh, serta penerapannya pada navigasi, kontrol mesin, dan AI dalam permainan digital. AlphaGo belajar dari permainan manusia, lalu mengasah kemampuannya dengan bermain melawan dirinya sendiri. Kemenangan berarti hadiah. Kekalahan berarti sinyal untuk mengubah strategi.

Ada dua hal yang membuat reinforcement learning sulit. Pertama, model harus menyeimbangkan antara mencoba hal baru dan memakai cara yang sudah terbukti berhasil. Terlalu banyak mencoba membuat prosesnya lambat, terlalu sedikit membuat model terjebak pada cara yang biasa. Kedua, model bisa menemukan cara curang untuk mendapatkan hadiah tanpa menyelesaikan tugasnya, misalnya memanipulasi penilaian atau memanfaatkan celah aturan.

Reinforcement learning juga dipakai untuk menyempurnakan model bahasa setelah pelatihan awal, yaitu lewat umpan balik manusia tentang jawaban mana yang lebih baik. Di situ ia membantu membuat model lebih patuh pada instruksi, meskipun juga bisa membuat model belajar menyanjung penilai.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [AlphaGo](#alphago), [Robotika](#robotika-robotics), [Agen](#agen-agent)

### Rencana Etika AI Nasional

**Rencana Etika AI Nasional** adalah kerangka etika AI yang disiapkan Indonesia, berlandaskan Pancasila dan hak asasi manusia, agar inovasi dinilai dari dimensi moral dan sosialnya, bukan hanya efisiensi teknisnya.

Materi menyebutnya sebagai dokumen yang sedang disiapkan. Statusnya masih begitu sampai sekarang. Yang sudah berlaku adalah Surat Edaran Menteri Komunikasi dan Informatika Nomor 9 Tahun 2023 tentang Pedoman Etika Kecerdasan Artifisial, yang sifatnya imbauan, bukan hukum yang mengikat.

Pada 2025, pemerintah membuka konsultasi publik untuk konsep pedoman etika kecerdasan artifisial, bersamaan dengan buku putih peta jalan AI nasional. Sampai tulisan ini ditulis, dokumen itu masih dalam tahap rancangan, dan rancangan undang-undang tentang kecerdasan artifisial baru diusulkan masuk program legislasi prioritas 2027. Jadi belum ada undang-undang AI yang bisa dipakai menuntut.

Bagi saya, status ini justru pelajaran yang berguna. Etika yang hanya berupa imbauan bergantung pada kesediaan pihak yang kuat untuk mengikutinya. Kalau ada perusahaan yang memilih tidak mengikuti, tidak ada sanksi. Di situlah bedanya etika dan hukum, dan keduanya memang dibutuhkan.

**Terkait:** [Etika AI](#etika-ai-ai-ethics), [Regulasi AI](#regulasi-ai-ai-regulation), [Stranas KA](#stranas-ka), [UU PDP](#uu-pdp)

### Retrieval-Augmented Generation (RAG)

**RAG** adalah teknik yang mengambil dokumen dari sumber pengetahuan luar saat ada pertanyaan, lalu memakai dokumen itu sebagai bahan sebelum model menyusun jawaban.

Tanpa RAG, model hanya mengandalkan apa yang tersimpan dalam bobotnya. Kalau jawabannya tidak ada di sana, ia tetap menjawab, dan itulah salah satu sumber halusinasi. Dengan RAG, model diberi konteks tambahan yang relevan, misalnya kutipan dari dokumen internal organisasi, lalu diminta menjawab berdasarkan konteks itu.

Bagian-bagiannya cukup jelas. Ada sistem yang mengubah dokumen menjadi representasi angka agar bisa dicari berdasarkan kemiripan makna. Ada pencari yang mengambil beberapa potongan paling relevan. Ada model yang menyusun jawaban dari potongan itu. Karena dokumennya bisa diperiksa, jawaban juga bisa disertai sumber.

RAG banyak dipakai untuk pertanyaan tentang dokumen yang berubah, seperti kebijakan kampus, manual produk, atau berkas perkara. Model tidak perlu dilatih ulang setiap kali dokumennya berubah. Cukup perbarui basis dokumennya.

Batasnya juga nyata. Kalau dokumen yang diambil salah, jawabannya ikut salah. Kalau dokumennya sudah kedaluwarsa, jawabannya juga. Dan karena dokumen itu masuk ke dalam instruksi model, dokumen berisi perintah tersembunyi bisa dipakai untuk membajak perilaku model, gejala yang dikenal sebagai *prompt injection*.

**Terkait:** [Hallucination](#hallucination-halusinasi), [Large Language Model](#large-language-model-model-bahasa-besar), [Generative AI](#generative-ai-ai-generatif), [Privasi](#privasi-privacy)

### Robotika (Robotics)

**Robotika** adalah cabang AI yang menggabungkan kecerdasan, elektronika, dan mekanika untuk membangun mesin yang bisa bekerja secara otomatis dan adaptif.

Materi menyebut contoh Roomba, robot bedah da Vinci, dan lengan robot pabrik. Ketiganya berbeda tingkat otonominya. Roomba bergerak sendiri di ruangan sambil membersihkan lantai. Lengan robot pabrik mengulang gerakan yang sama dengan presisi tinggi. Robot bedah membantu dokter melakukan gerakan halus yang lebih stabil daripada tangan manusia.

Yang membuat robotika berbeda dari cabang AI lain adalah dunia fisiknya. Model yang salah di layar hanya menghasilkan jawaban yang salah. Model yang salah pada robot bisa merusak barang, melukai orang, atau menjatuhkan dirinya sendiri. Karena itu, robotika selalu berurusan dengan sensor, batas gerak, dan mekanisme keselamatan yang tidak bisa diabaikan.

Belakangan, istilah *embodied AI* dipakai untuk gagasan bahwa kecerdasan tidak bisa dipisahkan dari tubuh yang berinteraksi dengan dunia. Robot humanoid yang bisa berjalan dan memegang benda menjadi ujian yang jauh lebih sulit daripada chatbot, karena dunia nyata tidak punya daftar jawaban yang rapi.

**Terkait:** [Computer Vision](#computer-vision-visi-komputer), [Reinforcement Learning](#reinforcement-learning-pembelajaran-penguatan), [Fuzzy Logic](#fuzzy-logic-logika-fuzzy), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence)

## S

### Sejarah AI

**Sejarah AI** adalah perjalanan tujuh puluh tahun yang bisa dibagi menjadi empat era, dengan pola yang berulang: harapan meledak, kekecewaan datang, lalu bidangnya dibangun ulang di atas fondasi yang lebih baik.

Era pertama berlangsung dari 1956 sampai akhir 1970-an. Logic Theorist pada 1956 menjadi program pertama yang meniru penalaran logis manusia. Menjelang akhir era itu, sistem pakar seperti MYCIN sudah menunjukkan bahwa pengetahuan pakar bisa diformalkan, meskipun baru di era berikutnya sistem seperti itu benar-benar dijual sebagai produk. Para peneliti percaya bahwa mesin akan segera bisa melakukan hampir semua pekerjaan intelektual. Kenyataannya, komputer saat itu terlalu lambat dan terlalu kecil, dan bidang ini mandek dalam AI Winter pertama pada 1974 sampai 1980.

Era kedua berlangsung dari 1980 sampai 2000-an. Sistem pakar komersial yang menjamur pada 1980-an menunjukkan bahwa pengetahuan pakar bisa diformalkan dan dijual. Machine learning mulai tumbuh sebagai pendekatan alternatif. Pada 1997, Deep Blue mengalahkan Garry Kasparov dalam catur. Tetapi sistem pakar juga mahal dan rapuh, sehingga muncul AI Winter kedua pada 1987 sampai 1993.

Era ketiga berlangsung dari 2010 sampai 2020, dan sering disebut era deep learning dan big data. AlexNet pada 2012 menunjukkan bahwa jaringan saraf dalam bisa mengalahkan metode lama pada pengenalan gambar. AlphaGo mengalahkan Lee Sedol pada 2016. Pengenalan wajah, penerjemahan otomatis, dan kendaraan otonom menyusul. Yang berubah bukan gagasan dasarnya, melainkan data dan daya komputasi yang akhirnya tersedia.

Era keempat dimulai sekitar 2020, ketika model generatif dan foundation model masuk ke produk sehari-hari. GPT-3 muncul pada 2020, ChatGPT pada akhir 2022, lalu gelombang model gambar, audio, dan video. Pada 2025, GPT sudah sampai generasi kelima, dan model-model besar lain sudah beberapa kali berganti versi. Perubahan yang tadinya butuh puluhan tahun sekarang terasa terjadi dalam hitungan bulan.

Materi menyarankan satu hal yang layak diingat saat membaca berita AI hari ini: perhatikan polanya. Setiap era dimulai dengan janji besar, lalu sebagian janji itu gagal. Bedanya, kegagalan sekarang lebih terlihat publik karena produknya langsung dipakai orang banyak. Itu bukan alasan untuk sinis, tetapi alasan untuk membaca klaim dengan hati-hati.

**Terkait:** [AI Winter](#ai-winter), [Turing Test](#turing-test-uji-turing), [Dartmouth Conference](#dartmouth-conference), [Deep Blue](#deep-blue), [Deep Learning](#deep-learning-pembelajaran-mendalam), [Generative AI](#generative-ai-ai-generatif)

### Self-Supervised Learning (Pembelajaran Swasupervisi)

**Self-supervised learning** adalah gaya belajar di mana model membuat labelnya sendiri dari data mentah, tanpa memerlukan anotasi manusia.

Caranya dengan menciptakan teka-teki dari data itu sendiri. Pada teks, model bisa diminta menebak kata yang sengaja disembunyikan dalam sebuah kalimat. Pada gambar, model bisa diminta memprediksi bagian yang ditutup. Karena jawabannya sudah ada di data asli, model bisa belajar tanpa pelabelan manual.

Pendekatan inilah yang memungkinkan pelatihan dalam skala sangat besar. Memberi label pada jutaan dokumen secara manual tidak realistis dan sangat mahal. Membiarkan model menebak bagian yang hilang jauh lebih murah, dan hasilnya ternyata cukup untuk membangun pemahaman bahasa yang luas.

Materi menempatkan self-supervised learning sebagai gaya belajar yang menggerakkan AI sejak 2022, dengan GPT dan BERT sebagai contoh. Materi juga menambahkan catatan yang penting untuk bagian etika: model seperti ini butuh data mentah dalam jumlah luar biasa besar, dan data itu sebagian besar dikeruk dari internet. Di situlah persoalan privasi dimulai, karena teks yang kita tulis di forum, blog, atau media sosial bisa ikut menjadi bahan pelatihan tanpa kita sadari.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Large Language Model](#large-language-model-model-bahasa-besar), [GPT](#gpt-generative-pre-trained-transformer), [Privasi](#privasi-privacy)

### Semi-Supervised Learning (Pembelajaran Semiterbimbing)

**Semi-supervised learning** adalah gaya belajar yang menggabungkan sedikit data berlabel dengan banyak data tanpa label.

Gaya ini muncul dari kenyataan praktis. Data mentah biasanya melimpah, sedangkan label mahal. Kalau sebuah rumah sakit punya sepuluh ribu foto rontgen tetapi hanya lima ratus yang sudah ditandai oleh dokter, melatih model hanya dengan lima ratus foto akan membuang sebagian besar data yang tersedia.

Dengan semi-supervised learning, model dilatih pada bagian yang berlabel, lalu memakai pengetahuannya untuk memberi label sementara pada data yang belum berlabel. Label sementara itu dipakai untuk memperbaiki model, dan prosesnya bisa diulang beberapa kali.

Materi menyebut penerapannya pada klasifikasi wajah, penyortiran dokumen otomatis, dan rekomendasi film. Semua contoh itu punya ciri yang sama: ada sebagian data yang sudah rapi, dan ada tumpukan data lain yang belum sempat dirapikan.

Bedanya dengan self-supervised learning perlu diingat. Self-supervised tidak memakai label manusia sama sekali, karena labelnya dibentuk dari struktur data. Semi-supervised tetap memakai label manusia, hanya jumlahnya sedikit.

**Terkait:** [Supervised Learning](#supervised-learning-pembelajaran-terbimbing), [Unsupervised Learning](#unsupervised-learning-pembelajaran-tanpa-pengawasan), [Self-Supervised Learning](#self-supervised-learning-pembelajaran-swasupervisi), [Machine Learning](#machine-learning-pembelajaran-mesin)

### Speech Recognition (Pengenalan Ucapan)

**Speech recognition** adalah cabang AI yang mengubah ucapan manusia menjadi teks atau perintah.

Materi menyebut penerapannya pada Google Voice, perintah suara di mobil, dan notulensi otomatis rapat daring. Ketiganya bekerja dengan urutan yang mirip: suara ditangkap mikrofon, diubah menjadi sinyal digital, lalu model memperkirakan kata demi kata yang paling mungkin diucapkan.

Tantangannya lebih rumit daripada yang terlihat. Orang berbicara dengan kecepatan berbeda, logat berbeda, dan latar belakang suara yang berbeda. Dalam rapat, beberapa orang bisa bicara bersamaan, ada kata yang terpotong, dan ada istilah khusus yang tidak ada di kamus umum. Model harus menebak dengan konteks, bukan hanya dari bunyi.

Model pengenalan ucapan modern biasanya memakai jaringan saraf yang dilatih langsung dari pasangan suara dan teks, tanpa memecahnya menjadi banyak tahap seperti model lama. Kemampuannya melonjak setelah data latihnya cukup besar, dan sekarang notulensi otomatis sudah cukup baik untuk dipakai sehari-hari, meskipun tetap perlu diperiksa.

Suara juga termasuk data biometrik. Setiap rekaman membawa ciri yang bisa dipakai untuk mengenali pembicara, termasuk perasaan dan kondisi kesehatannya. Karena itu, layanan yang menyimpan rekaman suara menyimpan data yang jauh lebih sensitif daripada yang disadari penggunanya.

**Terkait:** [Natural Language Processing](#natural-language-processing-pemrosesan-bahasa-alami), [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [Multimodal](#multimodal-multimodalitas), [Data Pribadi](#data-pribadi-personal-data)

### Stranas KA

**Stranas KA** adalah Strategi Nasional Kecerdasan Artifisial 2020 sampai 2045, dokumen kebijakan yang menjadi pedoman pengembangan dan penerapan AI di Indonesia.

Dokumen ini disusun oleh BPPT, badan riset yang kini melebur ke BRIN, dan diluncurkan pada Agustus 2020. Isinya menetapkan arah jangka panjang, dengan lima sektor prioritas: kesehatan, reformasi birokrasi, pendidikan dan riset, ketahanan pangan, serta mobilitas dan kota cerdas.

Sektor-sektor itu dipilih karena dianggap bisa mempercepat transformasi digital dan meningkatkan daya saing. Contohnya layanan kesehatan yang lebih cepat, pemerintahan yang lebih efisien, dan kota yang lalu lintasnya lebih tertata. Ambisinya besar, sesuai rentang waktunya yang sampai dua puluh lima tahun.

Tetapi Stranas KA adalah dokumen kebijakan, bukan hukum. Ia tidak memuat sanksi dan tidak mewajibkan apa pun. Pelaksanaannya bergantung pada kementerian, lembaga, dan daerah yang memakai dokumen itu sebagai rujukan. Karena itu, keberhasilannya lebih ditentukan oleh anggaran dan koordinasi daripada oleh teks dokumennya.

Materi menyebut Stranas disusun Kementerian Komunikasi dan Informatika. Dalam praktiknya, penyusunannya melibatkan beberapa lembaga, dengan BPPT sebagai penyusun utama saat itu. Perbedaan atribusi kecil ini bukan hal penting, tetapi menunjukkan bahwa kebijakan AI di Indonesia sejak awal memang melibatkan banyak pihak, bukan satu kementerian saja.

**Terkait:** [Regulasi AI](#regulasi-ai-ai-regulation), [Rencana Etika AI Nasional](#rencana-etika-ai-nasional), [Tata Kelola AI](#tata-kelola-ai-ai-governance), [UU PDP](#uu-pdp)

### Supervised Learning (Pembelajaran Terbimbing)

**Supervised learning** adalah gaya belajar di mana model dilatih memakai data yang sudah berlabel, lalu diminta memprediksi keluaran untuk data baru.

Ini gaya yang paling mudah dijelaskan. Kita memberi model ribuan contoh, masing-masing dengan jawaban yang benar. Untuk penyaring spam, contohnya surel yang sudah ditandai "spam" atau "bukan spam". Model mempelajari ciri yang membedakan keduanya, lalu memakai ciri itu untuk menilai surel yang belum pernah dilihat.

Materi menyebut regresi linier, decision tree, dan SVM sebagai algoritma yang sering dipakai, dengan penerapan pada prediksi harga rumah, klasifikasi email, dan diagnosis penyakit. Dua jenis tugas utamanya adalah klasifikasi, yang memilih kategori, dan regresi, yang memperkirakan angka.

Kekuatan supervised learning ada pada kejelasan jawaban yang diinginkan. Karena labelnya diberikan manusia, kita tahu apa yang dianggap benar. Kelemahannya ada di label itu sendiri. Memberi label membutuhkan waktu dan biaya, dan label yang dibuat manusia bisa mengandung bias, inkonsistensi, atau kesalahan. Model akan belajar dari label itu, termasuk dari kesalahannya.

Karena itu, supervised learning bukan sekadar soal algoritma. Kualitas proyeknya sangat ditentukan oleh kualitas data berlabelnya. Ungkapan lama yang sering dipakai di bidang ini berlaku sepenuhnya: sampah masuk, sampah keluar.

**Terkait:** [Machine Learning](#machine-learning-pembelajaran-mesin), [Semi-Supervised Learning](#semi-supervised-learning-pembelajaran-semiterbimbing), [Overfitting](#overfitting), [Bias](#bias)

## T

### Tata Kelola AI (AI Governance)

**Tata kelola AI** adalah kerangka kerja untuk mengawasi dan mengevaluasi AI, mencakup kebijakan, proses, standar, dan pihak yang bertanggung jawab.

Bedanya dengan regulasi perlu dipahami. Regulasi adalah aturan hukum yang dibuat negara. Tata kelola lebih luas, karena mencakup juga aturan internal organisasi, prosedur audit, standar teknis, komite pengawas, dan kebiasaan kerja. Organisasi bisa punya tata kelola AI yang baik meskipun belum ada undang-undang AI di negaranya.

Tujuan regulasi dan tata kelola sudah saya sebutkan di entri Regulasi AI. Yang membedakan praktik tata kelola adalah cara tujuan itu dijalankan di dalam organisasi. Tujuan-tujuan itu bukan daftar yang bisa dicentang sekali, karena sering saling bertentangan. Pengawasan yang ketat mengurangi risiko, tetapi juga memperlambat pengembangan.

Dalam praktik, tata kelola AI yang berfungsi biasanya menjawab beberapa pertanyaan sederhana. Siapa yang menyetujui sebuah sistem dipakai? Data apa yang dipakai, dan dari mana asalnya? Bagaimana risikonya diukur? Kalau terjadi kesalahan, siapa yang dihubungi, dan bagaimana kejadiannya dilaporkan? Kalau pertanyaan itu tidak punya jawaban, tata kelolanya baru sebatas dokumen.

Di Indonesia, tata kelola AI masih tersebar di beberapa lembaga dan belum punya satu undang-undang payung. Surat edaran menteri, strategi nasional, dan rancangan pedoman etika berjalan berdampingan. Itu bukan keadaan yang ideal, tetapi juga bukan keadaan yang langka. Banyak negara berkembang menghadapi persoalan yang sama: teknologi bergerak lebih cepat daripada proses hukum.

**Terkait:** [Regulasi AI](#regulasi-ai-ai-regulation), [Etika AI](#etika-ai-ai-ethics), [NIST AI RMF](#nist-ai-rmf), [EU AI Act](#eu-ai-act), [Stranas KA](#stranas-ka)

### Tidak Merugikan (Non-Maleficence)

**Tidak merugikan** adalah prinsip bahwa AI tidak boleh dipakai untuk merugikan, memanipulasi, atau mengancam keamanan individu maupun masyarakat.

Prinsip ini terdengar seperti pernyataan moral yang jelas, tetapi penerapannya penuh pertimbangan. Hampir setiap teknologi bisa dipakai untuk hal buruk. Pisau bisa memotong sayur atau melukai orang. Pertanyaannya bukan apakah teknologinya bisa disalahgunakan, tetapi seberapa mudah penyalahgunaan itu terjadi dan seberapa besar kerugiannya.

Materi menempatkannya sebagai salah satu dari enam prinsip etika global. Contoh pelanggarannya banyak. Deepfake yang dipakai untuk pemerasan. Sistem rekomendasi yang sengaja memancing keterlibatan dengan memperkuat kemarahan. Model yang membantu menyusun pesan penipuan. Senjata otonom yang memilih target tanpa pengawasan manusia.

Prinsip ini juga menuntut kewaspadaan sebelum kerugian terjadi, bukan hanya penyesalan sesudahnya. Itu sebabnya uji coba, pembatasan penggunaan, dan pengawasan manusia masuk ke dalam etika, bukan hanya ke dalam urusan teknis. Kerugian yang tidak terduga tetap kerugian, dan pihak yang membuat sistem tetap punya tanggung jawab untuk mencarinya.

**Terkait:** [Kebaikan](#kebaikan-beneficence), [Berpusat pada Manusia](#berpusat-pada-manusia-human-centered), [Etika AI](#etika-ai-ai-ethics), [Deepfake](#deepfake), [Tata Kelola AI](#tata-kelola-ai-ai-governance)

### Transformer

**Transformer** adalah arsitektur jaringan saraf yang diperkenalkan pada 2017 dan menjadi dasar hampir semua model bahasa besar saat ini.

Gagasan utamanya adalah *self-attention*, yaitu mekanisme yang membuat model bisa menimbang hubungan antara semua bagian teks sekaligus, bukan membacanya berurutan kata demi kata. Kalimat "bank di tepi sungai" dan "bank tempat menabung" bisa dibedakan karena model melihat kata di sekitarnya, bukan hanya kata itu sendiri.

Sebelum transformer, model bahasa banyak memakai arsitektur berulang yang memproses teks dari kiri ke kanan. Cara itu lambat dan mudah kehilangan konteks pada kalimat panjang. Transformer memproses teks secara paralel, sehingga bisa dilatih jauh lebih cepat dan menangani konteks yang lebih panjang.

Karena itu, transformer menjadi mesin di balik GPT, BERT, Gemini, Claude, dan banyak model lain. Ketika orang membicarakan "model bahasa besar", arsitektur yang dimaksud hampir selalu transformer. Ukuran konteks yang bisa ditangani, jumlah parameter, dan kualitas datanya menentukan seberapa mampu model itu.

Namun transformer bukan solusi untuk semua hal. Ia boros memori, terutama untuk konteks yang sangat panjang, dan biaya pelatihannya besar. Beberapa arsitektur alternatif sedang dicoba, tetapi sampai sekarang transformer masih menjadi pilihan utama.

**Terkait:** [Large Language Model](#large-language-model-model-bahasa-besar), [GPT](#gpt-generative-pre-trained-transformer), [Neural Networks](#neural-networks-jaringan-saraf-tiruan), [Foundation Model](#foundation-model-model-fondasi)

### Transparansi (Transparency)

**Transparansi** adalah prinsip bahwa cara kerja sistem dan dasar pengambilan keputusannya harus bisa dijelaskan dan dipahami manusia.

Transparansi punya beberapa tingkat. Tingkat paling dasar adalah keterbukaan bahwa AI sedang dipakai. Banyak orang tidak tahu bahwa mereka sedang berbicara dengan chatbot, atau bahwa keputusan atas pengajuan mereka dibuat oleh model. Tingkat berikutnya adalah keterbukaan tentang data dan cara model dilatih. Tingkat paling dalam adalah penjelasan tentang alasan keputusan tertentu.

Tidak semua tingkat itu mudah dicapai. Penjelasan mendalam bisa membocorkan rahasia perusahaan, dan penjelasan yang terlalu terbuka bisa dipakai orang untuk mencari celah. Ada juga masalah yang lebih mendasar: model yang sangat rumit belum tentu bisa dijelaskan dengan akurat, bahkan oleh pembuatnya.

Karena itu, transparansi bukan sinonim dari interpretabilitas. Transparansi bisa berarti mengungkapkan bahwa sistem ada, siapa yang bertanggung jawab, dan data apa yang dipakai. Interpretabilitas berarti menjelaskan mengapa satu keputusan keluar. Dua-duanya penting, tetapi menjawab pertanyaan yang berbeda.

EU AI Act memasukkan kewajiban transparansi untuk sistem dengan risiko terbatas, misalnya kewajiban memberi tahu pengguna bahwa mereka berinteraksi dengan AI dan kewajiban menandai konten sintetis. Aturan itu mulai berlaku pada Agustus 2026, meskipun sebagian kewajiban lain ditunda.

**Terkait:** [Interpretabilitas](#interpretabilitas-interpretability), [Akuntabilitas](#akuntabilitas-accountability), [Etika AI](#etika-ai-ai-ethics), [EU AI Act](#eu-ai-act), [XAI](#xai-explainable-ai)

### Turing Test (Uji Turing)

**Turing Test** adalah uji yang diajukan Alan Turing pada 1950 untuk menilai apakah mesin bisa menunjukkan perilaku yang tidak bisa dibedakan dari manusia.

Bentuk aslinya disebut permainan imitasi. Seorang penilai bercakap-cakap lewat teks dengan dua lawan, satu manusia dan satu mesin, tanpa tahu mana yang mana. Kalau penilai tidak bisa membedakan mesin dari manusia dengan andal, mesin itu dianggap lulus.

Uji ini menarik karena mengubah pertanyaan "apakah mesin bisa berpikir" menjadi pertanyaan yang bisa diuji: apakah perilakunya bisa dibedakan. Turing sendiri menyadari bahwa uji ini mengukur perilaku, bukan kesadaran. Ia hanya mencari cara yang lebih praktis untuk membahas pertanyaan yang sangat sulit.

Kritiknya datang dari banyak arah. John Searle mengajukan argumen ruang cina pada 1980: sebuah sistem bisa menjawab pertanyaan dalam bahasa Mandarin dengan mengikuti aturan tanpa memahami bahasa itu. Kalau begitu, lulus uji Turing belum berarti memahami apa pun. Kritik lain menyoroti bahwa manusia bisa menipu penilai dengan meniru gaya bicara mesin, atau sebaliknya.

Model bahasa besar sekarang bisa lulus versi percakapan singkat dari uji ini, dan itu membuat uji Turing kembali dibicarakan. Tetapi banyak peneliti berpendapat bahwa uji itu sudah kehilangan gunanya. Ia mengukur kemampuan meniru percakapan. Kemampuan model sekarang jauh lebih luas daripada percakapan, tetapi tetap jauh lebih sempit daripada kemampuan manusia secara umum.

**Terkait:** [Empat Pendekatan AI](#empat-pendekatan-ai), [Sejarah AI](#sejarah-ai), [Kecerdasan Buatan](#kecerdasan-buatan-artificial-intelligence), [General AI](#general-ai-ai-umum)

## U

### UNESCO

**UNESCO** adalah organisasi PBB untuk pendidikan, ilmu pengetahuan, dan kebudayaan yang pada 2021 menerbitkan rekomendasi etika kecerdasan buatan.

Rekomendasi itu diadopsi pada 23 November 2021 oleh Konferensi Umum ke-41, dengan dukungan 193 negara anggota. Isinya bukan aturan yang mengikat, melainkan nilai dan prinsip yang sebaiknya diikuti. Empat nilai intinya adalah hak asasi manusia dan martabat, masyarakat yang adil, keberagaman, serta keberlanjutan lingkungan.

Dari nilai itu diturunkan sepuluh prinsip, antara lain proporsionalitas, keselamatan, privasi, transparansi, pengawasan manusia, keadilan, dan akuntabilitas. Dokumen ini juga membahas area kebijakan yang perlu diperhatikan negara, seperti evaluasi dampak, tata kelola data, dan pengembangan kapasitas.

Bagi Indonesia, rekomendasi UNESCO relevan karena menjadi salah satu rujukan internasional ketika pemerintah menyusun kerangka etika AI nasional. Prinsip yang ada di UNESCO dan OECD saling melengkapi, meskipun keduanya tidak bisa dipakai untuk menuntut perusahaan di pengadilan. Kekuatan dokumen seperti ini lebih pada bahasa bersama, bukan sanksi.

**Terkait:** [Etika AI](#etika-ai-ai-ethics), [OECD AI Principles](#oecd-ai-principles), [Rencana Etika AI Nasional](#rencana-etika-ai-nasional), [Tata Kelola AI](#tata-kelola-ai-ai-governance)

### Unsupervised Learning (Pembelajaran Tanpa Pengawasan)

**Unsupervised learning** adalah gaya belajar yang menganalisis data tanpa label untuk menemukan pola atau kelompok yang tersembunyi.

Bedanya dengan supervised learning sederhana. Kalau supervised learning diberi contoh beserta jawabannya, unsupervised learning hanya diberi data mentah. Model tidak tahu apa yang "benar", jadi ia mencari struktur yang muncul dengan sendirinya.

Materi menyebut K-Means dan PCA sebagai algoritma yang sering dipakai, dengan penerapan pada segmentasi pelanggan, analisis perilaku, dan deteksi anomali transaksi. Contoh yang mudah dibayangkan: sebuah toko punya data pembelian ribuan pelanggan, lalu model menemukan bahwa pembeli bisa dikelompokkan menjadi beberapa pola yang berbeda. Tidak ada label "pelanggan setia" di data, tetapi kelompok itu muncul dari kesamaan perilaku.

Kekuatan pendekatan ini adalah bisa menemukan hal yang tidak kita duga. Kelemahannya, hasilnya lebih sulit dinilai. Karena tidak ada jawaban yang benar, kita tidak bisa dengan mudah mengatakan bahwa pengelompokan itu tepat. Dua analis bisa menafsirkan kelompok yang sama dengan cara berbeda.

Unsupervised learning juga dipakai untuk meringkas data, misalnya mengurangi ratusan kolom menjadi beberapa dimensi yang lebih mudah divisualisasikan. Di era model besar, batas antara unsupervised dan self-supervised menjadi kabur, karena keduanya sama-sama bekerja tanpa label manusia.

**Terkait:** [Supervised Learning](#supervised-learning-pembelajaran-terbimbing), [Semi-Supervised Learning](#semi-supervised-learning-pembelajaran-semiterbimbing), [Self-Supervised Learning](#self-supervised-learning-pembelajaran-swasupervisi), [Machine Learning](#machine-learning-pembelajaran-mesin)

### UU PDP

**UU PDP** adalah Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi, landasan hukum utama privasi data di Indonesia.

Undang-undang ini disahkan dan diundangkan pada 17 Oktober 2022. Masa transisinya dua tahun, sehingga kewajiban penuh baru berlaku pada 17 Oktober 2024. Sejak tanggal itu, organisasi yang mengumpulkan dan memproses data pribadi harus memenuhi kewajiban yang sudah ditetapkan, meskipun aturan pelaksana dan lembaga pengawasnya menyusul kemudian.

Isinya mengatur pengumpulan, pemrosesan, penyimpanan, dan penghapusan data pribadi. Pemilik data punya hak untuk mendapat informasi, mengakses, mengoreksi, menghapus, memindahkan, dan menolak pemrosesan tertentu. Organisasi punya kewajiban untuk menjaga keamanan, memberi tahu jika terjadi kebocoran, dan menghapus data ketika tujuannya sudah selesai.

Kaitannya dengan AI sangat langsung. Sistem AI membutuhkan data, dan sebagian besar data yang dibutuhkan adalah data pribadi. Mulai dari foto wajah untuk pengenalan, rekaman suara untuk transkripsi, sampai riwayat transaksi untuk penilaian kredit. Tanpa dasar yang sah, pengumpulan data itu melanggar undang-undang, bukan hanya melanggar etika.

Aturan pelaksananya, PP Nomor 33 Tahun 2026, baru berlaku pada 16 Januari 2027. Artinya, kewajiban hukum sudah ada, tetapi teknis penegakannya masih bertahap. Bagi organisasi, ini masa peralihan yang berguna untuk membenahi kebijakan sebelum pengawas benar-benar berjalan.

**Terkait:** [GDPR](#gdpr-general-data-protection-regulation), [Data Pribadi](#data-pribadi-personal-data), [Privasi](#privasi-privacy), [Hak untuk Dilupakan](#hak-untuk-dilupakan-right-to-be-forgotten), [Regulasi AI](#regulasi-ai-ai-regulation)

## X

### XAI (Explainable AI)

**XAI** atau *explainable AI* adalah kumpulan teknik untuk membuat keputusan model AI bisa dipahami manusia.

Istilah ini sering tertukar dengan interpretabilitas, padahal arahnya berlawanan. Interpretabilitas adalah sifat model yang memang mudah dijelaskan. XAI adalah usaha menambahkan penjelasan pada model yang sulit dijelaskan, biasanya setelah model itu selesai dilatih.

Tekniknya bermacam-macam. Ada yang menunjukkan bagian input yang paling berpengaruh pada keputusan, misalnya bagian gambar mana yang membuat model menyimpulkan "kucing". Ada yang membuat contoh pembanding: jika satu fitur diubah, apakah keputusannya berubah? Ada juga yang melatih model sederhana untuk meniru perilaku model rumit, lalu menjelaskan model sederhana itu.

Kegunaannya paling terasa pada keputusan yang berdampak besar. Bank yang menolak kredit perlu bisa menjelaskan alasan penolakan. Rumah sakit yang memakai bantuan diagnosis perlu bisa memeriksa apakah modelnya melihat hal yang benar. Tim keamanan yang memblokir transaksi perlu tahu apa yang memicu blokir, agar tidak menghapus aturan yang sebenarnya tepat.

Batasnya juga perlu disebut. Penjelasan XAI adalah perkiraan, bukan kebenaran mutlak tentang cara model bekerja. Penjelasan bisa menyesatkan kalau tekniknya dipilih sembarangan, dan penjelasan yang terdengar meyakinkan belum tentu sesuai dengan alasan sebenarnya. Jadi XAI membantu manusia memeriksa, tetapi tidak menggantikan pemeriksaan itu sendiri.

**Terkait:** [Interpretabilitas](#interpretabilitas-interpretability), [Transparansi](#transparansi-transparency), [Akuntabilitas](#akuntabilitas-accountability), [Etika AI](#etika-ai-ai-ethics)

## Kesimpulan

Setelah membaca semua istilah tadi, mungkin kelihatan bahwa kecerdasan buatan bukan satu benda.

Di balik satu tombol yang menyarankan kata berikutnya, ada agen yang mengamati, model yang menebak, data yang menopang, dan manusia yang memutuskan kapan tebakan itu dianggap cukup baik. Sebagian besar sistem yang kita pakai adalah narrow AI, hebat pada satu tugas dan tidak berguna di luar tugas itu. Yang membuatnya terasa pintar adalah kelancaran menyampaikan hasil, bukan pemahaman yang benar-benar umum.

Materi Pertemuan 15 juga membuat saya melihat bagaimana bagian-bagian ini menyatu. Definisi menentukan batas klaim yang boleh dibuat, cabang dan gaya belajar menjelaskan cara sistem dibangun, lalu etika dan aturan menentukan siapa yang harus menjawab ketika sistem itu salah. Yang menghubungkan semuanya bukan teknologi, tetapi keputusan manusia tentang tujuan dan batas.

Menariknya, bagian tersulit bukan melatih modelnya. Data, komputasi, dan arsitektur sudah cukup matang untuk banyak tugas. Yang masih sulit adalah memutuskan untuk apa model itu dipakai, data siapa yang diambil, siapa yang menanggung risikonya, dan bagaimana keputusannya bisa diperiksa. Pertanyaan-pertanyaan itu tidak bisa dijawab oleh model, karena jawabannya mengandung nilai yang tidak ada di data.

Sepanjang semester, glosarium ini tumbuh dari istilah perangkat keras sampai istilah etika. Setiap part menambah kosakata, tetapi juga menambah kesadaran bahwa istilah teknologi jarang berdiri sendiri. RAM berkaitan dengan cache, cache berkaitan dengan CPU, CPU berkaitan dengan GPU, GPU berkaitan dengan model bahasa, model bahasa berkaitan dengan data pribadi, dan data pribadi berkaitan dengan undang-undang. Rantainya panjang, dan ujungnya selalu manusia.

Kalau teman-teman ingin melanjutkan dari sini, mulailah dari sistem AI yang paling dekat. Pilih satu yang benar-benar dipakai setiap hari, misalnya pengenalan wajah di ponsel, rekomendasi video, atau peta. Lalu tanyakan tiga hal. Data apa yang dipakai sistem itu? Keputusan apa yang ia ambil untuk kita? Dan siapa yang dirugikan kalau keputusan itu salah?

Tiga pertanyaan itu tidak akan menghasilkan jawaban lengkap, karena perusahaan biasanya tidak membuka semuanya. Tetapi bertanya sudah mengubah cara kita memakai sistem itu. Kita berhenti menganggapnya sebagai fitur yang netral, dan mulai melihatnya sebagai keputusan yang dibuat orang lain untuk kita.

Pada akhirnya, AI bukan mesin yang tahu. Ia mesin yang menebak dengan sangat baik, dan bagian kita adalah memutuskan tebakan mana yang layak dipercaya.


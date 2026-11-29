---
title: "Glosarium Pengantar TI Part 7"
date: 2026-11-26T11:16:00+07:00
draft: false
tags: ["Glosarium", "Teknologi Informasi", "Pemrograman", "Algoritma", "Java", "Pemrograman Berorientasi Objek", "Paradigma Pemrograman", "Logika"]
categories: ["Glosarium", "Teknologi"]
summary: "Glosarium istilah pemrograman, dari logika dan tiga syarat algoritma sampai pseudocode, lima paradigma, empat pilar OOP, serta tipe data, operator, percabangan, dan perulangan dalam Java."
ShowToc: true
TocOpen: false
series: []

cover:
    image: "cover.png"
    alt: "Konsep dasar pemrograman mengelilingi sepasang kurung kurawal"
    caption: ""
    relative: true
---

## Pendahuluan

Ada satu kebiasaan yang hampir selalu muncul di awal semester: dosen memberi tugas membuat program, dan kita langsung membuka editor kode.

Kursor berkedip di baris pertama. Tangan sudah siap mengetik `public class`, padahal soalnya belum selesai dibaca sampai habis. Yang penting kelihatan sedang mengerjakan sesuatu.

Beberapa jam kemudian programnya jalan. Kita menutup laptop, mengumpulkan tugas, dan merasa sudah belajar pemrograman. Sampai minggu berikutnya ada tugas serupa, dan semuanya dimulai lagi dari nol dengan cara yang sama.

Materi Pertemuan 12 justru berangkat dari kebiasaan itu. Kalimat pembukanya sederhana: pemrograman adalah proses berpikir terstruktur untuk memecahkan masalah menggunakan komputer, bukan kegiatan mengetik perintah sampai programnya jalan.

Urutannya dibalik. Berpikirnya dulu, mengetiknya belakangan.

Dari situ, pekerjaan programmer jadi terlihat berbeda. Ia bukan penulis instruksi mesin, tetapi perancang solusi logis yang kemudian diterjemahkan ke bahasa yang dimengerti komputer. Ada tiga hal yang dikerjakan sebelum kode pertama ditulis: **analisis** untuk memahami masalahnya, **perencanaan** untuk menentukan urutan langkah dan batasannya, serta **kreativitas** untuk menemukan jalan sederhana di tengah masalah yang rumit.

Karena itu, pemrograman bukan cuma keterampilan teknis. Ia juga aktivitas berpikir. Dan seperti kebiasaan berpikir lainnya, ia tidak muncul sendiri saat kita menekan tombol run.

Posisinya dalam rekayasa perangkat lunak juga jelas. Di [part 6](/posts/glosarium-pengantar-ti-part-6/), [SDLC](/posts/glosarium-pengantar-ti-part-6/#sdlc-software-development-life-cycle) punya tujuh tahap, dan pemrograman adalah tahap [implementasi](/posts/glosarium-pengantar-ti-part-6/#implementasi-implementation). Kebutuhan, [diagram UML](/posts/glosarium-pengantar-ti-part-6/#uml-unified-modeling-language), dan arsitektur yang dirancang sebelumnya semuanya bermuara ke satu titik: kode yang bekerja dan bisa dipelihara.

Kalimat yang paling saya ingat dari bagian itu sederhana. Kode yang jalan tapi tidak bisa dipelihara baru menyelesaikan setengah masalah.

Di part 6 saya juga sempat menulis bahwa pemrograman adalah kegiatan menerjemahkan solusi yang sudah diketahui ke dalam bahasa pemrograman. Definisi itu tidak salah. Ia hanya dimulai dari titik ketika solusinya sudah ketemu, dan dalam praktiknya justru titik itulah yang paling lama dicapai. Menerjemahkan solusi yang belum ada adalah pekerjaan yang berbeda, dan di situlah analisis, algoritma, serta paradigma masuk.

Part [1](/posts/glosarium-pengantar-ti-part-1/) dan [2](/posts/glosarium-pengantar-ti-part-2/) membahas dasar perangkat keras dan lunak serta istilah cloud dan keamanan. Part [3](/posts/glosarium-pengantar-ti-part-3/) membahas profesi di bidang TI, part [4](/posts/glosarium-pengantar-ti-part-4/) sistem informasi, part [5](/posts/glosarium-pengantar-ti-part-5/) basis data, dan part [6](/posts/glosarium-pengantar-ti-part-6/) rekayasa perangkat lunak. Di part ketujuh ini, ceritanya turun satu tingkat lagi, ke dalam kode yang ditulis di tahap implementasi tadi.

Satu catatan kecil sebelum masuk. Semua contoh kode di sini memakai Java, karena bahasa itulah yang dipakai di kelas, bukan karena Java bahasa terbaik. Logika yang sama bisa ditulis di Python, C, atau apa pun yang sedang teman-teman pelajari.

Sama seperti sebelumnya, istilahnya saya susun alfabetis. Istilah yang berkaitan saya tautkan, jadi teman-teman bisa masuk dari mana saja dan mengikuti alurnya.

### Mulai membaca dari mana?

Kalau masih bingung mau mulai dari mana, beberapa jalur ini mungkin bisa membantu:

- **Dari definisi ke rantai berpikir:** [pemrograman](#pemrograman-programming) → [programmer](#programmer) → [logika](#logika-logic) → [algoritma](#algoritma-algorithm) → [pseudocode](#pseudocode) → [program](#program).

- **Lima paradigma:** [paradigma pemrograman](#paradigma-pemrograman-programming-paradigm) → [prosedural](#prosedural-procedural) → [berorientasi objek](#berorientasi-objek-object-oriented-programming) → [fungsional](#fungsional-functional) → [deklaratif](#deklaratif-declarative) → [berbasis logika](#berbasis-logika-logic-programming).

- **Empat pilar:** [empat pilar OOP](#empat-pilar-oop) → [enkapsulasi](#enkapsulasi-encapsulation) → [abstraksi](#abstraksi-abstraction) → [inheritance](#inheritance-pewarisan) → [polimorfisme](#polimorfisme-polymorphism).

- **Bahan penyusun:** [tiga struktur dasar](#tiga-struktur-dasar-three-basic-structures) → [tipe data](#tipe-data-data-type) → [variabel](#variabel-variable) → [operator](#operator) → [operator relasional](#operator-relasional) → [percabangan](#percabangan-branching) → [perulangan](#perulangan-looping).

- **Tiga perulangan:** [for](#for-perulangan-for) → [while](#while-perulangan-while) → [do-while](#do-while-perulangan-do-while) → [infinite loop](#infinite-loop-perulangan-tak-berujung).

- **Jebakan pemula:** [sintaks](#sintaks-syntax) → [operator relasional](#operator-relasional) → [strongly typed](#strongly-typed-tipe-data-kuat) → [infinite loop](#infinite-loop-perulangan-tak-berujung).

## Isi

## A

### Abstraksi (Abstraction)

**Abstraksi** adalah menyembunyikan kerumitan di balik sesuatu yang hanya menampilkan bagian yang perlu diketahui.

Bedanya dengan [enkapsulasi](#enkapsulasi-encapsulation) tipis tetapi penting. Enkapsulasi soal siapa yang boleh menyentuh data. Abstraksi soal apa yang perlu diketahui orang lain. Pada program [empat pilar](#empat-pilar-oop), `getNama()` membuka nama mahasiswa tanpa membocorkan bahwa nama itu disimpan di field `private` bertipe teks, atau bahwa ia diperiksa dulu sebelum dikembalikan.

Di kehidupan sehari-hari, kita memakai remote televisi tanpa tahu rangkaian di dalamnya. Tombol volume bekerja, dan itu cukup. Programmer menikmati hal yang sama setiap kali memanggil fungsi pustaka: kita tahu `System.out.println` akan mencetak ke layar, tanpa perlu tahu bagaimana ia berbicara dengan sistem operasi.

Abstraksi yang baik menyembunyikan detail yang tidak membantu pengambilan keputusan. Abstraksi yang buruk melakukan sebaliknya. Fungsi bernama `proses()` yang menerima sepuluh parameter justru memaksa pembacanya menebak, sedangkan nama seperti `hitungLuas(p, l)` sudah menjelaskan dirinya sendiri.

**Terkait:** [Enkapsulasi (Encapsulation)](#enkapsulasi-encapsulation), [Empat Pilar OOP](#empat-pilar-oop), [Kelas (Class)](#kelas-class)

### Algoritma (Algorithm)

**Algoritma** adalah rangkaian langkah sistematis untuk menyelesaikan masalah. Ia baru disebut algoritma kalau memenuhi tiga syarat wajib, dan kurang satu berarti bukan algoritma.

Syaratnya tiga. **Jelas dan pasti**, artinya tidak ada langkah yang bisa ditafsirkan dua cara. **Terbatas**, artinya ada awal dan akhir yang jelas. **Efektif**, artinya selesai dalam waktu dan sumber daya yang wajar.

Di [part 2](/posts/glosarium-pengantar-ti-part-2/#algoritma), saya menulis algoritma sebagai urutan langkah membuat teh. Materi ini menambahkan alasan mengapa urutan itu layak disebut algoritma. Bandingkan dengan resep yang berbunyi "tambahkan garam secukupnya, lalu masak sampai matang". Dua-duanya gagal. "Secukupnya" melanggar syarat jelas dan pasti, "sampai matang" melanggar syarat terbatas karena tidak ada yang bisa memastikan kapan prosesnya selesai.

Contoh yang lebih dekat dengan komputer: menentukan bilangan terbesar dari dua angka. Langkahnya empat. Baca dua nilai, bandingkan, cetak yang lebih besar, selesai. Empat langkah itu tidak bergantung pada bahasa apa pun.

```java
public class BilanganTerbesar {
    public static void main(String[] args) {
        int a = 17;
        int b = 42;

        if (a > b) {
            System.out.println("A lebih besar");
        } else {
            System.out.println("B lebih besar");
        }
    }
}
```

Program di atas mencetak "B lebih besar". Langkah pertama algoritma menjadi dua variabel, langkah kedua dan ketiga menjadi satu `if-else`, dan langkah keempat adalah program yang selesai sendiri. Kalau nilai `a` diubah menjadi 99 lalu dijalankan ulang, keluarannya berbalik menjadi "A lebih besar". Logikanya tidak berubah, hanya datanya.

Itulah sebabnya memahami algoritma lebih penting daripada menguasai satu bahasa. Terjemahkan langkah yang sama ke Python atau C, sintaksnya berubah, urutannya tetap.

**Terkait:** [Pseudocode](#pseudocode), [Flowchart](#flowchart), [Program](#program), [Infinite Loop (Perulangan Tak Berujung)](#infinite-loop-perulangan-tak-berujung)

## B

### Berbasis Logika (Logic Programming)

**Berbasis logika** adalah paradigma di mana programmer menulis fakta dan aturan, lalu sistem yang melakukan penalaran untuk menemukan jawabannya.

Kita tidak menulis langkah pencarian. Kita menuliskan bahwa Budi adalah mahasiswa, bahwa setiap mahasiswa punya kartu tanda mahasiswa, lalu sistem menyimpulkan bahwa Budi punya kartu tanda mahasiswa. Bahasa yang paling sering dipakai untuk gaya ini adalah Prolog.

Paradigma ini adalah fondasi kecerdasan buatan generasi awal, ketika orang percaya bahwa mesin cerdas berarti mesin yang bisa menalar dari aturan. Sekarang ia jarang dipakai untuk aplikasi bisnis biasa, tetapi idenya masih hidup di sistem pakar, pemrosesan bahasa alami, dan mesin inferensi.

Bedanya dengan [deklaratif](#deklaratif-declarative) ada pada bentuk masukannya. Deklaratif menerima pertanyaan atas data yang sudah ada, misalnya "ambil nama mahasiswa yang nilainya di atas 80". Berbasis logika menerima sekumpulan aturan, lalu menurunkan kesimpulan baru dari aturan itu.

**Terkait:** [Deklaratif (Declarative)](#deklaratif-declarative), [Fungsional (Functional)](#fungsional-functional), [Paradigma Pemrograman (Programming Paradigm)](#paradigma-pemrograman-programming-paradigm)

### Berorientasi Objek (Object-Oriented Programming)

**Berorientasi objek** atau **OOP** adalah paradigma yang memandang sistem sebagai kumpulan objek yang saling berinteraksi. Setiap objek mewakili entitas, punya data sendiri, dan punya perilaku sendiri.

Paradigma ini lahir dari keterbatasan cara [prosedural](#prosedural-procedural). Ketika program tumbuh, data tersebar di banyak fungsi, dan satu perubahan kecil bisa merusak bagian lain yang tidak terlihat hubungannya. OOP menjawabnya dengan menempelkan data dan perilaku pada tempat yang sama.

Contoh paling ringkas adalah menghitung luas persegi panjang. Versi prosedural-nya menyerahkan angka ke sebuah fungsi, dan fungsi itu tidak memiliki datanya. Versi objeknya berbeda: datanya tinggal di dalam objek, dan kita meminta luasnya kepada objek itu sendiri.

```java
class Persegi {
    double panjang, lebar;

    double luas() {
        return panjang * lebar;
    }
}

public class LuasOOP {
    public static void main(String[] args) {
        Persegi p = new Persegi();
        p.panjang = 8;
        p.lebar = 5;
        System.out.println("Luas = " + p.luas());
    }
}
```

Keluarannya sama dengan versi prosedural, yaitu 40.0. Yang berubah bukan hasilnya, melainkan siapa yang memiliki datanya. Versi prosedural bisa dilihat di bagian [prosedural](#prosedural-procedural).

Kekurangan OOP juga nyata, dan materi menyebutnya tanpa ragu. Hierarki kelas yang terlalu dalam membuat desain kaku, dan OOP sering disalahgunakan untuk hal-hal yang cukup diselesaikan satu fungsi. Warisan yang dipaksakan demi menghemat ketikan adalah salah satu penyebabnya.

**Terkait:** [Empat Pilar OOP](#empat-pilar-oop), [Kelas (Class)](#kelas-class), [Objek (Object)](#objek-object), [Prosedural (Procedural)](#prosedural-procedural)

### Boolean (Logika Boolean)

**Boolean** adalah sistem dua nilai, benar dan salah, yang biasanya ditulis `true` dan `false` atau 1 dan 0.

Komputer tidak berpikir seperti manusia. Ia hanya mengeksekusi instruksi logis, dan setiap keputusan yang diambilnya pada akhirnya berbentuk pertanyaan Boolean. Apakah nilai ini lebih besar dari 75. Apakah sisa baginya nol. Apakah kedua syarat terpenuhi.

Karena hanya ada dua kemungkinan, semua kondisi yang terasa abu-abu harus dipaksa menjadi tegas sebelum bisa diproses. "Mahasiswa aktif" bukan nilai yang bisa disimpan apa adanya. Ia harus diterjemahkan menjadi aturan yang bisa diperiksa, misalnya jumlah SKS lebih dari 12 dan pembayaran sudah lunas. Pekerjaan menerjemahkan itu bagian dari [analisis](#logika-logic), bukan bagian dari sintaks.

Di sinilah banyak program pemula runtuh. Kondisinya ditulis setengah hati, lalu hasilnya membingungkan. Padahal yang membingungkan bukan komputernya, melainkan aturan yang belum selesai dipikirkan.

**Terkait:** [Logika (Logic)](#logika-logic), [Operator Relasional](#operator-relasional), [Percabangan (Branching)](#percabangan-branching)

## D

### Deklaratif (Declarative)

**Deklaratif** adalah paradigma di mana kita menulis apa yang ingin dicapai, dan mesin yang menentukan cara mencapainya.

Contohnya satu baris SQL: ambil nama dari tabel mahasiswa yang nilainya di atas 80. Kita tidak memberi tahu database apakah ia harus membaca tabel dari awal, memakai indeks, atau mengurutkan hasilnya lebih dulu. Kita hanya menyatakan hasil yang diinginkan. [SQL](/posts/glosarium-pengantar-ti-part-5/#sql-structured-query-language) di [part 5](/posts/glosarium-pengantar-ti-part-5/) adalah contoh paling akrab dari gaya ini.

HTML juga bekerja dengan cara serupa. Kita menulis bahwa sebuah teks adalah judul, bukan instruksi tentang cara menggambar hurufnya. Peramban yang memutuskan ukuran, ketebalan, dan jaraknya.

Harga yang dibayar adalah kontrol. Karena mesin yang memilih langkahnya, kita tidak bisa memastikan urutan kerja atau menambal performa dengan cara yang tepat. Untuk sebagian besar pekerjaan, itu melegakan. Untuk bagian yang benar-benar lambat, programmer biasanya turun satu tingkat dan menulis instruksi yang lebih eksplisit.

**Terkait:** [Berbasis Logika (Logic Programming)](#berbasis-logika-logic-programming), [Fungsional (Functional)](#fungsional-functional), [Paradigma Pemrograman (Programming Paradigm)](#paradigma-pemrograman-programming-paradigm)

### Do-While (Perulangan do-while)

**Do-while** adalah perulangan yang menjalankan bloknya minimal satu kali, baru sesudah itu memeriksa kondisinya.

Urutannya sengaja dibalik. Pada [while](#while-perulangan-while), kondisi diperiksa lebih dulu, sehingga blok bisa tidak dijalankan sama sekali. Pada do-while, blok dijalankan dulu, jadi nol kali eksekusi tidak mungkin terjadi.

Bentuk ini cocok untuk hal yang memang harus terjadi sekali, misalnya menampilkan menu lalu menanyakan pilihan pengguna. Menu harus muncul minimal sekali, dan pengulangan berhenti ketika pengguna memilih keluar. Kalau memakai while, kita harus mengatur kondisi awal secara artifisial supaya menu tetap tampil pertama kali.

Konsekuensinya juga perlu diingat. Untuk memproses daftar yang mungkin kosong, do-while justru berbahaya karena bloknya tetap berjalan walaupun tidak ada data. Memilih perulangan bukan soal selera, melainkan soal apa yang kita ketahui di awal.

**Terkait:** [While (Perulangan while)](#while-perulangan-while), [For (Perulangan for)](#for-perulangan-for), [Perulangan (Looping)](#perulangan-looping)

## E

### Empat Pilar OOP

**Empat pilar OOP** adalah empat gagasan yang menopang [pemrograman berorientasi objek](#berorientasi-objek-object-oriented-programming): [enkapsulasi](#enkapsulasi-encapsulation), [abstraksi](#abstraksi-abstraction), [inheritance](#inheritance-pewarisan), dan [polimorfisme](#polimorfisme-polymorphism).

Keempatnya berangkat dari naluri yang sama: sembunyikan yang tidak perlu, gunakan ulang yang perlu. Kalau dipisah-pisah, masing-masing terdengar seperti istilah hafalan. Kalau dilihat dalam satu program kecil, keempatnya justru saling melengkapi.

```java
class Hewan {
    private String nama;
    Hewan(String nama) { this.nama = nama; }
    String getNama() { return nama; }
    String suara() { return "..."; }
}

class Kucing extends Hewan {
    Kucing(String n) { super(n); }
    @Override
    String suara() { return "Meong"; }
}

public class EmpatPilar {
    public static void main(String[] args) {
        Hewan h = new Kucing("Si Belang");
        System.out.println(h.getNama() + " -> " + h.suara());
    }
}
```

Program di atas mencetak "Si Belang -> Meong", dan keempat pilarnya ada di dalamnya.

1. **Enkapsulasi.** `nama` bersifat `private`, jadi tidak ada yang bisa menyentuhnya langsung dari luar kelas.
2. **Abstraksi.** `getNama()` hanya membuka yang perlu, dan menyembunyikan cara nama itu disimpan.
3. **Inheritance.** `Kucing extends Hewan`, sehingga ia mendapat `getNama()` tanpa menulis ulang.
4. **Polimorfisme.** Variabelnya bertipe `Hewan`, tetapi `suara()` yang dijalankan adalah milik `Kucing`.

Yang membuat ini berguna bukan jumlah pilarnya, melainkan efeknya. Menambah kelas `Anjing` tidak menuntut perubahan pada baris pemanggil. Kode lama tetap berjalan, dan perilaku baru masuk lewat kelas baru.

**Terkait:** [Enkapsulasi (Encapsulation)](#enkapsulasi-encapsulation), [Abstraksi (Abstraction)](#abstraksi-abstraction), [Inheritance (Pewarisan)](#inheritance-pewarisan), [Polimorfisme (Polymorphism)](#polimorfisme-polymorphism)

### Enkapsulasi (Encapsulation)

**Enkapsulasi** adalah menyembunyikan detail internal sebuah objek agar hanya bagian penting yang bisa diakses dari luar.

Bentuknya paling sederhana adalah kata kunci `private` pada sebuah field, lalu menyediakan metode untuk membaca atau mengubahnya. Pada program [empat pilar](#empat-pilar-oop), `nama` tidak bisa diubah sembarangan dari luar kelas, dan `getNama()` menjadi satu-satunya pintu masuk.

Manfaatnya bukan sekadar kerapian. Kalau ada aturan bahwa nama tidak boleh kosong, aturan itu bisa ditegakkan di satu tempat. Tanpa enkapsulasi, aturan yang sama harus diperiksa di setiap tempat yang menyentuh field itu, dan cepat atau lambat ada satu tempat yang terlewat.

Tapi enkapsulasi tidak otomatis muncul hanya karena setiap field punya getter dan setter. Kelas yang membuka semua datanya lewat getter dan setter polos sebenarnya hanya memindahkan masalah. Isi field-nya tetap bisa diubah dari mana saja, hanya lewat pintu yang lebih panjang. Enkapsulasi yang sungguhan berarti ada sesuatu yang dijaga di balik pintu itu.

**Terkait:** [Abstraksi (Abstraction)](#abstraksi-abstraction), [Kelas (Class)](#kelas-class), [Empat Pilar OOP](#empat-pilar-oop)

## F

### Flowchart

**Flowchart** adalah algoritma yang digambar dengan simbol grafis, biasanya memakai bentuk lonjong untuk mulai dan selesai, persegi untuk proses, belah ketupat untuk keputusan, dan tanda panah untuk alur.

Fungsinya sama dengan [pseudocode](#pseudocode): membuat cara berpikir terlihat sebelum tertutup oleh sintaks. Bedanya, flowchart lebih cepat dibaca ketika percabangannya banyak. Alur yang bercabang tiga tingkat lebih mudah dipahami sebagai gambar daripada sebagai paragraf bernomor.

Simbolnya juga memaksa kejelasan. Setiap keputusan harus punya dua jalur keluar, ya dan tidak. Kalau salah satu jalurnya tidak jelas mau ke mana, berarti logikanya memang belum selesai.

Seperti pseudocode, flowchart adalah alat berpikir, bukan dokumen yang harus dipertahankan selamanya. Gambar yang terlalu detail sampai menampilkan setiap penugasan variabel justru berhenti membantu dan mulai mengulang kode.

**Terkait:** [Pseudocode](#pseudocode), [Algoritma (Algorithm)](#algoritma-algorithm), [Percabangan (Branching)](#percabangan-branching)

### For (Perulangan for)

**For** adalah perulangan yang dipakai ketika jumlah pengulangannya sudah diketahui sejak awal.

Bentuknya memuat tiga bagian dalam satu baris: nilai awal, syarat berhenti, dan langkah yang dijalankan setiap putaran. Ketiganya terlihat bersamaan, sehingga mudah diperiksa. Kalau kita ingin mencetak mahasiswa pertama sampai ketiga, nilai awalnya satu, syaratnya masih kurang dari atau sama dengan tiga, dan langkahnya menambah satu.

Karena semuanya eksplisit, kesalahan yang paling sering muncul juga eksplisit: salah memilih batas. Memakai kurang dari pada saat seharusnya kurang dari atau sama dengan membuat data terakhir tidak ikut diproses, dan kesalahan itu tidak menimbulkan error sama sekali. Programnya berjalan mulus dengan hasil yang kurang satu.

Di program [perulangan](#perulangan-looping), versi for mencetak tiga baris dengan bentuk yang paling ringkas. Itu alasannya for sering jadi pilihan pertama ketika jumlah datanya sudah pasti.

**Terkait:** [While (Perulangan while)](#while-perulangan-while), [Do-While (Perulangan do-while)](#do-while-perulangan-do-while), [Perulangan (Looping)](#perulangan-looping)

### Fungsional (Functional)

**Fungsional** adalah paradigma yang memandang program sebagai komposisi fungsi, dan berakar pada matematika.

Fokusnya pada apa yang ingin dicapai, bukan pada urutan langkah untuk mencapainya. Nilai di dalamnya tidak berubah setelah dibuat, dan fungsi diperlakukan seperti data biasa: bisa dikirim ke fungsi lain, dikembalikan, atau digabungkan. Haskell dan Lisp termasuk yang paling sering disebut, sedangkan Scala serta sebagian Python dan JavaScript meminjam gagasannya.

Kekuatan utamanya muncul saat pekerjaan harus dibagi ke banyak prosesor. Kalau tidak ada data yang berubah, tidak ada yang perlu dikunci, dan tidak ada dua proses yang berebut nilai yang sama. Itu sebabnya gaya ini sering dipakai untuk pengolahan data besar.

Kelemahannya ada pada kebiasaan. Bagi pemula yang terbiasa membaca kode dari atas ke bawah, gaya tanpa urutan langkah terasa asing. Kita diminta memahami satu ekspresi utuh, bukan mengikuti jejak eksekusi baris demi baris.

**Terkait:** [Deklaratif (Declarative)](#deklaratif-declarative), [Berbasis Logika (Logic Programming)](#berbasis-logika-logic-programming), [Paradigma Pemrograman (Programming Paradigm)](#paradigma-pemrograman-programming-paradigm)

## I

### If-Else

**If-else** adalah [percabangan](#percabangan-branching) yang menjalankan satu blok kode bila kondisinya `true`, dan blok lain bila `false`.

Bentuknya bisa diperpanjang menjadi if, else if, lalu else, untuk menangani beberapa kemungkinan secara berurutan. Kondisinya diperiksa dari atas, dan yang pertama bernilai benar menang. Sisanya dilewati, walaupun mungkin juga benar.

```java
int nilai = 82;

if (nilai >= 85) {
    System.out.println("A");
} else if (nilai >= 75) {
    System.out.println("B");
} else {
    System.out.println("C");
}
```

Program di atas mencetak "B". Nilai 82 memang tidak memenuhi syarat pertama, tetapi memenuhi syarat kedua.

Urutan pemeriksaannya bukan selera. Kalau syarat kedua diletakkan lebih dulu, semua nilai 85 ke atas akan tertangkap di situ dan tidak pernah sampai ke syarat pertama. Hasilnya tetap berjalan, tanpa error, tetapi nilainya salah. Kesalahan logika seperti ini jauh lebih mahal dicari daripada kesalahan sintaks, karena programnya tidak pernah mengeluh.

**Terkait:** [Switch-Case](#switch-case), [Percabangan (Branching)](#percabangan-branching), [Boolean (Logika Boolean)](#boolean-logika-boolean)

### Infinite Loop (Perulangan Tak Berujung)

**Infinite loop** adalah perulangan yang tidak pernah berhenti karena kondisinya tidak pernah bernilai `false`.

Penyebabnya biasanya sepele. Variabel penghitung lupa ditambah, sehingga kondisinya selalu benar. Atau kondisinya memang ditulis selalu benar, misalnya mengulang terus selama sebuah nilai masih lebih besar dari nol, padahal nilai itu tidak pernah berubah.

Materi menempatkan masalah ini dengan rapi. [Algoritma](#algoritma-algorithm) wajib punya sifat terbatas, dan perulangan yang tidak berhenti melanggar syarat itu. Jadi infinite loop bukan sekadar bug teknis, ia pelanggaran terhadap definisi algoritma.

Ada pengecualian yang perlu dibedakan. Perulangan tanpa batas kadang memang disengaja, misalnya program yang harus terus melayani permintaan sampai dimatikan, atau menu yang berulang sampai pengguna memilih keluar. Bedanya, yang disengaja punya jalan keluar yang jelas di dalam bloknya. Yang tidak disengaja tidak punya jalan keluar sama sekali.

Cara memeriksanya sederhana. Pastikan ada sesuatu di dalam perulangan yang bergerak menuju kondisi berhenti. Kalau tidak ada, programnya bukan sedang bekerja keras. Ia sedang berputar di tempat.

**Terkait:** [Perulangan (Looping)](#perulangan-looping), [While (Perulangan while)](#while-perulangan-while), [Algoritma (Algorithm)](#algoritma-algorithm)

### Inheritance (Pewarisan)

**Inheritance** adalah kemampuan sebuah kelas untuk mewarisi sifat kelas lain, sehingga tidak perlu menulis ulang bagian yang sama.

Pada program [empat pilar](#empat-pilar-oop), `Kucing extends Hewan` membuat `Kucing` mendapat `getNama()` tanpa menuliskannya. Kelas yang mewarisi disebut kelas anak, dan yang diwarisi disebut kelas induk. Kata kunci `super` dipakai untuk memanggil konstruktor induk.

Manfaatnya jelas: kesamaan tidak perlu diulang, dan perubahan pada induk otomatis berlaku untuk semua anaknya. Tapi bagian ini paling sering disalahgunakan, dan materi memberi pegangan yang singkat. Mewarisi karena dua hal memang sejenis, bukan sekadar supaya tidak mengetik ulang.

Contoh pelanggarannya mudah dibayangkan. Membuat `Kucing extends Mesin` karena keduanya sama-sama punya metode `nyala()` akan terasa hemat di awal, lalu menyebar menjadi kode yang sulit dijelaskan. Kucing bukan mesin, dan tidak ada hubungan sejenis di antara keduanya. Warisan yang salah lebih mahal daripada mengetik ulang, karena ia menanamkan asumsi yang salah ke seluruh sistem.

**Terkait:** [Polimorfisme (Polymorphism)](#polimorfisme-polymorphism), [Kelas (Class)](#kelas-class), [Empat Pilar OOP](#empat-pilar-oop)

## J

### Java

**Java** adalah bahasa pemrograman berorientasi objek yang dipakai untuk semua contoh di tulisan ini.

Dua aturan dasarnya perlu diingat sejak awal. Semua kode harus berada di dalam sebuah kelas, dan nama berkas harus sama persis dengan nama kelas yang bersifat publik. Berkas `LuasOOP.java` berisi kelas `LuasOOP`. Kalau namanya berbeda, kompilasi gagal walaupun isi kodenya benar.

Aturan kedua adalah titik masuk program. Eksekusi dimulai dari metode `main`, dan tanpa metode itu program tidak melakukan apa pun. Bagi pemula, dua aturan ini yang paling sering menimbulkan pesan error yang membingungkan, karena yang salah bukan logikanya, melainkan tempat kode itu diletakkan.

Java juga bersifat strongly typed, sehingga setiap variabel harus punya tipe yang jelas. Gaya ini membuat Java terasa kaku di awal, tetapi ia menangkap banyak kesalahan sebelum program dijalankan. Di [part 2](/posts/glosarium-pengantar-ti-part-2/#compiler) sudah dibahas bahwa [compiler](#kompilasi-compilation) memeriksa sebagian kesalahan sebelum program berjalan, dan di situlah sebagian nilai dari kekakuan itu.

**Terkait:** [Kelas (Class)](#kelas-class), [Kompilasi (Compilation)](#kompilasi-compilation), [Strongly Typed (Tipe Data Kuat)](#strongly-typed-tipe-data-kuat), [Sintaks (Syntax)](#sintaks-syntax)

## K

### Kelas (Class)

**Kelas** adalah cetak biru yang mendefinisikan data dan perilaku dari sebuah jenis objek.

Pada contoh [OOP](#berorientasi-objek-object-oriented-programming), `Persegi` punya dua data (`panjang` dan `lebar`) serta satu perilaku (`luas()`). Kelas itu sendiri belum berisi angka apa pun. Angkanya baru ada setelah objek dibuat.

Kelas juga bisa membawa metode khusus bernama konstruktor, yang dijalankan saat objek dibuat. Pada `Hewan`, konstruktor mengisi `nama` sekali di awal, sehingga objek tidak pernah lahir dalam keadaan setengah jadi.

Cara berpikirnya mirip dengan cetakan kue. Cetakannya satu, tetapi kue yang dihasilkan bisa banyak dan ukurannya berbeda-beda. Karena itu, satu kelas bisa menghasilkan ribuan objek dengan data masing-masing, tanpa saling mengganggu.

**Terkait:** [Objek (Object)](#objek-object), [Metode (Method)](#metode-method), [Enkapsulasi (Encapsulation)](#enkapsulasi-encapsulation)

### Kompilasi (Compilation)

**Kompilasi** adalah proses menerjemahkan kode sumber menjadi bentuk yang bisa dijalankan mesin.

Pada Java, prosesnya dua langkah. `javac` membaca berkas `.java` dan menghasilkan berkas `.class` berisi bytecode. Setelah itu `java` menjalankan bytecode tersebut di atas mesin virtual Java. Karena yang dijalankan bukan kode sumber langsung, program Java bisa berjalan di sistem operasi yang berbeda tanpa diubah.

Kelebihan utamanya ada di pemeriksaan awal. Compiler membaca seluruh kode sebelum program dijalankan, sehingga kesalahan tipe dan salah tulis nama variabel ketahuan lebih dulu. Bandingkan dengan bahasa yang baru memeriksa satu baris ketika baris itu dieksekusi, di mana kesalahan serupa baru muncul ketika pengguna kebetulan melewati bagian tersebut.

Tapi kompilasi hanya memeriksa hal yang bisa dilihat dari bentuk kodenya. Program yang lolos kompilasi tetap bisa salah logika, dan itulah sebabnya error sintaks dan error logika diperlakukan berbeda.

**Terkait:** [Java](#java), [Strongly Typed (Tipe Data Kuat)](#strongly-typed-tipe-data-kuat), [Sintaks (Syntax)](#sintaks-syntax)

## L

### Logika (Logic)

**Logika** adalah cara berpikir teratur dan rasional untuk menentukan apakah suatu pernyataan benar atau salah.

Dalam komputasi, logikalah yang membuat mesin bisa mengambil keputusan berdasarkan kondisi tertentu. Nilainya hanya dua, `true` yang biasa ditulis 1, dan `false` yang biasa ditulis 0. Tidak ada nilai ketiga, dan tidak ada "agak benar".

Karena itu, kualitas sebuah program sangat bergantung pada kualitas logika penulisnya. Sintaks bisa dihafal dalam hitungan minggu. Kemampuan menyusun urutan penalaran yang efisien butuh jauh lebih lama, dan itulah yang membedakan pemrogram yang satu dari yang lain.

Contohnya sederhana. Dua mahasiswa menyelesaikan soal yang sama. Yang satu menulis 200 baris, yang lain 30 baris dengan hasil identik. Kalau keduanya benar, yang kedua lebih memahami masalahnya. Panjang kode bukan ukuran usaha, melainkan sering justru ukuran kebingungan.

**Terkait:** [Boolean (Logika Boolean)](#boolean-logika-boolean), [Algoritma (Algorithm)](#algoritma-algorithm), [Operator Relasional](#operator-relasional)

## M

### Metode (Method)

**Metode** adalah fungsi yang menempel pada sebuah objek atau kelas, dan menyimpan perilaku objek tersebut.

Pada `Persegi`, metode `luas()` menghitung dan mengembalikan nilai. Pada `Hewan`, `suara()` mengembalikan teks. Keduanya dipanggil lewat objeknya, misalnya `p.luas()` atau `h.suara()`.

Perbedaan metode dengan fungsi biasa bukan pada sintaksnya, melainkan pada kepemilikan. Metode punya akses langsung ke data objeknya, sehingga bisa menjaga aturan data itu di satu tempat. Fungsi biasa harus menerima datanya lewat parameter, dan tidak bisa memastikan apa pun tentang data tersebut.

Karena itu, metode yang baik biasanya pendek dan namanya menjelaskan niat. Metode `hitungTotalSetelahDiskon()` lebih berguna daripada metode `proses()` yang isinya dua puluh baris, walaupun keduanya secara teknis sama-sama bisa dijalankan.

**Terkait:** [Kelas (Class)](#kelas-class), [Objek (Object)](#objek-object), [Enkapsulasi (Encapsulation)](#enkapsulasi-encapsulation)

## O

### Objek (Object)

**Objek** adalah wujud nyata dari sebuah kelas, dibuat dengan kata kunci `new`, dan punya datanya sendiri.

Pada contoh [kelas](#kelas-class), `Persegi p = new Persegi()` membuat satu objek persegi. Setelah itu `p.panjang` diisi 8 dan `p.lebar` diisi 5, lalu `p.luas()` mengembalikan 40.0. Angka itu milik objek tersebut, bukan milik kelasnya.

Karena data tinggal di dalam objek, dua objek dari kelas yang sama bisa berisi angka berbeda tanpa saling mengganggu. Ini yang membuat OOP terasa dekat dengan dunia nyata: satu kelas `Mahasiswa`, banyak mahasiswa dengan nama dan nilai masing-masing.

Objek juga yang membuat [polimorfisme](#polimorfisme-polymorphism) mungkin. Variabel bertipe `Hewan` bisa menunjuk objek `Kucing`, dan yang dijalankan adalah perilaku `Kucing`. Dari luar, semuanya terlihat seperti satu jenis. Di dalam, perilakunya bisa berbeda-beda.

**Terkait:** [Kelas (Class)](#kelas-class), [Polimorfisme (Polymorphism)](#polimorfisme-polymorphism), [Metode (Method)](#metode-method)

### Operator

**Operator** adalah simbol yang menunjukkan tindakan terhadap satu atau lebih operand, yaitu nilai atau variabel.

Materi membaginya menjadi empat kelompok. **Aritmatika** untuk perhitungan, mencakup tambah, kurang, kali, bagi, dan sisa bagi. **Relasional** untuk membandingkan dua nilai. **Logika** untuk menggabungkan atau membalik kondisi. **Penugasan** untuk memberi nilai ke variabel.

```java
public class ContohOperator {
    public static void main(String[] args) {
        int a = 10, b = 3;

        System.out.println(a + b);
        System.out.println(a % b);
        System.out.println(a > b);
        System.out.println(a > b && b > 0);

        int c = a;
        c += 5;
        System.out.println(c);
    }
}
```

Keluarannya berurutan: 13, 1, true, true, dan 15. Baris pertama aritmatika biasa. Baris kedua memakai sisa bagi, sehingga 10 dibagi 3 menyisakan 1, bukan 3,33. Baris ketiga relasional karena menghasilkan `true`. Baris keempat logika karena menggabungkan dua kondisi dengan `&&`. Baris terakhir penugasan, karena `c += 5` hanyalah bentuk singkat dari menambah lima ke nilai `c` yang lama.

Satu jebakan kecil yang sering muncul: tanda persen bukan berarti persen, melainkan sisa bagi. Bagi pemula, hasil 1 dari 10 modulo 3 sering terasa salah sampai alasan di baliknya dipahami.

**Terkait:** [Operator Relasional](#operator-relasional), [Tipe Data (Data Type)](#tipe-data-data-type), [Variabel (Variable)](#variabel-variable)

### Operator Relasional

**Operator relasional** adalah operator yang membandingkan dua nilai dan menghasilkan `true` atau `false`.

Anggotanya kurang dari, lebih dari, kurang dari atau sama dengan, lebih dari atau sama dengan, sama dengan, dan tidak sama dengan. Semuanya menghasilkan nilai Boolean, sehingga bisa langsung dipakai sebagai kondisi pada [percabangan](#percabangan-branching).

Jebakan klasiknya ada pada dua tanda yang mirip. Satu tanda sama dengan berarti memberi nilai, dua tanda berarti membandingkan. Di Java, kesalahan ini tertangkap compiler karena hasil penugasan berupa angka, bukan Boolean. Di bahasa lain, programnya bisa berjalan dengan hasil yang membingungkan.

Jebakan kedua lebih halus. Untuk membandingkan isi teks, tanda sama dengan tidak cukup, karena yang dibandingkan adalah lokasi penyimpanannya, bukan isinya. Dua teks yang berbunyi sama bisa dianggap berbeda. Untuk teks, perbandingan isi memakai `equals()`, dan ini salah satu hal yang paling sering ditanyakan pemula Java.

**Terkait:** [Boolean (Logika Boolean)](#boolean-logika-boolean), [Operator](#operator), [Percabangan (Branching)](#percabangan-branching)

## P

### Paradigma Pemrograman (Programming Paradigm)

**Paradigma pemrograman** adalah pendekatan konseptual yang dibawa programmer dalam menulis, mengorganisasi, dan mengeksekusi kode. Ia memengaruhi cara masalah dianalisis, bukan hanya cara kodenya ditulis.

Materi menyebut lima paradigma: [prosedural](#prosedural-procedural), [berorientasi objek](#berorientasi-objek-object-oriented-programming), [fungsional](#fungsional-functional), [deklaratif](#deklaratif-declarative), dan [berbasis logika](#berbasis-logika-logic-programming).

Tidak ada satu cara tunggal yang benar. Setiap paradigma cocok untuk sebagian masalah dan menyulitkan sebagian lainnya. Prosedural mudah diikuti tetapi kusut saat sistem membesar. OOP rapi untuk sistem besar tetapi bisa menjadi hierarki kelas yang kaku. Fungsional kuat untuk pemrosesan paralel tetapi asing bagi pemula. Deklaratif produktif pada domainnya tetapi mengurangi kontrol. Berbasis logika cocok untuk penalaran tetapi jarang dipakai di aplikasi bisnis.

Memilih paradigma, dengan begitu, adalah memilih harga yang sanggup dibayar, bukan memilih tren yang paling baru. Bahasa modern seperti Python dan JavaScript bahkan mendukung beberapa paradigma sekaligus, sehingga pilihannya jatuh ke tangan penulis kode, bukan ke bahasanya.

**Terkait:** [Prosedural (Procedural)](#prosedural-procedural), [Berorientasi Objek (Object-Oriented Programming)](#berorientasi-objek-object-oriented-programming), [Fungsional (Functional)](#fungsional-functional), [Deklaratif (Declarative)](#deklaratif-declarative)

### Pemrograman (Programming)

**Pemrograman** adalah proses berpikir terstruktur untuk memecahkan masalah menggunakan komputer, dan baru diakhiri dengan menulis kode.

Definisinya sengaja dibalik dari yang biasa kita dengar. Mengetik perintah di editor hanyalah bagian terakhir dan terkecil. Yang lebih panjang adalah memahami masalahnya, menentukan langkah penyelesaiannya, dan memilih bentuk yang paling sederhana untuk menyatakannya.

Di [part 6](/posts/glosarium-pengantar-ti-part-6/#pemrograman-programming), saya menulis pemrograman sebagai kegiatan menerjemahkan solusi yang sudah diketahui. Itu tetap benar, hanya saja kalimatnya dimulai dari titik ketika solusinya sudah ada. Dalam praktik, mencari solusinya justru bagian yang paling banyak menghabiskan waktu, dan di situlah [algoritma](#algoritma-algorithm) berperan.

Perbedaan ini terasa pada hasilnya. Program yang ditulis setelah masalahnya dipahami biasanya lebih pendek, lebih jelas, dan lebih mudah diubah. Program yang ditulis sambil mengetik biasanya jalan, tetapi setiap tambahan fitur berikutnya terasa seperti membongkar ulang.

**Terkait:** [Programmer](#programmer), [Program](#program), [Logika (Logic)](#logika-logic), [Algoritma (Algorithm)](#algoritma-algorithm)

### Percabangan (Branching)

**Percabangan** adalah struktur kontrol yang menentukan kode mana yang dijalankan, berdasarkan sebuah kondisi.

Bentuknya empat. `if` menjalankan blok hanya bila kondisinya benar. `if-else` memilih di antara dua blok. `if-else if-else` menangani beberapa kemungkinan berurutan. `switch-case` memilih berdasarkan satu nilai yang punya banyak kemungkinan hasil.

Percabangan adalah tempat program terlihat seperti mengambil keputusan sendiri. Sebenarnya tidak. Keputusannya sudah ditentukan manusia lewat aturan yang ditulis, dan program hanya menjalankan aturan itu dengan konsisten. Kalau aturannya salah, programnya akan salah dengan sangat rapi, berulang kali, tanpa rasa ragu.

Di sinilah pentingnya [analisis](#pemrograman-programming). Menuliskan aturan yang benar untuk semua kemungkinan jauh lebih sulit daripada menulis sintaks percabangannya. Kasus yang terlewat tidak akan menimbulkan error, ia hanya akan menghasilkan keluaran yang keliru pada situasi tertentu.

**Terkait:** [If-Else](#if-else), [Switch-Case](#switch-case), [Tiga Struktur Dasar (Three Basic Structures)](#tiga-struktur-dasar-three-basic-structures)

### Perulangan (Looping)

**Perulangan** adalah struktur kontrol yang menjalankan satu blok kode berkali-kali selama kondisinya terpenuhi.

Ada tiga bentuk, dan ketiganya bisa menghasilkan keluaran yang sama persis. Yang membedakan adalah apa yang kita ketahui di awal.

```java
public class ContohPerulangan {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            System.out.println("Mahasiswa " + i);
        }

        int j = 1;
        while (j <= 3) {
            System.out.println("Mahasiswa " + j);
            j++;
        }

        int k = 1;
        do {
            System.out.println("Mahasiswa " + k);
            k++;
        } while (k <= 3);
    }
}
```

Ketiganya mencetak tiga baris yang sama, dari "Mahasiswa 1" sampai "Mahasiswa 3". Pilihan bentuknya tidak memengaruhi hasil, tetapi memengaruhi seberapa mudah kode itu dibaca dan dipercaya.

Perulangan juga tempat kesalahan paling mahal bersembunyi. Lupa menambah penghitung membuat program berputar selamanya. Salah menentukan batas membuat satu data terlewat tanpa pesan apa pun. Karena itu, menulis perulangan menuntut lebih banyak ketelitian daripada menulis percabangan, walaupun sintaksnya lebih pendek.

**Terkait:** [For (Perulangan for)](#for-perulangan-for), [While (Perulangan while)](#while-perulangan-while), [Do-While (Perulangan do-while)](#do-while-perulangan-do-while), [Infinite Loop (Perulangan Tak Berujung)](#infinite-loop-perulangan-tak-berujung)

### Polimorfisme (Polymorphism)

**Polimorfisme** adalah kemampuan objek berbeda untuk merespons pesan yang sama dengan caranya masing-masing.

Pada program [empat pilar](#empat-pilar-oop), variabel `h` bertipe `Hewan`, tetapi objek yang ditunjuknya adalah `Kucing`. Ketika `h.suara()` dipanggil, yang dijalankan adalah versi `Kucing`, sehingga keluarannya "Meong", bukan titik-titik dari kelas induk.

Kekuatannya terletak pada kemungkinan penambahan. Kalau nanti ada kelas `Anjing` dengan suara "Guk", pemanggilnya tidak perlu diubah sama sekali. Selama semuanya masih `Hewan`, baris yang sama bekerja untuk semuanya. Inilah yang membuat kode bisa diperluas tanpa dibongkar.

Harganya adalah kejelasan saat membaca. Apa yang tertulis di kode belum tentu yang berjalan, karena yang menentukan adalah jenis objek sebenarnya. Ketika ada masalah, pertanyaan pertamanya bukan "baris ini memanggil apa", melainkan "objek apa sebenarnya yang ada di sini".

**Terkait:** [Inheritance (Pewarisan)](#inheritance-pewarisan), [Empat Pilar OOP](#empat-pilar-oop), [Objek (Object)](#objek-object)

### Program

**Program** adalah kumpulan instruksi yang dijalankan komputer, dan merupakan ujung dari rantai logika, algoritma, lalu kode.

Ketiganya punya tugas berbeda. [Logika](#logika-logic) menjawab mengapa sebuah keputusan diambil. [Algoritma](#algoritma-algorithm) menjawab bagaimana urutan langkahnya. Program menjawab dengan bahasa apa langkah itu ditulis.

Inilah sebabnya program yang berjalan belum tentu menyelesaikan masalah yang benar. Ia bisa saja berjalan mulus untuk logika yang keliru. Materi menyebut ini sebagai kode yang baru menyelesaikan setengah masalah kalau ia tidak bisa dipelihara, dan di [part 6](/posts/glosarium-pengantar-ti-part-6/#pemeliharaan-maintenance) sudah terlihat bahwa biaya terbesar justru muncul setelah program dipakai.

Program yang baik karena itu bukan yang paling cepat selesai ditulis. Ia yang masih bisa dibaca, diubah, dan dipercaya oleh orang lain beberapa bulan kemudian.

**Terkait:** [Algoritma (Algorithm)](#algoritma-algorithm), [Pemrograman (Programming)](#pemrograman-programming), [Sintaks (Syntax)](#sintaks-syntax)

### Programmer

**Programmer** adalah perancang solusi logis yang menerjemahkan penyelesaian masalah ke dalam bahasa yang dimengerti komputer.

Peran ini menuntut tiga hal yang jarang disebut dalam tutorial. **Analisis**, untuk memahami masalah sebelum buru-buru mencari solusi. **Perencanaan**, untuk menentukan langkah, urutan, dan batasannya. **Kreativitas**, untuk menemukan jalan sederhana di tengah masalah yang rumit.

Yang membedakan programmer yang berpengalaman bukan jumlah sintaks yang dihafal, melainkan kemampuan menjelaskan mengapa sebuah baris ditulis seperti itu. Kalau alasannya tidak bisa dijelaskan, kemungkinan besar baris itu disalin dari suatu tempat, dan salinan yang tidak dipahami adalah utang yang dibayar saat ada perubahan.

Karena itu, belajar pemrograman bukan terutama belajar bahasa. Bahasa bisa berganti dalam hitungan bulan. Cara berpikirnya yang bertahan lebih lama.

**Terkait:** [Pemrograman (Programming)](#pemrograman-programming), [Logika (Logic)](#logika-logic), [Algoritma (Algorithm)](#algoritma-algorithm)

### Prosedural (Procedural)

**Prosedural** adalah paradigma yang menyusun program sebagai rangkaian langkah atau prosedur yang dijalankan berurutan. Gaya ini juga disebut imperatif.

Ciri utamanya ada pada alur eksekusi. Program dibaca dari atas ke bawah, dan setiap langkah dimulai setelah langkah sebelumnya selesai. Fungsi dipakai untuk memecah masalah besar menjadi bagian kecil, sedangkan data disimpan pada variabel global atau lokal. Contoh bahasanya adalah C, Pascal, dan BASIC.

```java
public class LuasProsedural {
    static double hitungLuas(double p, double l) {
        return p * l;
    }

    public static void main(String[] args) {
        double luas = hitungLuas(8, 5);
        System.out.println("Luas = " + luas);
    }
}
```

Keluarannya 40.0. Angkanya diserahkan ke sebuah fungsi, dan fungsi itu tidak memiliki datanya. Data datang sebagai parameter, dihitung, lalu dilupakan. Bandingkan dengan versi [berorientasi objek](#berorientasi-objek-object-oriented-programming), yang hasilnya sama tetapi datanya tinggal di dalam objek.

Kelebihannya adalah kesederhanaan. Logikanya linear seperti resep masakan, sehingga mudah diikuti pemula dan mudah dilacak ketika ada kesalahan. Kekurangannya muncul saat sistem membesar: data tersebar di banyak tempat, dan satu perubahan bisa merusak bagian lain yang tampak tidak berhubungan.

Prosedural juga bukan cara kuno yang sudah digantikan. Di dalam OOP pun, isi sebuah metode tetap ditulis secara prosedural. Yang berubah hanyalah ke mana data ditempelkan.

**Terkait:** [Berorientasi Objek (Object-Oriented Programming)](#berorientasi-objek-object-oriented-programming), [Fungsional (Functional)](#fungsional-functional), [Paradigma Pemrograman (Programming Paradigm)](#paradigma-pemrograman-programming-paradigm)

### Pseudocode

**Pseudocode** adalah cara menuliskan algoritma memakai bahasa alami yang menyerupai kode, tetapi tidak terikat pada sintaks bahasa tertentu.

Tujuannya satu: membuat logika terlihat sebelum tertutup oleh aturan penulisan. Contohnya untuk menentukan bilangan ganjil atau genap.

```text
Mulai
Baca bilangan N
Jika N mod 2 = 0, maka
     Tulis "Bilangan Genap"
Jika tidak, maka
     Tulis "Bilangan Ganjil"
Selesai
```

Bentuk itu belum bisa dijalankan komputer, tetapi sudah bisa diperiksa manusia. Kalau ada yang keliru, kesalahannya terlihat di dua atau tiga baris, bukan tersembunyi di antara tanda kurung dan titik koma.

Terjemahannya ke Java hampir satu banding satu. Baris "jika N mod 2 = 0" menjadi `if (n % 2 == 0)`, dan sisanya mengikuti. Dengan `n = 7`, programnya mencetak "Bilangan Ganjil".

Manfaat pseudocode bukan pada dokumennya, melainkan pada urutan kerjanya. Menulis pseudocode memaksa kita menyelesaikan logika sebelum bertengkar dengan compiler. Kalau pseudocode-nya masih bingung, kodenya juga akan bingung, hanya saja kali ini kesalahannya tersembunyi di balik pesan error.

**Terkait:** [Flowchart](#flowchart), [Algoritma (Algorithm)](#algoritma-algorithm), [Program](#program)

## S

### Sintaks (Syntax)

**Sintaks** adalah aturan penulisan sebuah bahasa pemrograman, mulai dari tanda baca sampai susunan perintah.

Pada Java, aturannya cukup ketat. Setiap pernyataan diakhiri tanda tertentu, setiap blok diapit kurung kurawal, dan nama berkas harus mengikuti nama kelas. Compiler memeriksa semuanya sebelum program dijalankan, dan satu karakter yang salah sudah cukup untuk menghentikan proses.

Sintaks adalah bagian yang paling cepat dipelajari dan paling cepat usang. Dalam beberapa minggu, seseorang bisa menulis kode Java yang berjalan. Dalam beberapa bulan, ia bisa berpindah ke Python dan merasa seperti memulai dari awal, padahal cara berpikirnya tidak berubah sama sekali.

Tapi sintaks tetap tidak bisa diremehkan. Compiler tidak punya selera humor, dan program yang hampir benar tetap tidak bisa dijalankan. Yang perlu dijaga adalah urutannya: pahami masalahnya, susun langkahnya, baru berurusan dengan aturan penulisannya.

**Terkait:** [Java](#java), [Kompilasi (Compilation)](#kompilasi-compilation), [Program](#program)

### Strongly Typed (Tipe Data Kuat)

**Strongly typed** adalah sifat bahasa yang menuntut setiap variabel punya tipe data yang jelas, dan tipe itu tidak berubah seenaknya.

Di Java, variabel harus dideklarasikan dengan tipenya, dan nilai yang dimasukkan harus cocok. Tipe itu tidak berubah sendiri ketika isinya berganti, sehingga penulis kode harus menyatakan sejak awal apakah sebuah nilai bilangan bulat, pecahan, atau teks.

Kekakuan ini terasa merepotkan di awal, terutama bagi yang terbiasa dengan bahasa yang lebih longgar. Tapi materinya menyebut alasan yang masuk akal: pada program besar, banyak kesalahan bisa dicegah sebelum program dijalankan. Kesalahan tipe ketahuan saat kompilasi, bukan saat presentasi di depan dosen atau saat dipakai pengguna.

Harga yang dibayar adalah lebih banyak hal yang harus ditulis. Keuntungannya, kode itu sendiri menjadi dokumentasi. Dari deklarasinya saja, pembaca sudah tahu data apa yang diharapkan, tanpa perlu menebak dari isinya.

**Terkait:** [Tipe Data (Data Type)](#tipe-data-data-type), [Variabel (Variable)](#variabel-variable), [Kompilasi (Compilation)](#kompilasi-compilation)

### Switch-Case

**Switch-case** adalah [percabangan](#percabangan-branching) yang memilih satu blok berdasarkan satu nilai yang punya banyak kemungkinan.

Bentuknya cocok ketika yang diperiksa bukan rentang, melainkan sekumpulan nilai tertentu. Nama hari dari angka satu sampai tujuh adalah contoh yang pas. Angka 3 menghasilkan "Rabu", angka 1 menghasilkan "Senin", dan nilai di luar itu ditangani oleh `default`.

Bagian yang paling perlu diperhatikan adalah `break`. Tanpa `break`, eksekusi tidak berhenti setelah satu kasus selesai, melainkan merembet ke kasus berikutnya. Perilaku ini disebut fall-through, dan kadang memang disengaja untuk menggabungkan beberapa kasus. Lebih sering, ia menjadi bug yang sulit dilihat karena programnya tetap berjalan.

Bedanya dengan `if-else if-else` ada pada bentuk pertanyaannya. Switch menanyakan "nilai ini sama dengan yang mana", sedangkan if menanyakan "kondisi mana yang terpenuhi". Untuk rentang nilai, if lebih tepat. Untuk daftar nilai yang terbatas, switch lebih mudah dibaca.

**Terkait:** [If-Else](#if-else), [Percabangan (Branching)](#percabangan-branching), [Boolean (Logika Boolean)](#boolean-logika-boolean)

## T

### Tiga Struktur Dasar (Three Basic Structures)

**Tiga struktur dasar** adalah [sekuensial](#tiga-struktur-dasar-three-basic-structures), [percabangan](#percabangan-branching), dan [perulangan](#perulangan-looping). Semua program, dalam bahasa apa pun, tersusun dari ketiganya.

**Sekuensial** berarti instruksi dijalankan berurutan dari atas ke bawah. Setiap langkah baru dimulai setelah langkah sebelumnya selesai. Ini bentuk yang paling sederhana, dan justru yang paling sering dipakai. Dua variabel dijumlahkan, hasilnya dicetak, selesai.

**Percabangan** membuat program bisa memilih jalur. **Perulangan** membuatnya bisa mengerjakan hal yang sama berkali-kali. Keduanya sudah punya bagian sendiri di tulisan ini, karena keduanya yang paling banyak menimbulkan kesalahan.

Yang menarik, ketiganya tetap sama walaupun bahasanya berkembang jauh. Bahasa tingkat rendah, bahasa tingkat tinggi, sampai gaya fungsional yang tidak lagi menuliskan urutan langkah secara eksplisit, semuanya masih dibangun di atas tiga gagasan ini. Itu sebabnya pseudocode bisa menjembatani hampir semua bahasa, karena ia hanya menampilkan ketiganya dan menyembunyikan sintaksnya.

**Terkait:** [Percabangan (Branching)](#percabangan-branching), [Perulangan (Looping)](#perulangan-looping), [Algoritma (Algorithm)](#algoritma-algorithm)

### Tipe Data (Data Type)

**Tipe data** memberi tahu komputer seperti apa data yang disimpan, apakah bilangan bulat, bilangan pecahan, karakter tunggal, nilai benar-salah, atau teks.

Java punya beberapa tipe yang paling sering dipakai. Bilangan bulat memakai `int`, bilangan pecahan memakai `double`, karakter tunggal memakai `char`, nilai benar-salah memakai `boolean`, dan teks memakai `String`.

Pilihan tipe bukan formalitas, melainkan keputusan desain. Nilai 82,5 yang disimpan di `int` akan kehilangan pecahannya, dan di Java perubahan itu bahkan ditolak compiler karena berisiko. Nilai uang yang disimpan di `double` bisa meleset sedikit akibat pembulatan biner, dan selisih kecil itu menjadi masalah besar ketika dijumlahkan sejuta kali.

Karena itu, pertanyaan "tipe apa yang cocok" sebaiknya muncul sejak awal perancangan, bukan setelah program berjalan dan hasilnya aneh. Tipe yang salah biasanya tidak menimbulkan error. Ia hanya menghasilkan angka yang sedikit berbeda, dan itu jauh lebih sulit dilacak.

**Terkait:** [Variabel (Variable)](#variabel-variable), [Strongly Typed (Tipe Data Kuat)](#strongly-typed-tipe-data-kuat), [Operator](#operator)

## V

### Variabel (Variable)

**Variabel** adalah wadah bernama untuk menyimpan sebuah nilai dengan tipe tertentu.

Bentuk penulisannya sederhana. Sebuah tipe diikuti nama, lalu nilai awal. Bilangan bulat untuk umur, pecahan untuk tinggi badan, boolean untuk status kelulusan, dan teks untuk nama. Komputer memakai tipe itu untuk menentukan berapa banyak memori yang perlu disiapkan.

Nama variabel adalah dokumentasi termurah yang tersedia. Variabel bernama `a` dan `b` memaksa pembaca menebak isinya dari konteks. Variabel bernama `jumlahMahasiswa` dan `batasKelulusan` menjelaskan dirinya sendiri, dan menghapus kebutuhan akan komentar.

Kebiasaan ini terlihat sepele, tetapi akibatnya menumpuk. Setiap variabel bernama samar adalah utang kecil yang dibayar saat ada kesalahan, karena orang yang memperbaiki kode harus lebih dulu memahami apa yang sebenarnya disimpan di sana.

**Terkait:** [Tipe Data (Data Type)](#tipe-data-data-type), [Operator](#operator), [Strongly Typed (Tipe Data Kuat)](#strongly-typed-tipe-data-kuat)

## W

### While (Perulangan while)

**While** adalah perulangan yang memeriksa kondisinya lebih dulu, baru menjalankan blok kode, dan dipakai ketika jumlah pengulangannya belum diketahui.

Karena pemeriksaannya di awal, bloknya bisa tidak dijalankan sama sekali. Itu bukan kelemahan, melainkan perilaku yang tepat untuk banyak kasus. Membaca isi berkas sampai habis, misalnya. Kita tidak tahu ada berapa baris, dan kalau berkasnya kosong, tidak ada yang perlu diproses.

Konsekuensinya, ada dua hal yang harus dipastikan. Pertama, kondisi awalnya benar-benar bisa berubah, biasanya lewat penambahan penghitung di dalam blok. Kedua, kondisi berhentinya bisa tercapai. Kalau salah satunya terlewat, perulangannya berubah menjadi [infinite loop](#infinite-loop-perulangan-tak-berujung) yang membekukan program.

Bedanya dengan [for](#for-perulangan-for) bukan pada kemampuan, karena keduanya bisa saling menggantikan. Bedanya pada kejelasan. Kalau jumlahnya sudah pasti, for menunjukkan ketiga bagiannya sekaligus. Kalau jumlahnya bergantung pada kondisi, while lebih jujur menyatakan bahwa kita tidak tahu akan berapa kali.

**Terkait:** [Do-While (Perulangan do-while)](#do-while-perulangan-do-while), [For (Perulangan for)](#for-perulangan-for), [Perulangan (Looping)](#perulangan-looping)

## Kesimpulan

Setelah membaca semua istilah tadi, ada satu hal yang berubah dari cara saya melihat pemrograman.

Dulu saya membayangkan pekerjaannya dimulai saat kursor berkedip. Sekarang saya melihatnya sebagai dua pekerjaan berbeda yang sering tertukar. Yang pertama adalah menemukan solusi, dan yang kedua adalah menuliskannya. Materi ini menghabiskan sebagian besar waktunya pada pekerjaan pertama, sementara saya dulu selalu memulai dari yang kedua.

Rantainya juga jadi terlihat jelas. Logika menentukan alasan sebuah keputusan. Algoritma menyusun urutan langkahnya. Pseudocode dan flowchart membuat urutan itu bisa diperiksa sebelum jadi kode. Program adalah bentuk akhirnya, dan paradigma hanyalah cara memilih bentuk yang paling cocok untuk masalah itu.

Bagian paradigma justru membalik anggapan saya tentang "cara yang benar". Prosedural, OOP, fungsional, deklaratif, dan berbasis logika bukan tingkatan dari kuno ke modern. Kelimanya adalah pilihan dengan harga masing-masing. Prosedural membayar dengan kusutnya kode saat sistem membesar. OOP membayar dengan hierarki kelas yang bisa menjadi kaku. Fungsional membayar dengan kebiasaan berpikir yang harus diubah. Tidak ada yang gratis.

Yang paling berguna untuk diingat justru bagian paling sederhana: tiga struktur dasar, yaitu sekuensial, percabangan, dan perulangan. Semua program yang akan teman-teman tulis, sekompleks apa pun, tersusun dari ketiganya. Kalau bingung membaca kode orang lain, coba cari tiga hal itu dulu, dan kodenya biasanya mulai masuk akal.

Sebagai latihan kecil, ambil satu rutinitas yang teman-teman lakukan setiap pagi, lalu tulis sebagai algoritma. Periksa apakah tiga syaratnya terpenuhi: apakah setiap langkahnya jelas, apakah ada akhirnya, dan apakah bisa dikerjakan dalam waktu yang wajar. Setelah itu, coba tebak bagian mana yang sekuensial, bagian mana yang bercabang, dan bagian mana yang berulang.

Latihan itu terasa sepele, tetapi ia memindahkan pemrograman dari layar ke kepala. Dan di situlah tempatnya seharusnya berada.

Karena pada akhirnya, kode yang baik bukan yang paling cepat selesai ditulis. Ia yang masih bisa dijelaskan ulang oleh orang lain, bertahun-tahun setelah kursor berhenti berkedip.

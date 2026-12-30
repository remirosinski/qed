# Mengaudit dengan QED

Kisi audit berikut menyaring sebuah proyek digital melalui 8+1 Hukum. Setiap Hukum mengajukan beberapa pertanyaan diagnostik dan mengusulkan pengungkitnya, berupa arah tindakan dan bukan pengaturan panel kendali. Ada 2 cara pemakaian, tergantung waktu yang Anda miliki: membaca pertanyaannya saja, yang sudah cukup untuk memunculkan apa yang belum pernah diperhatikan siapa pun, dan memberi skor 0 sampai 5 pada setiap Hukum, yang memberikan profil proyek dan memungkinkan membandingkannya dengan dirinya sendiri 6 bulan kemudian.

Kisi ini juga cocok untuk penggunaan yang diusung buku ini: serahkan teksnya kepada asisten, beserta apa yang Anda ketahui tentang proyek Anda, dan, setelah Anda sendiri menjawabnya, mintalah ia menjawab pada gilirannya untuk melihat apa yang ditemukannya. Anda tetap memegang keputusan, ia memegang daftarnya. Sebelum menyerahkan proyek Anda kepadanya, hapus nama-nama di dalamnya: bagian “[Menanyai buku ini dengan AI](https://github.com/remirosinski/qed/blob/main/md/id-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” menjelaskan apa yang harus tetap Anda simpan sendiri.

## Hukum 0: niat lebih dulu
*Semuanya berawal dari sebuah niat, sebelum layar pertama. Kepercayaan dirancang sejak awal.*

Pertanyaan
- Apakah niat ditulis sebelum mockup pertama?
- Apakah kita tahu mengapa produk ini ada, dan untuk siapa, sebelum memilih solusinya?
- Apakah kepercayaan dirancang sejak awal?

Pengungkit
- Merumuskan niat dan masalah sebelum antarmuka apa pun.
- Membedakan apa yang kita ketahui dari apa yang kita duga.

## Hukum 1: isi dan bentuk, bersama
*Isi dan bentuk tidak terpisahkan. Begitu pula desain dan kode.*

Pertanyaan
- Apakah desain dan kode dipikirkan bersama?
- Apakah sebuah keputusan antarmuka mengetahui biaya pembuatannya, dan sebuah pilihan kode mengetahui efeknya pada antarmuka?
- Apakah utang pengalaman diberi nama dan dipilih secara sadar?

Pengungkit
- Bahasa bersama desain ↔ pengembangan (token, sistem bersama).
- Memutuskan utang dengan penuh kesadaran, melunasinya di setiap iterasi.
- Membuat penolakan, pembatalan pendaftaran, dan pemutusan langganan semudah persetujuan, pendaftaran, dan berlangganan.

## Hukum 2: pengaruh konteks
*Konteks mengubah segala yang kita alami dari sebuah antarmuka. Pengalaman yang baik beradaptasi, dan tetap dapat digunakan ketika kondisi memburuk.*

Pertanyaan
- Apakah pengalaman menanggapi konteks yang dapat diamati (tempat, waktu, perangkat, jaringan, budaya) alih-alih pengguna rata-rata?
- Apakah produk tetap dapat digunakan ketika jaringan lambat atau perhatian tersita di tempat lain?
- Apakah produk berpegang pada konteks yang dapat diamatinya, tanpa menebak keadaan batin?

Pengungkit
- Merancang kasus-kasus terdegradasi sebagai kasus utama.
- Bersandar pada yang dapat diamati, bukan pada inferensi yang rapuh.

## Hukum 3: koherensi di setiap skala
*Pola yang sama berulang dari detail hingga sistem. Sebagian lapisan berevolusi cepat, yang lain lambat.*

Pertanyaan
- Apakah pola konsisten dari komponen hingga seluruh sistem?
- Apakah kita tahu apa yang boleh berubah cepat dan apa yang harus tetap stabil?
- Apakah perubahan lokal menghormati seluruh sistem?

Pengungkit
- Koherensi melalui pola yang dapat digunakan ulang.
- Memisahkan lapisan cepat dari lapisan lambat, menghormati setiap ritme.

## Hukum 4: akses untuk semua
*Pengalaman ditujukan kepada manusia yang sangat beragam, dan kini juga kepada mesin. Manusia lebih dulu.*

Pertanyaan
- Apakah kita tahu siapa yang dikecualikan oleh desain ini (disabilitas, konteks, budaya)?
- Apakah mesin pencari, asisten, dan agen dapat membaca, mengutip, dan menggunakan produk ini?
- Saat AI bertindak, apakah kita tahu siapa yang memutuskan dan siapa yang bertanggung jawab?

Pengungkit
- Jadikan produk dapat diakses oleh manusia terlebih dulu. Apa yang kemudian Anda lakukan untuk mesin juga akan bermanfaat bagi mereka.
- Arsitektur tanggung jawab: reversibilitas, keterlacakan, izin sesuai peran AI.

## Hukum 5: kenangan
*Kita mengingat puncak dan akhir. Emosi membentuk memori.*

Pertanyaan
- Apakah puncak dan akhir pengalaman dirancang?
- Apakah resonansi yang dicari melayani pengguna, tanpa menahannya hingga merugikan kepentingannya?
- Apakah mesin mengakui apa yang tidak diketahuinya, alih-alih menyanjung atau mengarang?

Pengungkit
- Merawat momen-momen peralihan (onboarding, akhir, keberhasilan).
- Mengakui keterbatasan sendiri, menyediakan jeda, mengajak untuk melihat ke tempat lain.
- Menguji setiap teknik persuasi dengan uji kaca: apakah teknik itu masih berhasil jika orang itu melihatnya, dan dapatkah orang itu kemudian menolaknya?

## Hukum 6: adaptasi berkelanjutan
*Produk yang hidup tetap terbuka. Ia belajar dan memperbarui diri, tanpa pernah membingungkan orang yang memakainya.*

Pertanyaan
- Apakah produk belajar tanpa membingungkan penggunanya?
- Apakah adaptasi mengikuti aturan yang dikuasai tim?
- Apakah pengguna tetap memiliki pegangan saat segala sesuatu di sekitarnya berubah?

Pengungkit
- Adaptasi yang diatur: aturan eksplisit, patokan yang stabil.
- Mengembangkan tanpa merusak peta mental pengguna.

## Hukum 7: jaringan hidup
*Tidak ada produk yang berdiri sendiri. Kehematan adalah tindakan desain.*

Pertanyaan
- Apakah kita tahu efek produk pada ekosistemnya dan pada produk lain?
- Apakah biaya energi ditimbang, terutama untuk pemrosesan agentik?
- Apakah yang diperoleh dalam siklus kerja ditimbang terhadap energi yang dihabiskannya?

Pengungkit
- Memikirkan efek jaringan dan eksternalitas sebagai bagian dari luaran.
- Menimbang biaya energi secara eksplisit.

## Hukum 8: antarmuka yang menghilang
*Pada puncak keahliannya, antarmuka menghilang. Namun yang tak terlihat harus tetap dapat dipahami dan terkendali.*

Pertanyaan
- Apakah yang menghilang tetap dapat dipahami pengguna?
- Apakah pengguna tetap memegang kendali atas apa yang diputuskan tanpa dirinya?
- Apakah penghilangan meringankan pelaksanaan tanpa menyembunyikan keputusan?

Pengungkit
- Membuat terlihat hal-hal pokok dari apa yang bekerja di balik layar.
- Menjaga kendali dan kemungkinan untuk mengambilnya kembali.

---

## Grafik radar 8+1 Hukum

Memberi skor pada sebuah Hukum berarti menempatkannya pada skala 0 sampai 5, skala yang sama untuk 8+1 Hukum. Setiap skor menggambarkan apa yang benar-benar dilakukan tim:

- 0: tidak ada yang memikirkannya.
- 1: dibicarakan, tidak ada yang dilakukan.
- 2: dilakukan, kadang-kadang.
- 3: dilakukan, dan diperiksa sekali.
- 4: dipertahankan dalam jangka panjang.
- 5: dipertahankan, diukur, dan hasil ukurnya sudah pernah mengubah sebuah keputusan.

Skor tidak mengatakan apakah jawabannya baik. Skor mengatakan sejauh mana tim telah menangani pertanyaan itu. Untuk memberi skor pada sebuah Hukum, ambil 3 pertanyaannya satu per satu. Untuk masing-masing, cari siapa yang pernah mengajukannya, apa yang sudah dilakukan, dan apa yang membuktikannya, sebuah dokumen, sebuah layar, sebuah angka. Lalu tempatkan pada skala. Hukum mendapat skor dari pertanyaannya yang paling lemah. Kita tidak merata-ratakan: satu pertanyaan bernilai 1 tidak tertebus oleh 2 pertanyaan bernilai 5. Pertanyaan yang memuat beberapa pertanyaan mendapat skor dari bagiannya yang paling lemah. Pertanyaan yang tidak relevan bagi produk Anda dicoret, dan tidak dihitung.

**Sebuah contoh, Hukum 0 dari portal pemesanan ruangan** (contoh radar dan halaman keputusan). Apakah niat ditulis sebelum mockup pertama? Ya, sebuah catatan pembingkaian bertanggal, dibaca ulang di setiap versi: dipertahankan dalam jangka panjang, 4. Apakah kita tahu mengapa produk ini ada, dan untuk siapa, sebelum memilih solusinya? Keluhan di meja resepsionis dihitung setiap bulan, dan angka ini sudah pernah membuat sebuah fitur ditinggalkan: 5. Apakah kepercayaan dirancang sejak awal? Data yang disimpan sudah didaftar sejak awal, dan daftarnya ditinjau di setiap versi: 4. Jadi Hukum 0 bernilai 4, skor dari pertanyaannya yang paling lemah. Skor itu dipindahkan ke sumbu Hukum 0 pada radar.

Contoh kedua, Hukum 4 dari portal yang sama. Apakah kita tahu siapa yang dikecualikan portal? Sebuah pemesanan gagal dengan papan ketik, hal itu dibicarakan, tidak ada yang diperbaiki, jadi 1. Dapatkah asisten membaca portal? Markup-nya bersih, diperiksa sekali, jadi 3. Tidak ada AI yang bertindak di portal, dan pertanyaan ketiga dicoret. Hukum 4 bernilai 1.

Satu aturan terakhir menjaga skala tetap jujur. Apa yang Anda duga tanpa dapat menunjukkannya tetaplah dugaan, dan skornya berhenti di situ. Skor tanpa pengamatan tidak melebihi 2.

**Anda mengaudit dari luar?** Apa yang dapat Anda lakukan dan lihat sendiri di aplikasi dihitung sebagai pengamatan: sebuah tindakan yang berhasil atau gagal, waktu tunggu yang diukur dengan stopwatch, sebuah layar yang ditangkap. Apa yang memerlukan tim tetap berupa dugaan, dan tidak melebihi 2. Radar lalu menunjukkan apa yang dialami pengguna, bukan apa yang dikehendaki tim. 9 langkah dalam “[Audit tanpa tim (dari luar)](https://github.com/remirosinski/qed/blob/main/md/id-quantum-expansive-design-qed.md#audit-tanpa-tim-dari-luar)” memberikan satu uji untuk setiap Hukum, dan cara membaca skala tanpa tim.

Lalu pindahkan 9 skor itu. Pada radar, setiap Hukum memiliki sumbunya: tandai skor di sumbu, lalu hubungkan 9 titik. Bentuknya menggambarkan tanda tangan proyek, dan lekukan-lekukannya menunjukkan di mana harus bertindak lebih dulu. Jika sebuah AI telah membuka proyek dan memberi skor dari sisinya, gambarkan garisnya dengan warna lain: selisih 2 poin atau lebih perlu didiskusikan, dan yang dipakai adalah skor terendah dari 2 skor itu selama belum ada yang memeriksanya langsung. Jika AI itu hanya mendapat deskripsi Anda, simpan keberatannya, bukan garisnya. Dalam contoh di halaman-halaman untuk dicetak, AI adalah agen yang telah membuka kode dan layar portal.

Radar bukan skor keseluruhan: 2 proyek dengan total yang mirip bisa memiliki kekuatan dan kelemahan yang berlawanan. Bacalah lekukannya, bukan rata-ratanya. Mengincar 5 di semua sumbu bukanlah tujuan. Sebuah produk memilih Hukum yang penting baginya, sesuai publiknya, biayanya, tenggat waktunya, atau regulasi: alat internal yang dipakai 10 ahli tidak memiliki tuntutan sebuah layanan publik. Yang penting adalah mengetahui mengapa sebuah skor tetap rendah, dan telah memilihnya. Skala-skala lain dalam buku ini tidak boleh dicampuradukkan dengan skala ini. Pengungkit panel kendali, seperti praktik Anda dengan AI agentik, berada pada sebuah jenjang bernama: pengungkit itu ditempatkan pada jenjangnya, tidak diberi skor. Indeks Kebajikan, dari 100, adalah indikator yang diukur, bukan pengaturan.

### **Buku ini, dalam semua formatnya**

Edisi bahasa Indonesia ini tersedia secara bebas, bagi manusia maupun bagi asisten mereka. Yang paling ringan adalah Markdown. Berikut 3 formatnya:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/id-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/id-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), untuk dibaca dan ditanyai oleh AI: https://github.com/remirosinski/qed/blob/main/md/id-quantum-expansive-design-qed.md

Referensi kuantum buku: **UFE-R-202612292005-QED**

Ini nomor versi buku ini: singkatan persamaannya, tanggal dan jam, lalu singkatan metodenya.

# Portfolio V2 · Product Discovery

**Fakhri Zaki Husnayan · 29 Desember 2026 · Phase 1**

**Pertanyaan produk** — Bagaimana seseorang bisa mengenal Fakhri dan mencoba cara ia bereksperimen dengan teknologi, bahkan sebelum melihat satu proyek?

Rancangan ini bertumpu pada jawaban Fakhri dan percakapan tentang Portfolio V2. Belum ada wawancara pengunjung, pengujian prototipe atau data penggunaan. Keputusan pemilik, usulan desain dan hipotesis pengunjung dibedakan di bawah.

## 1. Keputusan pemilik

| Hal yang ditanyakan | Keputusan | Dampak pada rilis pertama |
|---|---|---|
| Tujuan utama | Membangun identitas pribadi dan memamerkan eksperimen | Pengalaman pembuka dan Lab menjadi bagian inti. Keberhasilan utama dinilai dari apakah pengunjung mengenali Fakhri dan memahami eksperimennya. |
| Bahasa | Bahasa Indonesia dan Inggris sejak peluncuran | Seluruh pengalaman publik disiapkan dalam keduanya, termasuk kontrol Lab, status dan kesalahan, 404, teks alternatif dan metadata. |
| Apa yang tampil pertama | Fakhri sendiri dan pengalaman 3D orisinal yang terinspirasi kualitas interaksi Lusion | Nama dan pengenalan Fakhri memimpin layar pertama. Proyek tersedia melalui navigasi Work dan dapat muncul setelah layar pembuka. |
| Cakupan pendukung | Work dan studi kasus, fotografi, About, kontak dan CMS tetap tersedia | Pengunjung bisa langsung menuju konten pendukung. CMS melayani kebutuhan pengelolaan rilis. |

**Konteks yang telah dibahas.** Website baru dibangun dari nol. Arah visual Editorial Futurism menyatukan tipografi editorial, eksperimen grafis dan fotografi. Pemrograman dan kegiatan di alam memberi bahan konkret untuk mengenalkan Fakhri. Jangan mengimpor isi lama atau memublikasikan informasi pribadi secara otomatis.

## 2. Usulan pengalaman pembuka

Medan pegunungan, gerak garis, pilihan kontrol, hubungan dengan foto dan urutan bagian di bawah masih berupa konsep untuk ditinjau. Kebutuhan yang sudah ditetapkan adalah pembuka 3D orisinal dan Lab yang dapat dicoba.

Gunakan nama lengkap sebagai fokus tipografi. Di sebelah atau di belakangnya, satu bentuk pegunungan tersusun dari garis kontur. Saat penunjuk mendekat, satu lapisan kontur merenggang sehingga bentuk yang tadinya padat terlihat sebagai permukaan yang disusun oleh kode. Di layar sentuh, satu ketukan pada kontrol mengubah tampilan tanpa merebut gerak gulir.

Ketika pengunjung menggulir, tampilkan satu catatan pendek tentang alasan Fakhri tertarik pada bentuk tersebut. Beri jalan langsung ke eksperimen di Lab. Di sana pengunjung bisa mengubah jarak antarkontur dan melihat hasilnya. Foto pendakian milik Fakhri bisa menutup hubungan antara objek digital dan ketertarikannya pada alam.

**Batas gagasan.** Bentuk medan bersifat artistik. Jangan menyebut gunung tertentu, mengklaim akurasi elevasi atau menyiratkan bahwa data berasal dari perjalanan nyata tanpa sumber. Lusion menjadi referensi untuk respons gerak, pencahayaan, kedalaman dan perpindahan adegan. Gunakan bentuk, aset dan komposisi orisinal.

### Contoh naskah untuk menguji tata letak

| Elemen | Indonesia | English |
|---|---|---|
| Judul | Fakhri Zaki Husnayan | Fakhri Zaki Husnayan |
| Pengenalan | Aku belajar Informatika di Unsoed. Di luar layar, aku suka mendaki dan memotret. | I study Informatics at Unsoed. Away from the screen, I hike and take photos. |
| Kontrol opsional | Tampilkan garis kontur | Show contour lines |
| Aksi utama | Jelajahi Lab | Explore the Lab |
| Pengantar eksperimen | Seberapa rapat garis-garisnya harus disusun supaya kita bisa melihat sebuah lereng? | How close together do the lines need to be before you can see a slope? |

Ini draf suara personal untuk prototipe. Uji juga susunan nama dan satu kalimat saja, dengan kontrol tetap mudah ditemukan. Hindari mengulang bio ini secara utuh di About.

## 3. Kebutuhan pengunjung yang ingin diuji

| Pengunjung potensial | Hal yang ingin dilakukan | Hambatan yang perlu diuji | Respons rancangan |
|---|---|---|---|
| Orang yang baru mengenal Fakhri | Memahami siapa pemilik situs dan apa yang membuatnya menarik | Visual 3D disangka iklan studio atau gim | Nama, bio singkat dan pilihan bahasa langsung terbaca |
| Sesama developer atau desainer | Mencoba sebuah ide dan memahami cara kerjanya | Eksperimen terlihat seperti video tanpa kontrol | Satu kontrol berlabel, perubahan terlihat, tombol reset dan catatan teknik |
| Pengunjung yang tertarik pada alam | Mengetahui kaitan karya digital dengan kehidupan Fakhri | Foto terasa seperti dekorasi | Tautan kontekstual dari eksperimen ke sebuah foto dan catatannya jika bahan tersedia |
| Orang yang ingin berkolaborasi | Memeriksa peran Fakhri dalam proyek lalu menghubunginya | Proyek tersembunyi di balik urutan animasi | Work dan Contact tersedia di navigasi sejak awal |
| Fakhri sebagai pengelola | Memperbarui isi dua bahasa tanpa salah menerbitkan draf | Versi terjemahan terlupakan | Tanda kelengkapan per bahasa dan pratinjau berpasangan |

## 4. Hipotesis dan cara memutuskannya

Rencana berikut untuk tahap prototipe. Target awal bersifat eksploratif. Lima orang per bahasa merupakan usulan sampel kecil untuk menemukan masalah, bukan dasar generalisasi statistik. Sertakan pengguna ponsel dan orang yang belum mengenal Fakhri.

| ID | Tugas tanpa memberi petunjuk navigasi | Tanda keberhasilan awal per bahasa | Perubahan bila gagal |
|---|---|---|---|
| H1 | Tampilkan layar awal selama 5 detik, tutup, lalu tanyakan “Situs siapa ini dan apa yang kamu ingat tentang orangnya?” | Sedikitnya 4 dari 5 mengenali Fakhri dan satu minat atau bidangnya | Perjelas nama dan bio, kurangi kontras atau gerak objek di belakang teks |
| H2 | Minta peserta mencoba sesuatu yang dibuat Fakhri dan menceritakan apa yang berubah | 4 dari 5 berhasil mengubah satu parameter Lab tanpa bantuan dalam 30 detik sejak Home terbuka | Perjelas tautan Lab dan umpan balik kontrol |
| H3 | Dari detail eksperimen, minta peserta membaca penjelasan dalam bahasa lain | 5 dari 5 tetap pada eksperimen yang sama dan memahami instruksinya | Perbaiki label bahasa dan pasangan URL |
| H4 | Minta peserta menemukan satu proyek dan menjelaskan bagian yang dikerjakan Fakhri | 4 dari 5 menemukan Work serta menyebutkan satu kontribusi dengan tepat | Perjelas jalur langsung ke Work dan keterangan peran |

Uji terpisah untuk keyboard, pengurangan gerak dan WebGL yang tidak tersedia. Satu jalur utama yang buntu perlu diperbaiki meskipun target peserta terpenuhi.

**Lembar catatan.** Untuk setiap percobaan, tulis ID anonim, bahasa, perangkat, tugas, waktu, hasil tanpa bantuan, titik kebingungan, dan perubahan yang disarankan. Catat hasil nyata setelah pengujian. Tidak ada pengukuran yang sudah diklaim lulus.

## 5. Keputusan yang masih terbuka

| Usulan awal | Alasan | Kapan diputuskan |
|---|---|---|
| Pada `/`, pakai bahasa terakhir yang dipilih secara eksplisit atau Indonesia pada kunjungan pertama. Gunakan prefiks bahasa dan slug bersama | Pengunjung mendapat tujuan awal yang konsisten dan bisa membagikan tautan dalam bahasa yang dipilih | Sebelum menyetujui sitemap final |
| Satu eksperimen kontur untuk rilis awal, dengan pengaturan jarak garis dan versi 2D | Pengunjung dapat memahami satu hubungan sebab-akibat dan mengulanginya | Fase eksplorasi visual dan uji kelayakan |
| Modul serta naskah Lab dikelola di kode. Admin memakai bahasa Indonesia | Memudahkan pemeriksaan pasangan naskah dan membatasi cakupan CMS awal | Sebelum rancangan teknis final |
| Tautan kontak langsung dengan alamat yang bisa disalin | Menghindari penyimpanan pesan yang belum diperlukan | Sebelum desain kontak |
| Minimal satu studi kasus terverifikasi dan satu koleksi foto | Menjaga halaman pendukung tetap bermakna | Setelah kurasi aset dan izin publikasi |

Kandidat studi kasus mencakup EduSprint, KK Laundry atau Smart Lighting System. Tentukan peran, status karya dan bukti yang boleh ditampilkan terlebih dahulu. Jangan menampilkan prototipe sebagai layanan yang telah digunakan pelanggan.

## 6. Catatan tata kelola

[AGENTS.md](../AGENTS.md) masih menempatkan Lab sebagai fitur opsional, mengarahkan prototipe medan topografis, dan mencatat fase 0 sebagai scope yang disetujui. Untuk perencanaan fase 1 ini, permintaan terbaru Fakhri menetapkan Lab sebagai bagian inti rilis, menempatkan kontur sebagai usulan dan mengizinkan peninjauan empat dokumen. Pembaruan tata kelola dicatat untuk revisi terpisah.

**Lanjut baca** — [PRD](PRD.md) untuk cakupan rilis, [sitemap](SITEMAP.md) untuk jalur pengunjung, dan [arsitektur](ARCHITECTURE.md) untuk batas teknis.

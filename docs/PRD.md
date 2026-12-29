# Portfolio V2 · Product Requirements Document

**Pemilik** Fakhri Zaki Husnayan  
**Versi** 0.1 · 29 Desember 2026 · Phase 1 · Draf untuk ditinjau  
**Lingkup** Produk baru, situs publik Indonesia dan Inggris, beserta CMS pribadi.

## 1. Hasil yang diinginkan

Pengunjung mengenali Fakhri dari layar pertama, mencoba sebuah eksperimen dan bisa menjelaskan hubungannya dengan minat Fakhri. Mereka dapat membuka karya, fotografi atau kontak kapan saja. Tampilan 3D memperkenalkan cara Fakhri bereksperimen dengan kode.

**Keputusan pemilik** mencakup identitas personal sebagai tujuan utama, layar pertama yang menampilkan Fakhri dan pengalaman 3D orisinal terinspirasi kualitas interaksi Lusion, Lab sebagai bagian inti, serta bahasa Indonesia dan Inggris sejak rilis. Work, studi kasus, fotografi, About, kontak dan CMS tetap tersedia. Kontur, rancangan interaksi, target uji, urutan bagian setelah pembuka dan jumlah minimum konten di bawah adalah usulan. Lihat [Product Discovery](PRODUCT_DISCOVERY.md).

## 2. Cakupan rilis

| Prioritas | Komitmen yang diusulkan |
|---|---|
| P0 · Rilis pertama | Beranda identitas dengan pengalaman 3D dan alternatif ringan, Lab dengan eksperimen interaktif, Indonesia dan Inggris, Work dan studi kasus, About, fotografi di Beyond the Code, kontak dan CMS. Cakupan operasional yang diusulkan adalah satu eksperimen untuk memulai, kontak langsung, serta CMS untuk proyek, foto, autentikasi dan manajemen media. |
| P1 · Setelah alur inti teruji | Eksperimen tambahan, transisi antarrute yang lebih kompleks, pilihan tampilan Work, pencarian perintah dan formulir kontak jika berguna. |
| P2 · Eksplorasi | Peta perjalanan, Writing, terminal tersembunyi dan eksperimen shader terpisah. |
| Di luar rilis | Migrasi otomatis V1, pendaftaran pengunjung, kode eksperimen yang dapat dieksekusi dari CMS dan pengelolaan tim multi-peran. |

Animasi boleh disederhanakan per perangkat. Pengalaman 3D pada perangkat yang mendukungnya, eksperimen yang bisa dicoba, dan pengalaman publik lengkap dalam dua bahasa masuk P0.

## 3. Pengalaman inti dan kriteria penerimaan

### Identitas dan eksperimen

| ID | Kebutuhan | Kondisi lulus |
|---|---|---|
| FR-01 | Perkenalkan Fakhri pada layar pertama. | Pada 360 × 800 dan 1440 × 900, nama, bio singkat, pilihan ID/EN dan jalan ke Lab terbaca tanpa menunggu 3D. Tidak ada kartu, thumbnail, judul proyek unggulan atau ajakan utama ke Work pada layar pertama. Tautan Work di navigasi diperbolehkan. |
| FR-02 | Sajikan objek 3D orisinal yang merespons pengunjung. | Pada perangkat yang mendukung, satu interaksi mengubah representasi objek secara terlihat. Sentuhan dan keyboard memiliki kontrol setara. Teks dan navigasi tetap dapat dipilih. Tidak ada layar pembuka wajib, penahanan gulir atau keharusan menggerakkan penunjuk. |
| FR-03 | Sediakan alternatif tanpa WebGL atau gerak intensif. | Jika WebGL tidak tersedia, modul gagal dimuat, konteks grafis hilang atau pengguna mengurangi gerak, Home menampilkan visual statis tanpa perubahan tata letak besar dan Lab tetap dapat dicoba sesuai FR-05. Teks, navigasi dan tindakan inti tetap berfungsi. Pemuatan berakhir pada adegan atau alternatifnya. |
| FR-04 | Jadikan Lab tujuan utama setelah pengenalan. | Tautan utama dari Home membuka Lab. Dengan satu eksperimen, kontrol dapat langsung dicoba di Lab tanpa halaman daftar kosong atau klik perantara. Eksperimen juga punya URL detail yang bisa dibagikan. |
| FR-05 | Buat pengunjung memahami sebuah percobaan. | Tersedia pertanyaan, instruksi, kontrol berlabel, nilai awal dan nilai aktif, respons visual, keterangan perubahan dan reset. Untuk contoh kontur, mengubah jarak garis mengubah kerapatan dan ringkasan teks. Reset memulihkan kondisi awal. Alternatif 2D mempertahankan kontrol, rentang nilai, respons dan reset yang setara, termasuk untuk penggunaan keyboard dan pengurangan gerak. |

### Bahasa, navigasi dan konten

| ID | Kebutuhan | Kondisi lulus |
|---|---|---|
| FR-06 | Sediakan bahasa Indonesia dan Inggris sejak hari pertama. | Setiap halaman publik yang terbit memiliki pasangan bahasa. Sakelar mempertahankan halaman, entitas dan bagian kontak jika ada. Tautan langsung dan muat ulang mengikuti bahasa URL. Rute yang tidak tersedia menghasilkan 404 dalam bahasa URL yang valid, termasuk ketika slug mengarah ke draf atau arsip. |
| FR-07 | Terjemahkan seluruh pengalaman publik. | Kedua bahasa mencakup menu, bio, konten, instruksi dan label Lab, satuan serta nilai yang perlu dilokalkan, reset, ringkasan perubahan, status pemuatan dan alternatif, pesan kesalahan, keterangan foto, teks alternatif, nama aksesibel, 404 dan metadata publik. Teks alternatif informatif sesuai bahasa dan konteks penggunaan. Gambar dekoratif menggunakan `alt=""`. Nama diri dan istilah teknis yang wajar boleh sama. Kolom kosong tidak memicu tampilan kunci terjemahan atau pencampuran bahasa. |
| FR-08 | Sediakan jalur langsung ke konten lain. | Menu dapat dibuka dan ditutup dengan sentuhan atau keyboard. Escape menutup menu dan memulihkan fokus. Work, About, Beyond the Code, Lab dan Contact bisa dicapai tanpa menyelesaikan animasi. |
| FR-09 | Tampilkan karya dan kontribusi yang dapat dibuktikan. | Daftar hanya memuat proyek terbit. Setiap detail menyebut masalah, status karya, konteks tim, peran pribadi, keputusan dan bukti hasil. Tautan kosong disembunyikan. Slug privat atau tidak valid menghasilkan 404. |
| FR-10 | Beri konteks personal di About dan Beyond the Code. | About menghubungkan latar belakang dengan tindakan atau karya nyata. Galeri menampilkan foto berizin, keterangan dan teks alternatif. Penampil foto dapat ditutup dan memulihkan fokus. Tidak ada koordinat privat pada berkas publik. |
| FR-11 | Permudah kontak. | Tautan Contact menuju bagian kontak. Kanal kontak terverifikasi dapat dibuka atau disalin manual, termasuk jika clipboard atau aplikasi surel tidak tersedia. Situs tidak menampilkan status pesan terkirim tanpa pengiriman nyata. |

### Pengelolaan konten

| ID | Kebutuhan | Kondisi lulus |
|---|---|---|
| FR-12 | Batasi pengelolaan pada administrator. | Pengunjung anonim dan pengguna nonadmin tidak dapat membaca draf atau mengubah data lewat halaman, endpoint, database maupun akses objek. Logout mengakhiri akses admin. |
| FR-13 | Kelola proyek dan foto. | Admin dapat membuat, mengubah, mengurutkan, melihat pratinjau privat, menerbitkan, mengarsipkan dan memulihkan ke draf. Penghapusan memerlukan konfirmasi dan pemeriksaan referensi. Kegagalan simpan tidak menampilkan sukses palsu. |
| FR-14 | Kendalikan publikasi dua bahasa. | Draf boleh belum lengkap. Server menolak publikasi jika salah satu bahasa atau data bersama belum memenuhi kelengkapan di bagian 5. UI menandai bahasa dan kolom yang perlu diperbaiki. Selama admin menyunting draf revisi, pengunjung tetap melihat kedua versi terbit sebelumnya. |
| FR-15 | Jaga konsistensi publikasi dan media. | Penerbitan menayangkan pasangan revisi yang sama di kedua bahasa pada rute dan daftar yang tepat, beserta metadata dan sitemap yang relevan. Arsip menghilangkan keduanya dari semua keluaran publik. Pemulihan mengembalikan arsip ke draf. Akses publik hanya mencakup turunan media yang dirujuk konten terbit. Referensi dari draf atau konten terbit tetap mencegah penghapusan berkas. |

Antarmuka admin berbahasa Indonesia merupakan usulan awal. Editor harus dapat melihat dan memeriksa dua versi konten publik. Kode Lab dikelola di repository, terpisah dari unggahan media.

## 4. Kriteria kualitas

| ID | Sasaran | Cara memeriksa |
|---|---|---|
| NFR-01 | Tidak ada konten terpotong atau gulir horizontal tak sengaja | Periksa lebar 360, 390, 768, 1024, 1440 dan 1920 px di dua bahasa, termasuk nama panjang dan pemuatan font yang gagal. |
| NFR-02 | Target aksesibilitas WCAG 2.2 AA | Periksa urutan fokus, nama kontrol, heading, kontras, zoom 200%, navigasi keyboard, pembaca layar dan pengurangan gerak. Catat pemeriksaan manual terpisah dari skor otomatis. |
| NFR-03 | Target LCP ≤ 2,5 detik, INP ≤ 200 ms dan CLS ≤ 0,1 | Uji Home, Lab dan detail karya. Pisahkan hasil lab dari data pengguna nyata. Nilai persentil ke-75 per jenis perangkat saat data lapangan memadai. Tandai metrik yang belum tersedia. |
| NFR-04 | Target Lighthouse Performance desktop ≥ 95 dan seluler ≥ 90 | Usulkan median tiga pengukuran build produksi per halaman dan profil. Catat perangkat, jaringan, versi alat dan mode grafis. Jangan mematikan pengalaman utama khusus untuk tes. |
| NFR-05 | Gerak mulus dengan sasaran 60 FPS di perangkat yang sesuai | Ukur waktu frame selama interaksi, hentikan rendering yang tidak diperlukan saat objek tidak terlihat, lalu uji perpindahan Home–Lab berulang. Kurangi kualitas bila input terganggu. |
| NFR-06 | Privasi dan integritas | Uji matriks akses pada data uji, validasi unggahan, kegagalan jaringan dan sesi kedaluwarsa. Jangan memublikasikan token, data admin, materi tanpa izin atau metadata lokasi presisi. |
| NFR-07 | URL yang dapat dibagikan dan metadata sesuai bahasa | Periksa judul, deskripsi, atribut bahasa dokumen dan metadata berbagi bila digunakan. Setiap halaman terbit yang dapat diindeks memiliki canonical mandiri dan tautan `hreflang` timbal balik. 404 memiliki metadata lokal dan dikecualikan dari pengindeksan. Sitemap XML hanya memuat URL publik terbit yang dapat diindeks. |

## 5. Isi minimum untuk peluncuran

| Bahan | Kebutuhan sebelum terbit | Status awal |
|---|---|---|
| Nama, bio dan About | Dua naskah alami dan disetujui pemilik, tanpa klaim pekerjaan rekaan | Nama tersedia, naskah belum disetujui |
| Hero | Satu adegan orisinal, poster ringan, perilaku kontrol dan teks pendamping dua bahasa | Konsep kontur diusulkan |
| Lab | Satu eksperimen bekerja dengan kontrol, instruksi, status dan metadata dalam dua bahasa serta alternatif 2D teruji | Belum dibangun |
| Work | Minimal satu studi kasus dengan bukti dan peran terverifikasi | Belum dikurasi |
| Beyond the Code | Satu koleksi terkurasi dengan hak tayang dan keterangan dua bahasa | Aset belum ditinjau |
| Contact | Kanal publik pilihan pemilik dan jalur cadangan | Belum dikonfirmasi |

Kelengkapan publikasi yang diusulkan untuk proyek mencakup judul, ringkasan, masalah, status karya, konteks tim, peran, keputusan, bukti hasil dan metadata publik di kedua bahasa, beserta slug, sampul yang valid dan izin penggunaan media. Foto galeri memerlukan judul, keterangan dan teks alternatif informatif dalam kedua bahasa, beserta aset berizin dan turunan yang layak tayang. Tautan opsional dapat dikosongkan. Metadata boleh diturunkan dari naskah lokal yang telah diperiksa.

Untuk halaman dan teks yang dikelola di kode, pemeriksaan sebelum rilis atau pembaruan berlaku pada pasangan konten, kamus UI, metadata, 404, serta kontrol dan status Lab. Jumlah minimum karya dan foto pada tabel masih menunggu kurasi serta persetujuan.

## 6. Keputusan rilis

- **Tahan rilis** bila alur utama buntu, identitas tertutup animasi, eksperimen tidak dapat dicoba, versi bahasa hilang, konten privat terlihat, hak tayang tidak jelas atau pengelola berisiko kehilangan data.
- **Tinjau hasil** dengan pengujian H1–H4 di [Product Discovery](PRODUCT_DISCOVERY.md). Catat hasil tiap bahasa dan tindak lanjut jika target tidak tercapai. Jangan menyimpulkan keberhasilan dari durasi kunjungan saja.
- **Catat penyimpangan** jika sasaran performa belum terpenuhi. Jelaskan ongkos visual dan pilihan penyederhanaan sebelum memutuskan rilis. Tidak adanya data lapangan sebelum peluncuran harus dilaporkan secara terpisah.

## 7. Batas Phase 1

Hasil tahap ini berupa keputusan produk, kebutuhan yang dapat diuji, [sitemap dan pemetaan alur](SITEMAP.md#3-alur-yang-harus-bisa-diuji) serta [arsitektur awal](ARCHITECTURE.md). Tahap desain berikutnya perlu membandingkan komposisi pembuka serta menilai keterbacaan nama dan respons objek. Kriteria penerimaan, angka performa dan target uji di sini adalah rencana verifikasi. Pengujian aplikasi, pengukuran performa dan keputusan rilis menunggu fase terkait.

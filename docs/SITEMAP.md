# Portfolio V2 · Sitemap dan alur pengunjung

**Phase 1 · Usulan navigasi · 29 Desember 2026**

## 1. Beranda

Layar pertama mengikuti keputusan pemilik. Urutan bagian setelahnya adalah usulan untuk diuji. Setiap tujuan utama bisa dibuka langsung dari menu.

1. **Fakhri.** Nama lengkap, pengenalan singkat, pengalaman 3D orisinal, sakelar ID/EN dan tautan Lab. Nama, bio dan navigasi tersedia segera. Work dapat dibuka dari menu.
2. **Eksperimen.** Ajukan satu pertanyaan yang timbul dari objek pembuka. Tawarkan percobaan di Lab tanpa memuat scene berat kedua di beranda.
3. **Di luar layar.** Satu foto berizin dan catatan singkat menghubungkan bentuk digital dengan ketertarikan pada alam.
4. **Karya pilihan.** Tampilkan karya terkurasi setelah pengunjung mendapat konteks personal. Jangan mengulang isi halaman Work.
5. **Kontak.** Sediakan satu kanal utama dan opsi salin manual.

## 2. Peta rute publik

Usulan awal memakai awalan bahasa dan slug teknis yang stabil. Pola URL dan penanganan preferensi pada `/` masih perlu persetujuan. Label navigasi diterjemahkan. Logo atau nama Fakhri mengarah ke Home dalam bahasa aktif. Menu ringkas pada ponsel tetap menyediakan jalur ke semua tujuan.

| Indonesia | English | Rute Indonesia | Rute Inggris | Tujuan |
|---|---|---|---|---|
| Beranda | Home | `/id` | `/en` | Mengenal Fakhri |
| Lab | Lab | `/id/lab` | `/en/lab` | Mencoba eksperimen unggulan langsung di halaman |
| Detail eksperimen | Experiment | `/id/lab/[slug]` | `/en/lab/[slug]` | Membagikan percobaan dan membaca catatan teknik |
| Tentang | About | `/id/about` | `/en/about` | Mengenal latar dan minat |
| Di Luar Kode | Beyond the Code | `/id/beyond` | `/en/beyond` | Melihat fotografi dan cerita |
| Karya | Work | `/id/work` | `/en/work` | Menelusuri proyek terbit |
| Studi kasus | Case study | `/id/work/[slug]` | `/en/work/[slug]` | Memahami masalah, peran dan bukti hasil |
| Kontak | Contact | `#contact` pada halaman aktif, misalnya `/id#contact` | `#contact` pada halaman aktif, misalnya `/en#contact` | Menghubungi Fakhri dari halaman aktif |
| Halaman tidak ditemukan | Page not found | URL yang tidak tersedia di bawah `/id` | URL yang tidak tersedia di bawah `/en` | Menjelaskan kesalahan dalam bahasa URL dan menawarkan jalan ke Home atau Lab |

**Perilaku bahasa**

- Usulan untuk kunjungan ke `/` adalah mengarahkan ke bahasa yang terakhir dipilih secara eksplisit, atau `/id` jika belum ada pilihan maupun jika preferensi tidak bisa dibaca. URL dengan awalan bahasa selalu menentukan bahasa tampilan, termasuk setelah muat ulang.
- Sakelar mempertahankan entitas yang sama, misalnya dari `/id/lab/contours` ke `/en/lab/contours`. Slug `contours` adalah contoh. Mempertahankan nilai kontrol yang masih valid merupakan usulan tambahan.
- Setiap halaman konten publik memiliki bagian kontak lokal. Tautan dari menu menuju `#contact` pada halaman aktif. Saat berganti bahasa di sana, pertahankan fragmen itu.
- URL yang salah, slug draf dan slug arsip mendapat respons 404 yang sama dalam bahasa URL, dengan bahasa dokumen, judul, deskripsi dan label tindakan yang sesuai. Tautan pemulihan mengarah ke Home atau Lab dalam bahasa tersebut. Usulan untuk URL tanpa bahasa yang dikenali adalah 404 berbahasa Indonesia dengan pilihan menuju Home dalam kedua bahasa. Tampilan 404 tidak muncul di sitemap XML.
- Lab menerjemahkan judul, instruksi, kontrol, reset, nilai atau satuan yang relevan, ringkasan perubahan dan pesan pemuatan, gagal serta alternatif. Berlaku juga untuk label yang dibaca teknologi bantu. Galeri dan karya melokalkan keterangan serta teks alternatif gambar informatif. Halaman terbit memiliki metadata lokal dan pasangan bahasa yang bisa ditemukan melalui metadata.
- Admin memakai jalur tersendiri. Writing, peta perjalanan dan terminal belum masuk navigasi.

## 3. Alur yang harus bisa diuji

Pemetaan ini menghubungkan skenario rencana dengan [kriteria PRD](PRD.md). Kondisi penerimaan tiap kebutuhan berlaku penuh, termasuk pemeriksaan lintas ukuran layar, dua bahasa dan pengukuran performa yang relevan.

| Alur | Langkah dan hasil yang diperiksa | Kebutuhan terkait |
|---|---|---|
| U1 · Kunjungan pertama | Buka Home di kedua bahasa pada layar sempit dan lebar. Nama dan bio segera terbaca. Coba interaksi yang terlihat lewat sentuhan atau keyboard, atau langsung pilih Lab. | FR-01, FR-02, FR-04, FR-08 · NFR-01, NFR-02, NFR-03, NFR-04, NFR-05 |
| U2 · Eksperimen | Buka Lab. Coba kontrol, baca nilai dan ringkasan perubahan, lalu reset. Jika konsep kontur dipilih, uji perubahan jarak garis. Buka catatan detail dan buka ulang URL yang dibagikan. | FR-04, FR-05, FR-07 · NFR-02, NFR-03, NFR-04, NFR-05, NFR-07 |
| U3 · Alih bahasa dan 404 | Buka detail eksperimen, ganti bahasa dan muat ulang. Entitas tetap sama, kontrol serta metadata ikut bahasa URL. Ulangi dari bagian kontak untuk memeriksa fragmen. Buka URL keliru dalam kedua bahasa, lalu periksa status HTTP, teks, metadata dan tautan pemulihannya. | FR-06, FR-07, FR-11 · NFR-01, NFR-02, NFR-07 |
| U4 · Jalur ringan | Uji pengurangan gerak, WebGL tidak tersedia, modul gagal dimuat dan kehilangan konteks secara terpisah. Home tetap menampilkan teks dan poster. Lab tetap menyediakan kontrol 2D, ringkasan, reset dan navigasi lewat keyboard. | FR-02, FR-03, FR-05, FR-07, FR-08 · NFR-02, NFR-03, NFR-05 |
| U5 · Latar dan fotografi | Buka About untuk memeriksa kaitan latar dengan karya atau tindakan nyata. Buka Beyond the Code, pilih dan pindah foto, lalu tutup dengan Escape atau tombol tutup. Fokus kembali ke pemicu. Periksa keterangan dan teks alternatif di kedua bahasa, izin tayang dan metadata lokasi pada turunan publik. | FR-07, FR-10 · NFR-01, NFR-02, NFR-06 |
| U6 · Kolaborasi | Buka dan tutup menu dengan sentuhan dan keyboard, termasuk Escape dan pemulihan fokus. Masuk ke Work, periksa peran dan bukti pada studi kasus terbit, lalu buka kanal kontak atau salin manual. | FR-08, FR-09, FR-11 · NFR-02, NFR-03, NFR-04, NFR-07 |
| U7 · Publikasi | Uji admin, nonadmin, anonim dan sesi yang berakhir. Simpan serta pratinjau draf. Publikasi tanpa kolom wajib ditolak. Terbitkan pasangan lengkap dan periksa semua keluaran sebagai anonim. Sunting revisi baru dan pastikan publik masih membaca pasangan lama. Arsipkan dan periksa 404, daftar, metadata, sitemap serta akses media di kedua bahasa. Pulihkan ke draf dan periksa bahwa perlu tindakan terbit lagi. Uji kegagalan simpan, pengurutan dan penolakan penghapusan media yang masih dirujuk. | FR-09, FR-12, FR-13, FR-14, FR-15 · NFR-06, NFR-07 |

## 4. Area pengelola

| Rute | Kegunaan | Penanganan kegagalan |
|---|---|---|
| `/admin/login` | Masuk sebagai pengelola | Pesan umum dan opsi mencoba ulang |
| `/admin` | Memantau draf, kelengkapan terjemahan dan status terbit | Sesi hilang kembali ke login. Nonadmin tidak melihat data privat |
| `/admin/projects` | Menemukan proyek, mengatur unggulan dan urutan | Pulihkan urutan sebelumnya jika gagal |
| `/admin/projects/new` dan `/admin/projects/[id]` | Mengelola versi ID dan EN serta pratinjau | Tandai bahasa dan kolom yang perlu diperbaiki tanpa menghapus masukan |
| `/admin/gallery` | Mengelola foto, keterangan, status dan urutan | Tampilkan kegagalan per berkas dan opsi mencoba lagi |
| `/admin/media` | Memeriksa penggunaan aset | Tolak penghapusan aset yang masih dirujuk dan tunjukkan referensinya |

**Rujukan** — [PRD](PRD.md) memuat kriteria penerimaan. [Arsitektur awal](ARCHITECTURE.md) menjelaskan pemisahan data terbit dan draf.

# Portfolio V2 · Arsitektur awal

**Phase 1 · Usulan teknis · 29 Desember 2026**

Baca [PRD](PRD.md) untuk perilaku produk. Dokumen ini mengusulkan batas tanggung jawab dan kontrak awal untuk aplikasi greenfield. Pilihan dependensi, skema fisik dan layanan menunggu verifikasi serta persetujuan pada fase terkait.

## Batas aplikasi

Usulan awal berupa modular monolith dengan Next.js App Router dan TypeScript strict. Rute merangkai halaman, modul fitur menangani aturan bisnis dan akses data mengisolasi detail Supabase. Publik dan admin memakai model konten yang sama dengan jalur baca dan aturan akses tersendiri. Hindari menyediakan API kedua untuk operasi yang sudah ditangani langsung oleh server.

| Area | Tanggung jawab | Batas yang perlu dijaga |
|---|---|---|
| Publik | Merender teks, tautan dan media terbit melalui komponen server. | Kirim hanya kolom publik. Jangan sertakan draf dalam HTML, payload klien, metadata, pencarian atau sitemap. |
| Interaksi | Menu, lightbox, umpan balik form, adegan pembuka dan kontrol Lab. | Batasi JavaScript pada bagian interaktif. Pertahankan tautan HTML, teks, alternatif visual dan kontrol yang diperlukan saat efek gagal. |
| CMS | Login, daftar konten, penyuntingan, unggah, pratinjau dan perubahan status. | Verifikasi sesi dan wewenang di server setiap kali membaca data privat atau mengubah konten. |
| Data | PostgreSQL untuk entitas dan relasi. Supabase Auth untuk identitas. Storage untuk media. | RLS dan kebijakan objek membatasi akses sesuai peran. Rahasia tetap di server. |
| Publikasi | Validasi isi, ubah status dan perbarui keluaran publik ID dan EN. | Sinkronkan Home, Work, detail, galeri, cache, metadata dan sitemap. Tampilkan status perubahan yang gagal disebarkan. |

## Bahasa dan eksperimen

- Batasi segmen bahasa publik ke `id` dan `en` sesuai [sitemap](SITEMAP.md). Pada URL berprefiks, server memakai bahasa URL untuk konten, atribut `lang`, metadata dan 404. Pisahkan cache tiap bahasa. Kebijakan redirect pada `/` dan penanganan awalan yang tidak dikenali mengikuti usulan sitemap.
- Pisahkan kamus antarmuka, naskah editorial tiap bahasa dan data bersama. Dalam satu revisi, simpan slug, referensi media dan urutan sebagai data bersama. Identifikasi naskah dengan ID entitas, revisi dan locale. Uji sakelar bahasa dengan entitas yang sama pada dua URL.
- Bangun canonical mandiri, `hreflang` timbal balik dan sitemap XML dari URL terbit yang dapat diindeks. Hasilkan judul, deskripsi dan metadata berbagi jika digunakan dari teks lokal. Rute tidak tersedia mengirim status HTTP 404, judul dan deskripsi lokal serta arahan agar tidak diindeks. Gunakan respons yang sama untuk slug tidak valid, draf dan arsip. Fragmen kontak adalah jangkar pada halaman aktif.
- Awali Lab dengan satu modul percobaan dan satu sumber parameter untuk halaman Lab beserta detailnya. Detail memuat catatan tambahan. Kontrol HTML, nilai, reset dan ringkasan perubahan terlokalisasi dipakai oleh kedua tampilan dan alternatif 2D. Sisakan satu canvas aktif per tampilan eksperimen. Desain bentuk serta parameter masih perlu dipilih.
- Beranda mengirim nama, bio, navigasi dan poster statis sebelum adegan orisinal dimuat. Muat modul 3D secara terpisah. Saat WebGL tidak tersedia, modul gagal atau konteks hilang, Home beralih ke visual statis dan Lab ke alternatif 2D yang mempertahankan fungsi serta nilai kontrol. Gunakan jalur ringan saat pengurangan gerak aktif, dengan respons langsung pada input. Hentikan loop saat tidak diperlukan dan bersihkan listener maupun sumber daya grafis saat keluar dari scene. SVG dan Canvas 2D adalah pilihan yang akan dibandingkan.
- Untuk rilis awal, modul Lab dan kedua naskahnya diusulkan dikelola di kode. Verifikasi pasangan kamus dan konten statis sebelum rilis, termasuk 404, label aksesibel, kontrol, status alternatif dan metadata. CMS menerima data terstruktur serta media tervalidasi.

## Model konten minimum

| Objek | Data yang diperlukan | Aturan |
|---|---|---|
| Eksperimen | ID, slug, modul interaksi, kontrol, alternatif ringan, pertanyaan, catatan dan teks ID/EN | Modul dipilih dari kode tepercaya. Kedua tampilan memakai parameter dan batas yang sama. |
| Revisi dan teks | ID entitas, ID revisi, bahasa, isi dan kelengkapan | Draf boleh sebagian. Konten publik membaca pasangan bahasa dari satu revisi aktif. Kolom wajib di kedua bahasa serta data bersama harus valid sebelum terbit. |
| Proyek | ID stabil, slug, referensi naskah per revisi, sampul, status, urutan dan tautan opsional | Slug unik. Hanya proyek terbit yang boleh diunggulkan. Hasil boleh berupa prototipe atau dokumen. |
| Media | ID, kunci objek, dimensi, jenis, kredit dan izin | Pisahkan berkas asli privat dari turunan yang diizinkan tayang. Hanya turunan yang dipakai konten terbit tersedia untuk publik. |
| Relasi proyek–media | Proyek, media, urutan, fungsi, keterangan dan teks alternatif sesuai bahasa dan konteks | Urutan dapat berbeda per proyek. Satu sampul aktif per proyek. Gambar dekoratif memakai `alt=""`. |
| Foto galeri | Referensi media, judul, keterangan dan teks alternatif per bahasa, lokasi umum opsional, urutan, status | Foto terbit harus punya izin publikasi. Hilangkan metadata lokasi presisi dari turunan. |
| Pengelola | Identitas terautentikasi dan hak kelola | Akun biasa tidak memperoleh akses admin secara otomatis. Tidak ada pendaftaran admin publik. |
| Profil dan kontak | Nama tampilan, bio, kanal publik terverifikasi, tautan eksternal | Mulai dari konfigurasi terkurasi. Tambahkan editor CMS bila frekuensi perubahan membutuhkannya. |

Skema fisik, indeks, tabel tambahan, editor rich text dan kebijakan retensi dipilih saat kebutuhan lebih jelas. Tidak ada impor otomatis dari MySQL.

## Alur publikasi

1. Admin menyimpan draf, termasuk revisi baru untuk konten yang masih tayang. Server memvalidasi format, izin dan relasi media. Pratinjau dua bahasa memakai pemeriksaan sesi dan peran admin, tanpa cache publik. Revisi publik aktif tetap dibaca pengunjung selama penyuntingan draf.
2. Saat akan terbit, validasi kelengkapan kedua bahasa dan data bersama di server sesuai [PRD](PRD.md#5-isi-minimum-untuk-peluncuran). Periksa slug, tautan yang ditampilkan, rujukan dan hak pakai media, keterangan, teks alternatif serta metadata yang dipakai. Tunjukkan bahasa dan kolom yang perlu diperbaiki sambil mempertahankan masukan.
3. Setelah validasi lulus, pindahkan penunjuk ke satu revisi publik untuk dua bahasa secara atomik. Sinkronkan keluaran yang merujuk revisi, termasuk Home, Work, detail, galeri, metadata dan sitemap. Bedakan perubahan revisi di server dari penyegaran semua keluaran. Jika penyegaran gagal, laporkan statusnya dan sediakan percobaan ulang yang aman.
4. Pengarsipan menonaktifkan revisi publik di kedua bahasa. Cabut akses ke turunan media yang sudah tidak dirujuk konten terbit lain. Semua referensi yang masih disimpan, termasuk draf, diperiksa saat admin meminta penghapusan berkas. Salinan yang sudah diunduh pengunjung tidak bisa ditarik kembali.
5. Pemulihan arsip mengembalikan konten ke draf. Perlu aksi terbit terpisah untuk kembali tampil. Verifikasi perubahan publikasi dan arsip dari sesi anonim pada URL, daftar, media, metadata dan sitemap kedua bahasa.

## Keputusan teknis yang bisa ditunda

- **Tampilan.** Tailwind CSS dan CSS kustom memakai token yang ditentukan pada fase desain. Pastikan hak pakai font sebelum mengemasnya.
- **Motion.** Uji bagian pembuka dengan poster statis terlebih dahulu. Bandingkan dengan prototipe GSAP dan Three.js. Pertimbangkan React Three Fiber jika menyederhanakan siklus hidup scene. Hindari memuat modul grafis di CMS.
- **Data.** Pilih strategi cache per rute setelah menguji alur terbit dan arsip. Pastikan pembacaan publik mematuhi status aktif saat penyegaran cache gagal, termasuk akses URL media. Respons admin tetap privat. Gunakan validasi server untuk semua masukan.
- **Operasional.** Pisahkan data pengujian dari produksi. Pilihan awal hosting adalah Vercel. Verifikasi kebutuhan penggunaan, kuota dan biaya sebelum rilis. Rencanakan pemulihan database dan media secara terpisah.

## Uji kelayakan sebelum keputusan final

| Risiko | Eksperimen terkecil | Keputusan jika gagal |
|---|---|---|
| Pembuka 3D menghalangi identitas atau akses Lab | Buka beranda tanpa WebGL, dengan gerak dikurangi, lalu dengan 3D pada perangkat menengah | Pertahankan poster selama pemuatan, sederhanakan scene dan uji ulang akses Lab |
| Peralihan bahasa salah rute atau template belum lengkap | Ubah ID ke EN dari URL detail dan kontak lalu muat ulang. Uji 404, kontrol Lab, teks alternatif serta metadata di kedua bahasa | Perbaiki pasangan entitas, kelengkapan terjemahan dan kunci cache |
| Draf menggantikan terjemahan terbit | Ubah teks ID saja, simpan draf dan baca keduanya sebagai anonim | Pisahkan revisi publik dari pratinjau sebelum rilis |
| Lab hanya berfungsi pada GPU tertentu | Uji WebGL tidak tersedia, kegagalan muat modul, kehilangan konteks dan reduced motion. Coba kontrol 2D serta reset dari keyboard | Selesaikan alternatif interaktif 2D sebelum rilis |
| Proyek arsip masih terlihat | Terbitkan satu proyek contoh, kunjungi semua permukaan, arsipkan lalu kunjungi ulang sebagai anonim | Tunda rilis sampai semua akses publik konsisten |
| Aset draf dapat dibuka lewat URL | Uji URL asli dan turunan pada sesi terpisah dengan data uji | Pertahankan objek privat dan tinjau kebijakan akses |
| Perubahan gagal tersimpan | Simulasikan sesi kedaluwarsa atau jaringan putus saat menyunting | Sediakan pemulihan masukan dan cegah duplikasi saat mengulang |

Semua eksperimen di atas masih berupa rencana. Phase 1 tidak mencakup perubahan sistem, instalasi, migrasi, atau deployment.

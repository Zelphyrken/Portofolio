# Portfolio V2 · Phase 1

Ekstrak paket ini ke folder sementara. Buka repository Portfolio-V2 di VS Code. Salin folder hasil ekstraksi ke subfolder baru bernama `_phase1-review` di root repo. Pastikan `_phase1-review/docs/PRD.md` bisa dibuka. Dengan cara ini, dokumen lama tetap utuh untuk dibandingkan. Folder ini hanya untuk peninjauan lokal dan tidak perlu di-commit.

## Urutan membaca

1. [Product Discovery](docs/PRODUCT_DISCOVERY.md) membedakan keputusan pemilik, gagasan pembuka dan hipotesis yang perlu diuji.
2. [PRD](docs/PRD.md) memuat prioritas, kebutuhan dan kriteria penerimaan.
3. [Sitemap](docs/SITEMAP.md) merinci pasangan rute bahasa dan tujuh alur yang perlu diuji.
4. [Arsitektur awal](docs/ARCHITECTURE.md) memetakan batas aplikasi, publikasi dua bahasa dan kelayakan WebGL.

## Prompt untuk Codex di VS Code

Salin bagian berikut dalam sesi yang dibuka di root Portfolio-V2.

```text
Kerjakan hanya Phase 1 untuk Portfolio V2. Tujuannya menyelaraskan empat dokumen perencanaan di _phase1-review/docs dengan repository lokal.

Baca AGENTS.md dan instruksi yang berlaku jika tersedia. Periksa status Git, dokumen proyek dan skill relevan yang memang tersedia. Jangan mengasumsikan jumlah skill atau menjalankan installer, hook, runtime eksternal atau konfigurasi MCP. Jika belum ada AGENTS.md, laporkan dan lanjutkan peninjauan dokumen.

Gunakan keputusan terbaru Fakhri sebagai acuan produk. Tujuan pertama adalah membangun identitas pribadi dan memamerkan eksperimen. Layar pertama berisi Fakhri dan pengalaman 3D orisinal yang mengambil inspirasi dari kualitas interaksi Lusion. Hindari membuka halaman dengan proyek. Lab dan dua bahasa publik sejak rilis merupakan bagian inti. Pasangan bahasa yang dirancang adalah Indonesia dan Inggris. Kontur pegunungan dan detail penerapan lain masih berupa usulan. Work, studi kasus, fotografi, About, kontak dan CMS tetap tersedia. Proyek ini dimulai dari nol.

Bandingkan empat draf dengan dokumen lokal. Buat atau selaraskan hanya docs/PRODUCT_DISCOVERY.md, docs/PRD.md, docs/SITEMAP.md dan docs/ARCHITECTURE.md. Pertahankan isi lokal yang relevan, keputusan yang kompatibel dan perubahan pengguna. Jangan menyalin mentah di atas file yang sudah ada. Bila konflik substansial tidak terjawab oleh keputusan terbaru, pertahankan bagian yang diperselisihkan dan laporkan. Jika AGENTS.md masih menyebut Lab opsional, catat konflik tersebut untuk revisi terpisah. Jangan ubah AGENTS.md atau skill.

Periksa cakupan dua bahasa termasuk 404, kontrol Lab, teks alternatif dan metadata. Cocokkan FR-01 sampai FR-15 dan NFR-01 sampai NFR-07 dengan alur pengguna, kelengkapan publikasi, fallback WebGL dan status draf. Periksa semua tautan relatif. Laporkan file yang berubah, keputusan yang belum disetujui, pemeriksaan aktual dan batasan. Bedakan target dari hasil tes.

Jangan mulai desain Figma, implementasi aplikasi, instalasi paket, migrasi, akses database, commit, push, atau deployment. Jangan menyentuh V1. Berhenti setelah review dokumentasi Phase 1 dan berikan ringkasan dalam bahasa Indonesia.
```

## Pemeriksaan pemilik sebelum Phase 2

- [ ] Apakah pengunjung bisa mengenali Fakhri tanpa melihat proyek?
- [ ] Apakah mengubah jarak garis pada medan 3D cocok sebagai eksperimen pertama?
- [ ] Apakah bahasa Indonesia sebagai tampilan awal dan Inggris sebagai pilihan kedua sesuai?
- [ ] Apakah peran Work, fotografi dan kontak sudah proporsional?
- [ ] Apakah urutan konten dan cakupan CMS cukup untuk peluncuran pertama?

Contoh visual, kuota isi, hasil uji dan keputusan operasional belum otomatis disetujui. Tidak ada perubahan langsung ke repository lokal dalam paket ini.

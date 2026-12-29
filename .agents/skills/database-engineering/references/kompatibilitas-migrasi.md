# Kompatibilitas migrasi

- Tentukan apakah kode lama dan baru akan berjalan bersamaan. Untuk perubahan kontrak selama transisi, tambahkan struktur yang kompatibel terlebih dahulu, isi data lama, lalu pindahkan pembaca dan penulis sebelum menghapus struktur lama.
- Profilkan ukuran tabel dan distribusi nilai jika ada akses uji yang diizinkan. Periksa durasi lock, pertumbuhan log, dan dampak terhadap query aktif sebelum memilih strategi perubahan indeks atau constraint. Periksa apakah operasi dapat dijalankan di dalam transaksi yang digunakan migrator.
- Untuk backfill, pilih batch dengan checkpoint yang dapat diulang dan tentukan cara menjaga konsistensi bila tulis aplikasi masih berlangsung. Periksa jumlah baris, duplikasi, nilai kosong, dan referensi sebelum memberlakukan constraint baru.
- Catat kondisi penghentian dan cara pemulihan sebelum mengusulkan penerapan. Pada langkah destruktif, jelaskan ketergantungan pada cadangan dan kompatibilitas kode. Uji urutan migrasi serta pemulihan pada lingkungan terisolasi bila diizinkan.

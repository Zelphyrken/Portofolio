# Lifecycle animasi dan canvas

## Mount, unmount, dan pergantian rute

- Scope animasi GSAP dan ScrollTrigger ke komponen pemiliknya. Revert context saat teardown. Lepaskan pula callback, listener, observer, dan ticker yang dibuat terpisah. Periksa pengukuran ulang trigger setelah perubahan layout yang memengaruhi posisinya.
- Inventarisasi pemilik geometry, material, texture, render target, dan renderer. Ikuti disposal bawaan React Three Fiber untuk sumber daya yang dikelolanya. Buang secara eksplisit sumber daya yang dikelola manual saat pemakai terakhir selesai. Periksa aset dari cache loader dan objek yang dimasukkan sebagai `primitive` sebelum memutuskan siapa yang bertanggung jawab atas disposal.
- Ulangi mount dan unmount, termasuk navigasi kembali dan siklus efek development. Bandingkan jumlah listener, render loop, dan penggunaan sumber daya setelah perpindahan stabil.

## Context loss dan pemulihan

- Saat context hilang, hentikan pekerjaan scene, tampilkan fallback DOM, dan pertahankan posisi baca serta jalur keyboard pengguna.
- Jika pemulihan didukung, pastikan satu pemilik lifecycle menangani event kehilangan dan pemulihan. Setelah context pulih, biarkan renderer memulihkan sumber daya terkelola dan bangun kembali sumber daya GPU kustom yang diperlukan. Aktifkan scene kembali setelah render berhasil.
- Periksa urutan kehilangan dan pemulihan context di lingkungan uji yang mendukung simulasi. Jika inisialisasi ulang gagal, pertahankan fallback dan hindari loop percobaan ulang yang terus berjalan.

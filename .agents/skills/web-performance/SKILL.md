---
name: web-performance
description: 'Ukur dan optimalkan Core Web Vitals, pemuatan aset, bundle, caching, rendering, dan biaya GPU portofolio.'
---

# Web Performance

## Kriteria aktivasi

Gunakan untuk menetapkan budget, menyelidiki perubahan waktu muat atau respons, dan mengevaluasi biaya JS atau GPU.

## Cakupan

Budget dan pengukuran performa halaman. Untuk lifecycle renderer dan kualitas adaptif, gunakan `motion-webgl`. Ambil ambang proyek dari `AGENTS.md`.

## Alur kerja

1. Tetapkan rute, profil perangkat dan jaringan, serta langkah interaksi. Catat baseline dan versi build bila tersedia. Bedakan data pengguna nyata dari pengukuran laboratorium, termasuk saat INP lapangan belum tersedia.
2. Telusuri resource LCP, kerja main thread saat input, dan sumber layout shift. Optimalkan ukuran dan prioritas gambar utama, reservasi dimensi media atau canvas, subset font yang dipakai, dan pemuatan font kritis. Pisahkan kode dan aset WebGL dari jalur menuju konten utama jika bisa ditunda.
3. Pilih strategi rendering dan caching berdasarkan kebutuhan kebaruan data serta lingkup pengguna. Gunakan bundle analyzer atau profil CPU dan GPU bila ukuran JS atau frame menjadi kendala. Ulangi pengukuran dengan kondisi yang sebanding dan cek dampak pada pengalaman pengguna.

## Batasan

Laporkan target sebagai budget sampai pengukuran tersedia. Hindari optimasi yang merusak aksesibilitas, mengorbankan konten utama, atau membuat data privat dibagikan melalui cache.

## Kriteria kelulusan

Setiap klaim perbaikan ditopang hasil pengukuran yang menyebut rute, perangkat, build, dan kondisi uji. Jika pengukuran belum tersedia, catat budget dan metrik yang masih perlu diukur.

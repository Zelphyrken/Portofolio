---
name: motion-webgl
description: 'Implementasikan GSAP, ScrollTrigger, Three.js, dan React Three Fiber dengan lifecycle yang aman, kualitas adaptif, dan fallback yang dapat digunakan.'
---

# Motion dan WebGL

## Kriteria aktivasi

Gunakan saat menambah atau mengubah animasi GSAP, ScrollTrigger, scene Three.js, shader, render loop, atau perilaku canvas.

## Cakupan

Lifecycle animasi, sumber daya GPU, mode perangkat, reduced motion, dan WebGL context loss.

## Alur kerja

1. Mulai dari konten DOM dan fallback statis. Pilih animasi DOM atau canvas berdasarkan efek yang dibutuhkan. Aktifkan motion dan kualitas render sesuai preferensi pengguna serta kemampuan perangkat.
2. Tempatkan inisialisasi browser dalam lifecycle komponen. Gunakan render sesuai kebutuhan pada scene statis dan jeda kerja berulang saat scene tidak terlihat. Sesuaikan DPR, detail geometri, dan efek shader berdasarkan pengukuran frame.
3. Untuk teardown, pergantian rute, dan pemulihan canvas, baca [lifecycle canvas](references/lifecycle-canvas.md). Uji animasi di ukuran layar yang relevan, perangkat mobile, dan mode reduced motion.

## Batasan

Hindari scroll hijacking, render loop yang berjalan tanpa manfaat, dan cleanup yang melepaskan aset bersama sebelum pemakai terakhir selesai.

## Kriteria kelulusan

Konten tetap tersedia saat motion atau WebGL gagal. Mount ulang tidak menggandakan animasi, listener, atau aktivitas GPU. Perilaku terlihat konsisten pada mode yang diuji.

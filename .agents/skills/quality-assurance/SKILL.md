---
name: quality-assurance
description: 'Verifikasi perubahan portofolio melalui review, visual QA, aksesibilitas, pengujian lintas browser, dan tes regresi berbasis risiko.'
---

# Quality Assurance

## Kriteria aktivasi

Gunakan untuk review perubahan, verifikasi pengalaman UI, atau pemilihan tes bagi perilaku baru dan regresi.

## Cakupan

Pemeriksaan visual dan responsif, keyboard, kompatibilitas browser, unit, integrasi, dan end-to-end.

## Alur kerja

1. Turunkan skenario dari perubahan dan alur yang terdampak. Pakai unit untuk logika murni, integrasi untuk kontrak lintas modul, dan end-to-end untuk jalur pengguna yang perlu dibuktikan utuh.
2. Untuk UI, periksa layar sempit dan lebar, browser relevan, urutan fokus, semantik, keyboard, konten panjang, dan keadaan gagal. Tambahkan reduced motion atau canvas fallback ketika perubahan menyentuh pengalaman tersebut.
3. Jalankan pemeriksaan repo yang tersedia dan telusuri entry point yang digunakan pengguna. Catat browser atau lingkungan, skenario, hasil, dan celah yang masih perlu diverifikasi.

## Batasan

Laporkan keberhasilan hanya jika didukung pemeriksaan aktual. Bedakan hasil pengamatan dari inferensi review, termasuk untuk benchmark dan perilaku di browser yang belum diuji.

## Kriteria kelulusan

Setiap perilaku yang diklaim memiliki bukti yang dapat ditemukan kembali. Temuan memuat keadaan yang diamati dan dampaknya pada pengguna.

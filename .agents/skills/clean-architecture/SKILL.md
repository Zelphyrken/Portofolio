---
name: clean-architecture
description: 'Rancang dan ubah arsitektur Next.js App Router, React, dan TypeScript dengan batas modul serta tanggung jawab yang jelas.'
---

# Clean Architecture

## Kriteria aktivasi

Gunakan untuk perubahan struktur rute, batas server dan client, API komponen, akses data, atau penambahan dependency.

## Cakupan

Modular monolith, komposisi komponen, validasi, penanganan kesalahan, dan arah dependency aplikasi.

## Alur kerja

1. Petakan entry point, data masuk, dan pemilik state. Gunakan modul fitur sebagai pemilik logika. Biarkan rute merangkai halaman dan sisakan detail Supabase pada batas akses data yang membutuhkan penyedia tersebut.
2. Pilih batas client sekecil yang masuk akal dan kirim hanya data yang dibutuhkan UI. Validasi bentuk input runtime sebelum memanggil operasi inti dan gunakan TypeScript untuk kontrak setelah validasi.
3. Modelkan keadaan loading, kosong, gagal, dan berhasil sesuai rute. Gabungkan logika berulang ketika tanggung jawabnya sama. Evaluasi dependency dari kebutuhan fitur, biaya bundle, dan pemeliharaan.

## Batasan

Pertahankan kontrak yang masih dipakai. Tambahkan abstraksi saat ia menyelesaikan duplikasi nyata atau mengisolasi batas yang berubah. Hindari memperkenalkan layer atau dependency untuk kebutuhan spekulatif.

## Kriteria kelulusan

Alur dari rute ke operasi dan tampilan dapat ditelusuri, validasi berlangsung pada batas yang tepat, dan state gagal dapat ditangani tanpa membocorkan detail internal.

---
name: database-engineering
description: 'Rancang skema, migrasi, dan query PostgreSQL atau Supabase, termasuk relasi, indeks, kepemilikan, dan kebijakan akses baris.'
---

# Database Engineering

## Kriteria aktivasi

Gunakan untuk desain skema, perubahan SQL, optimasi query, relasi ke Supabase Auth, akses Storage, atau implementasi RLS.

## Cakupan

Integritas relasional, query plan, dan kompatibilitas perubahan skema. Gunakan `security-engineering` jika tugas juga menetapkan siapa yang boleh mengakses data atau objek.

## Alur kerja

1. Petakan entitas, identitas pemilik dari Auth, dan pola baca atau tulis. Nyatakan invariant yang cocok ditangani oleh foreign key, unique constraint, check constraint, atau nullability.
2. Untuk tabel terekspos dan objek Storage, petakan akses anonim, pemilik, dan pengguna lain per operasi. Bedakan penyaringan baris yang dapat diakses dari pemeriksaan isi baris yang akan ditulis. Rancang indeks mengikuti pola filter, join, dan pengurutan. Gunakan query plan dari lingkungan uji yang diizinkan saat tersedia.
3. Untuk perubahan skema dengan data lama atau beberapa versi aplikasi, baca [kompatibilitas migrasi](references/kompatibilitas-migrasi.md) sebelum menyusun langkah penerapan.

## Batasan

Utamakan dokumentasi resmi PostgreSQL dan Supabase yang sesuai versi ketika perlu memverifikasi detail produk. Skill dapat digunakan dengan skema dan dokumen lokal. Rancang perubahan secara lokal dan dapatkan persetujuan sesuai target sebelum menerapkannya.

## Kriteria kelulusan

Invariant, role, dan dampak terhadap data lama tercatat. Jika pengujian diizinkan, verifikasi integritas dan akses per operasi dengan role yang mewakili pengguna nyata.

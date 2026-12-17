---
title: Oracle24Shell — Celah 24 Tahun di Oracle Database, RCE Tanpa Login Lewat XML DB
author: Thyrh07
date: 2026-12-17 08:00:00 +0700
categories: [Research]
tags: [Oracle24Shell, Oracle Database, CVE-2026-127507, RCE, XML DB, Core Banking]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**

## **<span style='color:#ff5555'>Ringkasan</span>***

Peneliti Xint mengungkap Oracle24Shell pada 16 Desember 2026: celah remote code execution pre-authentication di Oracle Database dengan CVSS 9,8, terdaftar sebagai CVE-2026-127507. Kode rentannya sudah ada sejak Oracle 9.2.0.1 tahun 2002 — sekitar 24 tahun — dan demo eksploitasinya ditunjukkan pada Oracle Database Free 23.26.3.0.0 di Linux x64. Oracle menutupnya lewat Critical Patch Update Desember yang dirilis 15 Desember 2026. Saat pertama dilaporkan, belum ada eksploitasi di alam liar yang diketahui; setelah patch keluar, kode exploit pihak ketiga yang belum terverifikasi mulai beredar di GitHub, jadi urgensi patch-nya naik.

- **CVE:** CVE-2026-127507, CVSS 9,8
- **Jalur masuk:** XML DB mem-parse header Authorization sebelum verifikasi login
- **Dampak:** out-of-bounds write, lanjut ke eksekusi perintah OS sebagai akun oracle
- **Syarat:** akses jaringan ke database dan nama database; bisa lewat listener TCP 1521
- **Status eksploitasi:** belum diketahui dipakai di alam liar; exploit publik pihak ketiga belum terverifikasi

> ⚠ **Kenapa ini penting buat perbankan:** Oracle Database adalah tulang punggung banyak core banking. Celah pre-auth yang memberi perintah OS sebagai akun oracle berarti penyerang yang bisa menjangkau listener database tidak perlu kredensial apa pun untuk mulai bergerak.

## **<span style='color:#ff5555'>Cara Kerja Serangannya</span>***

**1. Header diproses sebelum login diverifikasi.** Komponen XML DB membaca dan mem-parse header Authorization pada request yang masuk sebelum autentikasi selesai. Input yang dibuat khusus (malformed) memicu out-of-bounds write di proses database.

**2. Dari memory corruption ke perintah OS.** Penulisan di luar batas itu diarahkan peneliti sampai eksekusi perintah sistem operasi berjalan sebagai akun oracle — akun yang sama yang menjalankan database, jadi akses file data, konfigurasi, dan kredensial di host ikut terbuka.

**3. Tidak perlu port web terpisah.** Serangan bisa masuk lewat listener database TCP 1521 dengan PRESENTATION=HTTP, walaupun tidak ada port web XML DB yang dibuka khusus. Syaratnya akses jaringan ke listener dan mengetahui nama database.

**4. Log login tidak membuktikan apa-apa.** Karena kode rentan berjalan sebelum proses login, log autentikasi database tidak bisa dipakai untuk memastikan eksploitasi pernah terjadi atau tidak. Hunting harus melihat sisi host dan jaringan, bukan cuma log login DB.

## **<span style='color:#ff5555'>Versi Terdampak dan Perbaikan</span>***

Versi terdampak mencakup Oracle Database 19.3–19.32, 21.3–21.24, dan 23.4.0–23.26.3. Perbaikannya ada di CPU Desember 2026: naik ke 19.33 atau lebih baru, 23.26.4 atau lebih baru, dan untuk 21c lewat update Desember (CPU465). CPU Desember ini besar — ratusan patch untuk ratusan CVE — jadi jadwalkan jendela maintenance-nya, jangan ditunda menunggu CPU berikutnya.

## **<span style='color:#ff5555'>Mitigasi Sementara</span>***

- Batasi akses TCP 1521 hanya dari klien dan server aplikasi yang tepercaya; listener database tidak boleh terjangkau dari jaringan pengguna umum, apalagi internet.
- Blokir jalur HTTP XML DB bila memang tidak dipakai aplikasi.
- Periksa host database untuk proses, file, dan koneksi keluar yang tidak dikenal, karena log login DB tidak cukup untuk hunting.
- Prioritaskan patch untuk database yang listener-nya terjangkau dari segmen jaringan yang lebih luas.

## **<span style='color:#ff5555'>Penutup</span>***

Oracle24Shell menambah daftar pola *2Shell tahun ini: celah pre-auth di produk yang jadi fondasi infrastruktur, kali ini database yang menyimpan data paling sensitif. Belum ada bukti eksploitasi di alam liar, tapi exploit yang beredar setelah patch biasanya memperpendek jarak antara pengungkapan dan serangan nyata. Untuk lingkungan perbankan, urutannya jelas: batasi 1521 hari ini, patch di jendela terdekat.

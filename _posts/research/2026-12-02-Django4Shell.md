---
title: Django4Shell - Perbaikan Ketiga GeoDjango yang Masih Bisa Jadi RCE Lewat RasterField
author: Thyrh07
date: 2026-12-02 08:00:00 +0700
categories: [Research]
tags: [Django4Shell, CVE-2026-124827, Django, GeoDjango, RCE, GDAL, RasterField]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***
***

Django merilis patch keamanan 6.1.4 / 6.0.11 / 5.2.20 pada 2 Desember 2026 untuk tujuh celah — yang paling serius adalah **Django4Shell**, celah server-side file write di GeoDjango yang bisa berujung remote code execution. Nama "Django4Shell" diberikan oleh Mohamed K. Fathy, head of cybersecurity di Robusta Technology Group, yang melaporkan celah ini.

- **Nama:** Django4Shell
- **ID:** CVE-2026-124827, skor CVSS 9.0 (Critical) — skor ini dilaporkan media/peneliti, bukan dari proyek Django sendiri, karena Django tidak menerbitkan skor CVSS
- **Pengungkap:** Mohamed K. Fathy (Robusta Technology Group), diungkap 2 Desember 2026, diliput The Hacker News di hari yang sama
- **Terdampak:** aplikasi yang memakai `django.contrib.gis` dengan model `RasterField` yang terekspos lewat Django Admin, ModelForm, atau writable model serializer — umum di platform GIS/pemetaan, pemerintahan, pertanian, dan lingkungan
- **Syarat utama:** akun berlevel staff — jadi **bukan** unauthenticated
- **Status eksploitasi:** **belum ada eksploitasi di alam liar yang terkonfirmasi dan belum ada PoC publik yang terkonfirmasi** (penelitinya sudah menulis rantai lengkapnya), belum masuk CISA KEV

> ⚠ **Klarifikasi penting:** Ini **bukan** celah yang bisa dipakai siapa saja tanpa login — penyerang butuh akun staff yang bisa mengakses admin/form model RasterField. Dan ini **bukan** celah baru dari nol: ini perbaikan ketiga untuk jalur kode raster GeoDjango yang sama dalam empat bulan — setelah CVE-2026-15307 (Agustus 2026) dan CVE-2026-87890 (Oktober 2026). Dua patch sebelumnya menutup jalur QuerySet lookup, tapi jalur assignment `RasterField` lolos. Patch kali ini juga tidak menutup semuanya: Django sendiri bilang SSRF masih mungkin kalau input tak tepercaya tetap di-assign ke `RasterField`.

## **<span style='color:#ff5555'>Cara Kerja Celahnya</span>***
***

**1. Guard-nya cuma nutup satu jalur.** CVE-2026-15307 (Agustus) adalah celah di parsing raster GeoDjango, lalu CVE-2026-87890 (Oktober) memakai payload GDAL Virtual Raster (VRT) untuk SSRF — memaksa server mengambil raster dari sumber eksternal. Perbaikan Oktober mewajibkan nilai raster berupa bytes dibungkus `GDALRaster` dulu sebelum dipakai di spatial lookup. Tapi perlindungan itu tidak berlaku untuk jalur assignment: meng-assign definisi raster langsung ke `RasterField` tidak melewati guard yang sama.

**2. JSON raster buatan lewat form/admin.** Karena `RasterField` jatuh kembali ke form field `CharField`, celah ini bisa dijangkau secara default dari model yang terdaftar di admin atau memakai ModelForm. Pengguna staff mengirim JSON raster buatan dengan parameter `name` yang dikontrol penyerang dan `driver` GDAL non-default — tanpa perlu memanggil `model.save()` dan tanpa interaksi database sama sekali.

**3. GDAL menulis file sembarang.** GDAL lalu menulis file ke lokasi yang dipilih penyerang, dengan nama dan isi yang juga dipilih penyerang. Pilihannya antara lain: menimpa source code aplikasi, menaruh webshell di direktori statis, atau merusak file konfigurasi.

**4. Kode jalan saat Python restart.** Trik paling berbahaya: menulis `sitecustomize.py` ke folder kerja worker (yang biasanya ada di `sys.path`) atau file `.pth` ke site-packages. Python otomatis meng-import file itu saat interpreter start berikutnya — sebelum aplikasi apa pun berjalan. Dari situ penyerang bisa membaca secret dan environment variable, mengekfiltrasi atau memodifikasi data, dan pivot ke host atau jaringan.

**Empat prasyarat — tiga di antaranya default.** Menurut peneliti, eksploitasi butuh: (1) GeoDjango dengan model `RasterField` — cukup umum; (2) `RasterField` terekspos lewat ModelForm atau admin default — sangat umum, karena model terdaftar otomatis kecuali sengaja dikecualikan; (3) build GDAL standar dengan driver EHdr — ikut bawaan di platform besar; (4) path target yang bisa ditulis, biasanya project root yang ada di `sys.path` dan bisa ditulis worker. Jadi di banyak deployment, satu-satunya penghalang yang nyata hanyalah akun staff itu sendiri.

## **<span style='color:#ff5555'>Seberapa Luas Paparannya</span>***
***

Yang kena bukan semua aplikasi Django — hanya yang memakai `django.contrib.gis` dengan `RasterField`, dan `RasterField` sendiri hanya diimplementasikan di PostGIS. Geometry field tidak terdampak. Tapi di ceruk itu, paparannya lebar: platform pemetaan, pemerintahan, pertanian, dan lingkungan adalah pengguna khas GeoDjango, dan admin default Django membuat `RasterField` terekspos tanpa konfigurasi khusus.

Rilis 2 Desember ini juga menambal enam celah lain, termasuk SQL injection di lookup `range` dan `in` pada ORM (CVE-2026-132092, high, pelapor Cristian Panaro) — jadi update ini penting juga buat aplikasi Django yang tidak memakai GeoDjango sama sekali. Versi yang sudah tidak didukung (5.1, 5.0, 4.2) tidak dievaluasi dan mungkin juga terdampak.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***
***

**1. Update sekarang ke 6.1.4 / 6.0.11 / 5.2.20.** Patch-nya dua lapis: `RasterField` sekarang default `editable=False`, jadi tidak masuk ModelForm kecuali sengaja di-include; dan assignment `dict` atau JSON string dengan driver non-default sekarang melempar `GDALException` — driver lain hanya boleh dipakai dengan membungkus nilainya di `GDALRaster` sebagai tanda nilai itu tepercaya.

**2. Audit akun staff yang punya akses admin ke model RasterField.** Karena akun staff adalah syarat utamanya, kurangi siapa yang bisa mencapai form itu — cabut akses admin yang tidak perlu dan periksa akun staff yang jarang dipakai.

**3. Cari file asing di server.** Cek ada tidaknya `sitecustomize.py` atau file `.pth` yang tidak dikenal di folder project dan site-packages, plus webshell di direktori statis. File-file ini adalah jejak yang ditinggalkan rantai exploit ini.

**4. Validasi input tak tepercaya sebelum di-assign ke RasterField.** Patch ini membatasi file write, tapi SSRF masih mungkin kalau input tak tepercaya tetap di-assign — baca bagian raster security considerations di dokumentasi Django dan terapkan validasi di lapisan aplikasi.

## **<span style='color:#ff5555'>Kaitannya dengan PHP2Shell dan Java4Shell</span>***
***

Kalau kamu membaca postingan PHP2Shell dan Java4Shell di blog ini, Django4Shell adalah anggota terbaru keluarga "4Shell" yang sama — nama yang diberikan peneliti untuk RCE di framework dan runtime yang dipakai luas. Bedanya, Django4Shell lebih sempit syaratnya: PHP2Shell dan Java4Shell bisa dijangkau tanpa login, sementara Django4Shell butuh akun staff. Tapi pola yang sama berulang: satu jalur parsing yang diperbaiki tidak tuntas, lalu perbaikan berikutnya menemukan jalur lain yang lolos — tiga kali dalam empat bulan untuk kode raster GeoDjango ini.

Pelajaran yang menghubungkan ketiganya: patch framework saja tidak cukup kalau jalur yang sama terus ditambal sebagian. Buat operator, yang wajib bukan cuma update — tapi juga audit siapa yang bisa mencapai form itu, dan cek apakah file `sitecustomize.py` atau `.pth` asing sudah lebih dulu mendarat di server.

## **<span style='color:#ff5555'>Referensi</span>***
***

- Django Project — "Django security releases issued: 6.1.4, 6.0.11, and 5.2.20", 2 Desember 2026: https://www.djangoproject.com/weblog/2026/dec/02/security-releases/
- The Hacker News — "New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation", 2 Desember 2026: http://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html
- django4shell.com — situs peneliti (Mohamed K. Fathy, Robusta Technology Group)

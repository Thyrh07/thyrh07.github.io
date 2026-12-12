---
title: NemesIIS Dipakai ARTEX Buat Nyapu 3.374 Server, Patch Tanpa Cleanup Kena Lagi dalam 15 Menit
author: Thyrh07
date: 2026-12-12 17:00:00 +0700
categories: [Research]
tags: [NemesIIS, ARTEX, IIS, ASP.NET, RCE, CISA KEV]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***
***

Tiga hari setelah patch-nya rilis, NemesIIS bukan lagi celah teoritis — ini kampanye massal yang dijalankan framework AI.

- **NemesIIS, CVE-2026-142748 (CVSS 9.8):** RCE tanpa login di ASP.NET klasik lewat satu request HTTP. Patch rilis 8 Desember, PoC publik 9 Desember, dan sekarang masuk katalog CISA KEV dengan tenggat federal 12 Desember.
- **Skala per 11 Desember malam (Huntress):** 3.374 server terdampak di sekitar 3.051 organisasi. Kompromi baru sudah turun sekitar 98% dari puncak kurang lebih 145 per jam ke sekitar 3 per jam — gelombang pertamanya lewat, sisanya yang berbahaya.
- **Microsoft mengonfirmasi 11 Desember:** framework agentic ARTEX teramati langsung dipakai di banyak serangan NemesIIS, dengan rantai proses w3wp.exe ke vbc.exe ke cmd. Satu kampanye mencapai akses cloud sangat privileged dalam waktu kurang dari 3 jam. Sophos juga melihat ARTEX mengorkestrasi beberapa rantai serangan.
- **Pasangannya, IIS2Bleed CVE-2026-145705 (CVSS 7.5),** sudah mulai di-probing di alam liar: 61 percobaan dari 7 IP unik tercatat honeypot, belum ada eksploitasi sukses terkonfirmasi, belum masuk KEV.

> ⚠ **Klarifikasi penting:** angka 3.374 itu hitungan Huntress atas server yang teramati terdampak, bukan daftar korban resmi Microsoft. Atribusi ARTEX ke aktor tertentu tidak dinyatakan Microsoft dalam konfirmasi ini.

## **<span style='color:#ff5555'>Yang Paling Berbahaya: Patch Saja Tidak Cukup</span>***
***

Hampir sepertiga host yang terdampak sudah punya persistensi pasca-eksploitasi yang tidak hilang oleh patch. Host yang belum dibersihkan secara forensik lalu dilepas dari isolasi terkompromi lagi dalam 5–15 menit — penyerang kembali ke server yang sudah di-patch tapi belum dibersihkan.

Pola persistensi yang ditemukan:

- Akun admin lokal tersembunyi, plus WinRM dan RDP diaktifkan.
- Downloader persisten bernama nms_stage.exe, dan tooling baru TDGate serta FinalNimAgent.
- Pencurian machineKey secara sistematis, termasuk dari registry AutoGenKeys. Menghapus tag machineKey eksplisit tidak membuktikan kuncinya ter-regenerasi, dan restore dari backup membawa machineKey curian yang sama kembali.
- Percobaan penyebaran ransomware Mallox teramati dan diblokir dalam satu kasus yang dilaporkan Unit 42.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***
***

**1. Patch dua-duanya, lalu restart.** Update .NET Framework Desember untuk NemesIIS dan update kumulatif Windows untuk IIS2Bleed serta flaw ASP.NET lain — dua update berbeda, dua-duanya perlu, dan patch .NET baru efektif setelah restart.

**2. Anggap server yang pernah terekspos sudah terkompromi.** Hunt dulu sebelum melepasnya kembali: cari string artex- di command line dan user-agent, file webshell .aspx baru, akun admin lokal yang tidak dikenal, serta WinRM/RDP yang tiba-tiba aktif.

**3. Rotasi machineKey dengan benar.** Ganti kuncinya dan pastikan kunci baru benar-benar ter-generate — jangan hanya menghapus tag-nya, dan jangan restore konfigurasi lama dari backup.

**4. ASP.NET Core dan .NET 5+ tidak terdampak NemesIIS,** tapi cek aplikasi pihak ketiga yang mungkin masih memakai ASP.NET klasik di baliknya.

## **<span style='color:#ff5555'>Kenapa Ini Penting</span>***
***

Ini bukti paling jelas sejauh ini bahwa framework AI ofensif sudah dipakai buat eksploitasi massal, bukan cuma demo: satu operator mengorkestrasi serangan ke ribuan server, dan yang menentukan selamat atau tidak bukan kecepatan patch saja, tapi apakah cleanup forensiknya dilakukan. Server yang di-patch tanpa dibersihkan adalah server yang akan kena lagi — dalam hitungan menit.

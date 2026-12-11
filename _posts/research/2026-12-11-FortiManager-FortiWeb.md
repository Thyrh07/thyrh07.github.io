---
title: FortiManager Sudah Dieksploitasi, FortiWeb yang Kamu Kelola Kena Auth Bypass 9.8
author: Thyrh07
date: 2026-12-11 08:15:00 +0700
categories: [Research]
tags: [FortiManager, FortiWeb, Fortinet, CVE-2026-147577, CVE-2026-142383, KEV]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***

Fortinet merilis 17 advisory keamanan pada 9 Desember 2026 — dan satu di antaranya sudah dipakai menyerang di alam liar. CVE-2026-147577 di FortiManager memungkinkan penyerang tanpa login menjalankan kode dari jarak jauh, dan Fortinet sendiri mengonfirmasi eksploitasi aktif plus menerbitkan IOC. Di batch yang sama ada CVE-2026-142383 di FortiWeb: auth bypass 9.8 yang memungkinkan penyerang tanpa login menjalankan perintah sebagai administrator.

- **Yang dieksploitasi:** FortiManager CVE-2026-147577 (CVSS 9.6) — improper authentication, RCE tanpa login lewat crafted HTTP/HTTPS ke interface admin; Fortinet: "found being exploited in the wild on FortiManager"
- **Yang paling relevan buat pengelola FortiWeb:** FortiWeb CVE-2026-142383 (CVSS 9.8) — path traversal / path confusion di GUI (CWE-22), bypass autentikasi lalu eksekusi request apa pun sebagai administrator
- **Masuk CISA KEV:** FortiManager CVE-2026-147577 ditambahkan 10 Des 2026, tenggat mitigasi federal 13 Des 2026; katalog KEV kini 1.824 entri
- **Status eksploitasi FortiWeb:** sampai 10 Des Fortinet tidak melaporkan eksploitasi aktif untuk CVE-2026-142383 — jangan samakan dengan FortiManager yang sudah terbukti dieksploitasi

> ⚠ **Klarifikasi penting:** yang sudah dieksploitasi itu FortiManager, bukan FortiWeb. FortiWeb tetap kritis karena skornya 9.8 dan tidak butuh login — tapi jangan klaim sudah ada serangan FortiWeb di alam liar, karena belum ada laporan seperti itu. Sebagian patch FortiManager sudah tersedia sejak 30 November, sebelum advisory resmi 9 Desember.

## **<span style='color:#ff5555'>Cara Kerja Serangannya</span>***

**1. FortiManager: login yang bisa dilewati.** CVE-2026-147577 adalah improper authentication di interface web admin FortiManager, FortiAnalyzer, FortiManager Cloud, dan FortiAnalyzer Cloud sebelum 8.0.3 dan 7.6.9. Penyerang tanpa akun mengirim crafted HTTP/HTTPS request — langsung RCE. Cabang 7.4 dan 7.2 tidak terdampak flaw ini.

**2. FortiWeb: jalur yang membingungkan GUI.** CVE-2026-142383 adalah path traversal di GUI FortiWeb: pembatasan pathname yang tidak benar membuat penyerang bisa melewati autentikasi dan menjalankan request administratif apa pun. Hasil akhirnya sama berbahayanya — kontrol penuh atas WAF dan aplikasi di belakangnya.

**3. Satu batch, tiga pintu kritis.** Selain dua di atas, batch yang sama menutup CVE-2026-149137 (9.8, path traversal ke RCE di FortiManager/Analyzer) dan CVE-2026-149138 (9.1, FortiAuthenticator — akses akun tanpa login lewat prosedur lupa password).

**4. Kenapa FortiManager jadi target empuk.** FortiManager mengelola banyak FortiGate dari satu tempat. Sekali masuk, penyerang memegang kendali atas seluruh firewall yang dikelola — bukan satu perangkat.

## **<span style='color:#ff5555'>Versi yang Terdampak dan Patch</span>***

**FortiManager / FortiAnalyzer — CVE-2026-147577 (9.6):**
- Terdampak: sebelum 8.0.3 dan sebelum 7.6.9 (termasuk Cloud)
- Fix: upgrade ke 8.0.3 atau 7.6.9 ke atas

**FortiManager / FortiAnalyzer — CVE-2026-149137 (9.8):**
- Fix: 8.0.2, 7.6.8, 7.4.12, 7.2.13 — perhatikan, versi fix ini beda dari CVE-2026-147577, jadi cek dua-duanya

**FortiWeb — CVE-2026-142383 (9.8):**
- Terdampak: 8.0.2–8.0.5, 7.6.5–7.6.9, 7.4.10–7.4.12, 7.2.12
- Fix: 8.0.6, 7.6.10, 7.4.14, 7.2.13

**FortiAuthenticator — CVE-2026-149138 (9.1):**
- Fix: 8.0.5 dan 6.6.12

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***

**1. Patch dulu yang dieksploitasi.** FortiManager ke 8.0.3 / 7.6.9 — tenggat KEV 13 Desember, jadi waktunya tinggal dua hari dari tulisan ini.

**2. Patch FortiWeb di jendela yang sama.** Ke 8.0.6 / 7.6.10 / 7.4.14 / 7.2.13 sesuai branch yang dipakai. Untuk FortiWeb tidak ada workaround yang diterbitkan vendor — jalannya hanya update.

**3. Sementara menunggu patch FortiManager:** batasi akses interface admin hanya dari IP admin tepercaya, atau matikan interface HTTP/HTTPS-nya.

**4. Cek kompromi di FortiManager.** Fortinet menerbitkan IOC untuk CVE-2026-147577 — periksa log interface admin terhadap IOC itu, terutama kalau FortiManager bisa diakses dari internet.

**5. Jangan andalkan satu upgrade menutup semua.** Versi fix CVE-2026-147577 dan CVE-2026-149137 berbeda — cek build yang terpasang terhadap kedua advisory sebelum menyatakan aman.

## **<span style='color:#ff5555'>Referensi</span>***

- Fortinet PSIRT — FG-IR-26-290 (FortiManager CVE-2026-147577) dan FG-IR-26-280 (FortiWeb CVE-2026-142383), 9 Desember 2026: https://fortiguard.fortinet.com/psirt/FG-IR-26-290
- SecurityWeek — "Fortinet Warns of Exploited FortiManager Vulnerability", 10 Desember 2026: https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/
- CISA Known Exploited Vulnerabilities Catalog — CVE-2026-147577 ditambahkan 10 Desember 2026, tenggat 13 Desember 2026: https://www.cisa.gov/known-exploited-vulnerabilities-catalog

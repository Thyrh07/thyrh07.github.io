---
title: Firewall Universitas Indonesia Dipakai Menyerang 351.000 Situs WordPress
author: Thyrh07
date: 2026-12-26 08:01:00 +0700
categories: [Research]
tags: [WordPress, OPNsense, Alfa Team, Webshell, Censys, Indonesia]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**

<div style="text-align: justify;" markdown="1">

## **<span style='color:#ff5555'>Ringkasan</span>***

Firewall OPNsense milik jaringan sebuah universitas di Indonesia dipakai sebagai infrastruktur serangan untuk memindai lebih dari 351.000 situs WordPress. Censys menemukan dua alamatnya, 103.69.197[.]43 dan 103.69.197[.]44, melayani direktori kerja operator, payload webshell, dan listener callback sejak 22 Desember 2026.

- **Infrastruktur:** satu firewall OPNsense berbasis FreeBSD di jaringan universitas Indonesia
- **Skala pindai:** 351.000+ situs untuk plugin Drag and Drop Multiple File Upload for Contact Form 7, lalu 54.029 situs Forminator dan 24.995 situs File Manager
- **Jalur masuk:** 14 kerentanan plugin upload file tahun 2026, semuanya lewat request tanpa login ke endpoint publik
- **Hasil akhir:** webshell Alfa Team, detail situs korban dikirim ke operator lewat Telegram
- **Kompromi terkonfirmasi:** 6 situs dari 5 organisasi
- **Status:** kampanye aktif terkonfirmasi Censys, pelaku belum diatribusikan

Penting dicatat sejak awal. Temuan ini tidak menyatakan universitasnya yang menyerang. Yang terbukti adalah firewall di jaringan universitas itu dipakai operator sebagai staging. Bagaimana operator mendapatkan akses ke firewall tersebut belum diungkap.

## **<span style='color:#ff5555'>Cara Kerja</span>***

Toolkit operator memburu situs WordPress yang menjalankan plugin form dan upload file versi rentan. Setiap serangan mengirim request tanpa autentikasi ke endpoint publik plugin, memanfaatkan kelemahan penanganan upload untuk menaruh file, lalu menanam webshell Alfa Team untuk akses jarak jauh yang persisten.

Daftar kerentanan yang dirujuk toolkit ini mencakup CVE-2026-0740 pada Ninja Forms File Uploads, CVE-2026-5718 pada Drag and Drop Multiple File Upload for Contact Form 7, CVE-2026-13001 pada Poodle Podcast Publisher, CVE-2026-18351 pada Drag and Drop File Upload for Elementor Forms, CVE-2026-15748 pada Forminator, CVE-2026-32475 pada Elementor Pro, CVE-2026-81780 pada Hash Form, CVE-2026-87902 pada WordPress Core, dan CVE-2026-106125 pada Sneeit Framework. Sisanya menyerang plugin tanpa CVE, yaitu Bricksforge, File Manager, Locate and Filter, Product Input Fields for WooCommerce, dan WP Event Aggregator.

Persistensinya tidak berhenti di satu file. Operator membuat salinan webshell di luar direktori yang dibersihkan plugin, termasuk salinan kedua di folder wp-content pada satu situs. Di situs lain, webshell diunggah ulang setelah cleanup per jam plugin menghapusnya. Pada situs Contact Form 7, operator mengunggah file .htaccess yang menyalakan kembali eksekusi PHP di folder upload.

Operasi ini terbongkar karena kesalahan operator sendiri. Sebanyak 1.103 file miliknya bisa diakses publik, berisi 424 script Python, 50 shell script, 15 scanner hasil compile, payload webshell, daftar target, dan catatan kompromi yang berhasil. Tujuh dari 15 scanner merujuk path sementara OpenCode, agen coding AI open source. Dari 474 nama script, 171 berakhiran nomor versi, dan 56 script khusus menguji form serta firewall satu situs nonprofit. Polanya menunjukkan operasi yang dibantu AI dan direvisi cepat berulang kali.

Hasilnya sendiri relatif kecil dibanding skala pindainya. Enam situs dari lima organisasi terkonfirmasi kena webshell, yaitu perusahaan tes DNA, firma konsultasi tempat kerja, proyek komunikasi sains, perusahaan software dengan dua situs demo, dan satu situs Ukraina. Censys menilai banyak situs target ternyata sudah menjalankan versi plugin yang terpatch.

Soal pelaku, belum ada atribusi. Path build menyebut workstation macOS pengguna /Users/alireza/anbar/ dan path server /root/anbar/. Arsip yang dibuat operator pada 22 Desember 2026 mencatat offset jam UTC+03:30, yang tumpang tindih dengan zona waktu Iran. Itu petunjuk, bukan bukti atribusi.

## **<span style='color:#ff5555'>Yang Perlu Dicek</span>***

- **Blokir dua IP staging ini sekarang.** 103.69.197[.]43 dan 103.69.197[.]44, lalu cari di log web apakah ada request dari keduanya ke endpoint plugin form atau upload sejak 22 Desember 2026.
- **Update plugin form dan upload file.** Contact Form 7 beserta addon upload-nya, Forminator, Elementor Pro, Ninja Forms, Hash Form, File Manager, dan plugin lain di daftar atas. Pindai sebesar ini hanya berhasil di situs yang patch-nya tertinggal.
- **Buru webshell Alfa Team di seluruh wp-content.** Jangan hanya cek folder upload plugin, karena operator menaruh salinan di wp-content dan mengunggah ulang setelah cleanup. Cari file PHP asing, file .htaccess baru di folder upload, dan file yang berubah sejak 22 Desember.
- **Matikan eksekusi PHP di folder upload.** Aturan server harus menolak menjalankan PHP dari direktori upload, dan file .htaccess kiriman pengguna tidak boleh bisa menyalakannya lagi.
- **Audit perangkat edge sendiri.** Pelajaran kedua kampanye ini ada di sisi infrastruktur. Firewall yang kompromi berubah jadi staging serangan berskala ratusan ribu situs. Periksa akun admin, aturan NAT dan port forward, layanan yang terbuka ke internet, serta direktori dan listener asing di perangkat OPNsense dan firewall lain.

## **<span style='color:#ff5555'>Status</span>***

Ini kampanye aktif terkonfirmasi, bukan proof of concept. Censys menerbitkan temuannya dan The Hacker News melaporkannya pada 26 Desember 2026. Jumlah kompromi terkonfirmasi masih enam situs, tetapi daftar target dan toolkitnya menunjukkan operator siap menyerang jauh lebih banyak situs begitu menemukan plugin yang belum terpatch.

Dua pelajaran utamanya sederhana. Plugin upload file tanpa login adalah permukaan serangan yang terus diburu secara massal, jadi patch-nya tidak bisa menunggu. Dan perangkat keamanan di tepi jaringan adalah aset bernilai tinggi bagi penyerang, karena satu firewall yang jatuh memberi mereka staging, payload, dan listener dalam satu tempat.

Sumber: [The Hacker News — Attacker Abuses University's Firewall in WordPress Campaign That Scanned Over 351,000 Sites](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)

</div>

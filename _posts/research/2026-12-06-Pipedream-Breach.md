---
title: Pipedream Dibobol Lewat Framework AI, API Key Pengguna Bocor
author: Thyrh07
date: 2026-12-06 12:00:00 +0700
categories: [Research]
tags: [Pipedream, Breach, API Key, AI Agent, Perplexity, Multi-Agent Framework]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***
***

Pipedream — platform otomasi workflow yang menghubungkan ratusan aplikasi bisnis — dibobol lewat dua celah dalam dua hari, dan API key statis milik pengguna akhirnya bocor. Yang pertama kali menangkap aktivitas jahatnya bukan Pipedream sendiri, melainkan Perplexity.

- **Nama:** pembobolan Pipedream, API key statis pengguna tereksfiltrasi (tanpa codename dari peneliti)
- **Pengungkap:** Pipedream lewat status page-nya, 4 Desember 2026; Perplexity yang pertama mendeteksi aktivitas jahat dari API key yang tersimpan di Pipedream
- **Linimasa:** 2 Des penyerang masuk ke development environment lewat satu celah dan menyalin sebagian kode; 3 Des celah kedua di sistem Workspace Invitation dipakai untuk masuk ke sejumlah workspace dan mencuri API key statis, lalu memakai akses itu untuk memanggil sistem pihak ketiga atas nama pengguna
- **Yang bocor:** API key statis milik end user dari sebagian pelanggan — jumlah key dan pelanggan tidak diungkap; Perplexity mengonfirmasi API key Slack milik sejumlah kecil pelanggannya ikut diakses
- **Status:** layanan Pipedream dimatikan sementara sejak 4 Des 17.27 UTC sebagai langkah pencegahan; Perplexity menonaktifkan ratusan connector berbasis Pipedream; update terakhir Pipedream 5 Des 20.22 UTC — dan per 6 Des 03.20 UTC layanan masih tercatat major outage. Pipedream menargetkan Connect kembali 5pm PST Selasa 8 Des, Workflows menyusul dalam 24 jam (status page, 6 Des).

> ⚠ **Klarifikasi penting:** yang terkonfirmasi bocor adalah API key statis — bukan token OAuth, menurut Perplexity tidak ada indikasi token OAuth pengguna terdampak, dan data serta kredensial yang tersimpan di infrastruktur Perplexity sendiri tidak ikut bocor. Pipedream tidak menyebut jumlah key atau pelanggan yang terdampak, tidak memberi nama pelaku, dan tidak ada CVE — ini insiden, bukan vulnerability dengan skor. Kaitan dengan framework multi-agent adalah penilaian Pipedream sendiri ("appears consistent with a broader pattern"), bukan atribusi ke ARTEX atau framework tertentu.

## **<span style='color:#ff5555'>Cara Kerja Serangannya</span>***
***

**1. Hari pertama: masuk lewat development environment.** Pada 2 Desember, penyerang mengeksploitasi satu celah untuk masuk ke development environment Pipedream dan mendapatkan salinan sebagian kode. Pipedream bilang aktivitas ini terdeteksi di hari yang sama, lalu celahnya langsung dimitigasi.

**2. Hari kedua: celah undangan workspace.** Pada 3 Desember, penyerang mengeksploitasi celah kedua — kali ini di sistem Workspace Invitation — untuk bergabung ke sejumlah workspace yang terbatas. Dari dalam workspace itulah API key statis milik end user dieksfiltrasi.

**3. Key curian langsung dipakai.** Penyerang tidak cuma menyimpan key-nya: mereka memakai akses itu untuk melakukan panggilan ke sistem pihak ketiga atas nama sebagian end user. Inilah yang akhirnya ketahuan — Perplexity mendeteksi aktivitas jahat dari API key statis yang tersimpan di Pipedream, lalu memberitahu Pipedream dan menonaktifkan connector-nya.

**4. Responsnya: matikan semuanya dulu.** Pada 4 Desember 17.27 UTC Pipedream mematikan seluruh layanannya sebagai pencegahan, lalu pada 21.37 UTC mengonfirmasi API key milik end user dari sebagian pelanggan sudah bocor. Perplexity menonaktifkan ratusan connector Pipedream dan menghubungi pelanggan yang kredensialnya terdampak.

**5. Pembersihan di hari yang sama.** Menurut update 5 Desember, Pipedream sudah memitigasi celah Workspace Invitation di hari yang sama (3 Des), menghapus semua akses penyerang yang diketahui dari workspace, menghentikan request mencurigakan, dan melakukan rotasi kredensial secara luas — serta melibatkan pakar forensik dari luar.

## **<span style='color:#ff5555'>Kenapa Ini Berbahaya</span>***
***

API key statis itu seperti kartu kredit perusahaan: siapa pun yang memegangnya bisa bertindak atas nama pemiliknya — menarik data, mengirim pesan, menjalankan tagihan — sampai key itu dicabut. Berbeda dengan token OAuth yang bisa kedaluwarsa dan dicabut per aplikasi, key statis tidak kedaluwarsa sendiri dan bekerja dari IP mana pun.

Ini juga kelanjutan langsung dari tema yang sudah muncul di blog ini sepanjang minggu: ARTEX, Strix/Cairn, dan sekarang Pipedream — Pipedream sendiri menyebut insiden ini konsisten dengan pola serangan yang memakai framework multi-agent terbaru untuk mendapatkan akses awal dan bergerak lateral dengan cepat. Bedanya, kali ini korbannya bukan satu perusahaan, melainkan platform integrasi yang menjadi jalur masuk ke ratusan aplikasi bisnis pelanggan — termasuk Slack, tempat percakapan internal perusahaan berada.

Dan satu pelajaran pahit: Pipedream baru sadar setelah Perplexity yang lebih dulu melihat aktivitas aneh dari key-key itu. Deteksi datang dari pelanggan downstream, bukan dari pemilik platformnya.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***
***

**1. Kalau kamu pakai Pipedream, rotasi API key statis sekarang juga.** Prioritaskan key yang tersimpan di workflow Pipedream: Stripe, AWS, OpenAI/Anthropic, GitHub, Slack, dan key penagihan lainnya. Jangan cuma ganti di Pipedream — cabut di konsol penyedia aslinya, lalu buat yang baru.

**2. Cek pemakaian key sejak 2–3 Desember.** Cari lonjakan tagihan, panggilan API yang tidak dikenal, pesan Slack yang tidak kamu kirim, atau deploy dan webhook yang berubah. Key curian bisa tetap valid di layanan pihak ketiga meski workflow Pipedream-nya sudah offline.

**3. Cabut juga koneksi OAuth Pipedream yang tidak perlu.** Perplexity bilang tidak ada indikasi token OAuth terdampak — tapi kalau ada koneksi yang sudah tidak dipakai, mencabutnya adalah langkah murah yang menutup satu jalur lagi.

**4. Jangan anggap layanan yang mati berarti aman.** Pipedream mematikan layanannya, tapi key yang sudah bocor tetap hidup di luar sana sampai dicabut di penyedia masing-masing. Mematikan platform menghentikan serangan lanjutan lewat platform itu, bukan membatalkan key yang sudah dicuri.

**5. Pelajaran buat yang membangun integrasi AI.** Key statis yang disimpan di platform pihak ketiga adalah satu titik kegagalan: sekali platformnya bobol, semua layanan yang terhubung ikut terbuka. Di mana pun memungkinkan, pakai kredensial berumur pendek dan berbatas izin — dan pantau pemakaiannya dari sisi penyedia, bukan cuma dari sisi platform.

## **<span style='color:#ff5555'>Referensi</span>***
***

- Pipedream Status — "Cybersecurity incident", update 4–5 Desember 2026 (17.27 UTC, 21.37 UTC, 20.22 UTC); status 6 Des 03.20 UTC masih major outage menurut PulsAPI: https://www.pulsapi.com/services/pipedream
- Hall Attorneys — ringkasan pernyataan Pipedream dan Perplexity: https://www.hallattorneys.com/investigations/pipedream
- Perplexity Status — deteksi aktivitas jahat dari API key statis di Pipedream, penonaktifan connector, 4 Desember 2026
- BleepingComputer — liputan insiden Pipedream/Perplexity, 5 Desember 2026
- MalwareTips — "Pipedream Breach: Which API Keys to Rotate After the Perplexity Warning": https://malwaretips.com/blogs/pipedream-breach-perplexity-computer-api-key-rotation/

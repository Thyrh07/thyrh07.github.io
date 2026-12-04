---
title: Zimbra - Ganti Password Pun Tak Cukup, Akses Mailbox Bertahan Lewat loginAs
author: Thyrh07
date: 2026-12-04 08:00:00 +0700
categories: [Research]
tags: [Zimbra, CVE-2026-137843, CVE-2026-93648, Rapid7, Stored XSS, Mailbox Persistence]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***

Rapid7 mengungkap **9 celah di Zimbra Collaboration Suite** pada 3 Desember 2026 — dan **5 di antaranya belum ada fix publik**. Yang paling berbahaya bukan skor tertingginya, melainkan sifatnya: penyerang yang sudah menguasai satu mailbox bisa menanam akses yang **tetap hidup meski pemiliknya sudah ganti password dan mencabut semua sesi**.

- **Nama:** Zimbra loginAs persistence (bagian dari riset Rapid7, 9 temuan)
- **ID utama:** CVE-2026-137843, skor CVSS 3.1 **8.1** (High) — bypass delegasi mailbox lewat jalur legacy
- **Pengungkap:** Jonah Burgess (CryptoCat), Rapid7; diungkap 3 Desember 2026, diliput The Hacker News 4 Desember 2026
- **Terdampak:** Zimbra Collaboration Suite (ZCS) 10.1.0 sampai 10.1.21 — platform email dan kalender self-hosted
- **Syarat utama:** penyerang sudah punya otoritas atas mailbox target (misalnya lewat stored XSS di sesi webmail korban) — bukan tanpa login dari nol
- **Status eksploitasi:** **belum ada serangan yang dilaporkan** memakai 9 temuan ini, belum masuk CISA KEV — tapi **PoC kesembilan temuan sudah publik** di tracker GitHub Rapid7

> ⚠ **Klarifikasi penting:** ini bukan celah yang membuat orang asing bisa membaca mailbox siapa saja. Pemberian hak `loginAs` butuh akun yang sudah punya otoritas atas mailbox target, dan penerimanya harus akun lokal di server yang sama. Yang membuatnya berbahaya adalah ketahanannya: sekali hak itu tertanam, reset password dan pencabutan sesi — dua respons standar pasca-kompromi — **tidak mengakhirinya**.

## **<span style='color:#ff5555'>Cara Kerja Celahnya</span>***

**1. Pintu masuknya: stored XSS 9.3 di Classic Scheduler.** Empat stored XSS ditemukan di klien web Classic dan Modern, masing-masing 9.3. Tiga sudah diperbaiki di rilis 10.1.21 (24 September), tapi yang keempat — **CVE-2026-93648** — belum ada fix. Celah ini meledak saat penerima dengan Group Calendar aktif membuka undangan dan memilih Propose New Time. Email atau pesan kalender yang dibuat khusus menjalankan skrip begitu pengguna yang sudah login berinteraksi dengannya.

**2. Skrip di dalam webmail bisa berbuat apa saja atas nama korban.** Skrip itu berjalan di origin webmail korban, jadi bisa membaca dan mengirim email, memasang aturan forwarding, dan — yang paling penting — memberikan hak mailbox ke akun lain.

**3. Hak `loginAs` adalah kunci duplikatnya.** Hak ini memungkinkan satu akun membuka mailbox pengguna lain dengan kredensialnya sendiri. Penerima hibah login dengan akunnya sendiri, jadi aksesnya tidak bergantung pada sesi atau password korban. Rapid7 menulisnya langsung di panduan remediasi: *"Password changes and session revocation alone do not end that access."*

**4. Jalur utamanya sudah ditutup — jalur lamanya belum.** Zimbra menutup pemberian `loginAs` di handler `GrantRightsRequest` pada rilis 10.1.20 (20 Juli, sebagai perbaikan CVE-2026-50054). Tapi handler legacy yang terdaftar terpisah, `GrantPermissionRequest`, masih menerima hak yang sama dan menuliskannya ke ACL akun. Itulah **CVE-2026-137843**.

**5. Hibahnya juga tidak terlihat.** Dalam pengujian Rapid7, tampilan Delegates di Classic tidak menampilkan grant tersebut — admin yang hanya mengecek antarmuka itu tidak akan melihatnya.

## **<span style='color:#ff5555'>Bukan Cuma Satu Celah</span>***

Lima temuan tanpa fix publik, menurut Rapid7:

- **CVE-2026-137843 (8.1)** — bypass delegasi `loginAs` lewat jalur legacy, akses mailbox persisten
- **CVE-2026-93648 (9.3)** — stored XSS di Classic Scheduler, pintu masuk ke sesi webmail korban
- **CVE-2026-93627 (5.3)** — batalkan atau ubah meeting yang sudah ada di kalender penerima
- **CVE-2026-93628 (5.3)** — palsukan RSVP orang lain atas meeting yang sudah ada
- **CVE-2026-93629 (5.3)** — sisipkan meeting palsu yang seolah-olah dari organizer lain, kalau auto-insert aktif

Tiga celah kalender itu tidak butuh interaksi sama sekali dan tidak butuh akun: pesan iCalendar palsu diproses otomatis begitu sampai, dan mencapai kalender — bukan mailbox itu sendiri. Untuk membatalkan atau mengubah meeting, pengirim butuh detail meeting yang sudah ada.

## **<span style='color:#ff5555'>Patch-nya Setengah Jalan</span>***

- **10.1.20 (20 Juli):** menutup jalur delegasi utama (CVE-2026-50054) — tapi jalur legacy lolos.
- **10.1.21 (24 September):** menutup tiga dari empat XSS, plus masalah OnlyOffice dan password-recovery.
- **10.1.22 (3 Desember, hari yang sama dengan pengungkapan):** hanya berisi lima fix untuk proxy NGINX bawaan — menurut peneliti, **tidak satu pun** dari temuan yang masih terbuka yang ditutup rilis ini.
- Halaman security advisory Zimbra bahkan tidak mencantumkan identifier CVE yang lebih baru ini, dan memperingatkan versi lama yang tidak didukung sering membawa celah yang sama.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***

**1. Update ke rilis terbaru — tapi jangan berhenti di situ.** Update menutup tiga XSS, tapi lima temuan di atas tetap terbuka, jadi update saja tidak cukup.

**2. Audit ACL setiap mailbox untuk grant `loginAs`.** Periksa daftar akses mailbox dan hapus grant yang tidak sengaja diberikan — jangan mengandalkan tampilan Delegates, karena grant ini tidak muncul di sana.

**3. Kalau ada dugaan kompromi, jangan berhenti di reset password.** Reset password dan cabut sesi tidak mengakhiri akses lewat `loginAs`. Periksa juga aturan forwarding dan Sieve yang mungkin dipasang penyerang.

**4. Waspadai undangan kalender yang mencurigakan.** Tiga celah kalender diproses otomatis saat pesan sampai — periksa meeting yang berubah atau muncul tanpa penjelasan, terutama yang seolah-olah dari organizer lain.

## **<span style='color:#ff5555'>Konteks: Zimbra Sudah Terbukti Jadi Target</span>***

Ini bukan pertama kalinya Zimbra diserang. Celah command injection di komponen monitoring SNMP, **CVE-2026-73570**, dieksploitasi untuk menanam web shell dan menarik data mailbox — dilaporkan Microsoft 30 September, masuk katalog KEV Agustus, dan sudah diperbaiki di 10.1.20. Celah itu bukan bagian dari riset baru ini, tapi menegaskan polanya: server Zimbra yang terekspos adalah target yang sudah terbukti, dan celah tanpa fix dengan PoC publik adalah jendela yang tidak boleh dibiarkan terbuka lama.

## **<span style='color:#ff5555'>Referensi</span>***

- The Hacker News — "New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets", 4 Desember 2026: http://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html
- Rapid7 — "Untrusted Email to Browser Authority: Calendar Forgery and Stored XSS in Zimbra (Part 2)": https://rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2
- Rapid7 Zimbra vulnerability tracker (PoC publik kesembilan temuan): https://github.com/jburgess-r7/zimbra-vulnerability-tracker
- CVE-2026-137843 — bypass GrantPermissionRequest, CVSS 3.1 8.1, ZCS 10.1.0–10.1.21

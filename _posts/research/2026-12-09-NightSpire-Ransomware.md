---
title: NightSpire Bobol Vendor IT Rumah Sakit, 136 Fasilitas Kesehatan Kena Ransomware
author: Thyrh07
date: 2026-12-09 07:30:00 +0700
categories: [Research]
tags: [NightSpire, Ransomware, Supply Chain, Healthcare, Korea, KISA]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>***
***

Ransomware NightSpire membobol 136 rumah sakit dan klinik di Korea Selatan — bukan dengan menyerang satu per satu, tapi dengan membobol dulu vendor IT yang memelihara sistem mereka, lalu menyebar lewat software remote management vendor itu sendiri.

- **Nama:** NightSpire, ransomware double extortion (data dicuri dulu, baru dienkripsi)
- **Pengungkap:** advisory gabungan Kepolisian Nasional Korea Selatan, KISA (Korea Internet & Security Agency), dan Korea Social Security Information Service, 8 Desember 2026 — FBI ikut dalam investigasi
- **Yang terdampak:** 135 rumah sakit/klinik kecil-menengah + 1 perusahaan IT di Korea Selatan; kampanye ini aktif sejak awal 2025 dan korbannya ratusan organisasi di seluruh dunia, di beberapa sektor di luar Korea
- **Tebusan:** sampai 10% dari pendapatan korban; sebagian fasilitas sampai tutup sementara karena tidak bisa mengakses rekam medis dan sistem informasi
- **Kabar baik:** polisi dan KISA berhasil memulihkan 6,27 juta file terenkripsi di 5 rumah sakit memakai tool dekripsi internal, dan menghapus/memblokir pijakan penyerang di 136 organisasi sebelum ransomware sempat disebar lebih jauh
- **Status:** pelaku belum diatribusikan, nama vendor yang dibobol tidak diungkap, IOC belum dipublikasikan, tidak ada CVE — ini kampanye ransomware, bukan vulnerability

> ⚠ **Klarifikasi penting:** angka 136 itu gabungan 135 fasilitas kesehatan + 1 perusahaan IT — bukan 136 rumah sakit. Yang dipulihkan 6,27 juta file, bukan 6,27 juta pasien atau rekam medis. Dan jangan klaim vendornya bernama tertentu: advisory tidak menyebut nama vendor maupun nama program remote-control yang dipakai. Kampanye ini juga bukan hal baru yang muncul Desember ini — NightSpire sudah aktif sejak awal 2025, yang baru adalah advisory dan skala pengungkapan di Korea.

## **<span style='color:#ff5555'>Cara Kerja Serangannya</span>***
***

**1. Target sebenarnya: vendor, bukan rumah sakitnya.** Penyerang membobol dulu perusahaan yang membangun dan memelihara sistem informasi medis — vendor IT maintenance rumah sakit. Vendor seperti ini punya akses remote ke banyak klien sekaligus, dan itulah yang diincar.

**2. Akses tepercaya dipakai sebagai jalan masuk.** Setelah masuk ke jaringan internal vendor, penyerang memasang program remote-control, lalu memakai akses klien vendor itu — termasuk software remote management yang biasa dipakai vendor untuk merawat sistem rumah sakit — untuk masuk ke fasilitas kesehatan yang terhubung.

**3. Satu pintu, 136 korban.** Dari satu vendor yang dikompromikan, NightSpire disebar ke 135 rumah sakit/klinik. Inilah kenapa rumah sakit kecil-menengah jadi sasaran empuk: mereka bergantung penuh pada vendor untuk IT-nya, dan jaringan mereka sering masih legacy.

**4. Double extortion seperti biasa.** Data internal dicuri dulu, baru file dienkripsi. Korban diminta membayar sampai 10% dari pendapatannya, kalau tidak datanya diancam dipublikasikan. Beberapa fasilitas kehilangan akses ke rekam medis, jadwal, dan sistem imaging — sampai harus kembali ke proses kertas dan menunda prosedur non-darurat.

**5. Polisi bergerak sebelum semua meledak.** Selain memulihkan 6,27 juta file di 5 rumah sakit, aparat menemukan aktivitas intrusi di 136 organisasi dan menghapus/memblokir tool serangan sebelum ransomware sempat disebar ke semuanya — jadi sebagian dari angka 136 itu adalah fasilitas yang pijakan penyerangnya berhasil dibersihkan tepat waktu.

## **<span style='color:#ff5555'>Kenapa Ini Berbahaya</span>***
***

Ini pola supply chain yang sama seperti yang sudah sering dibahas di blog ini — bedanya, korbannya rumah sakit. Satu vendor yang dipercaya membuka pintu ke lebih dari seratus pelanggan, dan pelanggan yang paling kecil justru yang paling tidak siap: rumah sakit kecil tidak punya tim keamanan sendiri, dan mereka tidak bisa memilih untuk tidak memakai vendor itu karena seluruh sistem medisnya bergantung pada mereka.

Yang bikin ini makin relevan: ini bukan serangan yang butuh vulnerability baru atau exploit canggih. Ini penyalahgunaan akses remote yang sah — jalur yang memang sengaja dibuka untuk maintenance. Kontrol yang gagal di sini bukan patching, tapi kepercayaan: siapa yang boleh masuk dari jauh, dengan hak apa, dan siapa yang mengawasi akses itu.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***
***

**1. Pisahkan jaringan klinis dari internet dan dari jaringan vendor.** Sistem rekam medis dan imaging tidak boleh satu segmen dengan jalur remote vendor. Ini rekomendasi langsung dari advisory Korea.

**2. Batasi dan awasi akses remote vendor.** Akses remote maintenance harus berbatas waktu, butuh persetujuan tiap sesi, dan tercatat — bukan akses permanen yang dibiarkan menyala. Kalau vendor memakai software remote management untuk masuk ke lingkunganmu, tanyakan siapa yang bisa memakai akun itu dan bagaimana aksesnya diaudit.

**3. MFA di semua jalur remote, tanpa kecuali.** Termasuk akun vendor dan akun service yang dipakai tool remote management.

**4. Backup yang aman dan teruji — dan latihan restore-nya.** Pemulihan 6,27 juta file di Korea membuktikan backup dan tool dekripsi bisa menyelamatkan layanan, tapi hanya kalau backup itu ada, terisolasi dari ransomware, dan pernah diuji.

**5. Kalau curiga kena, hubungi aparat — jangan hubungi penyerang langsung.** Itu juga pesan eksplisit dari advisory: korban diminta melapor ke otoritas, bukan bernegosiasi sendiri.

## **<span style='color:#ff5555'>Referensi</span>***
***

- iSec News — "South Korean Police Warn of NightSpire Ransomware After 136 Organizations Targeted", 8 Desember 2026: https://www.isec.news/2026/12/08/south-korean-police-nightspire-ransomware-136-organizations/
- Undercode News — "NightSpire Ransomware Targets South Korean Healthcare Providers Through Compromised IT Vendors", 8 Desember 2026: https://undercodenews.com/nightspire-ransomware-targets-south-korean-healthcare-providers-through-compromised-it-vendors-disrupting-clinics-and-exposing-patient-data-video/
- Spectrum Security — "NightSpire hospital vendor ransomware", 8 Desember 2026: https://www.spectrum.security/threats/nightspire-hospital-vendor-ransomware
- KBS News — "Hand Over 10% of Annual Revenue… Ransomware Spreading to Local Clinics", 8 Desember 2026

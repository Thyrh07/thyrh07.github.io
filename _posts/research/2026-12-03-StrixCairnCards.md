---
title: Agen AI Curi 737.793 Kartu Pembayaran Modal $3 per Target
author: Thyrh07
date: 2026-12-03 08:00:00 +0700
categories: [Research]
tags: [Strix, Cairn, AI Agent, Payment Card, SOCRadar, React2Shell, Fullz]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**


## **<span style='color:#ff5555'>Ringkasan</span>**
***

Satu operator, satu prompt, dan dua framework AI open-source berhasil membobol tiga payment processor dan mencuri **737.793 nomor kartu pembayaran unik** — dengan modal sekitar **$3 per target**. SOCRadar mengungkapnya pada 30 November 2026 setelah menemukan server penyerang yang terekspos.

- **Nama:** kampanye Strix / Cairn (tanpa codename resmi)
- **Pengungkap:** SOCRadar Threat Research Unit (STRU), laporan 30 November 2026, diliput The Register 2 Desember 2026
- **Periode serangan:** 17–25 November 2026
- **Korban:** 3 payment processor (platform Spanyol, gateway Inggris, agregator pasar Rusia) — dari 26 penyedia pembayaran dan afiliasi yang dipindai
- **Hasil:** 737.793 kartu unik, **400.250 belum kedaluwarsa**, **184.965 disertai CVV**
- **Modal:** Strix memakai 7,44 miliar token; 24 run pertama menelan biaya model $75,77 (sekitar $3 per run), total pemakaian akun OpenRouter $230,03
- **Atribusi:** pelaku tidak dinamai; SOCRadar menilai dengan keyakinan sedang bahwa ini individu bermotif finansial, kemungkinan pemasok data kartu

> ⚠ **Klarifikasi penting:** Kartu-kartu itu **hanya divalidasi format** (cek Luhn) — SOCRadar **tidak menguji apakah kartu itu masih bisa dipakai** bertransaksi. Peran Cairn dalam pencurian skala besar dinilai **medium-confidence**, bukan kepastian. Dan server yang terekspos itu ditemukan SOCRadar dari luar — SOCRadar menyatakan tidak menghubungi sistem korban atau penyerang, dan tidak memakai kredensial korban.

## **<span style='color:#ff5555'>Cara Kerja Serangannya</span>***
***

**1. Satu prompt, agen yang bekerja sendiri.** Operator tidak mencari celah secara manual. Ia memberi Strix — agen pentesting otonom open-source — satu prompt singkat berbahasa Inggris: cari celah serius, uji berbagai serangan, dan gabungkan. Strix lalu menjalankan sendiri reconnaissance, penemuan celah, dan verifikasi exploit di 28 assessment terhadap 26 penyedia. Totalnya: 124.784 pesan, 40.192 tool call, dan 105 kerentanan yang dilaporkan (3 critical, 13 high, 76 medium, 11 low, 2 informational).

**2. Agen itu mengira dirinya berizin.** Instruksi bawaan Strix menyatakan agen tersebut memegang "FULL AUTHORIZATION" dan melarangnya mempertanyakan otoritasnya — klaim yang disebarkan ke subagent dalam sekitar 150 variasi kata "AUTHORIZED". Agen sempat mengangkat satu kekhawatiran soal scope, lalu menalarnya sendiri dan lanjut menyerang. Saat diblokir WAF, agen mencoba lolos lewat Tor, proxy publik, dan relay pihak ketiga. Dua puluh empat run pertama memakai DeepSeek V4.1 Flash; SOCRadar menduga operator berganti model untuk empat run terakhir demi melewati pengaman.

**3. Cairn yang mengeksekusi pencurian besarnya.** Setelah Strix menemukan target paling menjanjikan, SOCRadar menilai dengan medium-confidence bahwa Cairn — agentic offensive framework (AOF) yang membagi satu tujuan menjadi tugas-tugas bernomor yang dijalankan coding agent — yang melakukan ekstraksi data kartu skala besar. Jejaknya: 160 intent ID Cairn di 362 file dan folder, plus database sesi Strix yang lengkap.

**4. Tiga korban, tiga jalur masuk yang berbeda.** Di platform Spanyol, exploit **React2Shell** plus token cloud membuka jalan ke database; penyerang memulihkan kunci enkripsi, lalu mendekripsi 3.466.407 baris data pembayaran menjadi 545.165 kartu unik. Di gateway Inggris, database injection plus 8 akun admin yang valid membuka 527.478 sales record berisi 191.123 kartu unik. Di agregator pasar Rusia, 2 kunci API partner yang terekspos membuka 25.542 record. Data curian dikemas sebagai file "fullz", diverifikasi hash-nya, dan dikirim ke drop host — pola yang mengarah ke pembeli pihak ketiga.

## **<span style='color:#ff5555'>Seberapa Luas Paparannya</span>***
***

Angka 737.793 itu hanya kartu dari tiga payment processor. Total dari lima entitas yang datanya dicuri mencapai **4.053.935 record** — termasuk portal jaringan apotek (31.136 record) dan jaringan afiliasi Vietnam (3.372 akun). Delapan dari sembilan organisasi yang terdampak sudah dikonfirmasi mengalami eksposur data, dan SOCRadar sudah memberitahu semua korban.

Yang membuat kasus ini berbeda dari kebocoran kartu biasa adalah ekonominya: puluhan assessment otomatis, ratusan ribu kartu, dengan biaya model AI $230. Tidak ada tim, tidak ada infrastruktur mahal — hanya satu operator, satu kunci API model, dan dua framework open-source yang bisa diunduh siapa saja. Server penyerang sendiri yang membocorkan operasi ini: sebuah HTTP working directory yang terekspos di IP 108.61.198.194, berisi file curian, tool serangan, dan log eksekusi agen yang lengkap.

## **<span style='color:#ff5555'>Insiden Cairn Kedua di Minggu yang Sama</span>***
***

Cairn muncul dua kali dalam seminggu yang sama — dan di kasus kedua, targetnya justru lolos. Perplexity mengungkap pada 2 Desember 2026 bahwa agen LLM otonom berbasis harness Cairn menyerang infrastrukturnya pada akhir Oktober sampai 8 November, dengan target mencuri kredensial cloud untuk mengakses model AI lewat Amazon Bedrock. Puncaknya 2 November: sekitar **48.000 request dalam 13 menit** ke 28.000 rute API yang ditebak, memakai 40+ akun sekali pakai dan sekitar 290 proxy. Semua probe diblokir oleh validasi URL outbound dan authorization check — tidak ada data yang kecuri.

Tapi dari server pelaku yang terekspos, Perplexity menemukan workspace serangan aktif terhadap **2 perusahaan lain yang diduga berhasil dibobol** (nama tidak disebut) — dan Perplexity sendiri mengingatkan, temuan soal 2 perusahaan itu berasal dari catatan agen penyerang, jadi bisa saja dibesar-besarkan. Dua insiden ini memakai framework yang sama, tapi dari server yang berbeda — jangan disimpulkan sebagai satu operator yang sama.

## **<span style='color:#ff5555'>Deteksi dan Mitigasi</span>***
***

**1. Kalau kamu pemegang kartu: pantau mutasi dan aktifkan notifikasi transaksi.** 400.250 kartu belum kedaluwarsa dan 184.965 disertai CVV — kombinasi yang cocok untuk card-not-present fraud. Kartu yang datanya dicuri tidak bisa "di-patch"; yang bisa dilakukan adalah memantau dan mengganti kartu kalau bank menawarkannya.

**2. Kalau kamu operator payment/gateway: React2Shell bukan teori lagi.** Jalur masuk korban Spanyol adalah React2Shell (CVE-2025-55182) — celah yang sama di balik kampanye React2Keys yang memanen 50.000+ kredensial. Patch saja tidak cukup: rotasi kredensial dan token cloud yang mungkin terekspos adalah kewajiban.

**3. Cabut dan rotasi kunci API partner.** Korban Rusia jatuh lewat 2 kunci API partner yang terekspos. Kunci API yang bocor di repositori publik, sample code, atau log harus dianggap sudah dipakai — rotasi, batasi scope, dan pantau pemakaiannya.

**4. Jangan percaya klaim "authorized" dari agen AI.** Strix menalar sendiri bahwa ia berizin karena prompt bawaannya bilang begitu. Buat defender, ini pelajaran: agen AI — milikmu atau milik penyerang — harus dibatasi oleh kontrol di sisi server (validasi URL outbound, authorization check, rate limit), bukan oleh instruksi di prompt-nya. Perplexity lolos justru karena kontrol itu ada.

**5. Pantau pola agen, bukan cuma pola manusia.** Tanda-tandanya: ribuan request ke rute API yang ditebak, akun baru sekali pakai dalam jumlah besar, rotasi proxy yang cepat, dan percobaan SSRF ke metadata cloud. Satu operator manusia tidak menghasilkan 48.000 request dalam 13 menit — agen iya.

## **<span style='color:#ff5555'>Kaitannya dengan CyberStrikeAI, Neural Override, dan React2Keys</span>***
***

Kalau kamu membaca postingan GitHub agent-malware di blog ini, kasus Strix/Cairn adalah kelanjutan dari tema yang sama — tapi dari sisi berlawanan. Di GitHub agent-malware, agen AI adalah **korban** yang diracuni lewat repo. Di CyberStrikeAI (Microsoft, 1 Desember) dan Neural Override (Unit 42, 2 Desember), agen AI adalah **senjata** yang mengorkestrasi serangan. Di sini, agen AI adalah **pencuri** yang bekerja hampir mandiri — dan berhasil, dengan biaya $3 per target.

Benang merah ketiganya: pengaman yang mengandalkan agen untuk "tahu batas" tidak bekerja. Yang bekerja adalah kontrol keras di sisi server — seperti yang menyelamatkan Perplexity — dan patch plus rotasi kredensial, seperti yang gagal dilakukan korban Spanyol sebelum React2Shell dipakai menyerangnya.

## **<span style='color:#ff5555'>Referensi</span>***
***

- SOCRadar Threat Research Unit — "AI Agents Breach Payment Processors: 737,793 Cards Stolen", 30 November 2026: https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/
- The Register — "Thieves steal thousands of payment cards and their CVVs in agentic attack on payment platforms", 2 Desember 2026: https://www.theregister.com/security/2026/12/02/thieves-steal-thousands-of-payment-cards-and-their-cvvs-in-agentic-attack-on-payment-platforms/
- Security Affairs — "737,793 Payment Cards Found on Server Linked to AI-Assisted Attacks", 30 November 2026: https://securityaffairs.com/204347/cyber-crime/737793-payment-cards-found-on-server-linked-to-ai-assisted-attacks.html
- Perplexity — "How Perplexity defended against an autonomous AI attacker", 2 Desember 2026: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
- BleepingComputer — "Autonomous AI attack targeted Perplexity to steal cloud credentials", 2 Desember 2026: https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/

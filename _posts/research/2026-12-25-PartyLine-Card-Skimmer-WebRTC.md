---
title: PartyLine — Skimmer Kartu di 300+ Halaman Pembayaran yang Kabur Lewat WebRTC
author: Thyrh07
date: 2026-12-25 11:22:00 +0700
categories: [Research]
tags: [PartyLine, PaperCut, Card Skimmer, WebRTC, Magecart, Guardio Labs]
excerpt: ""
---

>   **You are solely responsible for any actions or activities related to the material on this website. Some of the content here may be harmful or dangerous if misused. If you do not fully understand any material on this site, please leave. Before accessing or using these materials in any way, review the laws that apply in your province or country. All materials are provided for educational and research purposes only.**

<div style="text-align: justify;" markdown="1">

## **<span style='color:#ff5555'>Ringkasan</span>***

Skimmer kartu yang November lalu ditemukan di sekitar 80 halaman checkout koran Amerika Serikat ternyata cuma satu potongan dari operasi yang jauh lebih besar. Guardio Labs menamainya PartyLine. Loader yang sama duduk di lebih dari 300 halaman pembayaran di delapan negara, termasuk portal denda parkir, tagihan utilitas, pajak properti daerah, jaminan sosial, kredit telepon penjara, tiket, dan platform di belakang lebih dari 220 toko furnitur.

- **Operasi:** PartyLine, kelanjutan PaperCut, aktif setidaknya sejak Juni 2026
- **Skala:** 300+ halaman pembayaran di 8 negara, loader diminta 1.698.885 kali pada 10 November sampai 18 Desember 2026
- **Trik utama:** skimmer dikirim dan data kartu dicuri lewat WebRTC, bukan request HTTP biasa
- **Dampak:** nomor kartu, tanggal kedaluwarsa, CVV, plus nama, email, telepon, dan alamat kalau form memintanya
- **Status:** kampanye aktif terkonfirmasi, jumlah kartu yang dicuri tidak diungkap, pelaku belum diatribusikan

## **<span style='color:#ff5555'>Cara Kerja</span>***

Setiap penyebaran dimulai dari file JavaScript sekitar 12 KB yang menyamar sebagai library yang sudah dikenal, misalnya `jquery-3.6.4.js`, `vue.global.prod.js`, `modernizr-3.11.2.min.js`, atau nama yang disalin dari file korban sendiri. Di dalamnya kode itu menyebut dirinya ChatSDK. Tidak ada jendela chat dan tidak ada kode pencuri kartu di file itu.

Yang ada adalah alamat server penyerang yang ditanam langsung untuk handshake WebRTC. WebRTC adalah teknologi di balik video call browser dan biasanya butuh server perantara untuk memperkenalkan dua sisi. Di PartyLine, separuh handshake milik penyerang sudah ditulis di dalam loader, jadi browser korban tinggal menjawab. Loader tidur sampai field kartu seperti `#cvv` muncul, lalu membuka koneksi WebRTC ke server penyerang, umumnya UDP port 40000.

Server memeriksa halaman, alamat IP, dan browser dulu sebelum mengirim apa pun. Kalau lolos, server mengirim stealer sekitar 2,7 KB lewat data channel dan loader menjalankannya. Stealer mengambil nomor kartu, tanggal kedaluwarsa, dan CVV, plus nama, email, telepon, dan alamat kalau form memintanya, begitu pointer pembeli menyentuh tombol bayar. Data curian keluar lewat channel WebRTC yang sama dalam bentuk terenkripsi.

Di sinilah letak masalahnya buat pertahanan. Data kartu tidak pernah lewat sebagai request web biasa, jadi aturan `connect-src` di Content Security Policy bisa melewatkannya dan tab Network di browser tidak menunjukkan pencuriannya. Skimmer-nya juga tidak ada di file mana pun di halaman, karena server hanya mengirimnya ke pengunjung yang lolos pemeriksaan.

Loader masuk ke halaman lewat beberapa jalan. Satu baris script tambahan setelah script asli situs, field teks di content management system, sisipan di dalam JavaScript situs sendiri, atau file bersama di storage bucket yang diubah. Gelombang PaperCut di November menyisip lewat form checkout bersama milik payment processor Payway, sehingga satu baris tambahan menaruh skimmer di sekitar 80 checkout koran sekaligus.

GitHub dan jsDelivr menutup akun-akun operator pada 16 sampai 18 Desember 2026. Operator kembali dari host baru keesokan harinya. Pada 23 Desember file di 14 county Alabama aktif lagi dengan server baru dan UDP port 45179. Takedown hosting saja jelas tidak menghentikan operasi ini.

## **<span style='color:#ff5555'>Yang Perlu Dicek</span>***

- **Audit semua JavaScript pihak ketiga di halaman pembayaran.** Cari script tag yang tidak dikenal dan file vendor atau CDN yang berubah, terutama yang menyamar sebagai jquery, vue, bootstrap, atau widget. Satu baris tambahan di file bersama bisa menjangkau ratusan checkout.
- **Jangan hanya mengandalkan CSP dan monitoring HTTP.** Pencurian PartyLine tidak muncul sebagai request web. Uji halaman pembayaran sambil membuka `chrome://webrtc-internals` dan lihat apakah ada koneksi WebRTC yang tidak seharusnya ada di halaman checkout.
- **Buru koneksi UDP keluar yang aneh dari browser pengguna.** Build lama memakai UDP 40000 dan build 23 Desember memakai UDP 45179, jadi port saja tidak cukup. Yang dicari adalah WebRTC data channel dari halaman pembayaran ke server yang tidak dikenal.
- **Periksa storage bucket dan file bersama.** Loader juga disisipkan lewat file di bucket daerah dan file platform bersama. Integritas file JavaScript yang dimuat halaman pembayaran harus dipantau, bukan cuma kode aplikasi sendiri.
- **Anggap kartu yang pernah lewat halaman terdampak sudah terekspos.** Loader diminta hampir 1,7 juta kali dalam 39 hari, tetapi jumlah kartu yang benar-benar diambil tidak diungkap. Pemilik halaman terdampak perlu memberi tahu payment processor dan bank penerbit supaya kartu bisa dipantau atau diganti.

## **<span style='color:#ff5555'>Status</span>***

Ini kampanye aktif terkonfirmasi, bukan proof of concept. Guardio Labs menerbitkan temuannya 24 Desember 2026 dan menyatakan operator kembali beroperasi sehari setelah takedown, lalu mengaktifkan lagi file county Alabama pada 23 Desember. PartyLine dinilai klaster berbeda dari QuickFetch, skimmer WebRTC lain yang menyerang checkout DigiCert, walaupun playbook-nya sama.

Pelajaran utamanya buat pemilik halaman pembayaran sederhana. Skimmer modern tidak selalu berupa script jahat yang bisa dibaca di halaman. Loader kecil yang menyamar sebagai library sah, tidur sampai field kartu muncul, lalu menerima stealer lewat WebRTC cukup untuk melewati CSP dan monitoring request biasa. Yang harus diaudit adalah seluruh rantai script yang dimuat halaman pembayaran, termasuk file vendor dan bucket bersama.

Sumber: [Guardio Labs — PartyLine, the card-skimming crew behind PaperCut on 300+ payment pages](https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages)

Sumber: [The Hacker News — Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html)

</div>

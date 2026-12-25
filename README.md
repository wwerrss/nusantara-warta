# Nusantara Warta

**Portal Berita Digital Independen — Teknologi, Olahraga, Kuliner, Pariwisata, Desain & Riset Populer**

**Live Portal:** https://nusantara-warta.pages.dev/

> **Overview (EN):** Independent Indonesian digital news and long-form editorial portal built on **Cloudflare Pages, Workers, and D1**, featuring a calm, non-partisan 3-column editorial layout, 6 curated sections, instant search, dark/light theme support, and RSS syndication.

![Nusantara Warta — Halaman Muka Redaksi](docs/nusantara-warta-home.png)

---

## Rubrik & Cakupan Editorial

Nusantara Warta menghadirkan laporan terkurasi berbasis rujukan media kredibel dengan gaya baca modern yang tenang dan bebas politik partisan:

| Rubrik | Fokus Liputan | Tautan Langsung |
| :--- | :--- | :--- |
| **Teknologi** | Inovasi perangkat keras, perangkat lunak, AI, dan ekosistem digital | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/teknologi) |
| **Olahraga** | Liputan pertandingan, analisis atlet, dan sorotan olahraga global | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/olahraga) |
| **Kuliner & Masakan** | Resep, budaya pangan, dan eksplorasi cita rasa | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/kuliner) |
| **Pariwisata** | Destinasi wisata, perjalanan, dan panduan eksplorasi | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/pariwisata) |
| **Desain & Arsitektur** | Desain produk, tata ruang, dan arsitektur kontemporer | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/desain) |
| **Jurnal & Sains** | Riset populer, sains antariksa, dan temuan ilmiah terbaru | [Buka Rubrik](https://nusantara-warta.pages.dev/rubrik/jurnal) |

---

## Pengalaman Baca & Fitur Utama

- **Halaman Muka 3 Kolom (*Front Page*):** Memadukan daftar *Terpopuler* bernomor dengan estimasi waktu baca, *Liputan Utama* berfoto besar, dan arus *Terkini & Pilihan* di sisi kanan.
- **Tata Letak Responsif & Mode Gelap/Terang:** Adaptif di layar desktop maupun mobile, dilengkapi tombol ganti tema (*Light / Dark Mode*).
- **Navigasi Artikel & Pencarian Cepat:** Dilengkapi kolom pencarian arsip (`/cari`), daftar isi otomatis (*Peta Bacaan*) di halaman artikel, serta halaman redaksi (`/tentang`, `/pedoman`, `/kontak`).
- **Sindikasi Standar:** Mendukung RSS Feed (`/rss.xml`) dan XML Sitemap untuk indeksasi mesin pencari.

---

## Technical Architecture

- **Edge Web Delivery:** Frontend portal dan routing halaman di-deploy secara global pada **Cloudflare Pages** & **Pages Functions** untuk waktu muat cepat di desktop maupun perangkat mobile.
- **Serverless API & Database:** Menggunakan **Cloudflare Workers** dan **Cloudflare D1 (SQLite at the Edge)** untuk penyimpanan artikel, indeks rubrik, pencarian, RSS, dan peta situs.
- **Editorial Verification Pipeline:** Alur kurasi multi-tahap dengan triangulasi rujukan lintas media dan validasi atribusi kutipan sebelum terbit, dipadukan dengan analitik *cookieless* Cloudflare Web Analytics.

---

## Repository Notice

Repositori publik ini berfungsi sebagai etalase (*showcase*) dan dokumentasi untuk **[Nusantara Warta](https://nusantara-warta.pages.dev/)**. Kode sumber aplikasi, layanan backend, dan otomasi editorial dikelola secara terpisah di repositori privat.

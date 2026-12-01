# Jejak Jetis: Website Wisata Kampung Batik Jetis

[![Live](https://img.shields.io/badge/live-jejakjetis.com-a0603f)](https://jejakjetis.com)
![Next.js](https://img.shields.io/badge/Next.js-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

Website resmi wisata edukasi batik tulis Kampung Batik Jetis, Sidoarjo. Dibangun untuk **Pokdarwis Kampung Batik Jetis** agar pengunjung bisa mengenal sejarah kampung, melihat paket wisata dan UMKM lokal, lalu memesan kunjungan secara online.

> Source code berada di repositori private milik tim/klien. Repositori ini adalah showcase proyek dan peran saya di dalamnya.

![Beranda Jejak Jetis](./screenshots/home.webp)

## Fitur Utama

- **Sistem pemesanan tiket online.** Pengunjung memilih paket, tanggal, sesi, dan jumlah peserta.
- **Kuota per sesi.** Setiap sesi dibatasi 30 orang, dan sisa kuota ditampilkan setelah tanggal dipilih.
- **Aturan jadwal.** Kunjungan hanya Sabtu dan Minggu, dipesan paling lambat H-3 dan paling jauh 60 hari ke depan.
- **Validasi harga di server.** Total akhir dihitung ulang oleh sistem, sehingga harga tidak bisa dimanipulasi dari sisi klien.
- **Kode pesanan dan alur WhatsApp.** Setelah submit, pengunjung diarahkan ke WhatsApp pengelola untuk konfirmasi dan pembayaran QRIS.
- **Katalog paket wisata dan UMKM** lokal.
- **Peta wisata** dengan Google Maps embed.
- **SEO teknis.** Metadata, Open Graph, Twitter Card, dan canonical URL.

## Arsitektur

```mermaid
flowchart LR
    U[Pengunjung] --> CF[Cloudflare<br/>DNS · SSL · Hosting]
    CF --> N[Next.js App<br/>TypeScript]
    N -->|Prisma ORM| DB[(Supabase<br/>PostgreSQL)]
    N -->|kode pesanan| WA[WhatsApp Pengelola]
    WA -->|konfirmasi| Q[Pembayaran QRIS]
```

**Alur pemesanan:** form → validasi kuota sesi & aturan tanggal di server → hitung ulang total → simpan pesanan → buat kode pesanan → redirect ke WhatsApp.

## Peran Saya

Saya menangani **seluruh pengembangan teknis**; desain visual dikerjakan oleh anggota tim lain.

- Merancang **arsitektur aplikasi dan deployment**: struktur proyek, alur data, dan environment.
- Mendesain **skema database** dan logika bisnis pemesanan (kuota sesi, aturan tanggal, kalkulasi harga).
- Mengimplementasikan desain menjadi **front end yang responsif**.
- Membangun **backend/API** untuk pemesanan dan validasi.
- Menyiapkan **deployment ke Cloudflare**, domain, dan SSL.
- Menerapkan **SEO teknis** (metadata dan Open Graph).
- Berkoordinasi dengan klien (Pokdarwis) untuk menerjemahkan kebutuhan menjadi fitur.

## Screenshot

| Beranda | Form Pemesanan |
|---|---|
| ![](./screenshots/home.webp) | ![](./screenshots/booking.webp) |

## Kredit

- Klien: Pokdarwis Kampung Batik Jetis, Sidoarjo
- Desain UI: tim desain
- Development & Deployment: Farid Al Farizi

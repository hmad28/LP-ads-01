# ?? Hammad Studio — Mobile Meta Ads Landing Page

> **High-Converting Mobile Landing Page** yang dirancang khusus untuk traffic Meta Ads (Facebook & Instagram Ads) dengan rasio **30% Teks / 70% Visual**, direct WhatsApp conversion flow, dan zero friction.

![Hammad Studio](assets/images/logo-section-6.png)

---

## ?? Live Demo
- **URL GitHub Pages:** [https://hmad28.github.io/LP-ads-01/](https://hmad28.github.io/LP-ads-01/)
- **Target Device:** Mobile-First (Optimized for 360px - 440px viewport)

---

## ?? Key Features & Conversion Architecture

1. **? Fast & Scannable Hero Section**
   - Promo badge Mulai Rp499.000 + Bullet trust Domain .COM, Hosting, Mobile Friendly.
   - Tombol CTA Full-Width warna Lime Neon #D7FE3F yang sangat kontras & menonjol.
   - Friction-killer subtext: *"Belum siap order? Konsultasi dulu juga boleh."*

2. **?? Touch-Swipeable Hero Carousel**
   - 5 pilihan preview mockup website full-width yang responsif.
   - Mendukung gesture sentuh (*touch swipe*) di HP dan auto-slide 3.5 detik.
   - Klik/tap pada gambar langsung membuka WhatsApp untuk konsultasi.

3. **?? Problem & Pain Point Section**
   - Mengatasi 4 kendala utama prospek: belum punya web resmi, cuma link bio, info tersebar, kompetitor lebih meyakinkan.

4. **?? Compact Benefit Grid (Tanpa Bloat Teks)**
   - 6 poin utama: Domain .COM, Mobile Friendly, Cepat & Modern, Basic SEO, WhatsApp Integration, Hosting + SSL.

5. **?? Gapless Visual Project Showcase**
   - 7 tangkapan layar project nyata (showcase-1.png s/d showcase-7.png) ditampilkan berurutan secara vertikal tanpa jarak (*seamless stack*) dengan proporsi asli alami.

6. **??? Single Clear Offer (Rp499.000)**
   - 1 paket masuk to-the-point tanpa pilihan yang membingungkan (*choice overload*).
   - Meliputi domain .COM 1 tahun, hosting, SSL, SEO, dan revisi.

7. **? Social Proof & Testimonials**
   - Ulasan singkat 5-bintang dari klien nyata untuk membangun trust instan.

8. **?? Floating Sticky Bottom Thumb-Zone Bar**
   - Bar WhatsApp melayang di bagian bawah layar HP (Mulai Rp499rb | ?? WhatsApp) untuk memudahkan konversi seketika saat prospek sudah teryakinkan.

9. **?? Integrated Meta Pixel & Google Analytics Events**
   - Pelacakan otomatis event Contact (Meta Pixel bq) & generate_lead (GA4 gtag) pada setiap klik tombol WhatsApp.

---

## ?? Design System & Color Tokens

| Token | Hex Code | Role |
| :--- | :--- | :--- |
| **Cobalt Blue** | #023E8A | Primary Brand Trust Accent |
| **Deep Cobalt** | #002855 | Gradient & Container Depth |
| **Lime Neon** | #D7FE3F | High-Attention CTA & Highlights |
| **Dark Navy** | #051A2D | Typography & Contrast Cards |
| **Soft Background** | #EDF4FC | Soft Clean Canvas Background |
| **White** | #FFFFFF | Card & Section Background |

---

## ??? Tech Stack

- **Framework:** Pure HTML5 + Modern Semantic Structure
- **Styling:** Tailwind CSS (CDN Configuration)
- **Typography:** Google Fonts (*Plus Jakarta Sans*)
- **Icons:** Lucide Icons
- **Deployment:** GitHub Pages / Vercel / Netlify / cPanel (Zero build step required)

---

## ?? Konfigurasi WhatsApp

Nomor WhatsApp dan prefilled pesan dikelola secara terpusat di dalam tag <script> pada [index.html](index.html):

`javascript
const WA_CONFIG = {
  phone: "6285199391215", // +62 851-9939-1215
  messages: {
    nav: "Halo Hammad Studio, saya mau tanya-tanya seputar pembuatan website.",
    hero: "Halo Hammad Studio, saya mau konsultasi pembuatan website untuk bisnis saya.",
    hero_image: "Halo Hammad Studio, saya ingin konsultasi atau mau bikin website untuk bisnis saya.",
    portfolio: "Halo Hammad Studio, saya tertarik melihat contoh portfolio website dan ingin konsultasi untuk bisnis saya.",
    promo: "Halo Hammad Studio, saya tertarik paket website mulai Rp499.000 yang sudah include domain .COM.",
    final: "Halo Hammad Studio, saya mau konsultasi rekomendasi website yang cocok untuk bisnis saya.",
    floating: "Halo Hammad Studio, saya mau konsultasi pembuatan website bisnis."
  }
};
`

---

## ?? Local Development

Cukup buka file index.html langsung di browser atau gunakan live server:

`ash
# Menggunakan VS Code Live Server atau Python simple HTTP server
python -m http.server 8000
`

---

© 2026 **Hammad Studio**. All rights reserved.

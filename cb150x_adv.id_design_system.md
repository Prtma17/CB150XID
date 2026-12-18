---
name: "CB150X ADV.ID Tactical Adventure"
description: "Design system untuk website resmi komunitas motor CB150X Adventure Indonesia — memadukan ketangguhan medan jelajah Nusantara dengan identitas visual Crimson Red, Rally Blue, dan Slate Charcoal."
---

## Overview

**CB150X ADV.ID Tactical Adventure** dirancang untuk komunitas pengendara Honda CB150X di seluruh Indonesia. Sistem ini memadukan estetika **High-Contrast / Tactical Adventure** yang terinspirasi dari materi resmi Pengurus Nasional CB150X Adventure Indonesia: latar pegunungan gelap bernuansa cool slate-charcoal yang tegas, aksen Crimson Red yang energik, serta sentuhan Rally Blue dari livery motor adventure.

Target audiensnya adalah rider aktif, calon member, dan koordinator chapter daerah yang membutuhkan informasi cepat mengenai profil komunitas, jadwal touring nasional/regional, dokumentasi perjalanan, dan pendaftaran anggota (NRA).

---

## Colors

Palet warna berakar pada identitas resmi **CB150X ADV.ID**: **Crimson Red** (`#D92323`) sebagai warna aksi utama dan penanda identitas, **Rally Blue** (`#1D5BA8`) sebagai aksen sekunder teknis, serta permukaan **Cool Slate Charcoal** (`#11151B` – `#242B38`) untuk tampilan gelap berkarakter jelajah alam. Mode terang (`light:`) juga tersedia dengan permukaan slate bersih untuk kebutuhan keterbacaan tinggi di luar ruangan.

- **Primary / Crimson:** Digunakan untuk tombol aksi utama (CTA), penanda status aktif, dan aksen garis miring khas komunitas.
- **Secondary / Rally Blue:** Digunakan untuk badge teknis, kategori rute, dan aksen informatif.
- **Surface Hierarchy (Dark):** Bertingkat dari `#11151B` (kanvas utama) ke `#161B23` dan `#1C222D` (kartu & panel) tanpa menggunakan hitam pekat `#000000`.

```yaml
colors:
  brand-crimson: "#D92323"
  brand-blue: "#1D5BA8"
  success: "#16A34A"
  warning: "#D97706"
  light:
    primary: "#B3000F"
    on-primary: "#FFFFFF"
    primary-container: "#D92323"
    on-primary-container: "#FFF2F0"
    secondary: "#1D5BA8"
    on-secondary: "#FFFFFF"
    secondary-container: "#D6E3FF"
    on-secondary-container: "#003063"
    background: "#F8FAFC"
    on-background: "#0F172A"
    surface: "#F8FAFC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5F9"
    surface-container: "#E2E8F0"
    surface-container-high: "#CBD5E1"
    on-surface: "#0F172A"
    on-surface-variant: "#475569"
    outline: "#64748B"
    outline-variant: "#CBD5E1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
  dark:
    primary: "#FFB4AB"
    on-primary: "#690005"
    primary-container: "#D92323"
    on-primary-container: "#FFFFFF"
    secondary: "#A9C7FF"
    on-secondary: "#003063"
    secondary-container: "#1D5BA8"
    on-secondary-container: "#EFF6FF"
    background: "#11151B"
    on-background: "#F1F5F9"
    surface: "#11151B"
    surface-container-lowest: "#0D1015"
    surface-container-low: "#161B23"
    surface-container: "#1C222D"
    surface-container-high: "#242B38"
    on-surface: "#F1F5F9"
    on-surface-variant: "#94A3B8"
    outline: "#64748B"
    outline-variant: "#2D3646"
    error: "#FFB4AB"
    on-error: "#690005"
```

---

## Typography

Sistem tipografi memadukan **Archivo** untuk judul yang tegas dan berkarakter motorsport, **Commissioner** untuk teks isi yang bersih dan nyaman dibaca di berbagai ukuran layar, serta **Spline Sans Mono** untuk data teknis seperti nomor NRA, jarak tempuh (km), koordinat, dan tanggal agenda touring.

```yaml
typography:
  display-lg:
    fontFamily: "Archivo"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 58px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Archivo"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-xl:
    fontFamily: "Archivo"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-xl-mobile:
    fontFamily: "Archivo"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Archivo"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Archivo"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Archivo"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Archivo"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

---

## Layout & Spacing

Tata letak menggunakan **12-Column Fluid-Max-Width Grid** (maksimal lebar konten `1240px`) pada tampilan desktop, dan **Single-Column Fluid Grid** dengan margin samping `16px` pada tampilan mobile (`390px`). Skala spasi berbasis kelipatan `4px` dan `8px` menjaga ritme visual tetap rapi antara kepadatan kartu informasi dan ruang bernapas antar bagian.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

---

## Elevation & Depth

Hierarki visual dibangun melalui **Tonal Layering** dan **Low-Contrast Outlines** (`1px` garis batas `outline-variant`), bukan bayangan tebal atau efek kaca buram (`backdrop-blur` dihindari agar teks tetap tajam di atas latar gelap). Kartu konten berada satu tingkat di atas kanvas (`surface-container-low` atau `surface-container`), dengan sorotan hover berupa penegasan garis tepi atau pergeseran tonal halus.

---

## Shapes

Bahasa bentuk memadukan sudut tegas berkarakter teknis (`4px` – `8px`) untuk tombol, badge, dan kartu informasi, selaras dengan garis grafis miring dan potongan sudut pada poster resmi komunitas.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

---

## Motion & Micro-interaction

Gerakan bersifat cepat, presisi, dan fungsional—memberikan umpan balik instan saat tombol atau kartu diinteraksikan tanpa animasi dekoratif yang mengganggu fokus. Semua transisi hanya menganimasikan `transform`, `opacity`, dan warna.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

---

## Voice & Content Strategy

- **Tone of voice:** Solid, bersahabat, dan berjiwa petualang (seperti sesama rider di lapangan—lugas, informatif, penuh semangat persaudaraan, tanpa jargon korporat yang kaku).
- **Bahasa & Kapitalisasi:** Menggunakan Bahasa Indonesia yang natural. Judul utama menggunakan sentence case atau uppercase tegas untuk label divisi/event.
- **Terminologi:** Konsisten menggunakan istilah komunitas: *Chapter* (wilayah), *NRA* (Nomor Registrasi Anggota), *Touring Nasional / Kopdar*, *Life Member*, dan *Pengurus Nasional*.
- **Action labels:** Gunakan kata kerja yang jelas tujuannya, misalnya *"Daftar Member"*, *"Lihat Jadwal Touring"*, *"Jelajahi Chapter"*, bukan *"Klik di sini"* atau *"Submit"*.
- **Angka & Tanggal:** Format tanggal Indonesia (mis. `18–20 Jul 2026`), jarak tempuh dengan satuan `km`, dan angka tabel/statistik menggunakan `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

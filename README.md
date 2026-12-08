# 🚀 Fikstory. — Personal Developer Portfolio

Website portofolio interaktif yang dibangun menggunakan **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, dan **Framer Motion**. Proyek ini dirancang untuk menampilkan profil pengembang web *full-stack*, daftar keahlian teknis, layanan infrastruktur server, serta etalase proyek dalam tampilan antarmuka modern yang responsif[cite: 12].

![Preview Portofolio](public/images/project1/img1.png)

---

## 📋 Daftar Bagian (Sections)

| No | Nama Section | Deskripsi Singkat | Komponen |
| :--- | :--- | :--- | :--- |
| 1 | **Hero Section** | Halaman pembuka dengan navigasi cepat, latar belakang geometris interaktif, dan pengenalan singkat. | `components/HeroSection.tsx` |
| 2 | **About Me** | Profil lengkap **Muhammad Ainur Rofik** sebagai Web Developer dengan fokus arsitektur Laravel, manajemen server Linux/Nginx, dan alur kerja *AI-Assisted Development*. | `components/AboutSection.tsx` |
| 3 | **Tools & Tech Stack** | Daftar teknologi utama yang dikuasai mulai dari *backend*, *database*, *server*, hingga sistem kontrol versi. | `components/ToolsSection.tsx` |
| 4 | **Project Showcase** | *Carousel* interaktif dengan *mockup* browser untuk menampilkan detail, teknologi, dan tangkapan layar dari 4 proyek utama. | `components/ProjectSection.tsx` |
| 5 | **Services** | Penawaran layanan profesional meliputi *Web Development*, *Server & VPS Management*, dan *Auto Deployment (CI/CD)*. | `components/ServiceSection.tsx` |
| 6 | **Contact Me** | Kartu informasi kontak langsung (Email, Lokasi, Instagram) serta formulir kolaborasi. | `components/ContactSection.tsx` |

---

## 💼 Etalase Proyek (Project Showcase)

### 1. Mini E-Commerce Web Application *(Project Magang — PT Radnet Digital Indonesia)*
Aplikasi web e-commerce berbasis arsitektur MVC (Laravel) dengan katalog produk dinamis dan manajemen keranjang belanja *real-time*.

| Landing Page | Katalog Produk | Keranjang Belanja |
| :---: | :---: | :---: |
| ![Landing Page](public/images/project1/img1.png) | ![Katalog Produk](public/images/project1/img2.png) | ![Keranjang Belanja](public/images/project1/img3.png) |

---

### 2. Automated Deployment & Management Panel *(Project Tugas Akhir / Skripsi)*
Platform panel manajemen berbasis Laravel untuk mengotomatisasi proses *deployment* aplikasi ke server, dilengkapi *File Manager*, sistem antrean (*queue*), dan pemantauan log aktivitas.

| Landing Page | Dashboard Admin | Antrean Deployment |
| :---: | :---: | :---: |
| ![Landing Page](public/images/project2/img1.png) | ![Dashboard Admin](public/images/project2/img2.png) | ![Antrean Deployment](public/images/project2/img3.png) |

| Log Aktivitas | Dashboard User |
| :---: | :---: |
| ![Log Aktivitas](public/images/project2/img4.png) | ![Dashboard User](public/images/project2/img5.png) |

---

### 3. Sistem Presensi & Pelacakan Perangkat Juru Parkir *(Project Freelance — Dishub Kota Surabaya)*
Aplikasi manajemen aset untuk memantau sirkulasi perangkat kerja juru parkir melalui pemindaian *barcode* dengan pemisahan hak akses *Admin* dan *Superadmin*.

| Dashboard Superadmin | Manage Data | Scan Barcode |
| :---: | :---: | :---: |
| ![Dashboard Superadmin](public/images/project3/img1.png) | ![Manage Data](public/images/project3/img2.png) | ![Scan Barcode](public/images/project3/img3.png) |

---

### 4. Automated Deployment Web Hosting Panel *(Project Panel Shared Hosting)*
Platform SaaS penyedia layanan *web hosting* otomatis dengan integrasi *File Manager*, akses database *phpMyAdmin*, serta sistem langganan berbasis dompet digital.

| Landing Page | Dashboard Admin | Halaman Pembayaran |
| :---: | :---: | :---: |
| ![Landing Page](public/images/project4/img1.png) | ![Dashboard Admin](public/images/project4/img3.png) | ![Halaman Pembayaran](public/images/project4/img5.png) |

| Dashboard User | File Manager |
| :---: | :---: |
| ![Dashboard User](public/images/project4/img6.png) | ![File Manager](public/images/project4/img7.png) |

---

## ✨ Fitur Unggulan

- **Animasi Halus & Interaktif:** Menggunakan **Framer Motion** untuk transisi elemen saat di-scroll (`whileInView`) serta perpindahan *slide* dan *tab* pada *mockup* layar proyek[cite: 12].
- **Browser Mockup dengan Multi-Tab Preview:** Setiap proyek dilengkapi navigasi *tab* langsung di dalam *frame* browser sehingga pengunjung dapat melihat berbagai halaman aplikasi tanpa meninggalkan halaman utama[cite: 12].
- **Arsitektur Komponen Modular:** Dibangun menggunakan komponen terpisah berbasis **TypeScript** dan **shadcn/ui** sehingga mudah dikelola maupun dikembangkan lebih lanjut[cite: 12].
- **Desain Responsif:** Tata letak adaptif menggunakan **Tailwind CSS v4** yang optimal diakses melalui desktop, tablet, maupun perangkat seluler[cite: 12].

---

## 📂 Struktur Direktori

```text
├── app/
│   ├── favicon.ico            # Ikon tab browser
│   ├── globals.css            # Konfigurasi gaya global & Tailwind CSS
│   ├── layout.tsx             # Root layout & konfigurasi font Geist
│   └── page.tsx               # Halaman utama yang menggabungkan seluruh section
├── components/
│   ├── ui/                    # Komponen dasar UI (Badge, Button)
│   ├── HeroSection.tsx        # Bagian pembuka & navigasi
│   ├── AboutSection.tsx       # Bagian profil & ringkasan keahlian
│   ├── ToolsSection.tsx       # Daftar teknologi & tools
│   ├── ProjectSection.tsx     # Carousel showcase proyek + browser mockup
│   ├── ServiceSection.tsx     # Daftar layanan yang ditawarkan
│   └── ContactSection.tsx     # Informasi kontak & formulir pesan
└── public/
    └── images/                # Aset foto profil & tangkapan layar seluruh proyek
        ├── foto-profil.jpg
        ├── project1/          # Screenshot Mini E-Commerce
        ├── project2/          # Screenshot Panel Deployment Skripsi
        ├── project3/          # Screenshot Sistem Presensi Dishub
        └── project4/          # Screenshot Panel Shared Hosting SaaS

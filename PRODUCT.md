# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Next.js (App Router) + TypeScript + Tailwind CSS v4 + Motion (`motion/react`) + Phosphor Icons (`@phosphor-icons/react`), font via `next/font/google` (Figtree + IBM Plex Mono), siap deploy ke Vercel.

## Users

- **Primary ICP (UKM B2B PKP Indonesia):** Perusahaan distribusi, manufaktur ringan, dan logistik B2B formal berstatus Pengusaha Kena Pajak (PKP) dengan omzet Rp2 miliar–Rp50 miliar/tahun (150–1.000 faktur/bulan) yang sudah menggunakan cloud ERP **Accurate Online** atau **Mekari Jurnal**.
- **Komite Pembelian & Peran:**
  - **Owner / CFO (Economic Buyer):** Mengawasi likuiditas usaha, mengejar percepatan Days Sales Outstanding (DSO), dan menekan beban administrasi keuangan.
  - **Staf Finance / AR / Pajak (End-User):** Mengelola rekonsiliasi PO–Surat Jalan–Faktur–Mutasi Bank, validasi NPWP/NITKU & XML Coretax, serta penagihan piutang harian lewat WhatsApp.
  - **Kantor Jasa Akuntansi (KJA) / Konsultan Pajak (Gatekeeper & Channel Partner):** Memastikan kepatuhan regulasi `PER-11/PJ/2025`, integritas pelaporan PPN, dan ketersediaan jejak audit SHA-256.
- **Anti-ICP (di luar fokus):** Usaha mikro (< Rp2 miliar/tahun tanpa ERP) dan korporasi besar (> Rp500 miliar/tahun pengguna SAP/Oracle).

## Product Purpose

**KasFlowAI** adalah platform orkestrasi multi-agen otonom **WhatsApp-First** untuk siklus *Invoice-to-Cash* dan kepatuhan **Coretax DJP** berbasis **Human-in-the-Loop (HITL)** yang berjalan di atas ERP eksisting (**Accurate Online** dan **Mekari Jurnal**) tanpa migrasi sistem.

Keberhasilan produk berarti membebaskan staf keuangan dari pekerjaan klerikal repetitif (pencocokan surat jalan, entri ulang ERP, validasi NITKU, dan penagihan manual), mencegah penolakan faktur pajak Coretax, dan mempercepat penagihan piutang B2B tanpa merusak hubungan klien strategis.

## Positioning

KasFlowAI bukan pengganti buku besar (*system of record*), melainkan **autonomous execution overlay lintas ERP** (Accurate Online & Mekari Jurnal) yang menyatukan empat pilar secara utuh:

1. **2-Stage Decoupled Flow:** Memisahkan gerbang pajak pra-kas (**Tahap 1: Pre-Cash 2-Way Tax Gate H-0** saat penyerahan barang) dari pelunasan kas (**Tahap 2: Post-Delivery Collection & 3-Way Cash Settlement H+1–H+45+**) sesuai realitas kredit B2B (TOP 14–60 hari).
2. **Neuro-Symbolic 3-Way Coretax Reconciler:** Ekstraksi multimodal foto/PDF via WhatsApp dengan toleransi selisih **Rp0** dan triase deterministik `PER-11/PJ/2025` (Pasal 48 Faktur Pajak Pengganti, Pasal 49 & Pasal 33 huruf b Pembatalan wajib untuk kesalahan NPWP 16-digit/NITKU, serta validasi DPP Nilai Lain 11/12 sesuai PMK 131/2024 & PMK 11/2025) yang menghasilkan `TaxInvoiceBulk.xml` tervalidasi `TaxInvoice.xsd`.
3. **Adaptive WA Collection + VIP-Client Whitelist & Draft-Only Gate:** Penagihan piutang via WhatsApp Business API resmi dengan gerbang wajib tahan-sebagai-draf untuk akun strategis/VIP agar relasi bisnis tetap terjaga.
4. **Tata Kelola Human-in-the-Loop & Privasi UU PDP:** PII Tokenization Gateway lokal pra-LLM (Pasal 35 UU PDP No. 27/2022), Zero Data Retention (ZDR), SHA-256 Audit Ledger (Pasal 46), serta **Evidence-Linked HITL UI** (tombol persetujuan terkunci hingga bukti visual diperiksa) untuk mencegah *automation bias* (*rubber-stamping*).

## Operating Context

- **Alur kerja aktual pengguna:** Transaksi B2B Indonesia bergantung pada RFQ dan negosiasi syarat kredit (TOP 14–60 hari) lewat WhatsApp; dokumen fisik (surat jalan, PO, faktur) difoto staf/supir dan dikirim ke grup WA, lalu direkonsiliasi manual ke ERP dan portal Coretax.
- **Lonjakan akhir bulan:** Beban pajak, pelaporan, dan rekonsiliasi bank melonjak tajam pada tanggal 25–31 setiap bulan (hingga 2,2×–3,04×), dengan tenggat unggah faktur pajak tanggal 15 bulan berikutnya.
- **Konektivitas sistem:** OAuth 2.0 ke Accurate Online Public REST API & Mekari Jurnal Webhook Listener (onboarding < 48 jam), WhatsApp Business API resmi (BSP), bank feed (CSV/MT940, Accurate SmartLink, dan Open Finance API pada tahap lanjut), serta impor XML Coretax Fase 1 (Wajib Pajak Sign-Off) menuju API PJAP Fase 2.
- **Lead magnet utama:** *Diagnostic Audit Sandbox 50 Faktur* — calon klien mengunggah sampel 50 faktur historis untuk memperoleh laporan diagnostik risiko Coretax dan proyeksi percepatan kas dalam 10 menit.

## Capabilities and Constraints

- **9-Tahap Mesin Status:** (1) Ingestion → (2) PII Tokenization → (3) Multimodal Extraction → (4) Arithmetic Normalization (selisih Rp0) → (5) 2-Way/3-Way Coretax Matching → (6) Adversarial Critic → (7) Confidence & Risk Gate → (8) Autonomous API / HITL Queue (target Wq ≤ 15 menit) → (9) SHA-256 Audit Ledger.
- **Hard Gates Deterministik (Wajib Tinjau Manusia):** (1) Transaksi > Rp25.000.000, (2) selisih PPN > Rp500, (3) confidence VLM < 95%, (4) Wajib Pajak Sign-Off sebelum impor XML Coretax, dan (5) VIP-Client Draft-Only Gate untuk penagihan akun strategis.
- **Anti-Automation Bias (HITL Governance):** Evidence-Linked UI (verifikasi kotak bukti visual sebelum persetujuan aktif), kasus honeypot sintetis 5%, dan Dynamic Confidence Thresholding saat puncak akhir bulan.
- **Struktur Paket Harga Terkonfirmasi (Hybrid SaaS):**
  - **Starter:** Rp950.000/bln (150 faktur, overage Rp4.500/faktur, 1 ERP + Cek Pajak Standar, SLA HITL 4 jam)
  - **Growth (Flagship):** Rp1.500.000/bln (300 faktur, overage Rp3.500/faktur, 1 ERP + WA Gateway + 3-Way Lengkap, SLA Prioritas ≤ 15 menit)
  - **Scale:** Rp2.500.000/bln (750 faktur, overage Rp2.500/faktur, Multi-ERP + Multi-NITKU + Custom API, SLA Dedikasi 5 menit)
- **Surfaces yang Dirancang:** (1) **Landing Page pemasaran** (`/` — mode Persuade) dan (2) **Web App Dashboard** (`/app` — mode Operate).
- **MVP Scope & Information Architecture (2 Surface, 4 Route Utama):**
  - `/` — Landing Page pemasaran: Hero + Floating Decision Card, 2-Stage Flow + 4 Kartu Bento True-Isometric 3D (`#produk`), Diagnostic Audit Sandbox 50 Faktur interaktif (`#sandbox`), Role Accordion & integrasi ERP (`#peran`), Paket Harga (`#harga`), Deep Forest Security Band (`#keamanan`) + FAQ + Editorial Footer.
  - `/app` — Ringkasan Arus Kas & 9-Stage Pipeline, grafik kas teralokasi, kesehatan integrasi ERP, kalender puncak Coretax, dan feed aktivitas.
  - `/app/review` — Evidence-Linked HITL Reviewer: viewer dokumen sumber (PO / Surat Jalan / Faktur / Bank) dengan bounding box tertaut dua arah, toggle masking PII, rekonsiliasi `Selisih Rp0`, dan stempel audit SHA-256 nyata (`crypto.subtle`).
  - `/app/collection` — 2 Tab terpisah: **WhatsApp VIP** (*Draft-Only Gate*, persetujuan terikat versi draf, pengiriman tersimulasi) dan **Gerbang XML Coretax** (triase Pasal 48 vs Pasal 49/33b, DPP 11/12, pratinjau XML ilustratif, Wajib Pajak Sign-Off berbasis peran demo).
  - **In-App Utility Drawers** (bukan halaman terpisah di MVP): Status Integrasi ERP (Accurate Online / Mekari Jurnal) & Jejak Audit SHA-256.
  - **Shared Client State:** Satu store in-memory lintas seluruh route `/app/*` sehingga persetujuan di `/app/review` langsung memperbarui KPI, chart, pipeline (50 item), counter sidebar, dan jejak audit.
- **Di Luar Scope MVP Frontend (Fase Pilot Y0 / Backend):** Koneksi OAuth live ke Accurate Online & Mekari Jurnal, pengiriman pesan WhatsApp BSP nyata, unggah dokumen PII asli ke server/LLM, validasi XSD resmi DJP, dan autentikasi/RBAC produksi server-side. Seluruh data di MVP menggunakan fixture sintetis berlabel **Data Simulasi Ilustratif**.

## Brand Commitments

- **Nama produk:** `KasFlowAI`
- **Karakter & tone yang diminta pengguna:** Luwes tapi profesional seperti Slack — hangat, ramah dipakai sehari-hari oleh tim operasional, namun tetap berwibawa dan meyakinkan untuk pemilik bisnis, CFO, dan konsultan pajak.
- **Referensi yang diberikan pengguna:**
  - Referensi dashboard fintech ringan dan bersih dengan sidebar putih, kartu terstruktur, dan hierarki angka yang jernih (Image #1).
  - Referensi editorial hangat & tenang dengan tipografi bersih, ruang napas lega, indikator status sistem aktif, dan watermark nama merek besar di footer (Image #2).
- **Bahasa utama produk:** Bahasa Indonesia (dengan istilah teknis pajak/akuntansi/ERP yang lazim di kalangan finance Indonesia seperti Coretax, NITKU, DSO, PO, Surat Jalan, XML, HITL).

## Evidence on Hand

- **Sumber dokumen produk:** `C:\Users\user\orca\projects\gdgoc-ipb\GDGoC IPB.docx` (Proposal Business Plan Competition Tech League GDGoC IPB University 2026/27, Tim SunibMenang — BINUS).
- **Data empiris pasar terverifikasi (boleh dikutip pada permukaan pemasaran dengan sumber):**
  - 49% nilai faktur B2B Indonesia terlambat bayar (*overdue*) dan 8% menjadi kredit macet (Atradius, 2025).
  - 78% jam kerja staf keuangan tersita pada pekerjaan klerikal manual (12–18 menit/faktur; median gaji staf keuangan/pajak Jakarta Rp5,50 juta/bulan, JobStreet & Glints 2026).
  - 48,96% keluhan ulasan ERP mobile Play Store (N = 723) berasal dari UI rumit yang menuntut admin khusus; keluhan Pajak/Coretax XML pada tutorial desktop (N = 410) mencapai 31,95%.
  - Audit 105 pemasok B2B terverifikasi IndoTrading: 100% wajib RFQ, 53,33% memakai tombol WhatsApp 1-klik, dan hanya 0,95% mencantumkan syarat kredit (TOP) terbuka.
  - 37 insiden volatilitas Coretax dalam 23 bulan (21 downtime total 306 jam, 10 update XML, 6 perubahan regulasi).
- **Batasan klaim yang WAJIB dijaga (tidak boleh difabrikasi):**
  - Seluruh metrik dampak KasFlowAI (pangkas waktu ≥ 70%, < 45 detik/faktur, akurasi ≥ 99,2%, percepatan DSO ≥ 20%, potensi bebas kas Rp12–24 juta/bulan, ROI 8×–16×) adalah **target hipotesis siap uji pilot Y0**, bukan hasil historis klien yang sudah berjalan.
  - **Belum ada testimoni klien, logo pelanggan berbayar, atau data transaksi riil.** Seluruh angka pada mockup antarmuka dan demonstrasi wajib menggunakan **data sintetis ilustratif** yang diberi label jelas (tidak boleh memalsukan testimoni atau logo klien).

## Product Principles

1. **Zero-Migration, Zero-Friction:** Bekerja sebagai lapisan orkestrasi di atas Accurate Online, Mekari Jurnal, dan WhatsApp yang sudah dipakai klien — jangan memaksa pengguna belajar ulang akuntansi inti.
2. **Trust Through Verifiable Evidence:** Setiap tindakan AI yang berdampak pada pajak atau uang harus menunjukkan bukti sumbernya (kotak bukti visual, status triase aturan, jejak audit SHA-256) sebelum manusia menekan setuju.
3. **Protect Relationships Before Speed:** Relasi bisnis B2B lebih berharga daripada penagihan otomatis mentah; akun VIP wajib melewati gerbang draf (*Draft-Only Gate*) dan komunikasi WA tetap luwes serta santun.
4. **Calm Clarity Under End-of-Month Pressure:** Staf pajak bekerja di bawah tekanan tenggat akhir bulan dan tanggal 15; antarmuka harus menenangkan, memisahkan yang aman otomatis dari yang butuh keputusan manusia, dan menghilangkan kompleksitas UI ERP konvensional.
5. **Honest Claims, Real Mechanism:** Tunjukkan cara kerja sistem (pipeline 2-tahap, triase Coretax, PII masking, HITL) secara konkret; bedakan tegas antara data riset pasar terverifikasi, target pilot, dan data simulasi.

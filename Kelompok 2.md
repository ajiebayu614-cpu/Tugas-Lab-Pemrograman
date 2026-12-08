<div align="center">

# Proyek Showcase Dashboard — Kelompok 2

**Kumpulan Aplikasi & Dashboard Web Interaktif Berbasis HTML5, Tailwind CSS, dan Vanilla JavaScript**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Kelompok 2](https://img.shields.io/badge/Kelompok-2-10B981?style=for-the-badge)](#tentang-kelompok-2)

</div>

---

## Tentang Kelompok 2

Repositori ini merupakan dokumentasi sekaligus koleksi implementasi antarmuka (*dashboard* & aplikasi web interaktif) yang dikembangkan oleh **Kelompok 2**. Setiap anggota merancang solusi digital berbasis web untuk kebutuhan bisnis dan layanan yang berbeda — mulai dari sistem antrean *barbershop* secara *real-time*, *dashboard* evaluasi CV & simulasi wawancara berbasis ATS, platform SaaS direktori fotografer, hingga sistem perencanaan pernikahan (*wedding organizer*).

### Daftar Anggota & Pembagian Dashboard

| No | Nama Anggota | NIM / NPM | Dashboard yang Dikembangkan | File Sumber |
| :-: | :--- | :---: | :--- | :--- |
| 1 | *(Isi Nama Anggota 1)* | *(NIM)* | **Kala Booking** — Live Queue & Reservasi Barbershop | [`kala-booking.html`](./dashboards/kala-booking.html) |
| 2 | *(Isi Nama Anggota 2)* | *(NIM)* | **ScoreMyCV** — ATS CV Grader & AI Mock Interview | [`scoremycv.html`](./dashboards/scoremycv.html) |
| 3 | *(Isi Nama Anggota 3)* | *(NIM)* | **LensaNusantara** — Direktori & SaaS Studio OS Fotografer | [`lensanusantara.html`](./dashboards/lensanusantara.html) |
| 4 | *(Isi Nama Anggota 4)* | *(NIM)* | **Serantau Wedding Organizer** — Planner Pernikahan Pekanbaru | [`serantau-wedding.html`](./dashboards/serantau-wedding.html) |

> **Catatan:** Silakan ubah kolom *Nama Anggota* dan *NIM / NPM* pada tabel di atas sesuai data anggota Kelompok 2.

---

## Ringkasan & Tampilan Masing-Masing Dashboard

---

### 1. Kala Booking — Monitor Live Antrean & Reservasi Barbershop

**Deskripsi Singkat:**  
**Kala Booking** (`Barber Jaya Studio`) adalah aplikasi antarmuka pelanggan berbasis *mobile-first* dengan tema gelap (*aurora glassmorphism*) untuk memantau antrean *barbershop* secara *real-time* sekaligus melakukan reservasi tanpa perlu membuat akun.

**Fitur Utama:**
- **Monitor Live Antrean Real-Time:** Menampilkan daftar kursi kapster yang sedang melayani beserta estimasi sisa waktu, serta daftar antrean yang sedang menunggu.
- **Pelacak Nomor Antrean Jarak Jauh:** Pelanggan cukup mengetikkan nomor antrean (mis. `A-04`) untuk menyorot posisi antrean mereka secara otomatis.
- **Reservasi 4 Langkah Interaktif:** Pemilihan layanan potong & perawatan, kapster favorit, jadwal tanggal & slot jam *real-time*, hingga pengisian data diri + *quick chips* catatan gaya potongan.
- **Tiket Antrean Digital & Simulasi WhatsApp:** Setelah pemesanan, sistem menerbitkan tiket antrean lengkap dengan QR Code *check-in*, simulasi notifikasi WhatsApp otomatis, serta sinkronisasi data via `localStorage`.

**Tampilan Dashboard:**

![Tampilan Kala Booking](./screenshots/kala-booking.png)

---

### 2. ScoreMyCV — Seamless Interactive Dashboard (ATS CV Grader & Mock Interview)

**Deskripsi Singkat:**  
**ScoreMyCV** adalah *dashboard* SaaS karir yang membantu pencari kerja mengevaluasi kelayakan CV terhadap sistem **ATS (Applicant Tracking System)** serta berlatih wawancara kerja dengan standar rekruter Indonesia.

**Fitur Utama:**
- **Overview & Kuota Mingguan:** Menampilkan status paket aktif (*Freemium* / *Pro*), progres kuota mingguan, 3 metrik KPI utama (Skor ATS Tertinggi, Rata-Rata Mock Interview, Total CV Dianalisis), ringkasan 4 pilar skor ATS, dan daftar aktivitas terbaru.
- **AI ATS CV Grader:** Pengguna dapat menempelkan teks CV atau mengunggah file `.txt` untuk dinilai otomatis berdasarkan 4 pilar (*Formatting*, *Keywords*, *Quantifiable Impact*, dan *Action Verbs*), lengkap dengan contoh perbaikan *Before vs After AI Bullet Rewriter*.
- **AI Mock Interview (SJT & STAR):** Simulasi kuis wawancara berbasis *Situational Judgment Test* (SJT) & metode *STAR* dengan bobot penilaian HR (`100 / 70 / 40 / 10`) serta umpan balik langsung.
- **Paket & Checkout Indonesia:** Pilihan paket *Pro* (1, 3, 12 bulan), dukungan kode promo (`MAHASISWA20` untuk diskon 20%, `LOLOSKERJA10` untuk diskon 10%), serta simulasi pembayaran via **QRIS**, **Virtual Account**, dan **E-Wallet**.

**Tampilan Dashboard:**

![Tampilan ScoreMyCV](./screenshots/scoremycv.png)

---

### 3. LensaNusantara — Direktori & Platform SaaS Fotografer Indonesia

**Deskripsi Singkat:**  
**LensaNusantara** adalah platform dua sisi bergaya editorial yang menggabungkan **Direktori Pencarian Fotografer** (Semarang, Yogyakarta, Jakarta, Bandung) dengan **Dashboard SaaS Studio OS** untuk membantu studio fotografi mengelola pesanan, tagihan, hingga pengiriman foto klien.

**Fitur Utama:**
- **Direktori Klien & Kurasi Portofolio:** Pencarian fotografer berdasarkan spesialisasi (*Wisuda*, *Wedding*, *Portrait*, *Produk*, *Event*), kota domisili, urutan tarif/rating, fitur simpan favorit, modal detail paket + *lightbox zoom*, serta formulir pendaftaran/edit studio.
- **Dashboard SaaS (Studio OS):**
  - *Ringkasan & Analitik:* KPI omzet bulanan, proyek berjalan, kunjungan profil, konversi klien, grafik omzet 6 bulan, serta kuota penyimpanan *Cloud Gallery*.
  - *Booking & Invoice Otomatis:* Manajemen status proyek 4 tahap (*Booked DP* → *Selesai Foto* → *Proses Editing* → *Siap Download*) disertai generator invoice resmi siap cetak/PDF.
  - *Client Proofing & Auto-Watermark:* Galeri pemilihan foto oleh klien yang otomatis terkunci dengan *watermark* hingga tagihan dinyatakan lunas.
- **Paket Langganan & QRIS + Mode Gelap/Terang:** Dilengkapi halaman harga langganan bulanan (*Starter*, *Pro*, *Studio*) dengan modal pembayaran QRIS ber-timer serta tombol ganti tema *Light/Dark Mode*.

**Tampilan Dashboard:**

![Tampilan LensaNusantara](./screenshots/lensanusantara.png)

---

### 4. Serantau Wedding Organizer — Platform Perencanaan Pernikahan Pekanbaru, Riau

**Deskripsi Singkat:**  
**Serantau Wedding Organizer** adalah platform *wedding planner* dan direktori vendor khusus wilayah **Pekanbaru, Riau** dengan sentuhan estetika modern dan adat Melayu Riau (nuansa *cream*, *emerald*, dan *gold* lengkap dengan ornamen Selembayung).

**Fitur Utama:**
- **Kalender Interaktif & Filter Area Pekanbaru:** Pasangan dapat mengecek ketersediaan tanggal (*Tersedia*, *Sisa 1 Slot*, *Penuh*) dan memfilter rekomendasi gedung berdasarkan 5 kawasan utama di Pekanbaru (*Sudirman*, *Panam*, *Marpoyan Damai*, *Rumbai*, *Gobah*).
- **Direktori Vendor 7 Kategori:** Mencakup *Gedung*, *MUA*, *Dekorasi*, *Catering*, *MC*, *Entertainment*, dan *Suvenir* khas Riau lengkap dengan pencarian, rating, modal detail, serta tombol pilih langsung ke rencana anggaran.
- **Pilihan Paket WO & Galeri Momen:** Tiga paket pendampingan (*Akad & Intimate*, *Serantau Harmoni*, *Mahligai Royal*) serta galeri portofolio pernikahan yang dapat difilter (*Adat Melayu Riau*, *Modern Ballroom*, *Intimate & Garden*).
- **Simulasi Budget Real-Time & Chat Admin:** *Sticky bar* & *slide-over drawer* **"Rencana Pernikahan Saya"** yang menghitung total estimasi biaya secara otomatis, fitur salin ringkasan, serta widget *live chat* interaktif dengan Admin ("Kak Maya").

**Tampilan Dashboard:**

![Tampilan Serantau Wedding Organizer](./screenshots/serantau-wedding.png)

---

## Struktur Folder Repositori

```text
kelompok-2-dashboards/
├── README.md                          # Halaman utama & preview dokumentasi di GitHub
├── dashboards/
│   ├── kala-booking.html              # Dashboard 1: Kala Booking (Barbershop)
│   ├── scoremycv.html                 # Dashboard 2: ScoreMyCV (ATS & Mock Interview)
│   ├── lensanusantara.html            # Dashboard 3: LensaNusantara (Fotografer SaaS)
│   └── serantau-wedding.html          # Dashboard 4: Serantau Wedding Organizer
└── screenshots/
    ├── kala-booking.png               # Screenshot tampilan Kala Booking
    ├── scoremycv.png                  # Screenshot tampilan ScoreMyCV
    ├── lensanusantara.png             # Screenshot tampilan LensaNusantara
    └── serantau-wedding.png           # Screenshot tampilan Serantau Wedding Organizer
```

---

## Cara Menjalankan & Upload ke GitHub

1. **Jalankan secara lokal:**  
   Buka langsung salah satu file `.html` di dalam folder [`dashboards/`](./dashboards/) menggunakan browser (Chrome / Edge / Firefox) dengan koneksi internet aktif untuk memuat Tailwind CSS, Google Fonts, dan ikon Lucide.
2. **Upload ke GitHub:**  
   Unggah seluruh isi folder ini ke repositori GitHub Anda. GitHub akan secara otomatis menampilkan isi file `README.md` ini beserta keempat gambar *screenshot* pada halaman utama repositori.
3. **Aktifkan GitHub Pages (Opsional):**  
   Masuk ke **Settings → Pages → Branch: `main` (root)** agar setiap file di folder `dashboards/` juga bisa diakses sebagai halaman web interaktif secara langsung.

---

<div align="center">
  <sub>Disusun oleh <strong>Kelompok 2</strong> • 2026</sub>
</div>

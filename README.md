<div align="center">

# Proyek Showcase Dashboard — Kelompok 2

**Dokumentasi & Koleksi Aplikasi Web Interaktif Berbasis SaaS dan Layanan Digital**

</div>

---

## Tentang Kelompok 2

Repositori ini merupakan dokumentasi sekaligus koleksi implementasi antarmuka (*dashboard* & aplikasi web interaktif) yang dikembangkan oleh **Kelompok 2**. Setiap anggota merancang solusi digital berbasis web untuk kebutuhan industri dan layanan yang berbeda — mulai dari platform aset & jasa desain *live streamer*, sistem antrean *barbershop* & CRM *real-time*, evaluasi CV ATS & simulasi wawancara, *wedding organizer* khas Pekanbaru, hingga direktori & SaaS manajemen studio fotografer.

### Daftar Anggota & Pembagian Dashboard

| No | Nama Anggota | NIM | Dashboard yang Dikembangkan | File Sumber |
| :-: | :--- | :---: | :--- | :--- |
| 1 | **Ajie Bayu Fidianto** | `12010223140002` | **PixelCast** — Platform Aset & Jasa Desain Live Streamer | [`pixelcast.html`](./dashboards/pixelcast.html) |
| 2 | **Daniswara Gita Pradana** | `12010223140025` | **Kala** — Smart Queue & Client CRM (Admin) + Halaman Antrean Pelanggan | [`kala-crm-admin.html`](./dashboards/kala-crm-admin.html)<br>[`kala-booking-pelanggan.html`](./dashboards/kala-booking-pelanggan.html) |
| 3 | **Afanda Ahmad Dzaki** | `12010223140031` | **ScoreMyCV** — ATS CV Grader & AI Mock Interview | [`scoremycv.html`](./dashboards/scoremycv.html) |
| 4 | **Angga Rizky Setiawan** | `12010223140061` | **Website Manajemen Wedding Organizer** — Dashboard Planner Pernikahan | [`serantau-wedding.html`](./dashboards/serantau-wedding.html) |
| 5 | **Muhamad Rasya Ezar R** | `12010223140070` | **LensaNusantara** — Direktori & SaaS Studio OS Fotografer | [`[lensanusantara.html](https://sites.google.com/view/lensanusantaradirektoriphotogr/full-page-embed)`]([./dashboards/lensanusantara.html](https://sites.google.com/view/lensanusantaradirektoriphotogr/full-page-embed)) |

---

## Penjelasan & Tampilan Masing-Masing Dashboard

---

### 1. Ajie Bayu Fidianto (`12010223140002`) — PixelCast (Aset & Jasa Desain Live Streamer)

**Deskripsi Singkat:**  
**PixelCast** adalah platform digital dan *dashboard* SaaS bertema gelap (*dark indigo-pink*) bagi *live streamer* TikTok Live, YouTube, dan OBS untuk mengunduh aset visual/audio siap pakai serta memesan jasa desain *overlay* atau *editing* klip kustom.

**Fitur Utama:**
- **Landing Page & Pratinjau Live 9:16:** Dilengkapi simulasi layar ponsel *live stream* interaktif, pilihan paket langganan (*Starter* Gratis, *Creator Pro* Rp45.000/bulan, dan *Demo Tester Pass* Rp1.000), serta katalog aset dengan filter kategori (*Overlay 9:16*, *OBS Scene*, *Sound Alert*).
- **Akses Multi-Role & Mode Demo:** Mendukung login/registrasi manual maupun *Masuk Cepat* sebagai *Akun Kreator Gratis*, *Kreator Pro*, dan *Admin*.
- **Checkout QRIS & Aktivasi Otomatis:** Modal pembayaran QRIS lengkap dengan *countdown timer*, cek status otomatis, dan tombol simulasi bayar berhasil yang langsung membuka aset Pro, kode lisensi, serta kuota jasa kustom.
- **Dashboard Kreator & Admin:** Kreator dapat mengunduh aset, memesan jasa kustom memakai kuota, dan memantau riwayat transaksi. Admin dapat mengelola CRUD katalog aset, memperbarui status pesanan jasa + tautan hasil, serta memantau transaksi QRIS.

**Tampilan Dashboard:**

![Tampilan Dashboard PixelCast](./screenshots/pixelcast.png)

---

### 2. Daniswara Gita Pradana (`12010223140025`) — Kala (Smart Queue & Client CRM + Halaman Antrean Pelanggan)

**Deskripsi Singkat:**  
**Kala** (`Barber Jaya Studio`) adalah sistem manajemen antrean *barbershop* dua sisi bergaya *dark aurora glassmorphism* yang tersinkronisasi secara *real-time* melalui `localStorage`, terdiri dari **Dashboard Admin (Smart Queue & Client CRM)** dan **Halaman Antrean Pelanggan (Kala Booking)**.

**Fitur Utama — Dashboard Admin (`Smart Queue & Client CRM`):**
- **Antrean Hari Ini & KPI Real-Time:** Memantau 4 metrik utama (Total Antrean, Estimasi Omzet, Rata-Rata Tunggu, Pelanggan Retensi), filter status/kapster, input pelanggan *walk-in*, serta tombol *Panggil (Kirim WA)* dan *Selesai*.
- **Database Pelanggan (Mini-CRM):** Pencarian pelanggan, filter pelanggan yang sudah >30 hari tidak berkunjung atau pelanggan setia (5+ kunjungan), kartu catatan gaya potongan, serta pengiriman pengingat retensi WhatsApp.
- **Simulasi Link Booking, Otomasi WA & Laporan:** Pratinjau ponsel tautan `kala.id/barber-jaya`, pengaturan *toggle* otomasi pesan WA (H-1 jam, giliran tiba, retensi 30 hari, ulasan), editor template pesan, serta grafik performa kapster & layanan terlaris.
- **Paket & Langganan SaaS:** Pilihan paket *Starter UMKM* (Gratis), *Pro Growth* (Rp99.000/bln), dan *Business Multi-Cabang* (Rp249.000/bln) dengan *toggle* bulanan/tahunan (hemat 20%) dan modal *checkout* QRIS/VA.

**Fitur Utama — Halaman Pelanggan (`Kala Booking`):**
- **Monitor Live Antrean & Pelacak Jarak Jauh:** Menampilkan kursi kapster yang sedang melayani beserta sisa waktu, daftar antrean menunggu, dan kolom pelacak nomor antrean (mis. `A-04`).
- **Reservasi 4 Langkah Tanpa Akun:** Pemilihan layanan, kapster favorit, tanggal & slot jam *real-time*, hingga input data diri + *quick chips* catatan gaya potongan.
- **Tiket Digital & Simulasi WA:** Menerbitkan tiket nomor antrean lengkap dengan QR Code *check-in*, simulasi notifikasi WhatsApp masuk, serta sinkronisasi otomatis ke dashboard admin.

**Tampilan Dashboard Admin (Smart Queue & Client CRM):**

![Tampilan Kala Smart Queue & Client CRM](./screenshots/kala-crm-admin.png)

**Tampilan Halaman Pelanggan (Kala Booking):**

![Tampilan Kala Booking Pelanggan](./screenshots/kala-booking-pelanggan.png)

---

### 3. Afanda Ahmad Dzaki (`12010223140031`) — ScoreMyCV (ATS CV Grader & AI Mock Interview)

**Deskripsi Singkat:**  
**ScoreMyCV** adalah *dashboard* SaaS karir interaktif yang membantu pencari kerja mengevaluasi kelayakan CV terhadap sistem **ATS (Applicant Tracking System)** sekaligus berlatih wawancara kerja berbasis standar rekruter Indonesia.

**Fitur Utama:**
- **Overview & Kuota Mingguan:** Menampilkan status paket aktif (*Freemium* / *Pro*), progres kuota mingguan, 3 KPI utama (Skor ATS Tertinggi, Rata-Rata Mock Interview, Total CV Dianalisis), ringkasan 4 pilar ATS, dan daftar aktivitas terbaru.
- **AI ATS CV Grader:** Pengguna dapat menempelkan teks CV atau mengunggah file `.txt` untuk dinilai otomatis berdasarkan 4 pilar (*Formatting*, *Keywords*, *Quantifiable Impact*, dan *Action Verbs*), dilengkapi contoh perbaikan *Before vs After AI Bullet Rewriter*.
- **AI Mock Interview (SJT & STAR):** Simulasi kuis wawancara metode *Situational Judgment Test* (SJT) dan *STAR* dengan bobot penilaian HR (`100 / 70 / 40 / 10`) serta umpan balik langsung di setiap soal.
- **Paket & Checkout Indonesia:** Pilihan paket *Pro* (1, 3, dan 12 bulan), dukungan kode promo (`MAHASISWA20` diskon 20%, `LOLOSKERJA10` diskon 10%), serta simulasi pembayaran **QRIS**, **Virtual Account BCA**, dan **E-Wallet**.

**Tampilan Dashboard:**

![Tampilan Dashboard ScoreMyCV](./screenshots/scoremycv.png)

---

### 4. Angga Rizky Setiawan (`12010223140061`) — Website Manajemen Wedding Organizer 

**Deskripsi Singkat:**  
**Website Manajemen Wedding Organizer** adalah platform *wedding planner* dan direktori vendor khusus untuk mencatat setiap agenda internal dan appointment kepada para klien, sehingga tidak terjadi kesalahan human error dan menjadi dashboard terpadu dalam pengelolaan bisnis wedding organizer.

**Fitur Utama:**
- **Kalender Interaktif & Filter Area Pekanbaru:** Pasangan dapat mengecek status ketersediaan tanggal (*Tersedia*, *Sisa 1 Slot*, *Penuh*) dan memfilter gedung berdasarkan 5 kawasan utama (*Sudirman*, *Panam*, *Marpoyan Damai*, *Rumbai*, *Gobah*).
- **Direktori Vendor 7 Kategori:** Mencakup *Gedung*, *MUA*, *Dekorasi*, *Catering*, *MC*, *Entertainment*, dan *Suvenir* khas Riau lengkap dengan pencarian, rating, modal detail, serta tombol pilih langsung ke rencana anggaran.
- **Pilihan Paket WO & Galeri Momen:** Tiga paket pendampingan (*Akad & Intimate*, *Serantau Harmoni*, *Mahligai Royal*) serta galeri portofolio pernikahan yang dapat difilter (*Adat Melayu Riau*, *Modern Ballroom*, *Intimate & Garden*).
- **Simulasi Budget Real-Time & Live Chat Admin:** *Sticky bar* dan *slide-over drawer* **"Rencana Pernikahan Saya"** untuk menghitung estimasi biaya otomatis, salin ringkasan, serta widget *live chat* interaktif dengan Admin ("Kak Maya").

**Tampilan Dashboard:**

![Tampilan Serantau Wedding Organizer](./screenshots/serantau-wedding.png)

---

### 5. Muhamad Rasya Ezar R (`12010223140070`) — LensaNusantara (Direktori & Platform SaaS Fotografer)

**Deskripsi Singkat:**  
**LensaNusantara** adalah platform dua sisi bergaya editorial (mendukung *Light/Dark Mode*) yang menggabungkan **Direktori Pencarian Fotografer** lintas kota dengan **Dashboard SaaS Studio OS** untuk pengelolaan bisnis fotografi secara menyeluruh.

**Fitur Utama:**
- **Direktori Klien & Kurasi Portofolio:** Pencarian fotografer berdasarkan 5 spesialisasi (*Wisuda*, *Wedding*, *Portrait*, *Produk*, *Event*), kota domisili (*Semarang*, *Yogyakarta*, *Jakarta*, *Bandung*), urutan rating/tarif, simpan favorit, modal detail + *lightbox zoom*, serta form pendaftaran/edit studio.
- **Dashboard SaaS (Studio OS):**
  - *Ringkasan & Analitik:* KPI omzet bulanan, proyek berjalan, kunjungan profil, konversi klien, grafik omzet 6 bulan, jadwal terdekat, dan kuota penyimpanan *Cloud Gallery*.
  - *Booking & Invoice Otomatis:* Manajemen proyek 4 tahap (*Booked DP* → *Selesai Foto* → *Proses Editing* → *Siap Download*) disertai generator invoice resmi siap cetak/PDF.
  - *Client Proofing & Auto-Watermark:* Galeri pemilihan foto oleh klien yang otomatis terkunci dengan *watermark* hingga tagihan dinyatakan lunas.
- **Paket Langganan & Checkout QRIS:** Halaman harga langganan bulanan (*Starter* Rp25.000, *Pro* Rp99.000, *Studio* Rp249.000) lengkap dengan modal pembayaran QRIS ber-timer.

**Tampilan Dashboard:**

![Tampilan LensaNusantara](./screenshots/lensanusantara.png)

---

## Struktur Folder Repositori

```text
kelompok-2-dashboards/
├── README.md                              # Halaman utama & preview dokumentasi di GitHub
├── dashboards/
│   ├── pixelcast.html                     # Ajie Bayu Fidianto (dari: index.html)
│   ├── kala-crm-admin.html                # Daniswara Gita Pradana (dari: kala_smart_queue_client_crm before sp.html)
│   ├── kala-booking-pelanggan.html        # Daniswara Gita Pradana (dari: kala_booking_halaman_antrean_pelanggan (1).html)
│   ├── scoremycv.html                     # Afanda Ahmad Dzaki (dari: scoremycv_interactive_dashboard.html)
│   ├── serantau-wedding.html              # Angga Rizky Setiawan (dari: serantau_wedding_organizer_pekanbaru.html)
│   └── lensanusantara.html                # Muhamad Rasya Ezar R (dari: lensanusantara_direktori_photographer_saas.html)
└── screenshots/
    ├── pixelcast.png                      # Screenshot tampilan PixelCast
    ├── kala-crm-admin.png                 # Screenshot tampilan Kala Smart Queue & Client CRM
    ├── kala-booking-pelanggan.png         # Screenshot tampilan Kala Booking (Pelanggan)
    ├── scoremycv.png                      # Screenshot tampilan ScoreMyCV
    ├── serantau-wedding.png               # Screenshot tampilan Serantau Wedding Organizer
    └── lensanusantara.png                 # Screenshot tampilan LensaNusantara

# GasBayar — Aplikasi Web Pembayaran Tagihan Multi-Layanan & Pengisian Pulsa

**GasBayar** adalah aplikasi web frontend (*client-side Single Page Application*) yang mensimulasikan proses pembayaran berbagai tagihan rutin masyarakat Indonesia, cicilan biaya kuliah/SPP, serta pengisian pulsa dan paket data tanpa backend server nyata.

Aplikasi ini dirancang dengan fokus optimasi **tampilan Desktop** (*sidebar navigation* tetap dan *layout grid* modern), namun tetap sepenuhnya responsif di perangkat tablet maupun mobile. Seluruh data transaksi, saldo simulasi, status tagihan, akun simulasi, dan preferensi tema tersimpan secara otomatis di **`localStorage`** browser.

---

## Link Demo & Video Tutorial

- **Live Demo (GitHub Pages):** [https://srimashtufah.github.io/GasBayar/](https://srimashtufah.github.io/GasBayar/)
- **Repositori GitHub:** [https://github.com/srimashtufah/GasBayar](https://github.com/srimashtufah/GasBayar)
- **Video Tutorial (YouTube, maks. 5 menit):** *(Tambahkan link video YouTube Anda di sini)*

---

## Identitas Pembuat

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Sri Mashtufah Anjani |
| **NIM** | 231011401951 *(NIM Ganjil — Fokus Tampilan Desktop)* |
| **Program Studi** | Teknik Informatika |
| **Universitas** | Universitas Pamulang |

---

## Cara Menjalankan Aplikasi

Aplikasi ini berjalan 100% di sisi klien (*client-side*) tanpa memerlukan server, database, atau proses instalasi (*build tool*):

1. Unduh atau *clone* repositori ini, atau buka langsung melalui link **Live Demo** di atas.
2. Untuk menjalankan secara lokal, cukup buka file **`index.html`** langsung di browser modern (Google Chrome, Microsoft Edge, atau Mozilla Firefox).
3. Pastikan perangkat terhubung ke internet agar library CDN (Tailwind CSS, Font Awesome, QRCode.js, jsPDF, Chart.js, dan Google Fonts) termuat dengan sempurna.

### Struktur Proyek

Seluruh kode (*HTML5, CSS3, dan Vanilla JavaScript* yang terorganisir dalam tiga bagian logika: data simulasi, utilitas, dan logika aplikasi) digabungkan secara rapi di dalam satu file `index.html` agar ringan dan langsung kompatibel dengan GitHub Pages:

```text
GasBayar/
├── index.html          # Aplikasi SPA lengkap (HTML + Custom CSS + Data, Utils & App JS)
├── README.md           # Dokumentasi proyek
└── Dokumentasi/        # Folder penyimpanan screenshot Desktop 
```

---

## Daftar Fitur yang Diimplementasikan

### 1. Halaman / Section Utama (SPA Navigation)
1. **Dashboard / Beranda** — Ringkasan saldo simulasi awal Rp 5.000.000 (otomatis terpotong saat bayar), fitur **Isi Saldo Simulasi** instan/custom, total transaksi & pengeluaran, promo banner, tombol akses cepat 6 kategori layanan, dan daftar aktivitas transaksi terakhir.
2. **Bayar Tagihan Umum** — Mendukung 4 kategori: **Listrik PLN**, **PDAM**, **Internet & TV**, dan **Seminar/Event**. Dilengkapi validasi *real-time* & *on-submit* (8–12 digit angka, khusus Seminar *alphanumeric* 8–16 karakter), simulasi *loading state*, rincian tagihan pokok + denda + admin + jatuh tempo, serta *quick-fill* data uji cepat.
3. **Biaya Kuliah / SPP (Fitur Unggulan)** — Memiliki 2 mode pencarian:
   - **Cek via NIM (12 digit angka):** Menampilkan 6–8 item cicilan satu semester dalam bentuk tabel interaktif dengan *checkbox multi-select*, tombol **Pilih Semua Belum Lunas**, perhitungan total otomatis, serta status Lunas/Belum Lunas.
   - **Cek via No. / Kode Tagihan:** Menampilkan detail tagihan sesuai format `Kode Tagihan | Deskripsi | Semester | Status` (contoh: `986248962486438 | Tagihan UTS | Semester 20252 | Belum Lunas`).
4. **Isi Pulsa & Paket Data** — Grid 6 provider (**Telkomsel, XL Axiata, Indosat Ooredoo, Tri, Smartfren, Axis**), validasi nomor HP (`08xx`, 10–13 digit) dengan **deteksi provider otomatis berdasarkan prefix**, pilihan nominal Rp10.000–Rp200.000, **nominal custom** (Rp5.000–Rp1.000.000 kelipatan Rp1.000), pilihan **Paket Data Internet**, serta *sticky preview* pesanan sebelum bayar.
5. **Riwayat Transaksi** — Tabel histori lengkap tersimpan di `localStorage`, ringkasan statistik pengeluaran, **grafik distribusi pengeluaran per kategori (`Chart.js`)**, pencarian teks, filter kategori & metode pembayaran, buka ulang struk, dan tombol **Hapus Riwayat**.

### 2. Alur Pembayaran & Bukti Transaksi
- **3 Metode Pembayaran Wajib:**
  - **Virtual Account:** Pilihan bank (BCA, BNI, Mandiri, BRI) dengan nomor VA unik otomatis, tombol salin, dan panduan transfer per bank.
  - **QRIS:** Generate QR Code simulasi nyata menggunakan **`qrcode.js`** lengkap dengan ***countdown timer* 5 menit** dan tombol buat ulang QR jika waktu habis.
  - **Teller / Kasir:** Generate kode pembayaran unik (`GBCS-XXXX-XXXX-XXXX`), tombol salin, dan daftar lokasi gerai/kantor mitra.
- **Konfirmasi & Struk Pembayaran:** Simulasi *loading state* saat memproses pembayaran, notifikasi *toast*, modal bukti transaksi/struk yang bisa dicetak langsung (**`window.print()`** dengan `@media print` khusus struk) maupun diunduh sebagai file **PDF (`jsPDF`)**.

### 3. Fitur Nilai Tambah & Penanganan *Edge Cases*
- **Dark / Light Mode Toggle** (tersimpan di `localStorage` dan otomatis menyesuaikan warna grafik `Chart.js`).
- **Halaman Profil & Fake Login** (identitas pembayar otomatis tampil di struk, dilengkapi tombol **Reset Semua Data Demo**).
- **Halaman Bantuan / FAQ & Referensi Data Uji**.
- **Aksesibilitas:** Semantic HTML, atribut ARIA pada navigasi & modal, serta dukungan tombol `Esc` untuk menutup modal.
- **Penanganan *Edge Cases*:** NIM tidak terdaftar, nomor pelanggan tidak ditemukan, pencegahan pembayaran ulang pada tagihan/cicilan yang sudah **Lunas**, validasi format & prefix nomor HP, peringatan jika klik bayar tanpa memilih metode pembayaran, QRIS kedaluwarsa, saldo simulasi tidak cukup, serta konfirmasi sebelum menghapus riwayat.

---

## Data Simulasi (Dummy) untuk Pengujian

| Kategori | Nomor / Kode Uji | Keterangan |
| :--- | :--- | :--- |
| **Listrik PLN** | `512345678901` – `512345678905` | Belum Lunas (termasuk variasi denda & daya) |
| **Listrik PLN (Lunas)** | `512345678906` | Contoh status **Sudah Lunas** (*edge case*) |
| **PDAM** | `1002345678`, `1002345679`, `1002345680` | Belum Lunas (`1002345681` = Sudah Lunas) |
| **Internet & TV** | `122400889901` – `122400889904` | IndiHome, Biznet, MyRepublic, First Media |
| **Seminar / Event** | `SEM2026WEB01`, `CONF2026AI99`, `WKSPUIUX2026` | Kode *Alphanumeric* |
| **SPP (NIM 12 Digit)** | `231011400001`, `231011400002`, `231011400003` | Masing-masing 6–8 cicilan per semester |
| **SPP (Kode Tagihan)** | `986248962486438`, `986248962486439` | Belum Lunas (`986248962486440` = Sudah Lunas) |
| **Pulsa & Paket Data** | `0812...`, `0817...`, `0857...`, `0896...`, `0881...`, `0838...` | 10–13 digit, auto-detect 6 provider |

---

## Teknologi yang Digunakan

- **Core:** HTML5, CSS3 (Flexbox, Grid, Custom Properties, `@media print`), Vanilla JavaScript (ES6+)
- **Styling & Ikon:** Tailwind CSS (CDN), Font Awesome 6 (CDN), Google Fonts (*Plus Jakarta Sans*)
- **Library Pendukung:** `qrcode.js` (QRIS), `jsPDF` (Export Struk PDF), `Chart.js` (Grafik Pengeluaran)
- **Penyimpanan:** Web Storage API (`localStorage`)

---

## Screenshot Tampilan

### Tampilan Desktop
![Tampilan Desktop GasBayar](docs/desktop.png)

### Tampilan Mobile (Responsif)
![Tampilan Mobile GasBayar](docs/mobile.png)

---

> **Catatan:** Seluruh transaksi, saldo, kode Virtual Account, QRIS, dan kode pembayaran kasir pada aplikasi ini bersifat **simulasi murni** untuk keperluan pembelajaran *Frontend Web Development* dan tidak melibatkan transaksi keuangan nyata.

# Integrated Line Clearance Monitoring (Andon Digital — Kode C23)

Prototipe aplikasi web responsif berbasis **Single-File HTML** (`index.html`: HTML5, Tailwind CSS via CDN, Chart.js via CDN, dan Vanilla JavaScript dengan penyimpanan `localStorage`) untuk pemantauan proses *Line Clearance* pada lini **Mesin Produksi**.

> **Catatan Kepatuhan:** Aplikasi ini berfungsi sebagai alat bantu komunikasi dan pencatatan waktu, **bukan** pengganti pemeriksaan fisik maupun persetujuan *Batch Record* sesuai standar CPOB.

## Fitur Utama (KF-01 s/d KF-07)
- **KF-01 — Autentikasi & Peran Pengguna:** Role switcher untuk 4 peran (`Operator`, `Supervisor`, `QA`, `Engineering / Admin`). Akun `Supervisor`, `QA`, dan `Engineering / Admin` dilindungi password simulasi (dapat diubah di objek `CONFIG.ROLES` pada `index.html`).
- **Tampilan 1 — Terminal Andon Operator (KF-02 & KF-04):** Pilihan pos mesin, inisial operator, shift, nomor batch, jenis proses (`A2` / `A1`), opsi Disposisi QA, tombol besar **One-Tap Andon Call**, pencegahan panggilan ganda, timer berjalan, dan pengingat CPOB.
- **Tampilan 2 — Dashboard Monitoring Terpusat (KF-03, KF-05, KF-06):** 4 kartu KPI real-time, kartu status warna kontras tinggi (`WAITING`, `ON PROCESS`, `COMPLETED`, `IDLE`), **Mode Display TV**, antrean **FIFO Queue**, peringatan visual berkedip **SLA Alert (> 3 menit)**, dan notifikasi audio via Web Audio API.
- **Tampilan 3 — Rekap Log Waktu, Analitik & Benchmark C23 (KF-07):** Kalkulasi otomatis `WT_R`, `W_P`, `W_T`, grafik perbandingan benchmark terhadap Standar C23 (`20` menit) dengan fallback Canvas offline, Audit Trail, filter/pencarian, Export CSV (Excel), dan tombol Load Simulasi 20 siklus (`TO-BE` / `AS-IS`).
- **Sinkronisasi Antar Tab:** Menggunakan `localStorage` + event `window.addEventListener('storage', ...)` sehingga tab `Operator` dan tab `Supervisor` di browser/perangkat yang sama tersinkron secara real-time.

## Kustomisasi
Seluruh konfigurasi utama (`CONFIG`) berada di bagian atas tag `<script>` di dalam `index.html`:
- Daftar pos mesin (`STATIONS`) dan shift (`SHIFTS`)
- Target SLA respons (`SLA_RESPONSE_MINUTES`) dan standar C23 (`STANDARD_C23_MINUTES`)
- Password simulasi dan hak akses peran (`ROLES`)
- Data benchmark dan dataset 20 siklus (`BENCHMARK`, `DUMMY_TO_BE_PAIRS`, `DUMMY_AS_IS_PAIRS`)

## Catatan Penyimpanan & Keamanan Prototipe
- Data transaksi disimpan lokal di `localStorage` masing-masing browser (belum menggunakan database cloud lintas perangkat).
- Pengecekan password peran dilakukan di sisi klien untuk keperluan simulasi/demo.

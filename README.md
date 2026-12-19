# [Nama Proyek / Workshop Invoice App]

Aplikasi web satu halaman (*single-file*) untuk pencatatan transaksi, invoice, dan cetak struk bengkel serta servis elektronik ringan, dirancang agar nyaman dipakai di PC desktop maupun Android.

## Fitur Utama
- **Manajemen Invoice:** Input item jasa/sparepart, kontrol pajak manual, dan ringkasan total.
- **Cetak Struk Termurah/Harian:** Format cetak hitam-putih thermal **80mm** dan opsi ukuran lain.
- **Tema:** Dukungan *dark mode* dan *light mode*.
- **Penyimpanan:** [Sebutkan mekanisme penyimpanan, mis. `localStorage` / ekspor JSON / sinkronisasi sheet].

## Cara Menjalankan
1. *Clone* atau unduh repositori ini.
2. Buka `index.html` langsung di browser, atau aktifkan **GitHub Pages** pada *branch* utama.

## CI / Workflow (GitHub Actions)
- Jika menggunakan *artifact* pada workflow `.github/workflows/*.yml`, pastikan versi `actions/upload-artifact` dan `actions/download-artifact` sudah memakai rilis yang kompatibel dengan runtime runner terbaru agar tidak memicu *warning* deprecasi Node.js.

## Catatan & Batasan
- [Cantumkan catatan backup data, browser yang diuji, atau batasan versi].

## Lisensi
[MIT / Private / Lisensi Anda]
by:nw_project 

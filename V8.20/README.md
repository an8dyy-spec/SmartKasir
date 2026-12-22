# SmartKasir V8.20 — Smart CRM
Tanggal: 22 Desember 2026 WIB. Basis: V8.19 teruji oleh pengguna.

## Perubahan
- Menu Smart CRM pada menu utama, setelah login PIN yang sama.
- Enam indikator dari data pelanggan dan riwayat transaksi: total pelanggan, pelanggan baru bulan ini (transaksi pertama bulan ini, WIB), loyal, VIP, tidak aktif 90+ hari dan perlu follow-up.
- Filter nama/HP/alamat, segmentasi, jarak transaksi (30/60/90/180 hari), nama barang, sortir, pagination 25 pelanggan.
- Profil: nilai rata-rata nota, rata-rata jarak antar transaksi dan 20 nota terakhir beserta barang/status.
- Pengaturan tersimpan di D1: batas loyal (default 3 transaksi), VIP (default Rp2 juta nilai nota), mulai follow-up (default 90 hari), jeda follow-up (default 30 hari), template WhatsApp dengan {nama} dan {barang}.
- WhatsApp manual satu klik untuk pelanggan yang memenuhi jadwal; admin harus menandai sudah menghubungi secara manual setelah pesan terkirim. Tidak ada pengiriman otomatis, API WhatsApp, atau klaim/pembuatan voucher otomatis.
- Opt-out promo tersimpan dan dihormati pada dashboard. Tidak mengubah komunikasi transaksional lain.
- Jumlah transaksi dan total nilai nota mencakup semua status pembayaran; bukan kas masuk atau laba. Dashboard mencakup pelanggan di tabel customer; transaksi dipasangkan berdasarkan hp_norm.

## Database
Migrasi aditif, otomatis pada akses CRM: customer.crm_contacted dan customer.crm_optout (default 0). Pengaturan memakai tabel pengaturan yang sudah ada. Tidak ada perubahan pada aturan transaksi, voucher V8.19, website, maupun aplikasi Android. Cadangkan D1 sebelum deploy.

## Instalasi / uji
1. Cadangkan versi Worker aktif dan database D1.
2. Gunakan V8.20/worker-kasir-v8.20.txt sebagai source Cloudflare Worker (binding/secret yang sama dengan V8.19).
3. Deploy ke lingkungan uji apabila tersedia, masuk dengan PIN, buka Menu > Smart CRM.
4. Coba filter, profil, simpan pengaturan, dan follow-up pada pelanggan uji. Pastikan data asli tidak diubah saat pengujian.
5. Uji voucher website, pembayaran, cetak label, pickup, dan alur transaksi V8.19 sebelum mengganti produksi.

## Verifikasi pengembangan
- Node syntax check Worker dan JavaScript hasil render: lulus.
- Uji lokal SQLite dengan data simulasi: agregasi, filter, profil, pengaturan, migrasi kolom, cooldown dan opt-out lulus.
- Uji visual browser tidak dapat dijalankan karena executable Chromium tidak tersedia pada lingkungan ini. Belum diuji langsung pada Cloudflare/D1 produksi.

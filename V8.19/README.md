# SmartKasir V8.19

20 Desember 2026 · Sambabylaundry

## Perubahan di Transaksi Baru

- Masukkan nomor HP untuk melihat semua klaim website yang masih aktif, berlaku, punya kuota total dan harian, serta sesuai aturan pelanggan baru dan sekali pakai.
- Voucher yang belum memenuhi minimum subtotal tampil dengan syarat minimum dan belum bisa dipilih.
- Pilihan otomatis mengikuti potongan terbesar setelah batas maksimum diskon. Jika nilainya sama, klaim terbaru didahulukan.
- Klik voucher untuk memilih manual, **Tanpa voucher** untuk melewati, atau **Pilih otomatis** untuk kembali. Kode juga dapat diketik langsung.
- Mengubah nomor HP menghapus pilihan dan mengabaikan respons pencarian lama. Saat menyimpan, server memeriksa ulang pilihan website. Jika pilihan berubah, tekan **Cek** dan periksa total.
- Aturan diskon member dan partner tetap berlaku. Hanya voucher yang digunakan yang dihapus dari daftar klaim. Edit transaksi tetap memakai kode tersimpan.

## Pemasangan

Gunakan isi lengkap worker-kasir-v8.19.txt pada Worker kasir dengan binding dan pengaturan V8.18 yang sama. Tidak perlu migrasi tabel. File V8.18 tetap tersedia di direktori utama. Halaman klaim website tetap menggunakan /api/klaim.

## Pemeriksaan sebelum digunakan

Coba dua voucher dengan nominal berbeda pada transaksi uji. Ubah subtotal, pilih manual, lalu ganti nomor HP. Pastikan kode lama hilang. Cek kembali total sebelum menyimpan. Verifikasi pada perangkat kasir setelah pemasangan.

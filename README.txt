POS Warung — prototipe offline-first

CARA MENJALANKAN
1. Ekstrak ZIP.
2. Untuk uji komputer: buka folder melalui server lokal (mis. VS Code + Live Server) atau jalankan `python -m http.server 8000`, lalu buka http://localhost:8000.
3. Untuk kamera HP: unggah tiga file/folder ini ke repository GitHub dan aktifkan Settings > Pages > Deploy from branch, atau deploy folder ke Netlify. Buka URL HTTPS dari HP, pilih Buka kamera, lalu izinkan kamera.
4. Saat pertama kali membuka, internet diperlukan untuk memuat library html5-qrcode dari CDN. Setelah aset halaman tersimpan oleh service worker, transaksi/produk tetap dapat digunakan offline. Pemindai kamera memerlukan library sudah berhasil dimuat setidaknya sekali.
5. Gunakan menu Data & Backup untuk menyimpan JSON sebelum pindah perangkat. Pulihkan JSON di perangkat baru.

CATATAN
- Data disimpan di localStorage browser pada perangkat yang sedang digunakan; bukan database cloud dan tidak sinkron antarperangkat.
- QRIS di prototipe ini hanya mencatat metode pembayaran QRIS. Belum terhubung ke payment gateway atau verifikasi pembayaran.
- Cetak menggunakan dialog cetak browser. Printer thermal Bluetooth bergantung pada dukungan browser/driver; berbagi struk memakai Web Share atau salin teks ke WhatsApp.
- Laba pada laporan adalah estimasi laba kotor: (harga jual - harga beli) x kuantitas, belum memperhitungkan biaya operasional, pajak, retur, atau biaya QRIS.
- Untuk penggunaan produksi: tambah autentikasi, database server/sinkronisasi, validasi audit, dan backup terenkripsi.

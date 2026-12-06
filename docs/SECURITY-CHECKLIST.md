# SMR-ONE — Checklist Keamanan Sebelum Produksi

Dokumen ini adalah daftar verifikasi operasional. Item tidak boleh dianggap lulus hanya karena source code tersedia.

## Database dan migrasi
- [ ] Buat backup Google Spreadsheet privat sebelum deployment.
- [ ] Pastikan Script Property `SMR_SPREADSHEET_ID` menunjuk ke spreadsheet yang benar.
- [ ] Jalankan `initializeSmrDatabase()`; pastikan fungsi selesai tanpa error header.
- [ ] Pastikan sheet USERS, RESIDENTS, dan AUDIT_LOG berisi data lama utuh.
- [ ] Pastikan kolom `session_version` ditambahkan di akhir USERS bila belum ada.
- [ ] Pastikan spreadsheet tidak dibagikan publik.

## Autentikasi dan sesi
- [ ] Login benar dengan kredensial valid.
- [ ] Login salah ditolak dan percobaan berulang dibatasi.
- [ ] Akun INACTIVE tidak dapat login.
- [ ] Password sementara wajib diganti sebelum fungsi lain digunakan.
- [ ] Setelah ganti password, sesi lain harus ditolak.
- [ ] Setelah reset password, semua sesi warga lama harus ditolak.
- [ ] Setelah akun dinonaktifkan lalu diaktifkan kembali, token sesi sebelumnya tetap ditolak.
- [ ] Logout menghapus sesi yang sedang digunakan.

## Isolasi dan otorisasi
- [ ] WARGA tidak dapat memanggil fungsi admin dengan token sendiri.
- [ ] WARGA tidak dapat membaca atau mengubah resident_id/kavling lain.
- [ ] Tidak ada registrasi publik.
- [ ] Satu kavling tidak dapat dibuat dua kali.
- [ ] Username duplikat ditolak.
- [ ] Password hash dan salt tidak pernah dikirim ke browser.

## Deployment Apps Script
- [ ] Deploy Web App dengan Execute as: Me dan akses sesuai kebijakan organisasi.
- [ ] Pastikan URL pada `app.html` menunjuk ke deployment aktif.
- [ ] Uji login dari browser incognito dan perangkat mobile.
- [ ] Periksa Apps Script Executions dan audit log setelah pengujian.
- [ ] Rotasi kredensial bootstrap dan jangan menyimpannya di GitHub.

## Batasan yang masih belum selesai
- Modul tagihan, pembayaran, verifikasi, pemasukan/pengeluaran, laporan, ADMIN_KEUANGAN, WhatsApp gateway, dan API Android belum dianggap tersedia sampai diimplementasikan dan diuji secara terpisah.
- CacheService dapat menghapus cache sebelum TTL; pengguna mungkin perlu login kembali. Sesi tidak boleh diperlakukan sebagai penyimpanan permanen.
- Deployment `Anyone` membuat endpoint login dapat diakses publik. Rate limiting berbasis CacheService bukan perlindungan anti-abuse tingkat produksi; pertimbangkan kontrol tambahan sebelum penggunaan luas.

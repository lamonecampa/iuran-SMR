# SMR-ONE / SIM-MOBILE — Spesifikasi Terpadu

Dokumen ini menggabungkan kebutuhan portal web SMR-ONE, aplikasi Android SIM-MOBILE, administrasi iuran, keuangan, pembayaran transfer, dan notifikasi WhatsApp. Dokumen ini adalah spesifikasi implementasi, bukan klaim bahwa seluruh modul sudah tersedia di produksi.

## 1. Prinsip arsitektur
- Satu sistem dan satu sumber data: Google Sheets privat yang sudah dipakai SMR-ONE.
- Backend: Google Apps Script Web App. Portal web tetap berjalan melalui HTML Service; Android memakai endpoint JSON melalui doPost(e).
- Android: Kotlin + Jetpack Compose, MVVM, Repository Pattern, HTTPS.
- GitHub menyimpan source code dan dokumentasi. Jangan simpan credential, token gateway, password, atau data pribadi warga.
- Jangan membuat database warga/keuangan kedua. Jangan merusak sheet, kolom, autentikasi, dan data lama.
- Sebelum mengubah backend, audit file dan fungsi yang benar-benar ada. README saat ini menyatakan implementasi awal hanya mencakup autentikasi dasar; jangan menganggap modul lanjutan sudah tersedia.

## 2. Peran dan otorisasi
- SUPER_ADMIN: satu akun utama, kendali penuh dan konfigurasi sistem.
- ADMIN_KEUANGAN: jika diaktifkan oleh Super Admin, mengelola tagihan, pembayaran, pemasukan, pengeluaran, dan laporan. Tidak boleh mengelola Super Admin.
- WARGA: satu akun untuk satu kavling; hanya boleh melihat data kavling/resident_id miliknya.
- Semua otorisasi wajib diperiksa di backend pada setiap request, bukan hanya menyembunyikan menu di aplikasi.
- Tidak ada registrasi publik. Pembuatan akun oleh admin. Akun nonaktif tidak dapat login.

## 3. Status hunian dan aturan iuran
Setiap kavling mempunyai status hunian dengan periode efektif: DITEMPATI atau KOSONG. Perubahan status berlaku untuk periode yang ditentukan dan tidak mengubah invoice atau transaksi historis.

### Rumah ditempati
- Sampah: Rp30.000
- Keamanan/Ke-RT-an: Rp14.000
- Kas/sosial: Rp16.000
- Air: sesuai ketentuan tarif/pemakaian yang ditetapkan pengelola.
- Total dasar: Rp60.000 + air.

### Rumah kosong/tidak ditempati
- Sampah: Rp30.000
- Keamanan/Ke-RT-an: Rp14.000
- Kas/sosial: Rp16.000
- Kontribusi tambahan rumah kosong: Rp5.000
- Air: Rp0, tidak ditagihkan.
- Total: Rp65.000.

Rincian setiap komponen harus tersimpan pada invoice. Tarif dapat diubah dengan tanggal/periode mulai berlaku; perubahan tarif tidak boleh mengubah tagihan lama. Tarif air belum ditentukan secara universal sehingga harus dapat dikonfigurasi, bukan diasumsikan.

## 4. Tagihan dan pembayaran
- Buat invoice bulanan per kavling, kategori, dan periode; cegah duplikasi dengan kunci unik.
- Simpan invoice dan payment sebagai transaksi terpisah.
- Status: UNPAID, PARTIAL, PAID, OVERDUE, CANCELLED.
- Pembayaran sebagian didukung.
- Hanya pembayaran VERIFIED yang mengurangi saldo kewajiban.
- PENDING tidak mengurangi tunggakan; REJECTED tidak dihitung sebagai pembayaran.
- Sisa kewajiban = total invoice yang sah - pembayaran terverifikasi yang dialokasikan.
- Saldo piutang warga dipisahkan dari saldo kas perumahan.
- Pembatalan/koreksi harus beralasan, tercatat di audit log, dan tidak menghapus histori.
- Gunakan LockService dan idempotency key untuk mencegah transaksi ganda.

## 5. Rekening resmi bendahara
Informasi rekening awal yang ditampilkan kepada warga:
- Bank: Bank Muamalat
- Nomor rekening: 7280000730
- Atas nama: Miftachul Aflach

Rekening harus disimpan sebagai konfigurasi backend (misalnya sheet SETTINGS) dan dapat diubah Super Admin tanpa mengubah source code. Tampilkan di halaman detail tagihan dan template WhatsApp. Sediakan tombol salin nomor rekening. Minta warga mencantumkan nomor kavling pada berita transfer bila tersedia.

Jangan menganggap transfer berhasil hanya dari input warga atau unggahan bukti.

## 6. Pembayaran dan verifikasi
- Warga mengisi nominal, tanggal transfer, metode, dan mengunggah bukti JPG/PNG/PDF.
- Simpan file melalui backend ke Google Drive dengan akses terbatas; simpan URL/ID file di sheet, jangan membuat folder publik.
- Status awal PENDING.
- ADMIN_KEUANGAN/SUPER_ADMIN memeriksa bukti dan memilih VERIFIED atau REJECTED disertai catatan.
- Hanya VERIFIED yang memperbarui pembayaran invoice dan laporan pemasukan.
- Catat verifikator, waktu verifikasi, dan riwayat status.
- Jangan mengizinkan verifikasi ulang tanpa mekanisme koreksi/audit.

## 7. Pemasukan, pengeluaran, dan saldo kas
Pemasukan kas dicatat terpisah dari invoice. Penerimaan iuran masuk ke kas hanya setelah pembayaran diverifikasi.
Pengeluaran memiliki tanggal, kategori, uraian, nominal, penerima/vendor, bukti transaksi, pencatat, dan status.
Rumus:
- Penerimaan kas = total pembayaran warga yang VERIFIED + pemasukan sah lainnya.
- Total pengeluaran = total pengeluaran sah.
- Saldo akhir = saldo awal + penerimaan kas - pengeluaran.
- Piutang/tunggakan warga bukan saldo kas.
Sediakan koreksi transaksi dengan audit trail, bukan menghapus transaksi yang sudah tercatat.

## 8. Laporan
Sediakan filter periode (bulan/tahun/rentang tanggal), kavling, kategori, dan status.
Laporan:
1. Sampul laporan.
2. Sumber pemasukan.
3. Penerimaan iuran per kavling dan kategori.
4. Pengeluaran operasional.
5. Tunggakan per kavling.
6. Rekap pembayaran.
7. Ringkasan saldo kas.
8. Rekap bulanan Januari–Desember dan tahunan.
Ekspor PDF dan Excel harus memakai data aktual dari backend. Tampilkan periode, tanggal cetak, nomor transaksi/bukti, uraian, sumber dana, total, saldo awal, dan saldo akhir. Jangan membuat angka contoh seolah data aktual.

## 9. WhatsApp otomatis tanggal 1
- Apps Script time-driven trigger berjalan setiap tanggal 1 pukul 08.00 WIB (Asia/Jakarta); jadwal dapat diubah.
- Proses idempotent: satu notifikasi tagihan per kavling/periode, dengan log dan pencegahan duplikasi.
- Generate/validasi invoice periode berjalan terlebih dahulu, lalu kirim pesan personal ke nomor WhatsApp penghuni yang aktif.
- Isi pesan: nama penghuni, kode kavling (KAV-XX), periode, rincian komponen, total tagihan, tunggakan sebelumnya jika ada, batas pembayaran, rekening Bank Muamalat 7280000730 a.n. Miftachul Aflach, dan instruksi mengirim bukti melalui portal.
- Rumah kosong: tampilkan Rp30.000 sampah + Rp14.000 keamanan/Ke-RT-an + Rp16.000 kas/sosial + Rp5.000 kontribusi rumah kosong; air Rp0; total Rp65.000.
- Rumah ditempati: tampilkan Rp60.000 + air sesuai konfigurasi/pemakaian.
- Catat recipient, periode, invoice_id, provider message ID, timestamp, status, dan error ringkas pada NOTIFICATION_LOG.
- Pengiriman gagal dapat dicoba ulang secara manual/terjadwal dengan batas retry; jangan mengirim duplikat.
- Token/provider API key hanya di Apps Script Script Properties. Jangan menaruh token di Android atau GitHub.
- WhatsApp Gateway pihak ketiga wajib dikonfigurasi dan diuji; Apps Script tidak mengirim WhatsApp secara langsung tanpa provider.
- Admin dapat melihat status terkirim/gagal/belum dikirim dan mengirim ulang.

Template pesan:
Yth. Bapak/Ibu {nama}, penghuni {kavling}.
Tagihan iuran SMR periode {periode}:
{rincian_komponen}
Total tagihan: {total}
Tunggakan sebelumnya: {tunggakan}
Batas pembayaran: {jatuh_tempo}

Transfer:
Bank Muamalat
No. rekening: 7280000730
a.n. Miftachul Aflach

Mohon cantumkan nomor kavling pada berita transfer jika tersedia. Setelah transfer, unggah bukti melalui portal/aplikasi SMR-ONE. Terima kasih.

## 10. Modul portal web dan Android
### Admin dashboard
- Statistik warga, kavling ditempati/kosong, tagihan, pembayaran, tunggakan, pemasukan, pengeluaran, saldo kas.
- Manajemen warga dan user: cari, tambah, edit, nomor HP/WhatsApp, status akun, reset password.
- Status hunian dengan periode efektif.
- Kategori dan konfigurasi tarif.
- Generate dan kelola invoice.
- Verifikasi pembayaran.
- Pemasukan dan pengeluaran.
- Laporan PDF/Excel.
- Pengumuman.
- Pengaturan rekening dan WhatsApp.
- Log notifikasi dan audit.

### Dashboard warga
- Profil, nomor kavling dan status hunian.
- Tagihan berjalan, tagihan mendatang jika sudah diterbitkan, rincian komponen, total dan jatuh tempo.
- Tunggakan dan riwayat tagihan.
- Informasi rekening bendahara dan tombol salin.
- Form konfirmasi pembayaran dan unggah bukti.
- Status verifikasi dan histori pembayaran.
- Pengumuman.
- Ubah nomor HP/WhatsApp dan password.

### Android
- Native Kotlin + Jetpack Compose, Material 3, MVVM, Navigation Compose, Coroutines/StateFlow, Retrofit/OkHttp.
- Secure token storage memakai Android Keystore; jangan simpan password plaintext.
- Loading, error, empty state, refresh, retry terbatas, cache aman dan indikator waktu sinkronisasi.
- Role-based navigation, tetapi otorisasi tetap server-side.
- Package awal yang diusulkan: id.smrone.residential (konfirmasi sebelum rilis final).
- Build APK untuk pengujian dan AAB untuk distribusi setelah seluruh tes lulus.

## 11. Struktur data tambahan yang disarankan
Pertahankan sheet USERS, RESIDENTS, AUDIT_LOG dan kolom yang sudah ada. Tambahkan sheet hanya melalui migrasi non-destruktif:
- CATEGORIES: category_id, name, default_amount, active, effective_from, effective_to.
- RESIDENT_STATUS_HISTORY: resident_id, occupancy_status, effective_from, effective_to, changed_by, created_at.
- INVOICES: invoice_id, resident_id, period, status_hunian, subtotal, total, due_date, status, created_at.
- INVOICE_ITEMS: item_id, invoice_id, category_id, description, amount.
- PAYMENTS: payment_id, invoice_id, resident_id, paid_at, amount, method, proof_file_id, status, verified_by, verified_at, note, idempotency_key.
- INCOME: income_id, date, category, description, amount, source, proof_file_id, created_by.
- EXPENSES: expense_id, date, category, description, amount, payee, proof_file_id, status, created_by.
- SETTINGS: setting_key, setting_value, updated_at, updated_by.
- NOTIFICATION_LOG: log_id, resident_id, invoice_id, period, destination, provider_message_id, status, sent_at, error.
- ANNOUNCEMENTS: announcement_id, title, body, target, status, published_at, created_by.
Jangan mengasumsikan kolom ini sudah ada. Periksa header aktual dan lakukan migrasi idempotent.

## 12. REST API Android
Portal web yang memakai google.script.run harus tetap kompatibel. Tambahkan doPost(e) JSON router terpisah untuk Android dengan action/payload/token.
Kelompok action minimal:
- AUTH: login, logout, getMyProfile, changeMyPassword, updateMyPhone.
- ADMIN/RESIDENT: getDashboardStats, listResidents, createResident, updateResident, setResidentStatus, resetResidentPassword.
- BILLING: listCategories, saveCategory, createInvoice, createBulkInvoices, listInvoices, getInvoiceDetail.
- PAYMENT: submitPayment, listPayments, verifyPayment, rejectPayment, getPaymentHistory.
- FINANCE: createIncome, listIncome, createExpense, listExpenses, getFinancialSummary.
- REPORT: getMonthlyReport, getOutstandingReport, exportReport.
- WHATSAPP: getNotificationLogs, retryNotification, updateNotificationSettings.
Semua action harus memvalidasi sesi, role, kepemilikan data, tipe, rentang nominal, dan periode di server. Gunakan response konsisten {success, data, message}. Jangan mengekspos hash/salt password. Dokumentasikan endpoint dan contoh payload.

## 13. Keamanan dan privasi
- Spreadsheet tetap privat.
- Password hash/salt tidak pernah dikirim ke client.
- Token gateway hanya di Script Properties.
- Token sesi memiliki expiry, dapat dicabut, dan tidak dicatat ke log.
- Rate limit login dan endpoint sensitif.
- Validasi semua input server-side.
- Gunakan LockService untuk operasi kritis.
- Batasi akses bukti pembayaran ke pihak berwenang.
- Audit semua perubahan data keuangan, user, tarif, dan status hunian.
- Jangan commit data warga, nomor telepon, rekening selain rekening publik bendahara yang memang diminta, credential, file bukti, atau token rahasia.

## 14. Urutan implementasi dan acceptance criteria
Tahap 0 — Audit repository, sheet, deployment, dan fungsi yang ada; buat backup dan rencana migrasi.
Tahap 1 — Skema database dan migrasi non-destruktif.
Tahap 2 — API JSON, sesi, otorisasi, dan tes akses.
Tahap 3 — Status hunian historis dan generator tagihan dengan dua skenario tarif.
Tahap 4 — Pembayaran transfer, Drive proof, verifikasi, dan rekonsiliasi.
Tahap 5 — Pemasukan/pengeluaran, saldo, laporan PDF/Excel.
Tahap 6 — WhatsApp gateway, trigger tanggal 1, idempotency, retry, dan log.
Tahap 7 — Integrasi portal web dan aplikasi Android.
Tahap 8 — Uji keamanan, data integrasi, build APK/AAB, dokumentasi deployment.

Acceptance criteria minimum:
1. Rumah ditempati menghasilkan Rp60.000 + tarif air yang dikonfigurasi.
2. Rumah kosong menghasilkan tepat Rp65.000 dan tidak ada komponen air.
3. Perubahan status hunian tidak mengubah invoice periode lampau.
4. Pembayaran PENDING/REJECTED tidak mengurangi tunggakan.
5. Pembayaran VERIFIED mengurangi kewajiban tepat satu kali.
6. Saldo kas hanya menghitung penerimaan aktual dan pengeluaran sah.
7. Notifikasi tanggal 1 dikirim sekali per invoice/periode dan memiliki log.
8. Pesan WhatsApp memuat rincian tagihan dan rekening bendahara.
9. Warga tidak dapat mengakses data kavling lain meskipun memanipulasi request.
10. Portal web lama tetap berfungsi setelah migrasi.
11. Tidak ada data dummy yang disajikan sebagai data produksi.
12. Semua fitur yang belum terhubung ditandai BELUM DIIMPLEMENTASIKAN, bukan diberi status selesai.

## 15. Konfigurasi yang perlu diverifikasi sebelum produksi
- URL deployment Apps Script aktif.
- Spreadsheet ID aktif dan akses privat.
- Nomor WhatsApp tiap penghuni dalam format internasional 62.
- Provider WhatsApp, API endpoint, token, dan biaya.
- Tarif air dan cara hitungnya.
- Tanggal jatuh tempo tiap bulan.
- Saldo awal kas dan tanggal saldo awal.
- Aturan alokasi pembayaran sebagian ke invoice.
- Format dan retensi bukti pembayaran.
- Role ADMIN_KEUANGAN apakah akan diaktifkan.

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
- SUPER_ADMIN: tepat satu akun pengelola utama, kendali penuh dan konfigurasi sistem.
- ADMIN_KEUANGAN: role terpisah dan diaktifkan. Mengelola operasional tagihan, pembayaran, pemasukan, pengeluaran, dan laporan internal sesuai matriks permission pada Bagian 16. Tidak boleh mengelola akun SUPER_ADMIN atau konfigurasi keamanan inti.
- WARGA: maksimal 50 akun aktif, satu akun terhubung ke tepat satu kavling. Satu kavling hanya boleh memiliki satu akun warga aktif pada satu waktu.
- Tidak ada registrasi publik. Pembuatan akun, penautan akun ke kavling, perubahan role, dan penonaktifan akun dilakukan oleh SUPER_ADMIN.
- Semua otorisasi wajib diperiksa di backend pada setiap request, bukan hanya menyembunyikan menu di aplikasi.
- Akun nonaktif tidak dapat login. Setiap sesi memiliki masa berlaku dan dapat dicabut.
- Permission adalah hak tindakan; data scope menentukan baris/record yang boleh dibaca atau diubah. Keduanya wajib diperiksa secara terpisah.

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

Rekening harus disimpan sebagai konfigurasi backend (misalnya sheet SETTINGS) dan dapat diubah SUPER_ADMIN tanpa mengubah source code. Tampilkan di halaman detail tagihan dan template WhatsApp. Sediakan tombol salin nomor rekening. Minta warga mencantumkan nomor kavling pada berita transfer bila tersedia.

Jangan menganggap transfer berhasil hanya dari input warga atau unggahan bukti.

## 6. Pembayaran dan verifikasi
- Warga mengisi nominal, tanggal transfer, metode, dan mengunggah bukti JPG/PNG/PDF.
- Simpan file melalui backend ke Google Drive dengan akses terbatas; simpan URL/ID file di sheet, jangan membuat folder publik.
- Status awal PENDING.
- ADMIN_KEUANGAN/SUPER_ADMIN memeriksa bukti dan memilih VERIFIED atau REJECTED disertai catatan.
- Hanya VERIFIED yang memperbarui pembayaran invoice dan laporan pemasukan.
- Catat verifikator, waktu verifikasi, dan riwayat status.
- ADMIN_KEUANGAN dilarang memverifikasi atau menolak pengajuan pembayaran yang dibuat oleh akun itu sendiri. SUPER_ADMIN dapat melakukan pemeriksaan independen.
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

## 8. Laporan dan transparansi
- Laporan internal admin menyediakan filter periode (bulan/tahun/rentang tanggal), kavling, kategori, dan status sesuai permission.
- Laporan internal mencakup sumber pemasukan, penerimaan iuran per kavling/kategori, pengeluaran operasional, tunggakan per kavling, rekap pembayaran, saldo kas, rekap bulanan dan tahunan.
- SUPER_ADMIN dan ADMIN_KEUANGAN dapat melihat laporan internal sesuai batas akses masing-masing dan mengekspor PDF/Excel.
- WARGA hanya melihat ringkasan keuangan yang telah dipublikasikan: total pemasukan, total pengeluaran, dan saldo kas pada periode publikasi.
- WARGA tidak boleh melihat rincian transaksi internal, nama penerima/vendor, bukti transaksi, data pembayaran warga lain, daftar tunggakan warga lain, atau detail per kavling.
- Ringkasan publik harus memiliki periode laporan, tanggal publikasi/pembaruan, dan penanda bahwa angka merupakan ringkasan. Jangan menampilkan data yang belum disahkan/publikasikan.
- Ekspor PDF/Excel internal hanya tersedia bagi role admin yang berwenang. Warga tidak mendapat ekspor data transaksi internal.
- Semua laporan harus memakai data aktual dari backend. Jangan membuat angka contoh seolah data aktual.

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
- Navigasi dan tombol hanya menampilkan fungsi yang diizinkan role; backend tetap menjadi penentu otorisasi.

### Dashboard warga
- Ringkasan tagihan kavling sendiri, status hunian, dan status pembayaran.
- Profil sendiri; warga hanya dapat mengubah nomor HP/WhatsApp dan email.
- Nama/identitas utama, nomor kavling, role, status akun, dan status hunian hanya dapat diubah admin.
- Tagihan berjalan, tagihan mendatang jika sudah diterbitkan, rincian komponen, total dan jatuh tempo.
- Tunggakan dan riwayat tagihan milik kavling sendiri.
- Informasi rekening bendahara dan tombol salin.
- Form konfirmasi pembayaran dan unggah bukti.
- Status verifikasi dan histori pembayaran sendiri.
- Ringkasan pemasukan, pengeluaran, dan saldo kas yang sudah dipublikasikan.
- Pengumuman.
- Ubah password sendiri melalui alur autentikasi yang aman.
- Tidak ada akses ke data warga, tagihan, pembayaran, atau transaksi internal milik kavling lain.

### Android
- Native Kotlin + Jetpack Compose, Material 3, MVVM, Navigation Compose, Coroutines/StateFlow, Retrofit/OkHttp.
- Secure token storage memakai Android Keystore; jangan simpan password plaintext.
- Loading, error, empty state, refresh, retry terbatas, cache aman dan indikator waktu sinkronisasi.
- Role-based navigation, tetapi otorisasi tetap server-side.
- Package awal yang diusulkan: id.smrone.residential (konfirmasi sebelum rilis final).
- Build APK untuk pengujian dan AAB untuk distribusi setelah seluruh tes lulus.
- Web dan Android menggunakan API, aturan permission, identitas pengguna, serta sumber data yang sama. Perbedaan UI tidak boleh menghasilkan perbedaan hak akses.

## 11. Struktur data tambahan yang disarankan
Pertahankan sheet USERS, RESIDENTS, AUDIT_LOG dan kolom yang sudah ada. Tambahkan sheet hanya melalui migrasi non-destruktif:
- CATEGORIES: category_id, name, default_amount, active, effective_from, effective_to.
- RESIDENT_STATUS_HISTORY: resident_id, occupancy_status, effective_from, effective_to, changed_by, created_at.
- INVOICES: invoice_id, resident_id, period, status_hunian, subtotal, total, due_date, status, created_at.
- INVOICE_ITEMS: item_id, invoice_id, category_id, description, amount.
- PAYMENTS: payment_id, invoice_id, resident_id, paid_at, amount, method, proof_file_id, status, verified_by, verified_at, note, idempotency_key, submitted_by.
- INCOME: income_id, date, category, description, amount, source, proof_file_id, created_by.
- EXPENSES: expense_id, date, category, description, amount, payee, proof_file_id, status, created_by.
- SETTINGS: setting_key, setting_value, updated_at, updated_by.
- NOTIFICATION_LOG: log_id, resident_id, invoice_id, period, destination, provider_message_id, status, sent_at, error.
- ANNOUNCEMENTS: announcement_id, title, body, target, status, published_at, created_by.
- PUBLIC_FINANCIAL_SUMMARIES: summary_id, period_start, period_end, total_income, total_expense, cash_balance, published_at, published_by, status.
Jangan mengasumsikan kolom ini sudah ada. Periksa header aktual dan lakukan migrasi idempotent.

## 12. REST API Android
Portal web yang memakai google.script.run harus tetap kompatibel. Tambahkan doPost(e) JSON router terpisah untuk Android dengan action/payload/token.
Kelompok action minimal:
- AUTH: login, logout, getMyProfile, changeMyPassword, updateMyPhone, updateMyEmail.
- ADMIN/RESIDENT: getDashboardStats, listResidents, createResident, updateResident, setResidentStatus, resetResidentPassword.
- BILLING: listCategories, saveCategory, createInvoice, createBulkInvoices, listInvoices, getInvoiceDetail.
- PAYMENT: submitPayment, listPayments, verifyPayment, rejectPayment, getPaymentHistory.
- FINANCE: createIncome, listIncome, createExpense, listExpenses, getFinancialSummary, publishFinancialSummary.
- REPORT: getMonthlyReport, getOutstandingReport, exportReport, getPublishedFinancialSummary.
- WHATSAPP: getNotificationLogs, retryNotification, updateNotificationSettings.
Semua action harus memvalidasi sesi, role, scope data, tipe, rentang nominal, dan periode di server. Gunakan response konsisten {success, data, message}. Jangan mengekspos hash/salt password. Dokumentasikan endpoint dan contoh payload.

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
Tahap 5 — Pemasukan/pengeluaran, saldo, laporan PDF/Excel, dan ringkasan publik.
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
13. ADMIN_KEUANGAN tidak dapat mengubah role, akun SUPER_ADMIN, tarif, atau konfigurasi keamanan inti.
14. ADMIN_KEUANGAN tidak dapat memverifikasi pengajuan pembayaran miliknya sendiri.
15. WARGA hanya dapat mengubah nomor HP/WhatsApp, email, dan password sendiri.
16. WARGA hanya dapat melihat ringkasan keuangan yang telah dipublikasikan, bukan detail transaksi internal.
17. Maksimal 50 akun warga aktif dan setiap akun hanya terikat ke satu kavling.
18. Semua aturan permission dan scope data berlaku sama pada web dan Android.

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
- Identitas pemegang akun ADMIN_KEUANGAN dan prosedur pergantian petugas.
- Kebijakan periode dan pejabat yang berwenang memublikasikan ringkasan keuangan.

## 16. Keputusan final permission (mengikat untuk web dan Android)
Keputusan berikut telah disetujui dan menggantikan frasa opsional/bersyarat pada bagian sebelumnya:
- ADMIN_KEUANGAN adalah role terpisah yang aktif, bukan sekadar role opsional.
- Transparansi untuk warga menggunakan mode SUMMARY_ONLY: total pemasukan, total pengeluaran, dan saldo kas untuk periode yang dipublikasikan. Tidak ada detail transaksi, bukti, penerima/vendor, nama warga pembayar, atau tunggakan warga lain yang ditampilkan.
- Profil warga menggunakan LIMITED_SELF_SERVICE: warga hanya dapat mengubah nomor HP/WhatsApp, email, dan password sendiri. Identitas utama, nomor kavling, role, status akun, dan status hunian hanya dapat diubah SUPER_ADMIN.
- Sistem ditujukan untuk 50 kavling; maksimum 50 akun warga aktif, satu akun aktif per kavling. Akun admin tidak dihitung dalam kuota warga.
- Web dan Android wajib menggunakan matriks permission dan aturan data scope yang identik.

### 16.1 Matriks permission
| Kapabilitas | SUPER_ADMIN | ADMIN_KEUANGAN | WARGA |
|---|---|---|---|
| Dashboard | Semua | Ringkasan operasional keuangan | Kavling sendiri |
| Kelola akun/role | Semua | Tidak | Tidak |
| Kelola identitas warga/kavling | Semua | Lihat | Tidak |
| Ubah nomor HP/email sendiri | Ya | Ya | Ya |
| Ubah password sendiri | Ya | Ya | Ya |
| Ubah profil warga lain | Ya | Tidak | Tidak |
| Status hunian | Kelola | Lihat | Lihat status sendiri |
| Tarif/kategori | Kelola | Lihat | Tidak |
| Buat/generate invoice | Ya | Ya | Tidak |
| Lihat invoice | Semua | Semua | Kavling sendiri |
| Ajukan pembayaran | Tidak | Tidak | Kavling sendiri |
| Verifikasi/reject pembayaran | Ya | Ya, kecuali transaksi sendiri | Tidak |
| Lihat bukti pembayaran | Semua | Sesuai tugas verifikasi | Bukti sendiri |
| Pemasukan/pengeluaran | Kelola | Kelola operasional | Tidak |
| Laporan internal detail | Semua | Ya | Tidak |
| Publikasikan ringkasan keuangan | Ya | Tidak | Tidak |
| Lihat ringkasan keuangan terpublikasi | Ya | Ya | Ya |
| Pengumuman | Kelola | Buat/kelola sesuai penugasan | Lihat |
| WhatsApp dan konfigurasi gateway | Kelola | Lihat log dan retry sesuai izin | Tidak |
| Audit log | Semua | Aktivitas keuangan terkait | Tidak |
| Pengaturan sistem/keamanan | Semua | Tidak | Tidak |

### 16.2 Aturan scope dan validasi
1. Identitas aktor berasal dari sesi/token yang tervalidasi di backend. Jangan menerima role, user_id, resident_id, atau unit_id sebagai bukti otorisasi hanya karena dikirim oleh client.
2. Untuk WARGA, backend mengambil resident_id dan unit_id dari relasi akun yang tersimpan. Semua query invoice, pembayaran, bukti, profil, dan riwayat harus dibatasi ke relasi tersebut.
3. ADMIN_KEUANGAN hanya mendapat endpoint operasional keuangan yang tercantum pada matriks. Endpoint manajemen role, tarif, akun SUPER_ADMIN, dan pengaturan keamanan harus menolak role ini.
4. Setiap aksi verifikasi membandingkan submitted_by dengan identitas aktor. Jika sama dan aktor ADMIN_KEUANGAN, tolak aksi. Catat percobaan penolakan pada audit log.
5. Warga tidak dapat mengubah nominal invoice, status pembayaran, alokasi pembayaran, saldo, identitas utama, kavling, role, atau status hunian.
6. Ringkasan keuangan warga harus dibentuk dari endpoint khusus yang hanya mengembalikan agregat yang sudah dipublikasikan. Jangan mengirim seluruh transaksi lalu menyembunyikan detailnya di frontend.
7. Semua operasi tulis kritis memakai validasi server-side, LockService, idempotency key bila relevan, dan audit log.
8. Jika role atau permission tidak dikenal, default-nya DENY. Prinsip least privilege berlaku untuk semua endpoint.
9. Perubahan role, relasi kavling, atau penonaktifan akun harus membatalkan sesi aktif akun terdampak.
10. Ketentuan ini berlaku identik untuk portal web dan Android; tampilan UI bukan sumber otorisasi.

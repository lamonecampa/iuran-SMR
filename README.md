# SMR-ONE | Sempu Mulia Residence

Fondasi sistem administrasi iuran bulanan dengan portal admin dan warga.

## Status
Tahap awal: homepage animatif dan kerangka portal. Data pada kartu homepage adalah ilustrasi, belum berasal dari database. Form login belum aktif.

## Rencana arsitektur
- Frontend: HTML, CSS, JavaScript.
- Backend: Google Apps Script Web App.
- Database: Google Sheets.
- WhatsApp: gateway API, misalnya Fonnte, dipanggil dari Apps Script.
- GitHub: version control dan source code.

GitHub Pages dapat menayangkan homepage statis. Integrasi Google Sheets dan notifikasi memerlukan deployment Apps Script sebagai backend. Jangan menaruh token WhatsApp atau kredensial privat di frontend/repository.

## Rencana sheet
| Sheet | Kolom utama |
|---|---|
| Warga | resident_id, kavling, nama, nomor_hp, email, status |
| Akun | user_id, resident_id, role, password_hash, status |
| Tagihan | invoice_id, resident_id, kategori_id, periode, nominal, jatuh_tempo, status |
| Pembayaran | payment_id, invoice_id, tanggal, nominal, metode, bukti_url, verifikator |
| Pengeluaran | expense_id, tanggal, kategori, uraian, nominal |
| Kategori | kategori_id, nama, nominal_default, aktif |
| Pengaturan | key, value |
| Log_WhatsApp | log_id, resident_id, nomor_tujuan, pesan, status, provider_id, waktu |

## Aturan keuangan dan data
1. Setiap tagihan memiliki ID unik dan periode.
2. Pembayaran dicatat sebagai transaksi terpisah.
3. Status tagihan dihitung dari pembayaran terverifikasi dibanding nominal tagihan.
4. Saldo kewajiban warga dipisahkan dari saldo kas perumahan.
5. Tagihan mendatang bukan tunggakan.
6. Perubahan penting dicatat dalam audit log.
7. Warga hanya dapat mengakses data resident_id miliknya; validasi dilakukan di server, bukan hanya browser.

## Keamanan sebelum produksi
- Autentikasi dan sesi diverifikasi di server.
- Jangan menyimpan password plaintext.
- Admin dan warga memiliki otorisasi berbeda.
- Spreadsheet tidak boleh dibagikan publik.
- Simpan token gateway di Apps Script Properties.
- Validasi seluruh input dan gunakan LockService untuk operasi tulis yang memengaruhi akun dan status akses. Inisialisasi memeriksa urutan header dan hanya menambahkan kolom migrasi di bagian akhir; tidak menghapus atau menimpa data.
- Catat dan batasi percobaan login serta notifikasi.

## Autentikasi Google Apps Script (implementasi awal)

Kode backend ada di folder `gas/`. Frontend portal dijalankan oleh Apps Script HTML Service agar pemanggilan `google.script.run` tetap same-origin. Homepage GitHub Pages tetap menjadi landing page; login produksi harus memakai URL deployment Apps Script.

### Setup pertama kali
1. Buat Google Spreadsheet privat khusus SMR-ONE.
2. Dari spreadsheet pilih Extensions > Apps Script.
3. Tambahkan file script `Code.gs` dari folder `gas/` dan file HTML bernama `Index` dari `gas/Index.html`. Aktifkan manifest `appsscript.json` bila diperlukan.
4. Di Project Settings > Script Properties, tambahkan `SMR_SPREADSHEET_ID` dengan ID spreadsheet privat yang dibuat pada langkah 1. Jangan menaruh ID target database tetap di source code.
5. Jalankan `initializeSmrDatabase()` dari editor Apps Script dan izinkan akses. Fungsi ini membuat sheet USERS, RESIDENTS, dan AUDIT_LOG atau memeriksa header sheet yang sudah ada. Jika urutan header tidak cocok, proses dihentikan tanpa menimpa data; audit dan perbaiki migrasi secara manual.
6. Buka Project Settings > Script Properties. Tambahkan `BOOTSTRAP_USERNAME`, `BOOTSTRAP_PASSWORD`, `BOOTSTRAP_NAME`, dan `BOOTSTRAP_PHONE`. Gunakan password acak minimal 12 karakter dan nomor HP format 628xxxxxxxxxx.
7. Jalankan `bootstrapSuperAdmin()` satu kali. Properti bootstrap akan dihapus setelah akun berhasil dibuat.
8. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone. URL deployment adalah portal login SMR-ONE. Jangan bagikan spreadsheet.
9. Buat akun warga dari menu Buat Akun Warga pada Dashboard Super Admin. Satu kavling hanya boleh memiliki satu akun.

### Model akses
- Tepat satu akun `SUPER_ADMIN`, dibuat melalui bootstrap satu kali.
- Setiap kavling memiliki maksimal satu akun `WARGA`.
- Tidak ada registrasi publik.
- Warga hanya dapat memperbarui nomor HP dan password akunnya sendiri.
- Password disimpan sebagai PBKDF2-HMAC-SHA256 (120.000 iterasi) dengan salt unik.
- Token sesi disimpan di CacheService server-side; sesi berakhir maksimal 6 jam. Versi sesi pada akun dipakai untuk mencabut sesi lama setelah reset/ganti password atau perubahan status akun.
- Backend memeriksa role dan kepemilikan pada setiap fungsi sensitif.
- Spreadsheet harus tetap privat. Jangan memasukkan password bootstrap atau token ke GitHub.

### Batasan tahap ini
Implementasi ini mencakup setup database dasar, bootstrap Super Admin, login/logout, pembuatan akun warga, daftar warga, update nomor HP, ganti password, dan audit log. Modul tagihan, pembayaran, saldo, WhatsApp, reset password terverifikasi, dan pengujian keamanan independen belum termasuk. Deployment Web App `Anyone` memungkinkan endpoint login diakses publik; gunakan password kuat, batasi akses Google Sheet, dan tinjau kebijakan organisasi sebelum produksi.
 
## Pengembangan lokal
Jalankan `python -m http.server 8000` lalu buka `http://localhost:8000`.

## Tahap berikutnya
1. Code.gs dan appsscript.json.
2. Setup spreadsheet dan header sheet.
3. Autentikasi/otorisasi.
4. CRUD warga, kategori, tagihan, pembayaran.
5. Dashboard dari data nyata.
6. Integrasi WhatsApp dan log pengiriman.


## Homepage background
Foto satelit kawasan Sempu Mulia Residence disimpan lokal di `assets/images/smr-one-residence.webp` dan digunakan sebagai background hero dengan gradient overlay agar teks tetap terbaca. Tidak bergantung pada URL gambar eksternal.


## Spesifikasi terpadu SMR-ONE / SIM-MOBILE

Seluruh kebutuhan pengembangan portal web dan aplikasi Android telah dikonsolidasikan dalam dokumen:

- [Spesifikasi SMR-ONE dan SIM-MOBILE](docs/SMR-ONE-SIM-MOBILE-SPEC.md)
- [Checklist keamanan sebelum produksi](docs/SECURITY-CHECKLIST.md)

Dokumen tersebut mencakup aturan iuran rumah ditempati/kosong, tagihan, pembayaran transfer, rekening bendahara Bank Muamalat, pemasukan/pengeluaran, laporan PDF/Excel, WhatsApp otomatis setiap tanggal 1, hak akses, API Android, keamanan, skema data, dan tahapan pengujian.

### Status implementasi yang harus diperhatikan
Dokumen spesifikasi **bukan berarti semua fitur sudah terimplementasi**. Source code yang ada tetap merupakan fondasi awal. Modul keuangan, tarif berbasis status hunian, REST API Android, gateway WhatsApp, trigger bulanan, laporan, dan aplikasi Android harus dikembangkan serta diuji bertahap. Jangan menandai fitur selesai sebelum kode, integrasi, dan acceptance criteria-nya benar-benar diuji.

### Aturan iuran yang telah disepakati
- Rumah ditempati: sampah Rp30.000 + keamanan/Ke-RT-an Rp14.000 + kas/sosial Rp16.000 + air sesuai konfigurasi = Rp60.000 + air.
- Rumah kosong: komponen tetap Rp60.000 + kontribusi rumah kosong Rp5.000, tanpa tagihan air = Rp65.000.
- Rekening pembayaran bendahara: Bank Muamalat, 7280000730, a.n. Miftachul Aflach.
- Pengingat tagihan WhatsApp direncanakan setiap tanggal 1 pukul 08.00 WIB, setelah provider gateway dan trigger Apps Script dikonfigurasi.

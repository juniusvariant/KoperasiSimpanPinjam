# KOPPUJA — Sistem Simpan Pinjam Karyawan PT. Puninar Jaya

Aplikasi web simpan pinjam untuk **Koperasi Konsumen Karyawan PT. Puninar Jaya (KOPPUJA)**, dibangun dengan **Laravel 12**. Aplikasi ini mendigitalkan simpanan wajib, pengajuan dan persetujuan pinjaman, pembayaran angsuran, potong gaji, serta perhitungan **Sisa Hasil Usaha (SHU)**. Ketentuan bisnisnya mengikuti keputusan **RAT Tahun Buku 2025**.

Keputusan kelayakan dan persetujuan pinjaman dijalankan oleh **mesin aturan berbasis pengetahuan (rule-based / IF–THEN)**. Aturan disimpan di database, sehingga pengurus dapat menambah, mengubah, atau menonaktifkannya tanpa mengubah kode program.

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-XAMPP-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-000000?logo=threedotjs&logoColor=white)

![Halaman login dengan animasi 3D](docs/screenshots/login.png)

## Tampilan Aplikasi

### Anggota

| Beranda anggota & kartu anggota digital | Jadwal angsuran & simulasi pelunasan |
|---|---|
| ![Beranda anggota](docs/screenshots/member-dashboard.png) | ![Pinjaman anggota](docs/screenshots/member-loans.png) |
| **Profil & kartu anggota digital 3D** | **Kwitansi transaksi** |
| ![Kartu anggota](docs/screenshots/member-card.png) | ![Kwitansi](docs/screenshots/receipt.png) |

### Pengurus

| Dashboard pengurus | Verifikasi setoran & pembayaran |
|---|---|
| ![Dashboard pengurus](docs/screenshots/admin-dashboard.png) | ![Verifikasi](docs/screenshots/admin-verification.png) |
| **Potong gaji massal** | **Pelunasan dipercepat** |
| ![Potong gaji](docs/screenshots/admin-payroll.png) | ![Pelunasan dipercepat](docs/screenshots/admin-loan-payoff.png) |
| **Perhitungan & pembagian SHU** | **Basis aturan (rule engine)** |
| ![SHU](docs/screenshots/admin-shu.png) | ![Basis aturan](docs/screenshots/admin-rules.png) |

---

## Daftar Isi

1. [Menjalankan Aplikasi](#menjalankan-aplikasi)
2. [Akun Demo](#akun-demo)
3. [Fitur](#fitur)
4. [Ketentuan Bisnis (RAT 2025)](#ketentuan-bisnis-rat-2025)
5. [Mesin Aturan (Rule Engine)](#mesin-aturan-rule-engine)
6. [Perhitungan SHU](#perhitungan-shu)
7. [Arsitektur & Teknologi](#arsitektur--teknologi)
8. [Struktur Database (ERD)](#struktur-database-erd)
9. [Struktur Direktori](#struktur-direktori)
10. [Pengujian](#pengujian)
11. [Keamanan](#keamanan)
12. [Perbaikan dari Versi PHP Native](#perbaikan-dari-versi-php-native)

---

## Menjalankan Aplikasi

Prasyarat: PHP ≥ 8.2 (ekstensi `pdo_mysql`, `mbstring`, `openssl`), Composer, dan MySQL/MariaDB XAMPP dalam keadaan **Start**.

```bash
# 1. Clone
git clone https://github.com/whympxx/Koperasi-Simpan-Pinjam.git
cd Koperasi-Simpan-Pinjam

# 2. Buat database (sekali saja), via phpMyAdmin atau:
mysql -u root -e "CREATE DATABASE koppuja_laravel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"

# 3. Siapkan aplikasi
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed

# 4. Jalankan
php artisan serve            # buka http://127.0.0.1:8000
```

`.env.example` sudah berisi koneksi MySQL XAMPP bawaan (`root` tanpa password, database `koppuja_laravel`). Sesuaikan bila pengaturan MySQL Anda berbeda.

- Tandai angsuran terlambat setiap hari: `php artisan schedule:work` (atau cron `php artisan schedule:run`). Bisa juga manual: `php artisan loans:mark-overdue`.
- Email reset password ditulis ke `storage/logs/laravel.log` selama `MAIL_MAILER=log`.
- Bila folder ditaruh di `htdocs` dan dibuka lewat Apache, `.htaccess` di root mengarahkan semua akses ke `public/` sehingga `.env`, `vendor/`, dan `storage/` tidak bisa diakses dari browser.

---

## Akun Demo

Semua akun contoh menggunakan password **`Password123`**.

| Peran | NIK | Keterangan |
|---|---|---|
| Super Admin | `ADMIN001` | |
| Admin | `HRD001`, `FIN001` | HRD dan Finance |
| Nasabah | `PUN001` | Driver, potongan HRD, simpanan Rp 3 jt → plafon Rp 6 jt |
| Nasabah | `PUN002` | Karyawan, simpanan Rp 4 jt |
| Nasabah | `PUN003` | Outsourcing → plafon 1×, selalu review manual |
| Nasabah | `PUN004` | Masa kerja 6 bulan → belum boleh meminjam |

> ⚠️ Ganti password akun demo sebelum dipakai di lingkungan produksi, dan set `APP_DEBUG=false`.

---

## Fitur

### Nasabah (Anggota)

| Fitur | Keterangan |
|---|---|
| Beranda | Saldo simpanan wajib, pinjaman aktif, angsuran berikutnya, pengumuman koperasi, estimasi SHU, dan **kartu anggota digital 3D** (klik untuk membalik) |
| Simpanan Wajib | Saldo, setor simpanan (menunggu verifikasi pengurus), dan rekening koran. Simpanan bersifat **beku** selama masih menjadi anggota |
| Pengajuan Pinjaman | **Kalkulator angsuran otomatis** (bunga flat); plafon dan tenor maksimal sesuai kategori anggota |
| Persetujuan Otomatis | Pengajuan yang memenuhi kriteria langsung disetujui sistem; lainnya diteruskan ke review pengurus |
| Pembayaran Angsuran | Jadwal angsuran, penanda keterlambatan, denda, cetak jadwal, dan **simulasi pelunasan dipercepat** |
| Riwayat Transaksi | Filter jenis dan tanggal, plus **kwitansi** yang dapat dicetak |
| SHU Saya | Rincian SHU jasa simpanan dan jasa pinjaman dari laporan final |
| Notifikasi & Profil | Status pengajuan, pengingat pembayaran, ubah password, lupa password via email |

### Admin (Pengurus)

| Fitur | Keterangan |
|---|---|
| Dashboard | Pengajuan pending, pinjaman aktif, outstanding, total simpanan, grafik transaksi 12 bulan |
| Manajemen Anggota | Registrasi (otomatis membuka rekening simpanan), aktif/nonaktif, kategori anggota, status potongan HRD, **keluar keanggotaan** |
| Persetujuan Pinjaman | Filter & pencarian, detail pengajuan, setujui/tolak dengan catatan; persetujuan otomatis membuat transaksi pencairan |
| Verifikasi | Setoran simpanan dan pembayaran angsuran dari anggota diverifikasi sebelum dibukukan |
| Potong Gaji Massal | Iuran simpanan wajib bulanan + angsuran jatuh tempo seluruh anggota berpotongan HRD dibukukan sekaligus; aman diproses ulang |
| Pinjaman Aktif & Tunggakan | Monitoring sisa pinjaman, catat pembayaran, **pelunasan dipercepat**, daftar angsuran terlambat dan pengingat |
| Basis Aturan | CRUD aturan IF–THEN, aktif/nonaktif, **simulasi** keputusan, log jejak penalaran |
| SHU | Hitung per tahun buku, alokasi dana, pembagian per anggota, draf, kunci final, export CSV, cetak |
| Laporan, Pengumuman, Log Aktivitas | Rekap keuangan per periode, pengumuman ke anggota (opsional sebagai notifikasi), audit aktivitas pengurus |
| Pengaturan | Bunga, tenor, kelipatan plafon, minimal simpanan, denda, batas auto-approve, persentase alokasi SHU |

---

## Ketentuan Bisnis (RAT 2025)

| Ketentuan | Nilai bawaan | Dapat diubah |
|---|---|---|
| Plafon pinjaman — karyawan/driver dengan **potongan HRD/Yayasan** | **2× simpanan wajib** | ✅ |
| Plafon pinjaman — **outsourcing / angsur mandiri** | **1× simpanan wajib** | ✅ |
| Tenor standar | maks. **12 bulan** | ✅ |
| Tenor kebijakan khusus (dengan surat pernyataan bermaterai) | maks. **18 bulan** | ✅ |
| Minimal simpanan wajib | **Rp 50.000** | ✅ |
| Minimal masa kerja | **12 bulan** | ✅ |
| Bunga pinjaman | **1,5% per bulan (flat)** | ✅ |
| Denda keterlambatan | **0,5% per hari** dari nilai angsuran | ✅ |
| Simpanan sukarela | **Ditiadakan** (RAT ke-19) | — |
| Penarikan simpanan wajib | Hanya saat keluar keanggotaan (oleh pengurus) | — |
| Batas auto-approve | ≤ Rp 5.000.000 dan tenor ≤ 12 bulan | ✅ |

**Rumus angsuran (bunga flat):**

```
Angsuran per bulan = (Pokok ÷ Tenor) + (Pokok × Bunga per bulan)
Total pembayaran   = Angsuran per bulan × Tenor
```

Contoh: pinjaman Rp 3.000.000, tenor 12 bulan, bunga 1,5% menghasilkan angsuran Rp 250.000 + Rp 45.000 = **Rp 295.000/bulan**.

---

## Mesin Aturan (Rule Engine)

Logika keputusan pinjaman ada di `app/Services/RuleEngine.php` dan memakai pendekatan **sistem pakar berbasis aturan (forward chaining sederhana)**:

1. Sistem mengumpulkan **fakta** tentang nasabah dan pengajuan, misalnya `masa_kerja_bulan`, `simpanan_wajib`, `plafon_maksimal`, `jumlah_pinjaman`, `tenor_bulan`, `potongan_hrd`, dan `riwayat_tunggakan`.
2. Setiap **aturan** terdiri dari satu atau lebih **kondisi IF** (digabung dengan AND) dan satu **kesimpulan THEN** (`reject`, `manual_review`, atau `approve`).
3. Aturan dievaluasi berurutan berdasarkan **prioritas**. Aturan pertama yang terpenuhi menentukan kesimpulan.
4. Nilai pembanding bisa berupa angka tetap, **pengaturan sistem**, atau **fakta lain**.
5. Setiap evaluasi disimpan ke `rule_evaluation_logs` sebagai jejak penalaran (audit trail).

### Kelompok 1 — Kelayakan Pengajuan (`loan_eligibility`)

| Kode | JIKA | MAKA |
|---|---|---|
| R01 | masa kerja < minimal masa kerja | Tolak |
| R02 | masih punya pinjaman aktif | Tolak |
| R03 | masih ada pengajuan yang diproses | Tolak |
| R04 | status kepegawaian ≠ aktif | Tolak |
| R08 | simpanan wajib < minimal simpanan | Tolak |
| R05 | jumlah pinjaman > plafon (1×/2× simpanan wajib) | Tolak |
| R06 | tenor > tenor maksimal kebijakan (18 bulan) | Tolak |
| R07 | rasio angsuran terhadap gaji > 40% *(nonaktif bawaan)* | Tolak |

### Kelompok 2 — Keputusan Persetujuan (`loan_decision`)

| Kode | JIKA | MAKA |
|---|---|---|
| R10 | fitur auto-approve nonaktif | Review manual |
| R11 | jumlah pinjaman > batas auto-approve | Review manual |
| R16 | anggota outsourcing / tanpa potongan HRD | Review manual |
| R15 | tenor > tenor standar (12 bulan) | Review manual |
| R12 | tenor > batas tenor auto-approve | Review manual |
| R13 | riwayat tunggakan ≥ 3 kali | Review manual |
| R14 | *(aturan penutup)* tidak ada aturan review yang terpenuhi | **Setujui otomatis** |

Ke-15 aturan ini dibuat otomatis oleh seeder (`php artisan migrate --seed`).

---

## Perhitungan SHU

Diimplementasikan di `app/Services/ShuService.php`.

```
Pendapatan = Bunga pinjaman terbayar + Denda terbayar + Pendapatan lain
Beban      = Biaya operasional
SHU        = Pendapatan − Beban
```

**Alokasi SHU (bawaan, dapat diubah, total wajib 100%):**

| Pos | % |
|---|---|
| Cadangan koperasi | 25% |
| Jasa anggota | 40% |
| Dana pengurus | 10% |
| Dana karyawan | 5% |
| Dana pendidikan | 10% |
| Dana sosial | 10% |

**Jasa anggota** dibagi 50% jasa simpanan dan 50% jasa pinjaman:

```
SHU jasa simpanan anggota = (simpanan wajib anggota ÷ total simpanan) × pool jasa simpanan
SHU jasa pinjaman anggota = (bunga dibayar anggota ÷ total bunga)   × pool jasa pinjaman
```

Selisih pembulatan dialokasikan ke anggota terakhir agar total pembagian sama persis dengan pool. Laporan dapat disimpan sebagai **draf**, dikunci sebagai **final** (anggota melihat angka dari laporan final), di-export ke **CSV**, dan dicetak.

---

## Arsitektur & Teknologi

| Lapisan | Teknologi |
|---|---|
| Backend | Laravel 12 (PHP 8.2), Eloquent ORM, middleware peran |
| Database | MySQL / MariaDB (XAMPP); SQLite di memori untuk tes otomatis |
| Frontend | Blade, Bootstrap 5.3, Font Awesome 6, Chart.js 4, Three.js (scene 3D login), font Plus Jakarta Sans |
| Tampilan | Tema navy-emas (`public/css/koppuja.css`), efek tilt 3D & kartu anggota flip (`public/js/koppuja.js`), otomatis nonaktif bila perangkat meminta *reduced motion* |
| Dokumentasi | ERD, dokumen pengujian, dan skrip Python generator di `docs/` |

**Service inti (`app/Services/`):**

| Service | Tanggung jawab |
|---|---|
| `RuleEngine` | Evaluasi aturan IF–THEN, simulasi, log penalaran |
| `LoanService` | Pengajuan, persetujuan & pencairan, pembayaran angsuran, verifikasi, pelunasan dipercepat, denda, penandaan terlambat |
| `SavingsService` | Setoran simpanan wajib, verifikasi, penolakan, keluar keanggotaan |
| `PayrollService` | Potong gaji massal per periode (idempoten) |
| `ShuService` | Perhitungan, alokasi, pembagian, dan finalisasi SHU |
| `Settings` / `Audit` | Pengaturan sistem (dengan cache) dan log aktivitas |

---

## Struktur Database (ERD)

![ERD KOPPUJA](docs/ERD_SimpanPinjam_KOPPUJA.png)

Tabel utama: `users`, `divisions`, `savings_accounts`, `loan_applications`, `active_loans`, `loan_schedules`, `transactions`, `notifications`, `system_settings`, `activity_logs`, `rules`, `rule_conditions`, `rule_evaluation_logs`, `shu_periods`, `shu_member_shares`, `announcements`. Skema lengkap ada di `database/migrations/`.

---

## Struktur Direktori

```
├── app/
│   ├── Http/Controllers/      # Auth, Member, Admin, Profil, Notifikasi, Kwitansi
│   ├── Http/Middleware/       # EnsureRole (nasabah / admin / super_admin)
│   ├── Models/                # User, SavingsAccount, LoanApplication, ActiveLoan, Rule, ShuPeriod, ...
│   ├── Services/              # RuleEngine, LoanService, SavingsService, PayrollService, ShuService, ...
│   └── Support/helpers.php    # rupiah(), tanggal(), status_badge(), ...
├── config/koperasi.php        # Nilai bawaan ketentuan bisnis
├── database/
│   ├── migrations/            # Skema database
│   └── seeders/               # Pengaturan, 15 aturan, divisi, akun demo, pengumuman
├── docs/                      # ERD, dokumen pengujian BVA, rangkuman SHU, screenshot
├── public/                    # index.php, css/koppuja.css, js/koppuja.js, js/hero3d.js
├── resources/views/           # Blade: layouts, member, admin, partials (kartu anggota)
├── routes/web.php             # Rute berbahasa Indonesia (/pinjaman, /simpanan, /admin/potong-gaji, ...)
├── routes/console.php         # Jadwal harian loans:mark-overdue
└── tests/Feature/             # Tes otomatis
```

---

## Pengujian

```bash
php artisan test
```

Hasil terakhir: **30 tes lulus (161 assertion)**. Tes memakai SQLite di memori sehingga tidak menyentuh database MySQL. Cakupannya meliputi login & reset password, auto-approve dan pencairan, penolakan di atas plafon, masa kerja kurang, review manual outsourcing (tanpa persetujuan ganda), verifikasi setoran dan pembayaran, angsuran berurutan, denda 0,5%/hari, pelunasan dipercepat, potong gaji yang tidak dobel, keluar keanggotaan, pembagian SHU, rule engine, kwitansi, pengumuman, dan kontrol akses antar anggota.

Dokumen pengujian nilai batas (Boundary Value Analysis, TC-15 s.d. TC-26) atas ketentuan bisnis yang sama tersedia di [`docs/Pengujian_Nilai_Batas_BVA.pdf`](docs/Pengujian_Nilai_Batas_BVA.pdf), dan rangkuman fitur SHU di [`docs/Rangkuman_Penambahan_Perhitungan_SHU.pdf`](docs/Rangkuman_Penambahan_Perhitungan_SHU.pdf).

---

## Keamanan

- Password di-hash dengan **bcrypt**
- **CSRF token** di semua form (bawaan Laravel)
- Query lewat Eloquent / query builder (parameter terikat) untuk mencegah SQL injection
- Output Blade di-escape otomatis untuk mencegah XSS
- **Session timeout** 15 menit, regenerasi sesi saat login
- Kontrol akses berbasis peran, dan anggota hanya dapat mengakses data miliknya sendiri
- Reset password dengan token sekali pakai berbatas waktu
- `.htaccess` di root mencegah akses langsung ke `.env`, `vendor/`, dan `storage/` bila dibuka lewat Apache
- **Audit trail**: log aktivitas pengguna dan log jejak penalaran rule engine

---

## Perbaikan dari Versi PHP Native

Versi ini menggantikan versi PHP native sebelumnya (masih tersedia di riwayat git, commit `c6f795a`). Perbaikan utamanya:

- Pinjaman hanya lunas setelah angsuran **terakhir** dibayar; angsuran wajib dibayar berurutan.
- Setoran simpanan dan pembayaran angsuran dari anggota **menunggu verifikasi pengurus**; anggota tidak bisa memverifikasi setorannya sendiri.
- Anggota tidak bisa membayar atau melihat jadwal milik anggota lain.
- Pengajuan yang sudah diproses tidak bisa disetujui dua kali; persetujuan langsung mencatat **transaksi pencairan**.
- Denda tidak lagi terhitung ganda; status `overdue` ditandai otomatis setiap hari.
- Menandai notifikasi sebagai dibaca tidak lagi menghapus notifikasi lain.
- Fitur baru: potong gaji massal, pelunasan dipercepat, kwitansi, pengumuman, kartu anggota digital, keluar keanggotaan, log aktivitas.

---

## Pengembang

Dikembangkan oleh **[@whympxx](https://github.com/whympxx)** sebagai aplikasi Sistem Simpan Pinjam untuk Koperasi Konsumen Karyawan PT. Puninar Jaya (KOPPUJA).

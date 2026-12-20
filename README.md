MotoCare Pro — Sistem Pemantau Jadwal Servis & Perawatan Motor

**MotoCare Pro** adalah aplikasi web (SPA) berbasis **Google Apps Script** dan **Google Sheets** untuk memantau kondisi keausan suku cadang motor, mencatat riwayat perawatan bengkel, dan mengirimkan pengingat servis otomatis tanpa biaya server maupun gateway pihak ketiga.

---

## Fungsi Utama

- **Pemantauan Keausan Suku Cadang Real-Time**  
  Menghitung persentase pemakaian, sisa jarak aman (km), dan estimasi sisa hari penggantian tiap komponen berdasarkan kilometer servis terakhir dan rata-rata pemakaian harian.
- **Proyeksi Odometer Otomatis**  
  Memperkirakan kilometer aktual hari ini berdasarkan selisih hari sejak pembaruan odometer terakhir (`odo_updated_at`) dikalikan jarak tempuh harian (`km/hari`), sehingga jadwal servis tetap akurat meski pengguna lupa memperbarui speedometer beberapa hari.
- **Baseline Awal untuk Motor Baru maupun Bekas**  
  Mendukung pengaturan kilometer awal (`initial_odo`) saat mendaftarkan motor bekas agar perhitungan pemakaian dimulai dari kondisi saat registrasi tanpa memicu peringatan jatuh tempo palsu.
- **Indeks Kesehatan & Status Prioritas**  
  Menampilkan skor kesehatan menyeluruh, ringkasan jumlah komponen **Jatuh Tempo**, **Mendekati Batas**, dan **Kondisi Baik**, lengkap dengan filter kategori (*Semua, Perlu Servis, Pelumas, Penggerak, Rem & Suspensi, Mesin & Lainnya*).

---

## Fitur Lengkap

### 1. Manajemen Garasi Multi-Motor
- Mendukung lebih dari satu motor dalam satu database (tipe **Matic** dan **Manual / Sport**).
- Profil lengkap per motor: nama/model, plat nomor, tipe transmisi, odometer saat ini, baseline awal, rata-rata km/hari, serta kontak pemilik (nama, WhatsApp, email).
- Pembaruan odometer dilengkapi opsi **Koreksi Salah Ketik** apabila terjadi kesalahan input angka terlalu besar.
- Penghapusan motor otomatis membersihkan riwayat servis dan log notifikasi terkait (*cascade delete*).

### 2. Standar Komponen Pabrikan (Kustomisasi Penuh)
- Tersedia **13 komponen standar pabrikan motor Indonesia** secara otomatis saat inisialisasi pertama (Oli Mesin, Oli Gardan, V-Belt & Roller CVT, Servis CVT, Rantai & Gear, Kampas Rem Depan/Belakang, Minyak Rem, Busi, Filter Udara, Air Radiator, Throttle Body/Injektor, Oli Shockbreaker).
- Pengaturan **Tambah, Edit, dan Hapus (Soft-Delete)** komponen beserta interval kilometer dan kesesuaian tipe motor (*Semua / Matic / Manual*).
- Riwayat servis lama tetap menyimpan nama asli komponen meskipun komponen sudah dinonaktifkan dari daftar pemantauan.

### 3. Riwayat Servis & Biaya Bengkel (CRUD Lengkap)
- **Catat Servis Baru:** Tanggal, komponen, kilometer saat servis, merek suku cadang, bengkel/catatan mekanik, dan total biaya — sekaligus menyinkronkan odometer motor dan me-reset indikator keausan ke `0%`.
- **Edit & Hapus Riwayat Servis:** Koreksi atau hapus catatan servis langsung dari tabel riwayat dengan perhitungan ulang otomatis terhadap kondisi komponen.

### 4. Pengingat Servis (WhatsApp & Email Otomatis 24/7)
- **WhatsApp Click-to-Chat:** Membuat ringkasan kondisi komponen jatuh tempo dan mendekati batas yang siap langsung dikirim ke WhatsApp tanpa biaya gateway pihak ketiga.
- **Email Langsung via Google MailApp:** Kirim laporan servis dengan judul email kustom langsung dari server Google.
- **Otomasi Harian Cloud Google (07:00 WIB):** Trigger terjadwal harian yang mengevaluasi proyeksi kilometer seluruh armada, mengirim pengingat email otomatis lengkap dengan tautan cepat WhatsApp, serta dilengkapi **anti-spam throttle 20 jam** dan riwayat log pengiriman.

### 5. Keamanan & Reliabilitas Data
- **Proteksi PIN Akses Web App:** PIN 4–8 digit disimpan sebagai hash **SHA-256 + salt** di `ScriptProperties` (bukan di spreadsheet), sesi berbasis token (`CacheService`), pembatasan percobaan gagal (*rate limit*), tombol **Kunci Sekarang**, serta menu darurat reset PIN langsung dari Google Sheets.
- **Proteksi Konkurensi & Anti-XSS:** Seluruh operasi tulis dilindungi `LockService`, operasi baca/tulis spreadsheet berbasis batch, serta seluruh tampilan dinamis terlindungi HTML escaping.
- **Auto-Schema Setup:** Cukup tempel kode ke Google Sheet kosong — seluruh tab database, header, dan standar komponen terbentuk otomatis.

---

## Ringkasan Teknis

- **Backend:** Google Apps Script (V8 Runtime) — `Code.gs`
- **Frontend:** Single Page Application (HTML5, Tailwind CSS, Vanilla JS) — `index.html`
- **Manifest:** `appsscript.json` (Timezone `Asia/Jakarta`, `ANYONE_ANONYMOUS`)
- **Database:** Google Sheets (Container-Bound atau Standalone via `SPREADSHEET_ID`)
- **Wrapper Custom URL (Opsional):** `github-pages-index.html`

---

## Langkah Deploy Cepat (Dari Google Sheet Kosong)

1. Buat **Google Sheet kosong** baru, lalu buka menu **`Extensions > Apps Script`**.
2. Salin isi `Code.gs` ke file `Code.gs` bawaan editor.
3. Klik tombol **`+` > HTML**, beri nama **`index`** (huruf kecil), lalu salin isi `index.html`.
4. Pastikan **Time Zone** di *Project Settings* diset ke **`Asia/Jakarta (GMT+07:00)`** (atau aktifkan tampilan `appsscript.json` lalu salin isinya).
5. Simpan (`Ctrl+S`), pilih fungsi **`otorisasiIzinAplikasi`** di toolbar lalu klik **Run** dan setujui izin Google.
6. Jalankan fungsi **`testGetAppDataFromEditor`** untuk menginisialisasi seluruh tab database (`Bikes`, `Parts`, `ServiceLogs`, `Settings`, `NotificationLogs`).
7. Klik **`Deploy > New deployment > Web app`**:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
8. Buka URL Web App yang dihasilkan, lalu aktifkan **PIN Akses** (tombol **PIN** di header) dan **Otomasi 07:00 WIB** (tombol **Otomasi**) sesuai kebutuhan.

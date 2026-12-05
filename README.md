# 🕌 E-Imtihan — Sistem Penilaian Ujian Pesantren (SMP & SMA)

Aplikasi web satu file (`index.html`) untuk pengelolaan **Ujian Praktik** dan **Ujian Tulis** pesantren yang siap di-hosting gratis di **GitHub Pages**, lengkap dengan fitur **Impor/Ekspor Excel**, **Cetak Laporan per Kelas**, **Manajemen User (Admin & Ustadz)**, serta integrasi database **Google Sheets (Apps Script)**.

---

## ✨ Fitur Utama

1. **Halaman Login dengan Ceklis Password**
   - Akun default Admin: `admin` / `admin123`
   - Akun default Ustadz: `ustadz` / `ustadz123`
2. **Ujian Praktik + Rekap Hasil & Peringkat Otomatis**
   - **Penilaian Al-Qur'an**: Qiroah, Tajwid, Ibadah Amaliyah, Qouliyah, Surat Pendek, Fiqih.
   - **Bahasa Arab**: Muhadasah, Mutholaah, Nahwu, Sorof, Mahfudhot, Terjemah, Mufrodat, Imlak.
   - **Bahasa Inggris**: Conversation, Reading, Translation, Vocabulary, Dictation, Grammar.
3. **Ujian Tulis (4 Kelompok Mata Pelajaran)**
   - **Ilmu-ilmu Keislaman**: U. Qur'an, Tajwid, Tafsir, Hadits, M. Hadits, Fiqh, U. Fiqh, Tauhid, T. Islam, Faroid, Khot, Ushuluddin/Aqoid, Tarbiyah, Tarjamah.
   - **Ilmu-ilmu Arab**: Muhadatsah, Imla, Q. Imla, Insya, Mutholaah, Mahfudlot, Nahwu, Shorof, B. Arab, Balaghoh.
   - **Ilmu-ilmu Umum**: B. Indonesia, B. Inggris, Grammar, Matematika, Sejarah, Pend. Pancasila, TIK, IPA, IPS.
   - **Peminatan (SMA)**: Matematika, Kimia, Fisika, Biologi, Sejarah, Geografi, Ekonomi, Sosiologi.
4. **Data Santri & Kelas SMP/SMA + Upload Excel**
   - Manajemen kelas jenjang SMP & SMA, unduh template Excel, dan unggah massal siswa (`.xlsx` / `.xls` / `.csv`).
5. **Impor Nilai Excel di Setiap Menu Ujian**
   - Tersedia tombol **Template Excel**, **Impor Nilai Excel**, **Ekspor Excel**, dan **Simpan & Sync Sheets** di setiap halaman ujian.
6. **Cetak Laporan per Kelas**
   - Bisa mencetak **Rekap Ujian Praktik sendiri**, **Rekap Ujian Tulis sendiri**, maupun **per masing-masing menu ujian** dengan Kop Surat Pesantren & tanda tangan yang bisa diubah.
7. **Database Google Sheets + Auto-Save Browser (`localStorage`)**
   - Mendukung sinkronisasi dua arah dengan Google Sheets via Apps Script serta cadangan file `.json`.

---

## 🚀 Cara Upload & Hosting Gratis di GitHub.com (GitHub Pages)

### Langkah 1: Siapkan File `index.html`
1. Unduh atau salin seluruh kode file aplikasi `ujian-pesantren.html` lalu **ubah namanya menjadi `index.html`**.
2. *(Sangat disarankan)* Jika Anda sudah memiliki URL Web App Google Apps Script, buka `index.html` menggunakan Notepad / VS Code, cari baris berikut:
   ```javascript
   const DEFAULT_GSHEET_URL = '';
   ```
   Lalu masukkan URL Web App Anda di dalam tanda kutip:
   ```javascript
   const DEFAULT_GSHEET_URL = 'https://script.google.com/macros/s/KODE_DEPLOY_ANDA/exec';
   ```
   Dengan mengisi ini, seluruh Ustadz yang membuka aplikasi lewat link GitHub Pages akan otomatis tersinkronisasi dengan Google Sheets pondok tanpa perlu memasukkan URL satu per satu.

### Langkah 2: Buat Repositori di GitHub
1. Login ke [https://github.com](https://github.com).
2. Klik tombol **`+`** di pojok kanan atas &rarr; pilih **New repository**.
3. Isi **Repository name**, misalnya: `e-imtihan-pesantren`.
4. Pilih **Public**.
5. Klik **Create repository**.

### Langkah 3: Upload File ke GitHub
1. Pada halaman repositori baru, klik tautan **uploading an existing file**.
2. Tarik dan lepaskan file **`index.html`** dan **`README.md`**.
3. Scroll ke bawah lalu klik tombol hijau **Commit changes**.

### Langkah 4: Aktifkan GitHub Pages
1. Buka tab **Settings** pada repositori Anda.
2. Di menu samping kiri, klik **Pages**.
3. Pada bagian **Build and deployment** &rarr; **Branch**:
   - Pilih branch **`main`**
   - Pilih folder **`/ (root)`**
   - Klik **Save**.
4. Tunggu sekitar 1–2 menit lalu refresh halaman **Settings > Pages**.
5. Link website Anda akan muncul di bagian atas, contohnya:
   ```text
   https://username-anda.github.io/e-imtihan-pesantren/
   ```
6. Bagikan link tersebut kepada Admin & para Ustadz — bisa langsung dibuka dari HP Android, iPhone, maupun Laptop!

---

## 📊 Cara Menghubungkan ke Google Sheets (Apps Script)

1. Buka [Google Sheets](https://sheets.google.com) dan buat Spreadsheet baru.
2. Klik menu **Ekstensi (Extensions)** &rarr; **Apps Script**.
3. Buka aplikasi E-Imtihan &rarr; masuk ke menu **Google Sheets & Panduan** &rarr; klik **Salin Kode Apps Script**.
4. Tempelkan kode ke editor Apps Script lalu simpan (**Ctrl + S**).
5. Klik **Terapkan (Deploy)** &rarr; **Deployment baru (New deployment)** &rarr; pilih jenis **Aplikasi web (Web app)**.
6. Atur:
   - **Jalankan sebagai**: `Saya (Me)`
   - **Yang memiliki akses**: `Siapa saja (Anyone)`
7. Klik **Terapkan**, selesaikan otorisasi izin Google, lalu salin URL berakhiran `/exec` ke aplikasi (atau ke `DEFAULT_GSHEET_URL` di `index.html`).

---

## 🛠️ Struktur Repositori GitHub

```text
e-imtihan-pesantren/
├── index.html   # Seluruh aplikasi E-Imtihan (HTML, Tailwind CSS, JS, XLSX, Sync Sheets)
└── README.md    # Dokumentasi & panduan pemasangan
```
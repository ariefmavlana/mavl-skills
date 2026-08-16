# 💼 CELEPARTY — BRIEFING TEKNIS & PANDUAN DEMONSTRASI KLIEN (UAT TERMIN 2)

Dokumen ini disusun sebagai panduan utama (*master guide*) bagi pengembang untuk mempresentasikan hasil kerja sistem **Celeparty** secara profesional, terstruktur, dan meyakinkan di hadapan klien (**Rizky Fadillah Hermawan**). 

Dokumen ini mencakup:
1. **Penjelasan Komprehensif Arsitektur & Fitur** yang dibangun dari awal hingga akhir.
2. **Alur Kerja & Instruksi Eksekusi** untuk menjalankan seluruh ekosistem layanan secara lokal.
3. **Skenario Pengujian UAT (*Step-by-Step Validation Script*)** guna membuktikan kesiapan sistem dengan data uji coba riil dan simulasi pembayaran.

---

## 1. Penjelasan Komprehensif Arsitektur & Fitur (*System Design & Features*)

Sistem Celeparty dibangun menggunakan arsitektur modern berbasis pemisahan fungsi (*Separation of Concerns* / SoC):
- **Aplikasi Antarmuka (*Frontend Client*):** Berbasis *Next.js 14 App Router* dengan optimasi kompilasi dinamis, manajemen keadaan menggunakan *Zustand*, dan *caching* optimal via *React Query*.
- **Layanan Konten (*Backend CMS & API*):** Berbasis *Strapi 5 Headless CMS* dengan mesin basis data *SQLite* (untuk fase pengembangan) yang mengelola logika bisnis utama, *lifecycle hooks*, dan otorisasi API berbasis peran (*Role-Based Access Control* / RBAC).
- **Layanan Pihak Ketiga (*Third-Party Services Integration*):** Gerbang pembayaran *Midtrans Snap* (mode *Sandbox* untuk simulasi) dan pengiriman surel transaksional via *Resend Email Service*.

### Diagram Arsitektur Integrasi (*System Integration Flow*)

```mermaid
sequenceDiagram
    autonumber
    actor Pelanggan as Pelanggan (Browser)
    participant FE as Next.js Frontend (Port 3000)
    participant BE as Strapi Backend (Port 1337)
    participant MT as Midtrans Payment Gateway
    participant RS as Resend Email Service

    Pelanggan->>FE: Buka detail tiket / produk rental
    FE->>BE: GET /api/tickets/:id (Publik & Terbuka)
    BE-->>FE: Return data produk & varian aktif
    Pelanggan->>FE: Isi form & klik bayar (checkout)
    FE->>BE: POST /api/transactions (Pembuatan order pending)
    FE->>MT: Pemicuan modal Midtrans Snap (Order ID kustom)
    Pelanggan->>MT: Melakukan pembayaran virtual account / CC
    MT->>FE: Redirect ke /cart/success (Client-side update)
    MT->>FE: POST /api/midtrans-webhook (Callback pembayaran)
    FE->>BE: PUT /api/transactions/:id (Update status settlement)
    FE->>BE: PUT /api/vendor-balance/update (Header rahasia x-internal-webhook-secret)
    FE->>RS: POST /api/send-eticket-email (Kirim PDF & QR Code)
    RS-->>Pelanggan: Surel masuk dengan tiket PDF scannable
```

### Rangkuman Fitur yang Telah Diimplementasikan (*Core Module Features*)

#### A. Penyempurnaan Tampilan & Data (*Taxonomy & Interface Polish*)
1. **Pembersihan Taksonomi:** Kategori *"Event"* telah sepenuhnya dihilangkan dari sistem untuk menyisakan klasifikasi produk yang bersih. Hubungan produk lama yang terikat dengan kategori tersebut telah direasosiasikan ke kategori produk fisik/sewa.
2. **Penyederhanaan UI:** Elemen penilaian bintang dan ulasan (*Rating & Review*) telah dihilangkan dari seluruh halaman antarmuka pengguna untuk menjaga desain tetap minimalis dan fokus pada fungsionalitas pemesanan.
3. **Kepatuhan Responsivitas Mobile:** Penyelarasan antarmuka pada resolusi ponsel pintar terkecil (`375px`) untuk menjamin tidak ada guliran horizontal (*horizontal layout overflow*) dan ukuran area sentuh minimum `44x44px` terpenuhi.

#### B. Modul Tiket & Check-in Venue (*Ticketing & Venue Check-in*)
1. **Pemesanan Berkelompok:** Pembeli dapat memesan tiket dalam jumlah banyak secara sekaligus, dengan kewajiban mengisi data pemegang tiket (*recipient name, email, WhatsApp, KTP/SIM*) secara individual pada keranjang belanja (*cart page*).
2. **Generator Barcode 17-Digit Unik:** Tiket yang terbayar akan otomatis dibuatkan kode unik sepanjang 17 karakter numerik dengan rumus: `8 digit timestamp terakhir + 8 karakter acak heksadesimal + 1 digit checksum Luhn`. Sistem memiliki algoritma pencobaan ulang (*retry logic*) maksimal 3 kali jika terjadi bentrokan kode (*code collision*).
3. **Penerbitan E-Ticket PDF:** Tiket dikemas dalam berkas *PDF* dinamis (menggunakan *PDFKit*) yang menyertakan informasi acara, data penerima, gambar kode respons cepat (*QR Code*), serta barisan kode batang (*barcode*). Berkas ini langsung dikirim ke email masing-masing penerima secara terpisah menggunakan *Resend Email Service*.
4. **Alat Pemindai Tiket Tiga Mode (*Triple-Mode Scanner*):** Antarmuka vendor menyediakan panel pemindaian tiket yang mendukung mode kamera perangkat (*zxing library camera stream*), mode simulasi pemindai USB (*USB laser barcode scanner keyboard emulation*), dan masukan kode manual (*manual code entry*).
5. **Log Audit & Pencegahan *Double-Scan*:** Setiap tiket hanya dapat digunakan satu kali untuk *check-in*. Pemindaian ulang akan memicu pesan peringatan berwarna merah lengkap dengan waktu verifikasi pertama kali dan staf yang bertugas. Seluruh riwayat pemindaian dicatat pada tabel audit `ticket-verifications` di basis data.

#### C. Modul Sewa Peralatan & Rekening Bersama (*Escrow & Equipment Rental*)
1. **Pembayaran Bertahap 2-Fase:** Produk sewa yang ditandai dengan bendera *escrow* mendukung pembayaran bertahap: pembayaran uang muka (*Down Payment* / DP) 30% di awal, diikuti dengan persetujuan dari vendor mitra, dan pembayaran pelunasan sisa 70% pada H-1 tanggal *loading* logistik.
2. **Pemisahan Jalur Webhook Midtrans:** Notifikasi pembayaran dialirkan melalui satu alamat API Next.js `/api/midtrans-webhook` yang memisahkan logika berdasarkan akhiran *Order ID*:
   - `{order_id}-DP` $\rightarrow$ memicu perubahan status transaksi menjadi `dp_paid`.
   - `{order_id}-REMAINING` $\rightarrow$ memicu perubahan status transaksi menjadi `fully_paid` dan status pembayaran utama menjadi `settlement`.
3. **Sistem Persetujuan Vendor (*Vendor Decision State Machine*):** Vendor mitra memiliki wewenang untuk menyetujui atau menolak pesanan masuk setelah DP dibayar. Jika ditolak, vendor wajib memasukkan alasan penolakan yang akan otomatis dikirimkan ke surel pelanggan bersama pemberitahuan pengembalian dana manual (*manual refund*).
4. **Penjadwal Otomatis (*Automated Scheduler*):** Mesin penjadwal asinkron (*cron job*) di *backend* berjalan secara otomatis setiap menit untuk memantau status tenggat waktu, mengirim surel pengingat pelunasan sisa 70% pada H-1 tanggal *loading* (pukul 08:00 AM), serta membatalkan pesanan secara otomatis (*expired*) jika tidak dilunasi hingga hari H acara.
5. **Ekspor Laporan Finansial:** Vendor dapat mengunduh daftar transaksi sewa dalam format berkas Excel spreadsheet (*.xlsx* berbasis *SheetJS*) dan daftar tiket dalam format *.csv*.

#### D. Modul Penawaran Kustom Negosiasi Offline (*Custom Quotation*)
1. **Penerbitan Invoice Negosiasi:** Admin dapat membuat entri penawaran kustom (*Custom Quotation*) melalui panel administrasi untuk memfasilitasi transaksi bernominal besar hasil negosiasi luring (*offline*).
2. **Tautan Checkout Instan:** Sistem menghasilkan tautan pembayaran unik berformat `{FRONT_URL}/pay/QT-YYYYMMDD-XXXX` dengan masa kedaluwarsa otomatis selama 7 hari.
3. **Integrasi Callback Khusus:** Pihak pengelola dapat menerima notifikasi sukses pembayaran dari Midtrans dengan identifikasi nomor pesanan berawalan `QT-` untuk mengaktifkan status pesanan secara otomatis tanpa campur tangan manual.

---

## 2. Alur Kerja & Eksekusi Layanan Lokal (*Runbook & Execution Guide*)

Untuk memastikan demo berjalan dengan mulus di laptop presentasi, jalankan layanan sesuai dengan urutan perintah berikut:

### Langkah 1: Jalankan Backend Strapi 5
Buka terminal baru pada direktori *backend*, pastikan berkas konfigurasi `.env` telah sesuai, lalu jalankan perintah berikut:
```powershell
# Berada di d:\MAVLANA\J.O.B\celeparty-dev\celeparty-strapi
npm run develop
```
*   **Verifikasi Keberhasilan:** Terminal akan menampilkan tabel informasi proyek dan log keberhasilan: `[2026-07-09 XX:XX:XX.XXX] info: Strapi started successfully`.
*   **Alamat API:** `http://localhost:1337`
*   **Alamat Panel Kontrol Admin:** `http://localhost:1337/admin`

### Langkah 2: Jalankan Frontend Next.js 14
Buka terminal baru lainnya pada direktori *frontend*, pastikan berkas `.env.local` telah terisi kredensial *gateway* pembayaran dan kunci API Strapi, lalu jalankan:
```powershell
# Berada di d:\MAVLANA\J.O.B\celeparty-dev\celeparty-fe
yarn dev
```
*   **Verifikasi Keberhasilan:** Terminal akan memproses kompilasi antarmuka dan menampilkan log: `✓ Ready in 2.5s` dan `- Local: http://localhost:3000`.
*   **Alamat Aplikasi:** `http://localhost:3000`

---

## 3. Skenario Pengujian UAT Klien (*Step-by-Step Validation Script*)

Gunakan skenario pengujian di bawah ini untuk mendemonstrasikan pembuktian kode secara langsung di hadapan klien:

### Skenario A: Uji E2E Alur Pembelian Tiket Berkelompok (Fase UAT 2)

| Urutan Langkah | Tindakan Operator | Harapan Hasil (*Expected Outcome*) | Status Klien |
| :---: | :--- | :--- | :---: |
| **1** | Buka halaman utama `http://localhost:3000/auth/login`. | Halaman login bermerek Celeparty termuat dengan animasi transisi yang halus. | `[ ]` |
| **2** | Masuk menggunakan akun pelanggan:<br>• Surel: `customer_celeparty@mail.com`<br>• Sandi: `PasswordDemo123!` | Pengguna berhasil diarahkan ke beranda (*dashboard* pelanggan) tanpa *error console*. | `[ ]` |
| **3** | Akses katalog tiket, temukan produk **Java Jazz Festival Celeparty 2026**, lalu klik untuk melihat detail. | Halaman detail tiket termuat dengan sukses (Respons `200 OK`, memuat varian harga tiket aktif, dan tidak menampilkan *error network*). | `[ ]` |
| **4** | Pilih varian tiket **Daily Pass - Friday**, ubah jumlah tiket (*quantity*) menjadi **3**, lalu klik **Beli Tiket**. | Item tiket masuk ke keranjang belanja dan halaman beralih secara otomatis ke `/cart`. | `[ ]` |
| **5** | Periksa bagian formulir pengunjung (*recipient forms*) di halaman keranjang belanja. | Muncul **3 formulir data penerima tiket terpisah** (Nama, Surel, WhatsApp, Tipe Identitas, Nomor Identitas). | `[ ]` |
| **6** | Isi data penerima dengan lengkap dan berbeda, lalu klik tombol **Bayar Sekarang**. | Modal *Midtrans Snap* terbuka di layar tanpa memuat ulang (*refresh*) halaman utama. | `[ ]` |
| **7** | Salin nomor *Virtual Account* bank yang tertera pada modal pembayaran. | Nomor pembayaran berhasil disalin ke papan klip (*clipboard*). | `[ ]` |
| **8** | Buka simulator Midtrans di tab baru browser: `https://simulator.sandbox.midtrans.com/` | Halaman simulator pembayaran *Midtrans Sandbox* termuat dengan sukses. | `[ ]` |
| **9** | Masukkan nomor *Virtual Account* tadi dan tekan tombol **Pay** (Bayar). | Simulator menampilkan status pembayaran **Success** (Transaksi Berhasil). | `[ ]` |
| **10** | Kembali ke tab aplikasi Celeparty. | Modal pembayaran otomatis tertutup dan halaman dialihkan ke `/cart/success` yang menampilkan rincian pesanan. | `[ ]` |
| **11** | Buka kotak masuk email masing-masing penerima tiket. | Surel masuk dari Celeparty melampirkan berkas **PDF E-Ticket** berisi data penerima, *QR Code*, dan *Barcode 17-digit*. | `[ ]` |

---

### Skenario B: Uji Scan & Validasi Tiket di Venue (Triple-Mode Scanner)

| Urutan Langkah | Tindakan Operator | Harapan Hasil (*Expected Outcome*) | Status Klien |
| :---: | :--- | :--- | :---: |
| **1** | Masuk sebagai vendor menggunakan akun:<br>• Surel: `vendor_celeparty@mail.com`<br>• Sandi: `PasswordDemo123!` | Vendor berhasil masuk dan memiliki akses ke dashboard mitra. | `[ ]` |
| **2** | Buka halaman verifikasi tiket: `http://localhost:3000/user/vendor/tickets`. | Panel kontrol pemindaian tiket termuat dengan pilihan mode: Kamera, USB Scanner, dan Input Manual. | `[ ]` |
| **3** | **Uji Mode Input Manual:** Masukkan kode barcode unik tiket 1 dari email Budi (contoh: `20260703C12A4F9E8`), klik **Verifikasi**. | Sistem menampilkan status berwarna hijau: `✅ TIKET VALID` beserta detail data pemegang tiket. | `[ ]` |
| **4** | **Uji Proteksi Pemindaian Ganda (*Double-Scan*):** Masukkan kembali kode tiket Budi yang sama dan klik **Verifikasi**. | Sistem menampilkan status berwarna merah: `⚠️ ALREADY USED` lengkap dengan waktu pemindaian pertama. | `[ ]` |
| **5** | **Uji Pemindaian Tiket Palsu:** Masukkan kode tiket acak (contoh: `99999999999999999`) dan klik **Verifikasi**. | Sistem menampilkan status berwarna merah: `❌ INVALID / NOT FOUND`. | `[ ]` |

---

### Skenario C: Uji Alur Pembayaran Escrow Bertahap 2-Fase (Fase UAT 3)

| Urutan Langkah | Tindakan Operator | Harapan Hasil (*Expected Outcome*) | Status Klien |
| :---: | :--- | :--- | :---: |
| **1** | Sebagai pelanggan, pesan produk **Sewa Panggung Utama & Sound System** yang memiliki opsi *escrow* aktif. | Tampilan keranjang menampilkan nominal DP 30% sebesar **Rp 4.500.000** dan sisa pelunasan 70% sebesar **Rp 10.500.000**. | `[ ]` |
| **2** | Lanjutkan ke pembayaran DP 30% menggunakan Midtrans Sandbox. | Pembayaran berhasil diproses dengan nomor pesanan berakhiran `-DP`. Status pesanan berubah menjadi `dp_paid` di database. | `[ ]` |
| **3** | Masuk sebagai vendor mitra pemilik produk sewa di dashboard order vendor. | Pesanan di atas muncul dengan opsi tombol **✓ Terima Pesanan** dan **✗ Tolak Pesanan**. | `[ ]` |
| **4** | Klik tombol **✗ Tolak Pesanan**, isi alasan: *"Jadwal bertabrakan dengan maintenance"* dan kirim. | Transaksi dibatalkan secara otomatis, pelanggan menerima notifikasi email penolakan beserta alasan resmi dari vendor. | `[ ]` |
| **5** | *(Ulangi pemesanan baru dan setujui)* Klik **✓ Terima Pesanan** pada order baru. | Status vendor berubah menjadi `approved`, pelanggan menerima notifikasi bahwa pesanan diterima dan sisa pelunasan 70% dapat dibayarkan. | `[ ]` |
| **6** | Masuk kembali sebagai pelanggan di menu pesanan, lalu klik tombol **Bayar Pelunasan (70%)**. | Modal pembayaran Midtrans Snap terbuka dengan nominal **Rp 10.500.000** (sisa 70%) dengan kode pesanan berakhiran `-REMAINING`. | `[ ]` |
| **7** | Selesaikan pelunasan sisa pembayaran 70% di simulator Midtrans. | Sistem memperbarui seluruh status pesanan menjadi `fully_paid` dan status utama menjadi `settlement`. Tombol bayar hilang digantikan dengan tautan **Lihat Invoice PDF**. | `[ ]` |

---

Dengan mengikuti struktur penjelasan di atas dan melakukan demonstrasi fungsionalitas secara langsung sesuai naskah simulasi UAT, Anda akan memberikan jaminan profesionalitas kelas korporat yang mutlak dan meyakinkan klien akan kestabilan sistem **Celeparty** secara nyata.

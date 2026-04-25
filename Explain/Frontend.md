# Panduan Mengubah Tampilan (Frontend) di Bagisto

Bagisto dibangun dengan framework **Laravel**. Sistem templating yang digunakan adalah **Blade** (`.blade.php`), dan untuk styling biasanya menggunakan **Tailwind CSS** serta **Vue.js / Alpine.js** untuk interaktivitas datanya.

Berikut adalah penjelasan folder dan file utama jika Anda ingin mengubah tampilan website:

## 1. Tampilan Halaman Depan (Toko / Frontend)
Struktur kode Bagisto berbasis "package" (modul). Sebagian besar kode tampilan bawaan toko berada di folder Webkul:
- **Lokasi Utama:** `packages/Webkul/Shop/src/Resources/views/`
- Di dalam folder ini, Anda akan menemukan struktur halaman seperti:
  - `components/` : Potongan-potongan UI web seperti header, footer, modal, tombol.
  - `home/` : Tampilan halaman utama (Beranda).
  - `products/` : Tampilan halaman detail produk dan daftar katalog.
  - `checkout/` : Tampilan keranjang dan proses pembayaran.

## 2. Tampilan Halaman Admin (Backend)
Jika Anda ingin mengubah tampilan khusus di dashboard panel admin:
- **Lokasi Utama:** `packages/Webkul/Admin/src/Resources/views/`

## 3. Direktori Custom Theme (Sangat Direkomendasikan!)
*Penting:* **Sebaiknya jangan mengubah kode secara langsung** di dalam folder `packages/Webkul/...`! Mengapa? Karena jika Anda melakukan *update* versi Bagisto di masa depan, semua perubahan Anda bisa tertimpa dan hilang.

**Cara yang Benar (Best Practice):** 
Ubah (Override) tampilan tersebut ke dalam folder tingkat atas Laravel Anda, yaitu:
- **Lokasi:** `resources/themes/` atau mem-publish vendor view ke `resources/views/vendor/shop/`
- Bagisto diprogram untuk selalu memprioritaskan membaca file di folder `resources/` terlebih dahulu sebelum membaca file bawaan di `packages/`. 

## 4. Assets: Gaya (CSS) dan Interaktivitas (JavaScript)
Jika Anda ingin mengganti warna, tipografi, grid layout, atau script slider:
- **Lokasi CSS/JS Shop Bawaan:** `packages/Webkul/Shop/src/Resources/assets/`
- **Lokasi CSS/JS Global:** `resources/css/` dan `resources/js/`
- *Catatan:* Setiap kali Anda mengubah file CSS atau JS, sistem tidak memuatnya secara instan. Anda perlu menyalakan kompilator aset (Vite) dengan cara menjalankan perintah `npm run dev` di terminal.

---

### Ringkasan Alur Mengedit Tampilan:
1. Pastikan dua server lokal sedang berjalan (di terminal berbeda):
   - Terminal 1: `php artisan serve` (untuk Logic PHP & Blade)
   - Terminal 2: `npm run dev` (untuk CSS & JavaScript)
2. Cari file `.blade.php` mana yang bertugas menampilkan fitur yang ingin Anda edit (misal list produk -> `products/index.blade.php`).
3. Tulis kode HTML baru atau ubah yang sudah ada.
4. Simpan (`Ctrl + S`), dan Browser akan langsung memuat otomatis perubahan yang Anda buat!

---

![Tampilan Homepage](./Home.png)

## Penjelasan Tampilan Homepage (Berdasarkan Gambar)

Jika melihat struktur dari referensi gambar halaman utama Anda (*Header dengan Logo Velocity dan Search Bar, Slider/Carousel besar "Get Ready For New Collection", Banner Promosi "Get UPTO 40% OFF"*), berikut penjelasan detail di mana bisa mengubah elemen-elemen tersebut:

### A. Logo dan Menu Bar Atas (Header)
Untuk mengganti Logo (Velocity), *Search Bar*, dan ikon (Keranjang/Akun):
- **Kode Tampilan Header:** `packages/Webkul/Shop/src/Resources/views/components/layouts/header/index.blade.php`
- **Ubah Teks Logo via Admin:** Masuk ke Admin Panel -> **Settings** -> **Theme** -> *(Pilih Tema Aktif)* -> Scroll ke bagian **Logo**.

### B. Gambar dan Tulisan Besar di Tengah (Slider Carousel)
Gambar model dengan teks "Get Ready For New Collection":
- **Kode Tampilan Carousel:** `packages/Webkul/Shop/src/Resources/views/components/carousel/index.blade.php`
- **Ubah Konten (Text, Gambar, Tombol):** Masuk ke Admin Panel -> **Settings** -> **Theme** -> **Image Carousel**.  *(Konten ini dinamis dari database, jangan ganti di kode jika hanya beda gambar).*

### C. Banner Promo di Bawah Slider
Tulisan "*Get UPTO 40% OFF on your 1st order SHOP NOW*":
- **Kode Dasar (Bungkus Utama):** `packages/Webkul/Shop/src/Resources/views/home/index.blade.php`
- **Isi/Teks & Gaya Warna Banner:** Masuk ke Admin Panel -> **Settings** -> **Theme** -> **Static Content** (berada dalam konfigurasi layout halaman utama). Anda bisa memodifikasi HTML-nya lho di panel admin ini!

*Ingat, selalu ikuti langkah "Override" di poin (3) jika Anda mengedit kode strukturnya di file `.blade.php` supaya modifikasi Anda aman saat sistem diperbarui.*
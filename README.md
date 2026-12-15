# 🏠 Website Kos Muslimah Humaira UMS

Selamat datang di repositori website **Kos Muslimah Humaira UMS**. Website ini dirancang dengan gaya desain modern ala *Apple.com* (clean, minimalis, tipografi besar, dan animasi halus) namun tetap menyesuaikan identitas "Muslimah" dengan sentuhan warna gradasi pink-ungu yang elegan.

Website ini dibuat dalam **satu file HTML tunggal** agar sangat mudah digunakan, di-hosting, dan dimodifikasi tanpa perlu instalasi rumit (seperti Node.js atau database).

---

## ✨ Fitur Utama

1. **Desain "Apple-Inspired"**: Menggunakan *whitespace* yang lega, tipografi modern, dan sudut membulat (*rounded corners*) yang konsisten.
2. **Glassmorphism Navbar**: Menu navigasi atas memiliki efek kaca buram (*blur*) yang tetap menempel (*sticky*) saat di-scroll.
3. **Animasi Scroll Halus**: Elemen website akan muncul secara perlahan (*fade-in-up*) saat pengguna menggulir halaman ke bawah.
4. **Bento Grid Layout**: Bagian fasilitas menggunakan tata letak kotak-kotak modern yang sedang tren.
5. **Fully Responsive**: Tampilan otomatis menyesuaikan dengan sempurna di HP, Tablet, dan Desktop.
6. **Integrasi WhatsApp Langsung**: Tombol "Pesan Sekarang" langsung mengarah ke chat WhatsApp dengan pesan template otomatis.

---

## 🛠️ Teknologi yang Digunakan

Website ini bersifat *frontend-only* dan menggunakan teknologi berikut via CDN (tidak perlu instalasi):
- **HTML5**: Struktur dasar halaman.
- **Tailwind CSS**: Framework CSS untuk styling yang cepat dan konsisten.
- **Google Fonts**: Menggunakan font *Plus Jakarta Sans* (mirip dengan SF Pro milik Apple).
- **Lucide Icons**: Ikon modern dan ringan.
- **Vanilla JavaScript**: Untuk animasi scroll, menu mobile, dan interaksi sederhana.

---

## 📑 Struktur & Penjelasan Isi Website

Karena semua kode ada dalam satu file, berikut adalah "Daftar Isi" berdasarkan **Section (Bagian)** dari atas ke bawah:

| No | Nama Section | Deskripsi Isi |
|----|--------------|---------------|
| 1 | **`<head>` & Konfigurasi** | Memuat Tailwind CSS, Font, Ikon, dan kustomisasi warna utama (`brand-500` untuk pink, `brand-600` untuk ungu). |
| 2 | **Navbar** | Logo "H", menu navigasi (Beranda, Fasilitas, Kamar, Galeri, Kontak), dan tombol "Pesan Sekarang". Otomatis berubah jadi *hamburger menu* di HP. |
| 3 | **Hero Section** | Bagian pembuka dengan judul besar bergradasi, deskripsi singkat, dua tombol Call-to-Action (CTA), dan gambar interior utama yang besar. |
| 4 | **Fasilitas (Bento Grid)** | Menampilkan keunggulan kos: 100% Muslimah, 5 Menit ke UMS, WiFi High-Speed, CCTV 24 Jam, dan Dapur Bersama. Menggunakan layout grid yang dinamis. |
| 5 | **Tipe Kamar** | 3 Kartu harga: **Standard** (Rp 800rb), **Premium** (Rp 1,2jt - *ditandai sebagai "Paling Laris"*), dan **VIP** (Rp 1,8jt). Masing-masing memiliki daftar fasilitas dan tombol WA. |
| 6 | **Galeri** | Tata letak gambar model *masonry* (kotak-kotak dengan ukuran bervariasi) untuk menampilkan foto kamar, kamar mandi, dapur, dan ruang tamu. |
| 7 | **Kontak & Lokasi** | Bagian berlatar gelap (*dark mode*) yang berisi ajakan bertindak, alamat lengkap, nomor telepon, tombol WA besar, dan placeholder peta. |
| 8 | **Footer** | Hak cipta, navigasi cepat, link legal (Syarat & Ketentuan), dan ikon media sosial. |

---

## 🚀 Cara Menjalankan

Karena tidak memerlukan *build tools*, caranya sangat mudah:

1. Pastikan Anda memiliki file `index.html` dan `README.md` ini dalam satu folder.
2. Klik kanan pada file `index.html`.
3. Pilih **"Open with"** (Buka dengan) -> **Google Chrome**, **Microsoft Edge**, atau **Safari**.
4. Website langsung berjalan! Pastikan Anda terhubung ke internet agar font, ikon, dan gambar bisa dimuat.

---

## ⚙️ Panduan Kustomisasi (Cara Mengubah Isi)

Buka file `index.html` menggunakan text editor (seperti VS Code, Notepad++, atau Sublime Text), lalu cari bagian berikut untuk diubah:

### 1. Mengganti Nomor WhatsApp
Cari teks `https://wa.me/6281234567890`. Ganti `6281234567890` dengan nomor WhatsApp Anda (gunakan kode negara `62`, jangan pakai `08`).
> *Contoh:* `https://wa.me/6281234567890?text=Halo,%20saya%20tertarik%20dengan%20Tipe%20Premium`

### 2. Mengganti Foto/Gambar
Cari tag `

 ![](` yang memiliki atribut `src="https://images.unsplash.com/..."`. Ganti URL tersebut dengan:
- URL gambar Anda sendiri (jika diupload ke hosting/imgur).
- Atau nama file gambar lokal (misal: `src="foto-kamar-1.jpg"` jika foto ada di folder yang sama).

### 3. Mengubah Warna Tema
Jika ingin mengganti warna pink/ungu, cari bagian `<script>` di dalam `<head>` yang berisi `tailwind.config`. Ubah kode hex pada bagian `brand`:
```javascript
colors: {
    brand: {
        50: '#fdf2f8', // Warna sangat muda (background)
        500: '#ec4899', // Warna utama (Pink)
        600: '#db2777', // Warna hover/lebih gelap
    }
}

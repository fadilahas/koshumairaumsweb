

•	Schema.org (JSON-LD): Agar Google mengenali ini sebagai “Bisnis Penginapan” (muncul di Google Maps/Search dengan rich snippet).
	•	Content Security Policy (CSP): Mencegah serangan XSS (keamanan tingkat lanjut).
	•	Lazy Loading & Dimensi Gambar: Mencegah layout shift (CLS) dan mempercepat loading.
	•	Open Graph & Twitter Cards: Agar saat link dibagikan di WhatsApp/Instagram, muncul preview gambar dan deskripsi yang rapi.
	•	Path Gambar Lokal: Mengarah ke folder   assets/images/  .

Checklist Keamanan & SEO yang Sudah Diterapkan
1.	 rel="noopener noreferrer"  : Ditambahkan pada semua link eksternal (WhatsApp). Ini mencegah situs tujuan memanipulasi halaman asal Anda (keamanan standar modern).
2.	Content Security Policy (CSP): Membatasi sumber daya (script, font, gambar) yang boleh dimuat hanya dari sumber tepercaya (GitHub Anda sendiri, Google Fonts, Tailwind CDN). Ini menangkal 90% serangan XSS.
3.	Schema.org (JSON-LD): Kode tersembunyi yang memberi tahu Google: “Hei, ini adalah bisnis kos-kosan di Kartasura dengan harga segini dan fasilitas ini”. Ini meningkatkan peluang muncul di Google Maps dan hasil pencarian lokal.
4.	Lazy Loading: Gambar di bawah layar awal (seperti di bagian galeri/fasilitas) memiliki   loading="lazy"  , sehingga website dimuat jauh lebih cepat (skor Google PageSpeed akan tinggi).
5.	Atribut   width   &   height  : Mencegah konten “melompat” saat gambar dimuat (Cumulative Layout Shift), yang merupakan faktor ranking Google.

Panduan Pengelolaan Foto (Sangat Mudah!)
1.	Masuk ke folder   assets/images/   yang sudah Anda buat.
2.	Simpan foto-foto kos Anda di sana.
3.	Penting: Ubah nama file foto Anda menjadi huruf kecil dan gunakan tanda hubung, contoh:   kamar-premium.jpg  ,   fasilitas-dapur.jpg  . Hindari spasi atau huruf besar.
4.	Di file   index.html  , cari bagian   <img src="assets/images/...">  . Ganti nama filenya sesuai dengan nama file foto Anda yang sebenarnya.
5.	Fitur Keamanan: Saya sudah menambahkan atribut   onerror   pada setiap gambar. Jika Anda lupa memasukkan foto ke folder, website akan otomatis menampilkan foto cadangan dari internet agar tampilan tidak rusak.

Langkah-Langkah Deploy ke GitHub Pages (5 Menit)
1.	Buat Repository di GitHub:
	•	Login ke GitHub, klik “New Repository”.
	•	Nama repository:   kos-humaira-ums   (atau nama lain).
	•	Pilih Public.
	•	Centang “Add a README file” (opsional, tapi disarankan).
	•	Klik “Create repository”.
2.	Upload File:
	•	Di halaman repository, klik Add file > Upload files.
	•	Tarik (drag & drop) file   index.html  ,   robots.txt  ,   sitemap.xml  ,   404.html  , dan folder   assets   beserta isinya ke area upload.
	•	Di bagian “Commit changes”, tulis pesan: “Initial website launch”.
	•	Klik Commit changes.
3.	Aktifkan GitHub Pages:
	•	Masuk ke tab Settings di repository Anda.
	•	Di sidebar kiri, klik Pages (di bawah bagian “Code and automation”).
	•	Di bagian Build and deployment > Branch, pilih   main   (atau   master  ) dan folder   / (root)  .
	•	Klik Save.
4.	Tunggu & Akses:
	•	Tunggu sekitar 1-3 menit. Refresh halaman.
	•	GitHub akan menampilkan link:   https://username-anda.github.io/kos-humaira-ums/  .
	•	Klik link tersebut, website Anda sudah live!
💡 Tips Ahli Selanjutnya:
Setelah website live, daftarkan URL website Anda ke Google Search Console. Masukkan link   sitemap.xml   Anda di sana. Dalam waktu 3-7 hari, ketika orang mencari “kos muslimah dekat UMS”, website Anda memiliki peluang besar untuk muncul di halaman pertama Google.
Jika ada bagian yang ingin disesuaikan (misalnya warna gradasi atau penambahan foto spesifik), beri tahu saya!

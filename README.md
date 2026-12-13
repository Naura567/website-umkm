# Website Profil UMKM - Bakpia.id

Website statis untuk memperkenalkan profil, produk, galeri, dan kontak UMKM Bakpia.id, bakpia khas Yogyakarta.

## Fitur

- Beranda profil UMKM dengan tombol promo.
- Halaman tentang, produk, galeri, dan kontak.
- Katalog produk dinamis dari `data/products.json` memakai Fetch API, lengkap dengan filter kategori dan status loading, empty, success, serta error.
- FAQ produk dengan accordion Bootstrap.
- Galeri media (gambar dan audio).
- Form kontak dengan validasi aksesibel (Constraint Validation API) dan preferensi pengguna yang tersimpan di `localStorage`.
- Tampilan responsif dengan custom CSS dan Bootstrap 5.

## Struktur Folder

- index.html
- tentang.html
- produk.html
- galeri.html
- kontak.html
- css/
- js/
- data/
- img/
- audio/

## Cara Menjalankan

Jalankan menggunakan Live Server atau server statis lokal, lalu buka `index.html`. Katalog produk memakai `fetch()`, sehingga tidak berjalan jika halaman dibuka langsung lewat `file://`.

## Live URL

https://naura567.github.io/website-umkm/

## Catatan Quality Assurance

- Console: tidak ada error dari kode proyek pada kelima halaman.
- Network: CSS, JavaScript, gambar, `data/products.json`, dan Bootstrap (CDN) termuat.
- Responsive: layout dicek pada lebar mobile dan desktop, tanpa overflow horizontal.
- Lighthouse: (isi skor Accessibility, Performance, SEO, dan Best Practices setelah audit dijalankan)
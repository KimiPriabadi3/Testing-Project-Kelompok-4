12/17/2026 at 12:33 PM
Membuat API Test (white box) untuk website Erigo (https://erigostore.co.id) untuk semua anggota kelompok menggunakan Postman
API yang diuji: Shopify Ajax API (publik, tanpa token), karena website Erigo dibangun di atas Shopify
Membuat 5 skenario berbeda untuk 4 anggota kelompok

Dean - Produk
1. GET - Daftar Produk
2. GET - Daftar Produk dengan Limit 5
3. GET - Daftar Produk Halaman 2
4. GET - Daftar Produk dengan Limit Bukan Angka
5. GET - Detail Produk

Altaf - Detail, Koleksi, dan Pencarian
1. GET - Detail Produk yang Tidak Ada
2. GET - Daftar Koleksi
3. GET - Produk dalam Satu Koleksi
4. GET - Cari Produk "kaos"
5. GET - Cari Kata yang Tidak Ada

Ana - Tambah ke Keranjang
1. POST - Tambah Produk ke Keranjang
2. POST - Tambah Varian yang Tidak Ada
3. POST - Tambah dengan Quantity Negatif
4. POST - Tambah Melebihi Stok
5. GET - Tambah ke Keranjang dengan Method Salah

Nayla - Kelola Keranjang
1. GET - Lihat Isi Keranjang
2. POST - Ubah Jumlah Item Menjadi 3
3. POST - Hapus Item dengan Quantity 0
4. POST - Tambah Catatan Keranjang
5. POST - Kosongkan Keranjang


Skenario lain menyusul dan akan ditambahkan di laporan berikutnya
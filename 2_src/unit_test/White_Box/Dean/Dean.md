Menyiapkan white box test (Postman) untuk website Erigo, bagian Produk
API: Shopify Ajax API (publik, tanpa token)

Skenario yang akan dites:
1. GET - Daftar produk
2. GET - Daftar produk dengan limit 5
3. GET - Daftar produk halaman 2
4. GET - Daftar produk dengan limit bukan angka
5. GET - Detail produk

Detail endpoint dan expected result:
1. GET https://erigostore.co.id/products.json
   Expected: 200 OK, daftar produk tidak kosong, setiap produk punya title dan handle
2. GET https://erigostore.co.id/products.json?limit=5
   Expected: 200 OK, tepat 5 produk
3. GET https://erigostore.co.id/products.json?limit=5&page=2
   Expected: 200 OK, maksimal 5 produk, berbeda dari halaman 1
4. GET https://erigostore.co.id/products.json?limit=abc
   Expected: 200 OK, tidak error, tetap menampilkan produk
5. GET https://erigostore.co.id/products/erigo-progressive-tee-the-flag-white-kaos-unisex.js
   Expected: 200 OK, handle sesuai, ada 5 varian ukuran

Menyiapkan white box test (Postman) untuk website Erigo, bagian Detail, Koleksi, dan Pencarian
API: Shopify Ajax API (publik, tanpa token)

Skenario yang akan dites:
1. GET - Detail produk yang tidak ada
2. GET - Daftar koleksi
3. GET - Produk dalam satu koleksi
4. GET - Cari produk "kaos"
5. GET - Cari kata yang tidak ada

Detail endpoint dan expected result:
1. GET https://erigostore.co.id/products/produk-tidak-ada-123.js
   Expected: 404 Not Found
2. GET https://erigostore.co.id/collections.json
   Expected: 200 OK, daftar koleksi tidak kosong
3. GET https://erigostore.co.id/collections/all-pants/products.json?limit=3
   Expected: 200 OK, maksimal 3 produk celana
4. GET https://erigostore.co.id/search/suggest.json?q=kaos
   Expected: 200 OK, ada produk kaos di hasil
5. GET https://erigostore.co.id/search/suggest.json?q=xyzqwe123
   Expected: 200 OK, hasil produk kosong


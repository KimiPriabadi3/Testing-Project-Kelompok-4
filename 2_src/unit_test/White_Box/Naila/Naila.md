Menyiapkan white box test (Postman) untuk website Erigo, bagian Kelola Keranjang
API: Shopify Ajax API (publik, tanpa token)

Skenario yang akan dites:
1. GET - Lihat isi keranjang
2. POST - Ubah jumlah item menjadi 3
3. POST - Hapus item dengan quantity 0
4. POST - Tambah catatan keranjang
5. POST - Kosongkan keranjang

Detail endpoint dan expected result:
1. GET https://erigostore.co.id/cart.js
   Expected: 200 OK, ada item_count, items, total_price, currency
2. POST https://erigostore.co.id/cart/change.js
   Expected: 200 OK, quantity menjadi 3
3. POST https://erigostore.co.id/cart/change.js
   Expected: 200 OK, item hilang, item_count = 0
4. POST https://erigostore.co.id/cart/update.js
   Expected: 200 OK, note tersimpan
5. POST https://erigostore.co.id/cart/clear.js
   Expected: 200 OK, keranjang kosong, note tidak ikut terhapus
# Testing-Project-Kelompok-4

Project AOL mata kuliah ISYS6338003 Testing and Systems Implementation (Binus University).

## Anggota Kelompok
- **Ratu Anazilah** (Ketua)
- **Naila Alya Fahriza**
- **Dean Danendra Athaya Electra**
- **Muhammad Altaf Baihaqi Priabadi**

## Sistem yang Diuji
Erigo (web): https://erigostore.co.id

## Ruang Lingkup
Setiap anggota mengerjakan 5 skenario black box dan 5 skenario white box.

| PIC | Black Box | White Box (API) |
|---|---|---|
| Dean Danendra Athaya Electra | Beranda dan navigasi | Produk |
| Ratu Anazilah | Produk dan keranjang | Tambah ke keranjang |
| Muhammad Altaf Baihaqi Priabadi | Pencarian dan kategori | Koleksi dan pencarian |
| Naila Alya Fahriza | Halaman informasi | Kelola keranjang |

Selain skenario individu, terdapat 5 skenario black box tim:

| ID | Skenario | PIC |
|---|---|---|
| TIM-01 | Alur belanja lewat pencarian sampai keranjang | Dean |
| TIM-02 | Ubah jumlah dan hapus produk di keranjang | Ratu |
| TIM-03 | Navigasi menu Produk ke setiap kategori | Altaf |
| TIM-04 | Tampilan mobile (responsif) | Naila |
| TIM-05 | Pencarian kosong dan halaman tidak ada | Dean |

Pengujian tidak melanjutkan ke tahap checkout atau pembayaran.

## Tools
- Postman (white box, API testing)
- Playwright dengan pytest (black box individu, UI automation)
- Manual (black box tim)

## Struktur Folder
| Folder |
|---|
| `1_project` |
| `2_src` |
| `3_docs` |
| `4_keys` |
| `5_plugins` |

## Catatan
- Kredensial disimpan di file `.env` lokal dan tidak di-commit.
- Penggunaan AI dideklarasikan pada AI Use Declaration Form.

## Lisensi
Apache License 2.0

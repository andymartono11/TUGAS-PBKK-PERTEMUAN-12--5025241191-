# PBKK Pertemuan 12 — CRUD dalam CI

| Identitas | Keterangan |
| --- | --- |
| Nama | Antonius Andy Martono |
| NRP | 5025241191 |
| Kelas | PBKK-C |
| Pertemuan | 12 |

## Tujuan

Melanjutkan ShopEase dari Pertemuan 11 untuk menerapkan CRUD kategori dan produk melalui halaman admin CodeIgniter 4. Admin dapat menambah, melihat, mengubah, serta menghapus data. Pertemuan ini menambahkan penghapusan produk secara permanen dengan konfirmasi.

## Teknologi dan arsitektur

ShopEase menggunakan PHP 8.2, CodeIgniter 4.7.6, Composer, SQLite, Bootstrap 5, HTML, CSS, dan JavaScript.

| Komponen | Peran |
| --- | --- |
| [Routes](./app/Config/Routes.php) dan [AuthFilter](./app/Filters/AuthFilter.php) | Memetakan URL dan membatasi operasi pengelolaan untuk admin. |
| [CategoryController](./app/Controllers/CategoryController.php) dan [CategoryModel](./app/Models/CategoryModel.php) | Menangani CRUD kategori dan mencegah penghapusan kategori yang masih dipakai produk. |
| [ProductController](./app/Controllers/Admin/ProductController.php) dan [ProductModel](./app/Models/ProductModel.php) | Menangani CRUD produk, validasi data, dan perubahan status aktif. |
| [Tampilan admin](./app/Views/admin/) | Menampilkan daftar, formulir, notifikasi, dan dialog konfirmasi penghapusan. |
| [Migrasi dan seeder](./app/Database/) | Menyiapkan tabel, relasi kategori dengan produk, serta data dan akun demo. |

## Hasil demo

Tangkapan layar di bawah berasal dari Pertemuan 11 dan memperlihatkan fitur yang juga tersedia pada Pertemuan 12. Fitur baru **Hapus Produk** dijelaskan pada langkah 8.

### 1. Membaca kategori

Halaman **Manajemen Kategori** menampilkan Aksesoris, Fashion, dan Elektronik beserta slug dan tombol pengelolaannya.

![Daftar kategori di halaman admin](./img/KATEGORI_ADMIN.png)

### 2. Menambah kategori

Kategori **TEST** tampil dengan slug `test` dan notifikasi **Kategori berhasil ditambahkan**.

![Kategori TEST ditambahkan](./img/TAMBAH-KATEGORI.png)

### 3. Membuka formulir edit kategori

Formulir **Edit Kategori** memuat nama **Aksesoris**. Admin dapat mengubah nama dan deskripsi melalui formulir ini.

![Formulir edit kategori Aksesoris](./img/EDIT-KATEGORI_ADMIN.png)

### 4. Menghapus kategori

Tabel kembali menampilkan tiga kategori awal dan halaman menampilkan notifikasi **Kategori berhasil dihapus**.

![Daftar kategori setelah penghapusan](./img/DELETE-KATEGORI.png)

### 5. Menambah dan membaca produk di admin

Halaman **Manajemen Produk** menampilkan notifikasi **Produk berhasil ditambahkan**. Baris **TEST** mencantumkan harga Rp100.000, stok 10, dan status **Active**. Tombol **Edit** membuka formulir untuk mengubah data produk.

![Produk TEST di tabel admin setelah ditambahkan](./img/TAMBAH_PRODUK_SUDAH-DI-EDIT.png)

### 6. Membaca produk di katalog

Pada tangkapan layar katalog ini, kartu **TEST** menampilkan foto bola basket, kategori **Elektronik**, dan harga Rp10.000.

![Produk TEST di katalog publik](./img/PRODUK-BERHASIL-DITAMBAHKAN-DI-KATALOG.png)

### 7. Menonaktifkan produk

Setelah admin memilih **Nonaktifkan**, baris **TEST** tetap tampil di daftar admin dengan status **Inactive**. Produk nonaktif disembunyikan dari katalog publik.

![Produk TEST berstatus nonaktif di halaman admin](./img/NONAKTIFKAN-PRODUK.png)

### 8. Menghapus produk secara permanen

Di **Admin → Kelola Produk**, klik **Hapus** pada baris produk dan periksa nama produk di dialog. Klik **Ya, Hapus** untuk mengirim permintaan POST dengan token CSRF. Jika berhasil, aplikasi menampilkan **Produk berhasil dihapus**. Baris produk dihapus dari database sehingga hilang dari daftar admin dan katalog publik.

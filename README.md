# Petal & Bloom — Website Toko Bunga (Laragon + PHP + MySQL)

Project ini adalah website katalog dan pemesanan Petal & Bloom. Katalog, variasi ukuran, harga, stok, pelanggan, dan pesanan disimpan di MySQL. Keranjang sementara disimpan di browser pelanggan.

## Fitur pelanggan

- Katalog: satu produk ditampilkan satu kali, bukan dibuat menjadi produk terpisah untuk setiap ukuran.
- Saat produk dibuka, pelanggan dapat memilih variasi ukuran bucket:
  - Mini (XS): 15–20 cm
  - Small (S): 20–25 cm
  - Medium (M): 25–30 cm
  - Large (L): 30–40 cm
  - Jumbo (XL): 40–50 cm atau lebih
- Setiap ukuran memiliki harga tersendiri. Ukuran yang harga-nya belum diisi admin akan tampil sebagai belum tersedia.
- Pelanggan dapat menulis request warna bucket dan tulisan kartu ucapan pada detail produk.
- Keranjang menampilkan ukuran, harga, request warna, dan kartu ucapan. Pelanggan dapat mengubah jumlah, menghapus produk, atau kembali menambah produk lain.
- Checkout menyimpan nama, nomor WhatsApp, tanggal pesanan, metode penerimaan, alamat jika delivery, metode pembayaran, dan catatan untuk penjual.
- Ongkos kirim dihitung menggunakan tarif tetap yang diatur di `api/config.php`.
- Setelah pesanan tersimpan, tombol WhatsApp membuka chat penjual dengan detail pesanan yang sudah terisi. Pelanggan tetap perlu menekan tombol Kirim di WhatsApp.

## Fitur admin

- Login admin.
- Dashboard pesanan, pelanggan, stok, dan laporan.
- Tambah/edit produk dan foto.
- Atur harga untuk setiap ukuran bucket pada satu produk.
- Ukuran yang harga-nya dikosongkan tidak ditawarkan kepada pelanggan.
- Kelola status pesanan dan lihat detail ukuran, request warna, kartu ucapan, tanggal, serta metode penerimaan.

## 1. Persiapan

Pastikan sudah terpasang:
- Laragon (Apache dan MySQL)
- Visual Studio Code
- Browser (Chrome / Edge)

## 2. Pasang folder project ke Laragon

1. Ekstrak folder `petal_bloom_laragon`.
2. Pindahkan folder tersebut ke `C:\laragon\www\petal_bloom_laragon`.
3. Buka Laragon, lalu klik **Start All**.
4. Pastikan Apache dan MySQL berjalan.

## 3. Buat / perbarui database

### Jika membuat database baru

1. Buka HeidiSQL atau phpMyAdmin dari Laragon.
2. Jalankan seluruh file `database/petal_bloom.sql`.

### Jika sebelumnya sudah memakai database Petal & Bloom

Jangan hapus database lama. Jalankan **sekali saja** file `database/migration_variants_checkout.sql` untuk menambahkan kolom variasi ukuran, request warna, kartu ucapan, tanggal pesanan, dan ongkos kirim.

## 4. Atur koneksi database

Buka `api/db.php`. Pengaturan bawaan Laragon biasanya:

```php
$host = '127.0.0.1';
$database = 'petal_bloom';
$username = 'root';
$password = '';
```

Jika MySQL Laragon memakai password, ubah nilai `$password`.

## 5. Atur WhatsApp penjual dan ongkos kirim

Buka `api/config.php`:

```php
return [
    'seller_whatsapp' => '628xxxxxxxxxx',
    'delivery_fee' => 0,
];
```

- Ganti `628xxxxxxxxxx` dengan nomor WhatsApp penjual, tanpa tanda `+`, spasi, atau angka `0` di depan. Contoh format Indonesia: `6281234567890`.
- Ganti `delivery_fee` dengan ongkos kirim tetap dalam Rupiah. Nilai `0` berarti ongkir gratis. Jika ongkir berbeda berdasarkan lokasi, tarif tetap ini perlu disesuaikan atau diganti dengan perhitungan ongkir berdasarkan wilayah.

## 6. Buka project di Visual Studio Code

1. Buka Visual Studio Code.
2. Pilih **File → Open Folder**.
3. Pilih `C:\laragon\www\petal_bloom_laragon`.
4. Buka website melalui browser, bukan dengan klik dua kali file HTML.

Alamat:
- `http://localhost/petal_bloom_laragon/`
- atau `http://petal_bloom_laragon.test/` jika Auto Virtual Hosts Laragon aktif.

## 7. Login admin

Akun demo dibuat otomatis saat API pertama kali dipanggil:
- Username: `admin`
- Password: `bunga123`

Gunakan menu titik tiga (⋮) → **Login Admin**. Ganti password demo sebelum website dipublikasikan.

## 8. Mengatur harga ukuran produk

1. Login admin.
2. Buka menu **Produk**.
3. Klik **Edit** pada produk atau **Tambah Produk**.
4. Isi harga Mini, Small, Medium, Large, dan/atau Jumbo sesuai harga toko.
5. Kosongkan ukuran yang tidak dijual.
6. Simpan. Katalog pelanggan akan menampilkan harga mulai dari harga variasi termurah yang tersedia.

Untuk produk lama, harga lama otomatis dipakai sebagai harga Medium (M) sampai admin mengatur harga ukuran lainnya.

## 9. Catatan teknis

- Pastikan ekstensi PHP `pdo_mysql` aktif.
- Buka website melalui `localhost` atau domain `.test`, bukan `file:///...`.
- Jika muncul error kolom database tidak ditemukan, pastikan migration dijalankan pada database lama.
- Tombol WhatsApp hanya membuka aplikasi/halaman WhatsApp dengan teks pesanan yang sudah disiapkan. Pengiriman pesan tetap dilakukan oleh pelanggan.

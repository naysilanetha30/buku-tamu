# Buku Tamu Kampus

## Identitas
Nama dan NIM: Naysila Netha Khallifa Za - A12.2025.07378
Tema: Buku Tamu / Form Kontak

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) dan menampilkan respons.
Belum menyimpan permanen atau mengirim email.

## Cara menjalankan
Kebutuhan: Laragon, Apache, PHP 8.x, mbstring.
Folder: C:\laragon\www\buku-tamu
URL: http://localhost/buku-tamu/index.php

## Aturan input
Nama: wajib, maksimal 80 karakter setelah trim.
Email: format valid, maksimal 120 karakter.
Pesan: wajib, maksimal 500 karakter setelah trim.

## Hasil uji aktual
- W9-01: Kosongkan nama, isi email & pesan valid -> Browser menahan submit dengan peringatan wajib isi (Lulus)
- W9-02: Isi email "rani" -> Browser menahan submit karena format email tidak valid (Lulus)
- W9-03: Klik label Nama, Email, Pesan -> Fokus berpindah ke masing-masing kolom input (Lulus)
- W9-04: Tekan Tab sampai tombol Kirim -> Urutan fokus berpindah berurutan dan terlihat jelas (Lulus)
- W9-05: Lebar layar 360px -> Tampilan form responsif tanpa gulir horizontal (Lulus)
- W10-01: Buka latihan.php dengan jumlah=1, status="aktif" -> Tampil "Jumlah pesan: 1" dan "Form siap." (Lulus)
- W10-02: Ubah jumlah=3 -> Tampil "Jumlah pesan: 3" dan "Form siap." (Lulus)
- W10-03: Ubah status="tutup" -> Tampil "Jumlah pesan: 3" dan "Form ditutup." (Lulus)
- Cek lingkungan & tujuan: PHP 8.1.10 dengan mbstring tersedia; submit form mengarah ke proses.php tanpa 404 (Lulus)
- W11-01 s.d. W11-04 (Versi 1 kolom): Nama Rani tampil, spasi tepi ter-trim, akses GET ditolak 405, ketidakcocokan atribut name menghasilkan nilai kosong lalu dipulihkan (Lulus)
- W11-05: Kirim nama Rani, email rani@example.com, pesan Halo kampus -> Ketiga nilai tampil sesuai isian (Lulus)
- W11-06: Kirim pesan <b>Halo</b> -> Tag tampil literal sebagai teks biasa tanpa menjadi tebal berkat htmlspecialchars (Lulus)
- W11-07: Kirim pesan dua baris -> Baris baru tetap terjaga sesuai white-space: pre-wrap (Lulus)
- W11-08: Akses langsung proses.php via address bar -> Permintaan GET ditolak dengan status 405 (Lulus)
- W12-01: Data normal (Rani, rani@example.com, Halo kampus) -> Data diterima dan tampil lengkap (Lulus)
- W12-02: Nama diisi spasi saja -> Ditolak dengan peringatan nama wajib diisi (Lulus)
- W12-03: Email diisi rani@ -> Ditolak dengan peringatan format email belum valid (Lulus)
- W12-04: Pesan diisi spasi saja -> Ditolak dengan peringatan pesan wajib diisi (Lulus)
- W12-05: Nama 80 dan 81 karakter -> 80 lolos, 81 ditolak melebihi batas (Lulus)
- W12-06: Pesan 500 dan 501 karakter -> 500 lolos, 501 ditolak melebihi batas (Lulus)
- W12-07: Email valid 120 dan 121 karakter -> 120 lolos, 121 ditolak melebihi batas (Lulus)
- W12-08: Pesan berisi <b>Halo</b> -> Tercetak apa adanya tanpa dieksekusi sebagai tag HTML (Lulus)
- W12-09: Buka proses.php langsung di address bar -> Ditolak dengan pesan gunakan form untuk mengirim data (Lulus)

## Perbaikan
-

## Catatan perbaikan
- Tidak ditemukan bug atau kegagalan fungsi pada kode, seluruh pengujian dari Minggu 9 hingga Minggu 12 lulus sesuai ketentuan.

## Luaran akhir
Tautan repository: https://github.com/naysilanetha30/buku-tamu
Tautan video: https://drive.google.com/file/d/1Jbjloo9YO6TfzIi1EfKEFKodyEv7r4C6/view?usp=sharing
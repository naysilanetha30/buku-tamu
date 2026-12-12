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

## Perbaikan
-

## Luaran akhir
Tautan repository: https://github.com/naysilanetha30/buku-tamu
Tautan video: AKAN DIISI SETELAH MINGGU 12
# Blush Diary — Kas Tim

Aplikasi kas tim mobile-friendly dengan dashboard, transaksi pemasukan/pengeluaran, impor Excel, ekspor CSV, album dokumentasi, referensi kuliner, serta sinkronisasi Firebase.

## Publikasi

- GitHub Pages: https://me-tya.github.io/Blackpink/
- Repository: https://github.com/me-tya/Blackpink
- Firebase project: `blackpink-47d86`

## Akses tanpa login (mulai v29)

Aplikasi langsung terbuka tanpa login Google. Setiap perangkat otomatis masuk secara anonim (Firebase Anonymous Auth) dan dapat melihat serta mencatat kas.

1. Firebase Console → Authentication → Sign-in method → **Anonymous** → Enable → Save.
2. Salin `firestore.rules` ke Firestore Database → Rules → **Publish**; salin `storage.rules` ke Storage → Rules → **Publish**.
3. Superadmin masuk dengan **Masuk Google (superadmin)**, lalu menu profil → **Atur PIN admin**.
4. Anggota yang perlu akses admin memilih menu profil → **Masuk mode admin (PIN)**. Nama untuk catatan audit diatur lewat **Atur nama saya**.

Catatan: siapa pun yang mengetahui tautan aplikasi dapat melihat dan mengubah data kas.

## Login dan role (Google)

1. Aktifkan Google Authentication dan Cloud Firestore pada Firebase.
2. Salin isi `firestore.rules` ke tab **Firestore Database → Rules**, lalu klik **Publish**.
3. Login pertama kali, lalu ambil UID akun Google dari Firebase Authentication.
4. Buat dokumen Firestore `members/{UID}` dengan field `name` (string), `email` (string sama dengan Gmail akun), dan `role` (string `admin`). Admin pertama ini kemudian dapat mengundang anggota dari **ikon profil → Pengaturan → Pengguna**.
5. Admin memasukkan nama, Gmail, tanggal lahir, role, serta foto. Pemilik Gmail mengaktifkan akun dengan login Google memakai alamat yang sama.

Role `admin` atau `superadmin` mengelola pengguna dan pengaturan. Role `bendahara` dapat mengelola transaksi. Anggota dapat mencatat transaksi dan mengelola item album miliknya.

## Album dan foto

- Tab **Dokumentasi** menerima unggahan foto.
- Tab **Referensi kuliner** dapat menyimpan tautan tempat makan dan URL thumbnail gambar. Untuk thumbnail, gunakan URL gambar langsung yang dapat dibuka publik.
- Unggahan cloud memerlukan Firebase Storage. Project Firebase baru saat ini meminta paket Blaze untuk Storage; jangan aktifkan billing sebelum pengelola menyetujui biayanya. Jika belum diaktifkan, link dan thumbnail langsung tetap dapat digunakan; unggahan foto ke cloud akan gagal sampai Firebase Storage tersedia. Mode lokal tetap mendukung foto di perangkat itu saja.
- Foto profil dipotong di browser (geser, atur zoom), disimpan sebagai gambar kecil pada profil Firestore.

## Privasi data

Jangan simpan data kas pribadi dalam repository publik. Transaksi, anggota, audit, traffic, dan pengaturan aplikasi disimpan di Firebase. Firestore Rules harus dipublikasikan agar role admin/member berlaku.

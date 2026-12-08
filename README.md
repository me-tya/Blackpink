# Pink Ledger · Kas Tim

Aplikasi kas bersama Blackpink dengan tema hitam-pink, dashboard interaktif, tampilan responsif untuk ponsel, impor Excel, ekspor CSV, transaksi tersinkron, dan album foto.

## Privasi data

Repository ini hanya berisi kode dan aturan akses. Jangan menambahkan nama anggota, nominal kas, foto, atau riwayat transaksi ke file kode. Transaksi disimpan di Cloud Firestore. Foto album disimpan di Firebase Storage setelah fitur Storage diaktifkan.

## Aplikasi

GitHub Pages: https://me-tya.github.io/Blackpink/

## Menjalankan dan menyinkronkan kas

1. Di Firebase, aktifkan Google pada Authentication dan buat database Cloud Firestore.
2. Tambahkan domain `me-tya.github.io` di Authentication → Settings → Authorized domains.
3. Salin `firestore.rules` ke Firestore → Rules, lalu klik Publish.
4. Setiap anggota masuk sekali dengan tombol **Masuk Google**. Catat UID dari Authentication, lalu buat dokumen `members/{UID}` melalui tab Data Firestore dengan isi `{ "role": "anggota" }`. Untuk bendahara, isi `{ "role": "bendahara" }`.
5. Anggota yang terdaftar melihat data kas bersama secara langsung.

## Memasukkan workbook kas

Di dashboard tekan **Impor Excel**, lalu pilih file `Kas_Tim_2024-2026.xlsx`. Impor membaca sheet **Buku Kas** dan aman diulang tanpa menggandakan baris karena memakai ID yang konsisten. Untuk database bersama, lakukan impor setelah masuk sebagai anggota yang telah didaftarkan. Setelah proses selesai, saldo dihitung dari seluruh transaksi yang ada di database.

## Album foto

Album berjalan lokal bila aplikasi digunakan tanpa Firebase. Agar foto bisa dibagikan dan tampil di semua perangkat:

1. Aktifkan Firebase Storage pada project.
2. Salin `storage.rules` ke Firebase Console → Storage → Rules, lalu publish.
3. Gunakan akun anggota terdaftar untuk mengunggah foto.

**Perhatian biaya:** Firebase Storage untuk project baru memerlukan paket Blaze (pay-as-you-go). Biaya dapat timbul berdasarkan pemakaian. Aplikasi tidak mengubah paket Firebase atau mengaktifkan penagihan secara otomatis. Persetujuan pengelola diperlukan sebelum mengaktifkannya.

## Fitur

- Saldo kas, ringkasan bulan berjalan, grafik enam bulan, dan transaksi terbaru.
- Impor Excel dan ekspor CSV.
- Pencarian, filter, pencatatan, ubah, dan hapus transaksi.
- Daftar anggota dari nama yang tercatat.
- Album foto dengan kompresi gambar sebelum disimpan.
- Layout responsif ponsel dan desktop.
- Mode lokal untuk mencoba tanpa database. Data lokal tidak dibagikan antarperangkat.

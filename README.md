# Pink Ledger · Kas Tim

Aplikasi web sederhana untuk mencatat setoran dan pengeluaran kas tim. Tampilan memakai palet hitam dan pink, dengan dashboard saldo, ringkasan bulanan, pencarian transaksi, daftar anggota yang muncul pada transaksi, serta ekspor CSV.

## Data dan privasi

Repository ini hanya menyimpan kode aplikasi dan aturan keamanan. Jangan memasukkan nama anggota, nominal kas, atau riwayat transaksi ke file HTML atau repository publik. Data transaksi disimpan di Cloud Firestore setelah Firebase dikonfigurasi. Tanpa konfigurasi Firebase, aplikasi berjalan dalam mode lokal di browser dan datanya tidak tersinkron ke perangkat lain.

## Menjalankan aplikasi

Buka `index.html` melalui GitHub Pages atau server web statis. GitHub Pages dapat diaktifkan dari **Settings → Pages**, lalu pilih branch `main` dan folder root.

## Menyalakan sinkronisasi Firebase

1. Buat project Firebase khusus untuk kas tim. Daftarkan aplikasi web, aktifkan **Authentication → Google**, lalu buat database **Cloud Firestore**.
2. Di Authentication, tambahkan domain GitHub Pages aplikasi pada daftar authorized domains.
3. Salin konfigurasi aplikasi web dari Firebase Console. Isi `apiKey`, `authDomain`, `projectId`, dan `appId` pada objek `firebaseConfig` di `index.html`. Web config bukan kata sandi; akses data tetap wajib dibatasi dengan Firestore Security Rules.
4. Salin isi `firestore.rules` ke **Firestore → Rules**, lalu publikasikan.
5. Setiap anggota masuk dengan Google satu kali. Pengelola membuat dokumen `members/{UID}` di Firestore untuk setiap UID yang diizinkan. Isi minimalnya: `{ "role": "anggota" }`. Gunakan `{ "role": "bendahara" }` untuk pengelola kas. UID dapat dilihat dari Firebase Authentication.
6. Muat ulang aplikasi dan masuk. Semua anggota yang terdaftar membaca koleksi transaksi yang sama secara langsung. Anggota dapat mengubah atau menghapus transaksi yang mereka buat; bendahara dapat mengelola semua transaksi.

## Isi dashboard

- Saldo kas dihitung dari seluruh setoran dikurangi pengeluaran.
- Kartu setoran dan pengeluaran menunjukkan total bulan berjalan.
- Grafik membandingkan arus kas enam bulan terakhir.
- Riwayat dapat dicari, difilter menurut jenis transaksi, diubah oleh pembuatnya, dan diekspor ke CSV.
- Mode lokal hanya cocok untuk mencoba tampilan. Data browser lokal tidak dibagikan antaranggota.

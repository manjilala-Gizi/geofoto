# GeoFoto Gizi v2 — Kamera Lapangan

GeoFoto Gizi v2 adalah penyempurnaan dari Versi 1. Aplikasi tetap berbasis web/PWA, tidak memerlukan login atau server, dan pengaturan tersimpan di browser/HP masing-masing pengguna.

## Fitur utama
- Kamera depan/belakang, pengaturan blitz, dan orientasi portrait/landscape.
- Cap foto berisi waktu pemotretan aktual, tanggal kegiatan, alamat, koordinat GPS, nama petugas, instansi, kegiatan, tempat, catatan, logo, dan kode foto.
- **Tanggal kegiatan dapat diatur manual oleh pengguna.**
- Format tanggal angka (13/11/2026) atau panjang (13 November 2026).
- Metadata EXIF tetap menggunakan waktu pemotretan aktual dan koordinat GPS aktual.
- Unduh/bagikan foto dan galeri sesi pemotretan.
- Dukungan PWA/offline untuk fungsi yang sudah tersimpan di cache.

## Pengaturan tanggal kegiatan
1. Ketuk chip kegiatan di bagian atas.
2. Isi nama kegiatan, tempat, dan catatan jika diperlukan.
3. Centang **Atur tanggal kegiatan secara manual**.
4. Pilih tanggal yang ingin dicantumkan pada foto.
5. Ketuk **Pakai**.
6. Tanggal pilihan akan tercetak pada watermark tanpa keterangan tambahan “Tanggal kegiatan” atau “foto diambil”. Jam pemotretan dan metadata EXIF tetap menunjukkan waktu pengambilan foto sebenarnya.

Jika pilihan manual tidak dicentang, tanggal pada foto mengikuti tanggal HP secara otomatis.

## Pemasangan di GitHub Pages
1. Buka repository GitHub yang digunakan untuk GeoFoto Gizi.
2. Unggah dan timpa seluruh file dari paket v2: `index.html`, `manifest.json`, `sw.js`, dan folder `icons`.
3. Pastikan GitHub Pages aktif pada branch dan folder yang benar.
4. Buka ulang aplikasi. Jika masih menampilkan versi lama, tutup aplikasi/browser lalu buka kembali. Service Worker v2 menggunakan cache baru untuk memuat pembaruan.

## Cara menggunakan
1. Buka aplikasi melalui HTTPS menggunakan Chrome Android atau Safari iPhone.
2. Izinkan akses kamera dan lokasi.
3. Isi nama petugas dan instansi pada menu Pengaturan.
4. Pilih kegiatan dan atur tanggal kegiatan bila diperlukan.
5. Tunggu GPS memperoleh lokasi. Ambil foto.
6. Pada Android, foto dapat diunduh ke folder Download. Pada iPhone, gunakan Bagikan lalu Simpan Gambar.

## Catatan penting
- Tanggal yang diatur manual hanya mengubah tanggal kegiatan yang tercetak pada watermark; bukan mengubah waktu asli pengambilan foto.
- EXIF tetap menyimpan waktu pemotretan aktual serta GPS yang tersedia.
- Alamat membutuhkan internet. Koordinat GPS membutuhkan izin lokasi dan sinyal GPS yang memadai.
- Galeri internal masih berupa galeri sesi berjalan; daftar foto dapat hilang saat halaman dimuat ulang. Foto yang sudah diunduh tetap berada di penyimpanan perangkat.
- Kode foto merupakan penanda unik, bukan jaminan bahwa foto tidak dapat diedit.
- Minta persetujuan sebelum memotret ibu, balita, atau warga. Hindari membagikan foto yang mengandung identitas atau lokasi sensitif tanpa izin.

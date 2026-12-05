# GeoFoto Gizi v2.1

## Pembaruan
- Pengaturan tanggal kegiatan manual dipindahkan ke menu **Pengaturan**, tepat di bawah pilihan format tanggal.
- Tanggal manual dapat diaktifkan/dinonaktifkan dari menu Pengaturan. Jika nonaktif, tanggal mengikuti HP.
- Tanggal manual tetap tersimpan sampai pengguna mengubah atau menonaktifkannya.
- Tanggal pada watermark disejajarkan secara vertikal dengan jam.
- Peta mini lokasi ditampilkan di kiri bawah watermark, berdampingan dengan alamat, koordinat, dan identitas petugas.
- Peta menggunakan tile OpenStreetMap dan pin lokasi dari koordinat GPS. Peta memerlukan internet; jika tile tidak berhasil dimuat, aplikasi menampilkan sketsa peta sederhana sebagai penanda lokasi.
- Jam pemotretan, koordinat GPS, dan EXIF tetap menggunakan data aktual.

## Cara mengatur tanggal
1. Tekan ikon roda gigi.
2. Di bawah **Format tanggal**, centang **Gunakan tanggal kegiatan manual**.
3. Pilih tanggal kegiatan.
4. Tekan **Simpan**.
5. Untuk kembali ke tanggal otomatis, hilangkan centang dan tekan **Simpan**.

## Cara memperbarui
Unggah seluruh isi paket ke repository GitHub Pages yang sama, timpa file lama termasuk `index.html`, `sw.js`, `manifest.json`, dan folder `icons`. Tutup aplikasi lalu buka kembali. Cache service worker telah dinaikkan ke versi baru.

## Catatan
- Peta membutuhkan koneksi internet untuk memuat tile OpenStreetMap. Koordinat GPS tetap digunakan untuk pin.
- Jika browser atau jaringan memblokir pemuatan tile lintas domain, peta mini akan menggunakan sketsa lokasi sebagai fallback.
- Foto dan koordinat dapat mengandung informasi sensitif. Minta persetujuan sebelum mendokumentasikan warga dan sebelum membagikan foto.
- Galeri foto internal masih bersifat sesi, mengikuti keterbatasan Versi 1/2.

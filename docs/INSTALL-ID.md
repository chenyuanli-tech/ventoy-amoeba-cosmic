# Panduan Instalasi AMOEBA COSMIC

## Persiapan
- Flashdisk yang sudah dipasang Ventoy.
- Backup data flashdisk sebelum memasang atau memperbarui Ventoy.
- ISO milik sendiri dari sumber resmi/tepercaya.

## Pemasangan tema
1. Unduh repository sebagai ZIP melalui tombol **Code → Download ZIP**, atau clone repository.
2. Ekstrak arsip.
3. Buka partisi data utama USB Ventoy, bukan partisi kecil `VTOYEFI`.
4. Salin folder `ventoy` dan `ISO` dari repository ke root partisi utama USB.
5. Jika Windows menanyakan penggabungan folder, pilih gabungkan. Jika `ventoy.json` sudah ada, backup dahulu lalu gabungkan pengaturan secara manual; jangan menimpa konfigurasi pribadi tanpa memeriksanya.
6. Masukkan ISO ke subfolder kategori.
7. Boot dari USB untuk menguji tema.

## Mengganti nama ISO
Nama alias di `ventoy/ventoy.json` hanya cocok untuk nama/path contoh yang tercantum. Jika file ISO berbeda nama, ubah nilai `image` agar sama persis dengan path ISO di USB, atau hapus entri alias tersebut.

## Catatan ASUS X550DP
Untuk kompatibilitas dengan BIOS Legacy laptop lama, skema MBR saat instalasi Ventoy biasanya pilihan yang sesuai. Pengaturan MBR/GPT tidak diubah oleh file tema ini. Windows 7 mungkin memerlukan driver USB 3.0 tambahan. Uji boot Legacy dan UEFI sesuai opsi firmware yang tersedia.

## Troubleshooting tampilan
Jika mode grafis tidak tampil baik, hapus properti `gfxmode` dari bagian `theme` di `ventoy.json`, lalu coba boot kembali.

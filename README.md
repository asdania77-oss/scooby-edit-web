# SCOOBY EDIT Web

Editor video di browser oleh **Duha / DWDA** (Lombok Timur). Satu file `index.html` mandiri, tanpa framework dan tanpa CDN — buka file-nya atau host di GitHub Pages, langsung bisa dipakai.

## Fitur

- Impor video, foto, dan audio dari perangkat (banyak berkas sekaligus)
- Pratinjau kanvas dengan rasio 16:9, 9:16, 1:1, 4:5
- Timeline tiga jalur (Video/Foto, Audio, Teks): seret klip untuk memindah, seret ujung klip untuk trim, zoom timeline
- Bagi klip di playhead, salin klip, hapus klip
- Teks overlay: isi, ukuran, posisi tegak, warna
- Filter CSS per klip (Vivid, Vintage, Hitam Putih, Kontras, Soft, Neon, Negatif)
- Kecepatan 0,25×–3× dan volume per klip
- **Zoom Ikuti Kursor**: nyalakan toggle-nya, atur level 1,2×–3×, lalu gerakkan mouse di atas pratinjau — kanvas memperbesar area mengikuti kursor dengan gerakan halus dan tetap di dalam batas frame. **Klik** di pratinjau untuk menampilkan penuh area yang diklik: zoom masuk 3× ke titik klik, tahan sebentar, lalu kembali halus. Berlaku di pratinjau dan ikut terekam saat ekspor (gerakkan/klik kursor selama ekspor untuk mengarahkan zoom-nya)
- Ekspor + unduh hasil langsung dari browser
- Mobile-first, tombol besar, menghormati safe-area/status bar

## Batas ekspor browser (jujur)

- Ekspor memakai `canvas.captureStream` + `MediaRecorder`, berjalan **real-time**: lama ekspor sama dengan durasi video. Tab jangan ditutup selama ekspor.
- Format hasil mengikuti dukungan browser: **MP4** bila browser mendukung (mis. Safari/Chrome baru), kalau tidak **WebM**. WebM tidak selalu bisa diputar di semua pemutar/galeri HP.
- Kualitas dibatasi bitrate pilihan (2,5 / 6 / 12 Mbps) dan resolusi kanvas.
- Codec sumber yang tidak bisa diputar browser (mis. sebagian H.265/HEVC di Chrome) tidak bisa diimpor di versi web; pakai aplikasi Android SCOOBY EDIT untuk berkas seperti itu.
- Semua berkas diproses lokal di perangkat, tidak diunggah ke server mana pun.

## Cara pakai

1. Buka halaman web-nya.
2. Ketuk **Impor Video / Foto / Audio**, pilih berkas.
3. Atur klip di timeline, tambah teks/filter sesuai kebutuhan.
4. Ketuk **Ekspor & Unduh Video**, tunggu sampai selesai, berkas hasil terunduh.

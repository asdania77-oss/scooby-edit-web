# SCOOBY EDIT Web

Editor video di browser oleh **Duha / DWDA** (Lombok Timur). Satu file `index.html` mandiri, tanpa framework dan tanpa CDN — buka file-nya atau host di GitHub Pages, langsung bisa dipakai.

## Fitur

- Impor video, foto, dan audio dari perangkat (banyak berkas sekaligus)
- Pratinjau kanvas dengan rasio 16:9, 9:16, 1:1, 4:5
- Timeline tiga jalur (Video/Foto, Audio, Teks): seret klip untuk memindah, seret ujung klip untuk trim, zoom timeline
- Bagi klip di playhead, salin klip, hapus klip
- Teks overlay: isi, ukuran, posisi tegak, warna
- Filter CSS per klip (Vivid, Vintage, Hitam Putih, Kontras, Soft, Neon, Negatif)
- **Filter & Warna (preset LUT/warna buatan sendiri)**: Teal & Orange, Sinematik, Retro 70-an, Pastel, Noir, Hangat, Dingin, Vivid Pop, Faded Film, Sunset, Hutan, Neon Malam, Kulit Lembut, Mono Biru, Sepia, Kontras Keras, Dreamy — klik tombolnya untuk menerapkan ke klip video/foto terpilih, atur **slider intensitas filter**
- **Efek WebGL gaya CapCut**: Zoom Blur, Tilt Shift, Lens Blur, Blur Lembut, Swirl, Bulge, Pinch, Ink, Halftone, Dot Screen, Denoise, Unsharp/Tajam, Vignette, Noise/Grain, Pixelate, Edge Work — klik tombolnya untuk menerapkan ke klip terpilih, atur **slider intensitas efek**
- **Impor LUT warna `.cube` (3D)** per klip + slider intensitas LUT; LUT ikut tersimpan di berkas proyek/autosave
- Kecepatan 0,25×–3× dan volume per klip
- **Zoom Ikuti Kursor Video**: untuk video rekaman layar. Nyalakan toggle-nya dan atur level 1,2×–3× — editor mendeteksi otomatis panah kursor putih **di dalam video** (bukan mouse editor) dari analisis frame, lalu zoom kanvas mengikuti posisi kursor itu dengan kursor **selalu tepat di tengah kanvas** (transform memetakan titik kursor persis ke pusat kanvas, tanpa clamp tepi — bila kursor dekat tepi video, area di luar video tampil sebagai background hitam agar kursor tetap di tengah). Deteksi berjalan tiap ±33ms dengan prediksi kecepatan dan smoothing responsif berbasis waktu supaya kursor tidak tertinggal/lag. Saat kursor video berhenti sesudah bergerak atau tampilan di titiknya berubah (tanda klik), zoom masuk lebih penuh (3×) fokus ke titik klik, tahan sebentar, lalu kembali halus. Status deteksi tampil di samping slider. Berlaku di pratinjau dan ikut terekam saat ekspor real-time.
  - Batas deteksi: bekerja untuk panah standar putih bertepi hitam pada rekaman layar yang cukup tajam. Kursor bentuk lain (tangan, I-beam teks, kursor berwarna/besar, kursor yang disembunyikan perekam), video buram/terkompresi berat, atau latar putih terang bisa membuat deteksi meleset atau hilang sesaat; bila hilang lebih dari sesaat zoom kembali halus ke tengah. Deteksi klik bersifat perkiraan dari berhentinya kursor/perubahan tampilan, bukan data klik asli dari rekaman.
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
4. Di panel kanan klik tombol **Ekspor** untuk membuka isinya, lalu ketuk **Ekspor & Unduh Video**, tunggu sampai selesai, berkas hasil terunduh.

## Tampilan desktop & fitur profesional

Layout utama **desktop**: toolbar atas ramping dengan satu tombol kecil titik tiga (⋮) di pojok kanan atas — klik untuk membuka menu bahasa ID/EN, template, dan simpan/buka proyek — panel kiri Media, pratinjau tengah besar, panel kanan Properti, dan timeline lebar rapat langsung di bawah kanvas + tombol transport (tanpa ruang kosong besar; panel samping menggulir di dalam tingginya sendiri). Semua panel bisa di-resize: seret handle ⋮ di antara panel kiri/pratinjau/panel kanan untuk lebarnya, handle ⋯ di bawah pratinjau untuk tinggi pratinjau, dan handle ⋯ di atas timeline untuk tinggi timeline; isi menyesuaikan tetap di dalam frame dan ukuran tersimpan di browser. Di layar kecil layout menyusut bertumpuk, tetapi prioritasnya desktop.

- **Panel kanan daftar tombol (accordion)**: fitur panel Klip Terpilih tidak tampil semua memanjang. Tiap fitur satu baris tombol — Klip Terpilih (dasar: filter, kecepatan, volume, teks), Filter & Warna, Efek, Overlay & Transform, Keyframe Animasi, Transisi Masuk, Color Grading, Chroma Key, Stabilisasi, Audio, Ekspor. Klik tombolnya untuk menampilkan isi fitur itu, klik lagi untuk menyembunyikan. Saat halaman dibuka, semua tertutup kecuali dasar klip (Klip Terpilih) yang terbuka.
- **Filter & efek per klip**: di tombol **Filter & Warna** ada daftar tombol preset warna + impor LUT `.cube`; di tombol **Efek** ada daftar tombol efek WebGL. Pilih klip video/foto di timeline, klik preset/efek untuk menerapkannya ke klip itu saja (klip utama maupun overlay), lalu atur intensitasnya dengan slider. Filter preset, LUT `.cube`, dan efek bisa dipakai bersamaan dan ikut terekam saat ekspor. Pemrosesan WebGL dibatasi sisi terpanjang 1280px demi kelancaran, jadi ekspor 1080p dengan efek bisa sedikit lebih lembut; efek blur berat di perangkat lemah bisa menurunkan FPS pratinjau/ekspor. LUT `.cube` yang didukung adalah LUT 3D (ukuran 2–64, termasuk `DOMAIN_MIN/MAX`); LUT 1D belum didukung. Bila browser tidak punya WebGL, filter/efek ini tidak berjalan dan video tampil apa adanya.
- **Multi-track**: Video/Foto, Overlay, Audio, Teks, Subtitle. Klip visual dijadikan overlay lewat panel kanan (posisi X/Y, skala, opasitas).
- **Keyframe** posisi/skala/opasitas untuk teks & overlay: atur nilai, ketuk "Keyframe di Playhead", ulangi di waktu lain — nilai diinterpolasi halus.
- **Transisi masuk** fade/slide/zoom per klip dengan durasi.
- **Color grading**: brightness, contrast, saturation, temperature, vignette, di luar filter preset.
- **Subtitle** manual + impor berkas `.srt`. Klik subtitle yang tampil di pratinjau, atau klik klip subtitle di timeline (tanpa menyeret), untuk memilihnya dan membuka editor teks langsung di atas pratinjau — ubah kata-katanya dan perubahan langsung tampil di kanvas, timeline, dan panel properti; tekan Enter/Selesai untuk menutup. Subtitle digambar sesudah transform Zoom Ikuti Kursor Video, jadi selalu tampil penuh di bagian bawah frame dan tidak kepotong zoom (termasuk saat ekspor); teks panjang otomatis membungkus ke baris berikutnya.
- **Chroma key**: hapus background satu warna pada overlay (warna kunci + toleransi). Hasil terbaik pada background polos merata; tepi rambut/objek semi-transparan bisa kasar.
- **Stabilisasi sederhana**: crop 7% + estimasi geser global antarframe yang dihaluskan. Membantu goyangan kecil; bukan pengganti gimbal/stabilisasi profesional, gerakan besar/rolling shutter tidak teratasi.
- **Audio mixing**: volume per klip + fade in/out per klip.
- **Template proyek**: YouTube Landscape, TikTok/Reels Portrait, Promo UMKM, Tutorial Rekaman Layar (rasio + teks pembuka/penutup; template tutorial menyalakan Zoom Ikuti Kursor Video).
- **Simpan/buka proyek JSON + autosave localStorage**: yang disimpan metadata klip, teks, subtitle, keyframe, grading, dsb. Berkas media (video/foto/audio) **tidak** ikut tersimpan — saat proyek dibuka, impor ulang media dengan nama berkas yang sama dan klipnya pulih otomatis.
- **Ekspor**: pilihan resolusi (480p/720p/1080p/ikuti kanvas), FPS 24/30/60, bitrate. Tetap real-time via MediaRecorder (lihat batas ekspor di atas); FPS/resolusi tinggi membebani perangkat dan hasil akhir mengikuti kemampuan browser.
- **Multi-bahasa** Indonesia/English untuk label utama antarmuka.

## Sumber terbuka & lisensi

- Efek WebGL di editor ini (zoom blur, tilt shift, lens blur, swirl, bulge/pinch, ink, halftone, denoise, unsharp mask, vignette, noise, dll) terinspirasi dari **glfx.js** oleh Evan Wallace — https://evanw.github.io/glfx.js/docs/ — yang dirilis di bawah **lisensi MIT**. Shader di `index.html` ditulis ulang secara ringkas agar editor tetap satu file mandiri tanpa CDN.
- Preset warna (Teal & Orange, Sinematik, Retro, Pastel, Noir, dll) adalah buatan sendiri untuk SCOOBY EDIT.
- **Tidak ada aset, filter, atau efek asli CapCut** yang dipakai — CapCut bukan open source. Yang dibuat adalah fitur sejenis dari sumber terbuka.
- Berkas LUT `.cube` yang diimpor pengguna adalah tanggung jawab pengguna (pastikan lisensinya mengizinkan pemakaianmu).

Lisensi MIT glfx.js (ringkas): perangkat lunak disediakan "sebagaimana adanya" tanpa jaminan apa pun; pemberitahuan hak cipta dan izin ini harus disertakan dalam semua salinan atau bagian substansial perangkat lunak. Teks lisensi lengkap: https://evanw.github.io/glfx.js/docs/

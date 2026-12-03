# Hasil /clone — prathamfolio.com

Tanggal: 2026-12-03

## 1. Ringkasan

**Status: belum selesai / paket parsial, bukan clone situs yang dapat dijalankan.**

Sumber: https://prathamfolio.com/
Folder tujuan: https://drive.google.com/drive/folders/1num377CmAdoslPOLNZei7WvXAOwU-SWZ

Akses tulis Drive berhasil dibuktikan melalui pembuatan tujuh subfolder dan pengunggahan satu font asli. Paket memuat CSS yang berhasil disimpan, katalog aset parsial, peta folder Drive, serta laporan ini. Tidak dibuat HTML atau JavaScript rekonstruksi, aset pengganti, maupun placeholder. Persyaratan pelestarian 100% DOM belum dapat dipenuhi.

## 2. Daftar item nav yang di-clone

Berikut **target yang teridentifikasi, belum berhasil di-clone**:

| Navigasi | URL sumber | Target lokal | Status |
|---|---|---|---|
| Pratham | https://prathamfolio.com/ | index.html | HTML utuh belum diperoleh |
| About Me | https://prathamfolio.com/about-me/ | about-me.html | HTML utuh belum diperoleh |
| Projects | https://prathamfolio.com/projects/ | projects.html | HTML utuh belum diperoleh |

Hanya tiga halaman ini yang masuk cakupan. Endpoint REST/CSS yang diperiksa adalah sumber pendukung, bukan tambahan halaman clone. Tidak ada penelusuran rekursif halaman di luar navigasi awal.

## 3. Daftar link internal yang tidak di-clone → URL asli

Daftar lengkap belum tersedia karena atribut HTML tidak dapat diekstrak secara utuh. Tidak ada tautan yang sengaja dibuang atau diganti. URL aset dalam CSS tetap mengacu ke sumber asli; URL relatif pada CSS yang diproses telah diabsolutkan. Belum ada HTML untuk ditulis ulang ke tautan lokal.

## 4. Statistik assets per tipe & status upload Drive

Katalog `assets.json` **tidak lengkap** (`complete: false`); hanya mencakup URL dalam CSS tersimpan dan sebagian temuan sumber. Angka berikut bukan jumlah seluruh aset situs.

| Tipe | Jumlah terdeteksi |
|---|---:|
| fonts | 7 |
| images | 12 |
| svg | 1 |

| Status | Jumlah |
|---|---:|
| belum-diunduh | 18 |
| berhasil-upload | 1 |
| gagal-unduh | 1 |

Font `swiper-icons.woff` (1.632 byte) diekstrak dari data URI asli; signature WOFF dan panjang header sesuai. Berhasil diunggah ke:
https://drive.google.com/file/d/1he5f1yUkEUYNNwAZPJFlyiSQD7JFLMr0/view

Subfolder `images`, `videos`, `svg`, `fonts`, `icons`, `documents`, dan `other` telah dibuat; ID tersimpan di `drive-folders.json`. Hanya `fonts` yang berisi unggahan dari pekerjaan ini. Aset berstatus `belum-diunduh` belum dicoba satu per satu; tidak dilabeli seolah setiap URL telah diuji gagal.

Temuan metadata Media Library sebelumnya menunjukkan berkas berikut melampaui 50 MB dan tidak diunduh. Path URL lengkap tidak tersimpan secara andal sehingga tidak ditebak untuk katalog:

| Nama | Ukuran byte | Keputusan |
|---|---:|---|
| copy_1271E7A3-502A-46DC-8C3E-965781A263ED.mov | 54.523.727 | dilewati-terlalu-besar |
| copy_971F372E-3A50-4C44-8003-D6258EA65552.mov | 123.259.724 | dilewati-terlalu-besar |
| a3.pdf | 90.230.466 | dilewati-terlalu-besar |
| PaperBoat-Consumer-Behaviour-1.pdf | 94.932.726 | dilewati-terlalu-besar |
| Media-Planning-3.pdf | 110.563.937 | dilewati-terlalu-besar |

## 5. Hasil verifikasi per halaman

| Halaman | Jumlah elemen asli/lokal | id/class & data/aria | style/onclick inline | Hasil |
|---|---|---|---|---|
| index.html | Tidak tersedia / berkas tidak dibuat | Belum terverifikasi | Tidak dapat dihitung | Tidak lulus |
| about-me.html | Tidak tersedia / berkas tidak dibuat | Belum terverifikasi | Tidak dapat dihitung | Tidak lulus |
| projects.html | Tidak tersedia / berkas tidak dibuat | Belum terverifikasi | Tidak dapat dihitung | Tidak lulus |

Jumlah HTML aktual: **0**, target: **3**. Tidak dinyatakan cocok. Tidak ada pengujian visual/browser karena halaman clone belum tersedia. Katalog JSON dapat diparse; satu font diperiksa header binernya. Verifikasi kelengkapan CSS terhadap sumber utuh dan urutan muat belum dapat dilakukan.

## 6. Masalah dan keterbatasan

- Unduhan langsung ke `prathamfolio.com` dari sandbox gagal (`SSL_ERROR_SYSCALL`); domain berada di luar daftar host jaringan yang diizinkan. Ini bukan bukti situs mati atau memerlukan login.
- Pembaca web menyediakan teks terproses, bukan source HTML mentah. Tag pembuka, atribut, SVG, serta sebagian ekspresi JavaScript terhapus, termasuk HTML yang dibungkus JSON REST. Sumber itu tidak aman untuk merekonstruksi DOM atau JS dengan akurasi 100%.
- `eicons.svg` gagal/tidak ditemukan melalui pembaca web (HTTP 500). Aset biner lain yang belum diuji tidak dinyatakan 404.
- Metadata head, DOCTYPE, atribut html/body, komentar, script, serta DOM runtime belum tersimpan lengkap. Tidak dibuat pengganti berdasarkan perkiraan.
- `css/index.css`, `css/about-me.css`, dan `css/projects.css` tersedia dari CSS Elementor yang disimpan. `css/style.css` menggabungkan bagian CSS bersama yang tersedia; bukan seluruh dependency situs. Normalisasi escape Markdown dan URL bukan bukti kesetaraan byte sumber.
- `css/nayla-style.partial.css` sengaja diberi nama parsial: hanya potongan 0–4 dari 39 stylesheet tema. Jangan menganggapnya lengkap. CSS widget gabungan berasal dari beberapa berkas; asal setiap deklarasi dan seluruh URL belum dapat diaudit ulang.
- Pemisahan script, preservasi defer/async/module, pemindahan JSON-LD, rewrite navigasi, inventaris inline SVG, serta verifikasi URL kosong belum selesai. Tidak ada JS buatan untuk mengganti interaksi asli.

## 7. Cara membuka

Ekstrak `clone-prathamfolio.com-20261203.zip`, lalu baca `result.md` dan `assets.json`. Paket ini **belum dapat dibuka sebagai situs clone** karena tidak memuat tiga HTML wajib.

Untuk melanjutkan tanpa mengarang elemen, diperlukan unggahan arsip source asli tiga halaman beserta CSS/JS (misalnya hasil “Save Page, Complete” untuk masing-masing halaman), atau lingkungan pengunduhan yang dapat mengakses domain sumber. Jika membutuhkan DOM setelah JavaScript berjalan, sertakan pula snapshot DOM hasil browser. Jangan mengirim kredensial atau cookie login. Setelah sumber utuh tersedia, pemisahan berkas, pengunggahan aset, serta pemeriksaan DOM dapat dilanjutkan.

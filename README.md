# Yayasan Taqwa Cerdas Kreatif: beranda (prototipe)

Prototipe beranda baru untuk **Yayasan Taqwa Cerdas Kreatif · Alfa Centauri Schools, Bandung**. Halaman ini menaungi Daycare & Preschool, SD, SMP, SMA, English Now, dan LCDU.

Status: **prototipe gerak (v7, 7 Desember 2026)**. Isi bertanda "Teks contoh" masih menunggu rumusan resmi dari Yayasan.

## Isi repo

```
index.html   seluruh halaman: HTML, CSS, dan JavaScript dalam satu berkas (ID + EN)
img/         gambar yang dipakai halaman (WebP/PNG/JPG)
```

Halaman ini sepenuhnya statis: tidak ada proses build dan tidak ada dependensi. Pustaka luar hanya Google Fonts (Fraunces + Plus Jakarta Sans).

## Menjalankan di komputer

Gunakan server lokal, jangan membuka berkasnya langsung. Tekstur planet dibaca lewat canvas, dan sebagian peramban membatasi canvas pada `file://`.

```bash
python3 -m http.server 8000
# atau
npx serve .
```

Lalu buka `http://localhost:8000`. Versi Inggris: `http://localhost:8000/?lang=en`.

## Menyambungkan ke Vercel (nanti)

1. Vercel → Add New → Project → impor repo `reyhanadiva/yayasan`.
2. Framework Preset: **Other**. Build Command: kosong. Output Directory: `.` (akar repo).
3. Deploy. Setiap push ke `main` akan tayang otomatis, dan setiap branch atau pull request mendapat tautan preview.

## Daftar periksa sebelum rilis

- [ ] `og:url` dan `og:image` di `<head>` saat ini menunjuk ke `yayasan-eight.vercel.app` (agar pratinjau tautan prototipe muncul); ganti ke domain final saat rilis.
- [ ] Hapus "(prototipe)" dari `<title>`.
- [ ] Kalimat arti Taqwa, Cerdas, dan Kreatif dari Yayasan (sekarang teks contoh).
- [ ] WhatsApp, email, dan Instagram resmi Yayasan (sekarang "menyusul").
- [ ] Daftar dan logo mitra dikonfirmasi.
- [ ] Foto asli untuk tiap slot (lihat panduan di bawah).
- [ ] Uji di iPhone (Safari) dan Android kelas menengah.

## Panduan foto nilai (Taqwa · Cerdas · Kreatif)

Ada 9 slot tetap. Tiap slot bisa berisi **1–3 foto**; jika lebih dari satu, foto berganti tiap 6 detik saat nilainya tampil. Pembagian unit di bawah masih usulan dan diputuskan Yayasan.

| Slot (`data-slot`) | Bingkai | Rasio foto | Usulan isi |
|---|---|---|---|
| `taqwa-1` | kubah kiri | 3:4 tegak | SMA/SMP: munaqosyah, tahfidz |
| `taqwa-2` | kubah kanan | 3:4 tegak | LCDU |
| `taqwa-3` | kubah kecil kanan atas | 3:4 tegak | Belum ditentukan (sementara: foto kegiatan di koridor) |
| `cerdas-1` | kaca pembesar | 1:1, objek di tengah | SD: eksperimen sains |
| `cerdas-2` | buku catatan | 4:3 mendatar | English Now |
| `cerdas-3` | papan jepit | 4:3 mendatar | Belum ditentukan (sementara: foto siswa membaca) |
| `kreatif-1` | polaroid | 1:1 | Daycare/TK |
| `kreatif-2` | kertas sobek berselotip | 4:3 mendatar | SMP |
| `kreatif-3` | prangko | 4:5 tegak | SMA |

Cara menambah foto: simpan berkas di `img/` (WebP, sisi panjang ±1200 px), lalu tambahkan `<img src="img/nama.webp" alt="">` di dalam `<span class="foto">` pada slot yang dimaksud.

Aturan foto:
- Foto asli kegiatan sekolah, bukan buatan AI.
- Ada izin dari sekolah dan orang tua.
- Hindari close-up wajah anak tanpa izin.

## Sumber data dan atribusi

- **Peta lokasi:** jalan dan titik sekolah dari © kontributor OpenStreetMap (ODbL), diambil Desember 2026.
  - Jalan utama dan jalan sedang sudah dicek ulang terhadap OSM (selisih ≤ ±6 m).
  - Jalan lingkungan lengkap dalam radius ±900 m dari tiap sekolah; di luar radius itu disederhanakan.
  - Proyeksi: `x = (lon − 107.571) × 18604.65`, `y = (−6.893 − lat) × 18604.65` (viewBox 1600×763; 84,2 satuan = 500 m).
- **Data unit:** alamat, kontak, dan akreditasi diambil dari situs resmi Yayasan dan situs tiap unit (dicek 1 dan 7 Desember 2026).
- **Ilustrasi:** nebula, planet, pemandangan fajar, benda Cerdas/Kreatif, pita cat, dan ornamen dibuat dengan ChatGPT (tanpa orang, tanpa teks, tanpa kaligrafi).
- **Foto siswa:** milik Alfa Centauri Schools.

## Aksesibilitas

Halaman ini sudah mendukung:
- navigasi keyboard, dengan fokus yang selalu terlihat;
- teks alternatif pada gambar;
- pengaturan `prefers-reduced-motion` dari perangkat (gerak dimatikan);
- versi bahasa Inggris (`?lang=en`, pilihan bahasa tersimpan).
